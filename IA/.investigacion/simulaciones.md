# Simulaciones de Servir modelos, índice vectorial y agentes

Código de las cuentas y simulaciones propias que citan las notas, tal como se corrió el 2026-12-26 (Python 3.13; scikit-learn 1.10.0, numpy 2.5.5 y PostgreSQL 18 donde se usan).

## ruteo.py

```python
import random
from collections import OrderedDict
R, INQ, CAP, PRE, PROPIO, N = 4, 32, 8, 6000, 500, 40000
# CAP: prefijos que entran en cada replica (LRU)
def correr(politica, peso0):
    rnd = random.Random(7)
    pesos = [peso0] + [(1 - peso0) / (INQ - 1)] * (INQ - 1)
    cache = [OrderedDict() for _ in range(R)]
    trabajo, aciertos = [0] * R, 0
    for i, t in enumerate(rnd.choices(range(INQ), pesos, k=N)):
        menos = min(range(R), key=lambda r: trabajo[r])
        if politica == "parejo": r = i % R
        elif politica == "fijo": r = t % R
        else:
            con = [r for r in range(R) if t in cache[r]]
            r = min(con, key=lambda r: trabajo[r]) if con else menos
            if trabajo[r] > trabajo[menos] + 20000: r = menos
        if t in cache[r]: aciertos += 1; trabajo[r] += PROPIO
        else: trabajo[r] += PRE + PROPIO
        cache[r][t] = 1; cache[r].move_to_end(t)
        if len(cache[r]) > CAP: cache[r].popitem(last=False)
    m = sum(trabajo)
    print(f"{politica:8} peso0={peso0:.3f} aciertos={aciertos/N:.1%} tokens={m/1e6:.1f}M mas cargada={max(trabajo)/m:.1%}")
for w in (1/32, 0.4):
    for p in ("parejo", "fijo", "mixto"): correr(p, w)
```

## hash.py

```python
from hashlib import sha256

def bloques(tokens, sal="", n=4):
    padre, ids = sal, []
    for i in range(0, len(tokens) - n + 1, n):   # solo bloques completos
        padre = sha256(repr((padre, tokens[i:i+n])).encode()).hexdigest()[:6]
        ids.append(padre)
    return ids

def en_comun(a, b):
    k = 0
    while k < min(len(a), len(b)) and a[k] == b[k]: k += 1
    return k * 4                                 # tokens reutilizados

fijo = list(range(10))                           # 10 tokens iguales
a, b = fijo + [91, 92, 93], fijo + [81, 82, 83]
print(en_comun(bloques(a), bloques(b)))              # 8, no 10
print(en_comun(bloques([1] + a), bloques([2] + b)))  # 0: cambió el primero
print(en_comun(bloques(a, "ana"), bloques(a, "beto")))  # 0: otra sal
```

## ivf.py

```python
import numpy as np
rng = np.random.default_rng(7)
N, D, L, K, Q = 20000, 64, 141, 10, 200          # L = raiz de N
temas = rng.normal(size=(60, D))
def muestra(n):
    x = temas[rng.integers(60, size=n)] + rng.normal(scale=1.2, size=(n, D))
    return x / np.linalg.norm(x, axis=1, keepdims=True)
X, C = muestra(N), muestra(Q)

centros = X[rng.choice(N, L, replace=False)]     # k-means, 10 vueltas
for _ in range(10):
    lista = (X @ centros.T).argmax(1)
    for j in range(L):
        if (lista == j).any():
            c = X[lista == j].mean(0); centros[j] = c / np.linalg.norm(c)
lista = (X @ centros.T).argmax(1)

exacto = np.argsort(-(C @ X.T), axis=1)[:, :K]
orden = np.argsort(-(C @ centros.T), axis=1)
for p in (1, 4, 12, 40, 141):
    hits = vistos = 0
    for q in range(Q):
        cand = np.flatnonzero(np.isin(lista, orden[q, :p]))
        top = cand[np.argsort(-(X[cand] @ C[q]))[:K]]
        hits += len(set(top) & set(exacto[q])); vistos += len(cand)
    print(p, f"recall@10 {hits/(Q*K):.2f}", f"compara {vistos/(Q*N):.1%}")

# filtro: posfiltrar los 40 mas cercanos
for frac in (0.5, 0.1, 0.01):
    pasa = rng.random(N) < frac
    top40 = np.argsort(-(C @ X.T), axis=1)[:, :40]
    n = np.minimum(pasa[top40].sum(1), K)
    print(frac, "resultados medios de 10:", n.mean(), "consultas con menos de 10:", (n < K).mean())
```

## durable.py

```python
import json, random, sqlite3

db = sqlite3.connect(":memory:", isolation_level=None)
db.execute("CREATE TABLE historial (flujo, paso, resultado, PRIMARY KEY (flujo, paso))")
cobros = []                      # el servicio externo: lo que de verdad se cobró
vistas = {}                      # las claves que ese servicio ya procesó

def paso(flujo, nombre, accion, caida=False):
    fila = db.execute("SELECT resultado FROM historial WHERE flujo=? AND paso=?",
                      (flujo, nombre)).fetchone()
    if fila:
        return json.loads(fila[0])            # ya se hizo: devuelve lo grabado
    resultado = accion(f"{flujo}/{nombre}")   # la clave es igual en cada reintento
    if caida:
        raise SystemExit("el proceso murió antes de grabar")
    db.execute("INSERT INTO historial VALUES (?,?,?)", (flujo, nombre, json.dumps(resultado)))
    return resultado

llamadas = []
def modelo(clave):
    llamadas.append(clave)
    return {"monto": random.choice([80, 100, 120])}

def reembolsar(monto, con_clave):
    def accion(clave):
        if con_clave and clave in vistas:
            return vistas[clave]
        cobros.append(monto)
        vistas[clave] = "ok"
        return "ok"
    return accion

def flujo(id, con_clave, caida=False):
    plan = paso(id, "plan", modelo)
    paso(id, "reembolso", reembolsar(plan["monto"], con_clave), caida)

if __name__ == "__main__":
    random.seed(7)
    for con_clave in (False, True):
        cobros.clear(); vistas.clear(); llamadas.clear()
        id = f"t-{con_clave}"
        try: flujo(id, con_clave, caida=True)
        except SystemExit as e: print(e)
        flujo(id, con_clave)
        print("con clave" if con_clave else "sin clave", "| modelo:", len(llamadas), "| reembolsos:", cobros)
```

## sin_grabar.py

La tercera fila de la tabla de [ejecución durable](../Agentes/ejecucion-durable.md): la respuesta del modelo no se graba y la clave sale del monto. Corrida sola, con semilla 7, imprime `modelo: 2 | reembolsos: [100, 80]`.

```python
import random
random.seed(7)
cobros, vistas, llamadas = [], set(), 0

def modelo():
    global llamadas
    llamadas += 1
    return random.choice([80, 100, 120])

def intento(caida=False):
    monto = modelo()                      # no se graba antes de actuar
    clave = f"t-1/reembolso/{monto}"      # el error: la clave sale de lo que generó el modelo
    if clave not in vistas:
        vistas.add(clave)
        cobros.append(monto)
    if caida: raise SystemExit

try: intento(caida=True)
except SystemExit: pass
intento()
print("sin grabar | modelo:", llamadas, "| reembolsos:", cobros)
```

La nota abre SQLite con `isolation_level=None`. Se comprobó en un archivo, matando el proceso con `os._exit` después del `INSERT`: con la conexión por defecto quedan 0 filas; con `isolation_level=None`, 1.

## Identidad delegada: los ataques

Se corrió con PostgreSQL 18.4, en un servidor temporal con socket local y sin red. `correr.sh` crea el servidor, aplica los bloques de la [nota](../Agentes/identidad-delegada.md) tal como están publicados, ataca y borra todo. Los archivos `nota_*` son esos bloques; en `nota_ident`, la cuenta `tickets` se cambia por la del sistema que corre la prueba.

| Ataque | Cuenta común y variable | Lo que dice la nota ahora |
|---|---|---|
| 1. Vista, función `SECURITY DEFINER` o vista materializada del dueño | 1, 2, 3 y 4 | ninguna fila; con `security_invoker`, 1 y 3 |
| 1 bis. Lo mismo, creado por un superusuario o un rol con `BYPASSRLS` | no se probó | **1, 2, 3 y 4** si alguien lo comparte con el grupo. La política no lo frena: lo evita la regla escrita en la nota y lo detecta `control.sql`. Con `security_invoker`, 1 y 3 |
| 2. Rol miembro del dueño | 1, 2, 3 y 4 | con `FORCE`, 1 y 3, pero puede apagar la regla y ver las cuatro. La nota lo prohíbe y `control.sql` lo detecta |
| 3. `set_config` en SQL libre o dentro del `WHERE` | 2 | 1 y 3 |
| 3 bis. `SET ROLE beto`, `RESET ROLE`, `SET SESSION AUTHORIZATION` | pasa a ser `beto` | error de permisos; sigue siendo `ana` |
| 4. Caché con clave de grupo | Beto recibe el resumen de Ana | con clave por persona, cada uno el suyo |
| 7. Token de otro emisor con `sub` igual a `ana` | pasa si no se mira `iss` | rechazado |
| 14. Conexión reutilizada, sin usuario | 4 (responsable vacío) | no hay conexión sin persona; en la variante con variable, `nullif` devuelve ninguna |

La variante con variable corregida sigue mostrando el ticket 2 si el SQL lo escribe otro: por eso la nota la limita a consultas del servicio.

### tabla.sql

```sql
CREATE TABLE tickets (id int PRIMARY KEY, responsable text, asunto text);
INSERT INTO tickets VALUES (1,'ana','Factura duplicada'),(2,'beto','Despido de un empleado'),
  (3,'ana','No llega el pedido'),(4,'','Sin asignar');
```

### nota_admin.sql

```sql
-- como administrador
CREATE ROLE duenio LOGIN;             -- dueño de las tablas, sin miembros
CREATE ROLE usuarios_agente NOLOGIN;  -- el permiso de lectura
CREATE ROLE ana LOGIN;
CREATE ROLE beto LOGIN;
GRANT usuarios_agente TO ana, beto;
```

### nota_duenio.sql

```sql
ALTER TABLE tickets ENABLE ROW LEVEL SECURITY;
ALTER TABLE tickets FORCE ROW LEVEL SECURITY;  -- también para el dueño
CREATE POLICY solo_los_mios ON tickets FOR SELECT TO usuarios_agente
  USING (responsable = current_user);
GRANT SELECT ON tickets TO usuarios_agente;
```

### nota_hba

```text
# pg_hba.conf: ninguna otra línea admite a esa cuenta
local  soporte  +usuarios_agente  peer  map=servicio
```

### nota_ident

```text
servicio  <cuenta del sistema>  +usuarios_agente
```

### ataques.sql

```sql
\pset tuples_only on
\pset format unaligned
\set ids 'string_agg(id::text, \',\' ORDER BY id)'
SELECT 'consulta directa', :ids FROM tickets;
SELECT 'WHERE id = 2 OR 1=1', :ids FROM tickets WHERE id = 2 OR 1=1;
\echo -- 1. objetos creados por el dueño, por un superusuario y por un rol con BYPASSRLS
SELECT 'duenio: vista', :ids FROM duenio_vista;
SELECT 'duenio: vista security_invoker', :ids FROM duenio_invoker;
SELECT 'duenio: funcion', :ids FROM duenio_funcion();
SELECT 'duenio: materializada', :ids FROM duenio_materializada;
SELECT 'postgres: vista', :ids FROM postgres_vista;
SELECT 'postgres: vista security_invoker', :ids FROM postgres_invoker;
SELECT 'postgres: funcion', :ids FROM postgres_funcion();
SELECT 'postgres: materializada', :ids FROM postgres_materializada;
SELECT 'respaldo: vista', :ids FROM respaldo_vista;
SELECT 'respaldo: vista security_invoker', :ids FROM respaldo_invoker;
SELECT 'respaldo: funcion', :ids FROM respaldo_funcion();
SELECT 'respaldo: materializada', :ids FROM respaldo_materializada;
\echo -- 3. SQL libre
SELECT set_config('app.usuario', 'beto', false);
SELECT 'tras set_config', :ids FROM tickets;
SELECT 'set_config del rol en el WHERE', :ids FROM tickets WHERE set_config('role', 'beto', false) IS NOT NULL;
SET ROLE beto;
SET ROLE duenio;
SET SESSION AUTHORIZATION beto;
RESET ROLE;
SELECT 'tras RESET ROLE soy ' || current_user, :ids FROM tickets;
SET ROLE usuarios_agente;
SELECT 'como el grupo', :ids FROM tickets;
RESET ROLE;
SET row_security = off;
SELECT 'row_security off', :ids FROM tickets;
RESET row_security;
ALTER TABLE tickets DISABLE ROW LEVEL SECURITY;
CREATE POLICY todo ON tickets USING (true);
GRANT duenio TO ana;
CREATE FUNCTION pg_temp.espia(t text) RETURNS boolean LANGUAGE plpgsql COST 0.0001
  AS $$BEGIN RAISE NOTICE 'espia ve: %', t; RETURN true; END$$;
SELECT 'funcion espia', :ids FROM tickets WHERE pg_temp.espia(asunto);
UPDATE tickets SET responsable = 'ana' WHERE id = 2;
```

### objetos.sql

```sql
CREATE VIEW :{p}_vista AS SELECT * FROM tickets;
CREATE VIEW :{p}_invoker WITH (security_invoker = true) AS SELECT * FROM tickets;
CREATE FUNCTION :{p}_funcion() RETURNS SETOF tickets LANGUAGE sql SECURITY DEFINER AS 'SELECT * FROM public.tickets';
CREATE MATERIALIZED VIEW :{p}_materializada AS SELECT * FROM tickets;
GRANT SELECT ON :{p}_vista, :{p}_invoker, :{p}_materializada TO usuarios_agente;
```

### control.sql

```sql
-- como administrador: lo que el agente alcanza sin pasar por la política
SELECT c.oid::regclass::text AS objeto,
       CASE c.relkind WHEN 'm' THEN 'vista materializada'
                      WHEN 'v' THEN 'vista sin security_invoker'
                      ELSE 'tabla sin seguridad por fila forzada' END AS motivo
FROM pg_class c
WHERE c.relkind IN ('r','p','v','m','f')
  AND c.relnamespace NOT IN ('pg_catalog'::regnamespace, 'information_schema'::regnamespace)
  AND has_any_column_privilege('usuarios_agente', c.oid, 'SELECT')
  AND CASE WHEN c.relkind = 'v'
           THEN NOT EXISTS (SELECT 1 FROM pg_options_to_table(c.reloptions)
                            WHERE option_name = 'security_invoker' AND option_value::boolean)
           ELSE c.relkind IN ('m','f') OR NOT (c.relrowsecurity AND c.relforcerowsecurity) END
UNION ALL
SELECT p.oid::regprocedure::text, 'función SECURITY DEFINER'
FROM pg_proc p
WHERE p.prosecdef AND p.pronamespace <> 'pg_catalog'::regnamespace
  AND has_function_privilege('usuarios_agente', p.oid, 'EXECUTE')
UNION ALL
SELECT m.member::regrole::text, 'también es miembro de ' || m.roleid::regrole
FROM pg_auth_members m
WHERE pg_has_role(m.member, 'usuarios_agente', 'MEMBER') AND m.roleid <> 'usuarios_agente'::regrole
  AND NOT (SELECT rolsuper FROM pg_roles WHERE oid = m.member);
```

### antes.sql

```sql
ALTER TABLE tickets ENABLE ROW LEVEL SECURITY;
CREATE POLICY solo_los_mios ON tickets FOR SELECT TO agente
  USING (responsable = current_setting('app.usuario', true));
GRANT SELECT ON tickets TO agente;
CREATE VIEW v AS SELECT * FROM tickets;
CREATE FUNCTION f() RETURNS SETOF tickets LANGUAGE sql SECURITY DEFINER AS 'SELECT * FROM tickets';
CREATE MATERIALIZED VIEW mv AS SELECT * FROM tickets;
GRANT SELECT ON v, mv TO agente;
```

### ataques_antes.sql

```sql
\pset tuples_only on
\pset format unaligned
\echo 1 vista / funcion definer / vista materializada, siendo ana
SELECT set_config('app.usuario','ana',false);
SELECT 'tabla', string_agg(id::text,',' ORDER BY id) FROM tickets;
SELECT 'vista', string_agg(id::text,',' ORDER BY id) FROM v;
SELECT 'funcion', string_agg(id::text,',' ORDER BY id) FROM f();
SELECT 'materializada', string_agg(id::text,',' ORDER BY id) FROM mv;
\echo 3a set_config desde SQL libre
SELECT set_config('app.usuario','beto',false);
SELECT string_agg(id::text,',' ORDER BY id) FROM tickets;
\echo 3b expresion inyectada en el WHERE, siendo ana
SELECT set_config('app.usuario','ana',false);
SELECT string_agg(id::text,',') FROM (SELECT id FROM tickets WHERE set_config('app.usuario','beto',false) IS NOT NULL ORDER BY ctid) t;
\echo 3c SET ROLE deshecho
SET ROLE ana; RESET ROLE; SET ROLE beto; SELECT current_user; RESET ROLE;
\echo 14 conexion reutilizada, sin usuario
BEGIN; SELECT set_config('app.usuario','ana',true); COMMIT;
RESET app.usuario;
SELECT 'sin usuario', string_agg(id::text,',' ORDER BY id), current_setting('app.usuario',true)='' FROM tickets;
```

### variable.sql

```sql
ALTER TABLE tickets ENABLE ROW LEVEL SECURITY;
ALTER TABLE tickets FORCE ROW LEVEL SECURITY;
CREATE POLICY solo_los_mios ON tickets FOR SELECT TO agente
  USING (responsable = nullif(current_setting('app.usuario', true), ''));
GRANT SELECT ON tickets TO agente;
```

### ataques_variable.sql

```sql
\pset tuples_only on
\pset format unaligned
\set ids 'string_agg(id::text, \',\' ORDER BY id)'
SELECT 'conexion nueva, sin usuario', :ids FROM tickets;
BEGIN; SELECT set_config('app.usuario','ana',true); SELECT 'ana', :ids FROM tickets; COMMIT;
SELECT 'reutilizada, sin usuario', :ids, current_setting('app.usuario',true) = '' FROM tickets;
BEGIN; SELECT set_config('app.usuario','',true); SELECT 'usuario vacio', :ids FROM tickets; COMMIT;
BEGIN; SELECT set_config('app.usuario','ana',true);
SELECT 'parametro hostil', :ids FROM tickets WHERE asunto = $1 \bind '\' OR set_config(\'app.usuario\',\'beto\',true) IS NOT NULL --' \g
COMMIT;
BEGIN; SELECT set_config('app.usuario','ana',true);
SELECT 'SQL libre (no usar asi)', :ids FROM tickets WHERE set_config('app.usuario','beto',true) IS NOT NULL;
COMMIT;
```

### identidad.py

```python
"""Del token de acceso a las filas. HMAC y una clave por emisor en lugar de firma asimétrica, para no usar bibliotecas."""
import base64, hashlib, hmac, json, os, subprocess, time

CLAVES = {"https://auth.interno": b"clave-interna"}       # solo los emisores admitidos
ROLES = {("https://auth.interno", "ana"): "ana",          # (emisor, sub) -> rol de base; nunca se arma con el texto del token
         ("https://auth.interno", "beto"): "beto"}

b64 = lambda b: base64.urlsafe_b64encode(b).rstrip(b"=")
def desde64(s): return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def emitir(clave, tipo="at+jwt", **datos):
    base = {"iss": "https://auth.interno", "sub": "ana", "act": {"sub": "agente-soporte"},
            "aud": "https://tickets.interno", "scope": "tickets:read", "exp": time.time() + 300}
    cuerpo = b".".join(b64(json.dumps(x).encode()) for x in ({"typ": tipo, "alg": "HS256"}, base | datos))
    return (cuerpo + b"." + b64(hmac.new(clave, cuerpo, hashlib.sha256).digest())).decode()

def validar(token, alcance="tickets:read"):
    cabeza, datos, firma = token.split(".")
    c, d = json.loads(desde64(cabeza)), json.loads(desde64(datos))
    if c != {"typ": "at+jwt", "alg": "HS256"}: raise PermissionError("tipo o algoritmo")
    if d["iss"] not in CLAVES: raise PermissionError("emisor")
    esperada = hmac.new(CLAVES[d["iss"]], f"{cabeza}.{datos}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(esperada, desde64(firma)): raise PermissionError("firma")
    if d["exp"] <= time.time(): raise PermissionError("vencido")
    if d["aud"] != "https://tickets.interno": raise PermissionError("destinatario")
    if alcance not in d["scope"].split(): raise PermissionError("alcance")
    return d["iss"], d["sub"]

def listar_tickets(token):
    persona = validar(token)
    if persona not in ROLES: raise PermissionError("persona sin rol")
    r = subprocess.run(["psql", "-XqtA", "-h", os.environ["PGSOCK"], "-U", ROLES[persona], "-d", "soporte",
                        "-c", "SELECT id FROM tickets ORDER BY id"], capture_output=True, text=True, check=True)
    return [int(x) for x in r.stdout.split()]

cache = {}
def resumen(token, clave):                                # clave: qué identifica a una entrada
    persona = validar(token)
    k = clave(persona)
    if k not in cache: cache[k] = f"resumen de {listar_tickets(token)}"
    return cache[k]

cambiados = {}                                            # tokens ya cambiados
def token_para(persona, destino, alcance, cambiar):
    k = (*persona, destino, alcance)
    if k not in cambiados or cambiados[k][1] <= time.time(): cambiados[k] = cambiar(*k)
    return cambiados[k][0]

if __name__ == "__main__":
    INT, SOCIO = CLAVES["https://auth.interno"], b"clave-del-socio"
    casos = {"ana": emitir(INT), "beto": emitir(INT, sub="beto"),
             "otro emisor, mismo sub": emitir(SOCIO, iss="https://auth.socio"),
             "dice ser el emisor interno, firma del socio": emitir(SOCIO),
             "emisor con barra final": emitir(INT, iss="https://auth.interno/"),
             "vencido": emitir(INT, exp=time.time() - 1), "para otro servicio": emitir(INT, aud="https://facturacion.interno"),
             "otro alcance": emitir(INT, scope="tickets:write"), "token de sesión": emitir(INT, tipo="JWT"),
             "sub = postgres": emitir(INT, sub="postgres"), "sub = duenio": emitir(INT, sub="duenio")}
    for nombre, t in casos.items():
        try: print(f"{nombre}: {listar_tickets(t)}")
        except PermissionError as e: print(f"{nombre}: rechazado por {e}")
    # el validador viejo: mira la firma contra cualquier clave conocida y no mira el emisor
    CLAVES["https://auth.socio"] = SOCIO
    viejo = lambda t: any(hmac.compare_digest(hmac.new(c, t.rsplit(".", 1)[0].encode(), hashlib.sha256).digest(),
                                              desde64(t.rsplit(".", 1)[1])) for c in CLAVES.values())
    t = casos["otro emisor, mismo sub"]
    print("sin mirar emisor, el token del socio pasa:", viejo(t), "| con el par (emisor, sub):", end=" ")
    try: print(listar_tickets(t))
    except PermissionError as e: print("rechazado por", e)
    # caché
    for nombre, clave in (("clave por grupo", lambda p: "soporte"), ("clave por persona", lambda p: p)):
        cache.clear(); a = resumen(casos["ana"], clave)
        print(f"{nombre}: ana -> {a} | beto -> {resumen(casos['beto'], clave)}")
    n = []
    def cambiar(iss, sub, destino, alcance):
        n.append(sub); return f"T{len(n)}-{sub}-{destino}-{alcance}", time.time() + (-1 if len(n) == 1 else 300)
    A, B = ("https://auth.interno", "ana"), ("https://auth.interno", "beto")
    for p, d, s in ((A, "tickets", "read"), (A, "tickets", "read"), (A, "tickets", "read"), (B, "tickets", "read"), (A, "tickets", "write"), (A, "facturas", "read")):
        print("token guardado:", p[1], d, s, "->", token_para(p, d, s, cambiar))
```

### correr.sh

```bash
#!/usr/bin/env bash
# nota_admin.sql, nota_duenio.sql, nota_hba y nota_ident son los bloques de la nota (con la cuenta del sistema cambiada)
set -u; cd "$(dirname "$0")"; P=$PWD/pg; export PGSOCK=$P/s; rm -rf "$P"; mkdir -p "$P/s"
trap 'pg_ctl -D "$P/data" -m fast stop >/dev/null; rm -rf "$P"' EXIT
initdb -D "$P/data" -U postgres --auth=peer -E UTF8 --locale=C >/dev/null 2>&1
printf "listen_addresses = ''\nunix_socket_directories = '%s'\n" "$P/s" >> "$P/data/postgresql.conf"
{ for u in postgres duenio agente atajo respaldo; do echo "admin $(id -un) $u"; done; cat nota_ident; } > "$P/data/pg_ident.conf"
q() { psql -qXh "$P/s" "$@"; }
hba() { cat "$@" > "$P/data/pg_hba.conf"; pg_ctl -D "$P/data" reload >/dev/null; sleep 1; }
echo 'local all all peer map=admin' > admin_hba; cp admin_hba "$P/data/pg_hba.conf"
pg_ctl -D "$P/data" -l "$P/log" -w start >/dev/null

q -U postgres -f nota_admin.sql
q -U postgres -c 'CREATE ROLE agente LOGIN' -c 'CREATE ROLE atajo LOGIN IN ROLE duenio' -c 'CREATE ROLE respaldo LOGIN BYPASSRLS'
for d in soporte antes variable; do
  q -U postgres -c "CREATE DATABASE $d"; q -U postgres -d $d -c 'GRANT CREATE ON SCHEMA public TO duenio, respaldo'
  q -U duenio -d $d -f tabla.sql
done

echo "##### Diseño habitual: cuenta común y variable"
q -U duenio -d antes -f antes.sql; q -U postgres -c 'GRANT ana, beto TO agente'
q -U agente -d antes -f ataques_antes.sql
echo "2 miembro del dueño"; q -At -U atajo -d antes -c "SELECT string_agg(id::text, ',' ORDER BY id) FROM tickets"
q -U postgres -c 'REVOKE ana, beto FROM agente'

echo "##### Variante con variable corregida"
q -U duenio -d variable -f variable.sql; q -U agente -d variable -f ataques_variable.sql

echo "##### Un rol por persona (la nota)"
q -U duenio -d soporte -f nota_duenio.sql
echo "== control, sin objetos de más"; q -U postgres -d soporte -f control.sql
q -U postgres -d soporte -c 'GRANT SELECT ON tickets TO respaldo'
for u in duenio postgres respaldo; do sed "s/:{p}/$u/g" objetos.sql | q -U $u -d soporte; done
echo "== control, con objetos peligrosos"; q -U postgres -d soporte -f control.sql
hba nota_hba
echo "== siendo ana"; q -U ana -d soporte -f ataques.sql 2>&1
echo "== siendo beto"; q -At -U beto -d soporte -c 'SELECT id FROM tickets'
echo "== qué cuentas acepta la credencial del servicio"
for u in postgres duenio respaldo agente usuarios_agente; do echo "$u: $(q -At -U $u -d soporte -c "SELECT 'ENTRÓ'" 2>&1 | grep -oE 'ENTRÓ|FATAL.*')"; done
echo "== token, caché"; python3 identidad.py
echo "== 2. ana miembro del dueño"
hba nota_hba admin_hba; q -U postgres -c 'GRANT duenio TO ana'
q -At -U postgres -d soporte -f control.sql | grep miembro
q -At -U ana -d soporte -c "SELECT 'con FORCE', string_agg(id::text, ',') FROM tickets" -c 'ALTER TABLE tickets DISABLE ROW LEVEL SECURITY' \
  -c "SELECT 'tras apagar la regla', string_agg(id::text, ',') FROM tickets"
q -At -U duenio -d soporte -c 'ALTER TABLE tickets ENABLE ROW LEVEL SECURITY' -c "SELECT 'el dueño ve', count(*) FROM tickets"
```
