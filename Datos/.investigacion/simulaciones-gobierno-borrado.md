# Simulaciones de borrado y anonimización

Código de las pruebas propias de `retencion-y-borrado.md`, `restaurar-sin-resucitar-borrados.md` y `anonimizacion.md`. Corridas el 2026-12-26. Datos inventados.

## Reidentificación, agrupamiento y ruido

Python 3 sin bibliotecas; semilla 20261226. 40.000 personas, 20 códigos postales, fechas de nacimiento uniformes entre 1940 y 2006; padrón de 22.000 y clínica de 2.000 sorteados aparte. Límite: una población real no reparte así las fechas ni los códigos.

Resultado (solos en la tabla / un candidato en el padrón / acierta / se equivoca / k mínimo / filas con k<5): fecha completa 1998/1073/1052/21/1/2000; mes y año 1881/838/521/317/1/2000; año 952/0/0/0/1/1985; década 2/0/0/0/1/167; década y zona 0/0/0/0/42/0. Error medio del ruido de Laplace: 9,98 con ε=0,1 y 1,0 con ε=1.

```python
import random
from collections import Counter, defaultdict
from datetime import date, timedelta

r = random.Random(20261226)
D0, DIAS = date(1940, 1, 1), 24472            # nacidos entre 1940 y 2006
DIAG = ["hipertension", "diabetes", "asma", "depresion", "vih"]
PESO = [40, 25, 20, 12, 3]

pob = [dict(id=i, cp=str(r.randint(1000, 1019)),
            nac=D0 + timedelta(r.randrange(DIAS)), sexo=r.choice("FM"))
       for i in range(40000)]                 # 20 codigos de ~2.000 personas
padron = r.sample(pob, 22000)                 # lista publica con nombre: 55 %
clinica = [dict(p, diag=r.choices(DIAG, PESO)[0]) for p in r.sample(pob, 2000)]

RECETAS = {
 "fecha completa, CP, sexo":  lambda p: (p["cp"], p["nac"], p["sexo"]),
 "mes y anio, CP, sexo":      lambda p: (p["cp"], p["nac"].year, p["nac"].month, p["sexo"]),
 "anio, CP, sexo":            lambda p: (p["cp"], p["nac"].year, p["sexo"]),
 "decada, CP, sexo":          lambda p: (p["cp"], p["nac"].year // 10, p["sexo"]),
 "decada, zona de 10 CP, sexo": lambda p: (p["cp"][:3], p["nac"].year // 10, p["sexo"]),
}
print("receta | solos en la tabla | un solo candidato en el padron | acierta | se equivoca | k min | filas con k<5 | homogeneos k>=5 (filas)")
for nombre, q in RECETAS.items():
    g = defaultdict(list)
    for p in clinica: g[q(p)].append(p)
    pad = defaultdict(list)
    for p in padron: pad[q(p)].append(p["id"])
    solos = sum(len(v) == 1 for v in g.values())
    cand = [(p["id"], pad[q(p)][0]) for p in clinica if len(pad[q(p)]) == 1]
    ok = sum(a == b for a, b in cand)
    chicos = sum(len(v) for v in g.values() if len(v) < 5)
    hom = [v for v in g.values() if len(v) >= 5 and len({p["diag"] for p in v}) == 1]
    print(nombre, "|", solos, "|", len(cand), "|", ok, "|", len(cand)-ok, "|",
          min(map(len, g.values())), "|", chicos, "|", len(hom), f"({sum(map(len,hom))})")

# unicidad en toda la poblacion
for nombre, q in RECETAS.items():
    c = Counter(map(q, pob)); print("poblacion:", nombre, round(100*sum(v for v in c.values() if v == 1)/len(pob), 1), "% unicos")

# grupo homogeneo y composicion, a mano
A = {"asma", "vih", "diabetes"}; B = {"vih", "hipertension", "depresion"}
print("composicion:", A & B)

# ruido de Laplace para un conteo, una fila por persona
def lap(b): return r.expovariate(1/b) - r.expovariate(1/b)
for eps in (0.1, 1):
    x = [abs(lap(1/eps)) for _ in range(200000)]
    print("eps", eps, "error absoluto medio", round(sum(x)/len(x), 2))
```

## Hash con y sin clave

Resultado: la lista revela los dos SHA-256 y ninguno de los HMAC.

```python
import hashlib,hmac,secrets
sha=lambda s:hashlib.sha256(s.encode()).hexdigest()
lago=[sha("ana@ejemplo.com"),sha("beto@ejemplo.com")]
lista=["zoe@ejemplo.com","ana@ejemplo.com","beto@ejemplo.com"]
d={sha(e):e for e in lista}; print([d.get(h) for h in lago])
k=secrets.token_bytes(32); m=lambda s:hmac.new(k,s.encode(),hashlib.sha256).hexdigest()
print([d.get(m(e)) for e in ("ana@ejemplo.com","beto@ejemplo.com")], m("ana@ejemplo.com")==m("ana@ejemplo.com"))
```

## Restaurar resucita a la persona

Rehecha el 2026-12-26 tras una revisión: la primera versión del script (`viejo.sql`) informaba `siguen = 0` y confirmaba con la persona adentro. PostgreSQL 18.4, instancia temporal con socket local, `autovacuum=off` y `wal_level=logical`. Los tres archivos van en una carpeta; se corre `PGBIN=<binarios> bash t.sh <directorio vacío>`.

| Caso | `viejo.sql` | `reaplicar.sql` |
|---|---|---|
| Correcto | no se corrió acá | código 0, `DELETE 1`; quedan Ana y Caro, 0 visitas de Beto y la factura. Repetido: código 0, `DELETE 0` |
| Alta y baja el mismo día, lista con fecha sin hora | código 0, `siguen = 0`, la persona queda | código 3 por la restricción de formato |
| Lo mismo, fecha rellenada con 00:00 | no se corrió | código 3, `siguen en la tabla: {7}` |
| Lo mismo, con la hora real | no se corrió | código 0, `DELETE 1` |
| Rol con una política que le oculta a Beto | código 0, `siguen = 0`, Beto queda | código 3, `query would be affected by row-level security policy`; con `BYPASSRLS`, código 0 y `DELETE 1` |
| Lista con solo el encabezado | código 0, `siguen = 0`, Beto queda | código 3, `lista incompleta: se cargaron 0 filas` (también con `filas=0`) |
| Lista sin la última fila | código 0, `siguen = 0` | código 3, `lista incompleta: se cargaron 1 filas` |
| Lista cortada a mitad del último renglón | no se corrió | código 3 por la restricción de formato |
| Falta el archivo, o falta `-v filas` | no se corrió | código 3; error de sintaxis |
| Disparador que anula el `DELETE` | código 0, `siguen = 1` | código 3, `siguen en la tabla: {2}` |
| `creado` nulo | código 0, `siguen = 0` | código 3, `siguen en la tabla: {2}` |
| Elsa ya recibió el 4 de Dora | no se corrió | código 3, `siguen en la tabla: {4}`; con `revisados={4}`, código 0 y Elsa queda |

Pasan sin error y sin borrar lo que falta: base equivocada o tabla vacía (`DELETE 0`), una vista que filtra con el nombre de la tabla, una copia sin clave foránea, y una lista vieja acompañada de su cuenta vieja. Beto recreado por otro sistema recibe un identificador nuevo y no se detecta. Con `setval`, tras aplicar la lista dos veces, el alta siguiente recibió el 6 y no el 4.

Bytes del email en una tabla de cinco filas: si se borra la tercera, `VACUUM` lo saca del archivo; si se borra la quinta, el email sigue en el archivo después de `VACUUM` y sale con `VACUUM FULL`. En los dos casos sigue en el registro de escrituras.

Réplica lógica con `publish='insert,update'`: se borra la fila 2 en el origen y el destino la conserva.

`reaplicar.sql`:

```sql
-- psql -X -v filas=2 -v revisados='{}' -d restaurada -f reaplicar.sql
\set ON_ERROR_STOP on
BEGIN;
SET LOCAL row_security = off;  -- si una política ocultaría filas, da error
SELECT set_config('lista.filas', :'filas', true) AS filas,
       set_config('lista.revisados', :'revisados', true) AS revisados;
CREATE TEMP TABLE supresiones (
  persona_id bigint PRIMARY KEY,
  suprimido_en text NOT NULL CHECK (suprimido_en ~  -- exige hora y zona
    '^\d{4}-\d\d-\d\d[ T]\d\d:\d\d(:\d\d)?([+-]\d\d(:?\d\d)?|Z)$')
) ON COMMIT DROP;
\copy supresiones FROM 'supresiones.csv' WITH (FORMAT csv, HEADER match)
DELETE FROM public.clientes c USING supresiones s
 WHERE c.id = s.persona_id AND c.creado < s.suprimido_en::timestamptz;
DO $$
DECLARE n bigint; quedan bigint[];
BEGIN
  SELECT count(*) INTO n FROM supresiones;
  IF n = 0 OR n <> current_setting('lista.filas')::bigint THEN
    RAISE EXCEPTION 'lista incompleta: se cargaron % filas', n;
  END IF;
  SELECT array_agg(c.id) INTO quedan  -- solo por identificador, sin la fecha
    FROM public.clientes c JOIN supresiones s ON c.id = s.persona_id
   WHERE c.id <> ALL (current_setting('lista.revisados')::bigint[]);
  IF quedan IS NOT NULL THEN
    RAISE EXCEPTION 'siguen en la tabla: %', quedan;
  END IF;
END $$;
SELECT setval(q, greatest(nextval(q), (SELECT max(persona_id) FROM supresiones)))
  FROM pg_get_serial_sequence('public.clientes', 'id') AS q;
COMMIT;
```

`viejo.sql`, solo para comparar:

```sql
BEGIN;
CREATE TEMP TABLE supresiones (persona_id bigint, suprimido_en timestamptz);
\copy supresiones FROM 'supresiones.csv' CSV HEADER
DELETE FROM clientes c USING supresiones s
 WHERE c.id = s.persona_id AND c.creado < s.suprimido_en;
SELECT count(*) AS siguen FROM clientes c JOIN supresiones s
    ON c.id = s.persona_id AND c.creado < s.suprimido_en;
COMMIT;
```

`t.sh`:

```bash
# uso: bash t.sh <directorio vacío para la base> ; reaplicar.sql y viejo.sql al lado de este archivo
A=$(cd "$(dirname "$0")" && pwd); W=$1; [ -n "$W" ] && mkdir -p "$W" && cd "$W" && [ -z "$(ls)" ] || { echo "falta un directorio vacío"; exit 1; }
B=${PGBIN:?ruta a los binarios de postgresql}
$B/initdb -D d -A trust -U postgres >/dev/null || exit 1
$B/pg_ctl -D d -o "-k $W -c listen_addresses='' -c autovacuum=off -c wal_level=logical" -l log -w start >/dev/null || { tail log; exit 1; }
trap "$B/pg_ctl -D d -m fast stop >/dev/null; echo apagado" EXIT
export PGHOST=$W PGUSER=postgres PGTZ=America/Argentina/Buenos_Aires
q(){ db=$1; shift; psql -X -q -At -d $db -v ON_ERROR_STOP=1 "$@" 2>&1; }
q postgres -c 'show server_version' -c 'create database tienda'
q tienda <<'X'
create table clientes(id bigint generated by default as identity primary key, email text, creado timestamptz);
create table visitas(cliente_id bigint references clientes on delete cascade, pagina text);
create table facturas(numero int primary key, comprador text, total numeric);
insert into clientes(email,creado) values ('ana@ejemplo.com','2026-01-10'),('beto@ejemplo.com','2026-02-01'),('caro@ejemplo.com','2026-03-05');
insert into visitas values (1,'/a'),(2,'/oferta'),(2,'/talles'),(3,'/a');
insert into facturas values (501,'beto',12000);
X
pg_dump -Fc -d tienda -f resp.dump                                  # 1 de junio
nueva(){ dropdb --if-exists $1 2>/dev/null; createdb $1; pg_restore -d $1 resp.dump; }
lista(){ { echo persona_id,suprimido_en; printf '%s\n' "$@"; } > supresiones.csv; }
buena(){ lista '4,2026-06-05 11:00-03' '2,2026-06-10 09:30-03'; }
estado(){ echo "   clientes: $(q $1 -c "select string_agg(id||' '||split_part(email,'@',1),', ' order by id) from public.clientes") | visitas de 2: $(q $1 -c 'select count(*) from visitas where cliente_id=2') | facturas: $(q $1 -c 'select count(*) from facturas')"; }
nuevo(){ db=$1; f=$2; r=$3; shift 3; psql -X -d $db -v filas=$f -v revisados=$r "$@" -f $A/reaplicar.sql >sal 2>&1; c=$?; echo "   nuevo: código $c; $(grep -E 'DELETE|ERROR|COMMIT|ROLLBACK|error:' sal | sed 's/^psql:[^ ]* //' | tr '\n' ' ')"; }
viejo(){ db=$1; shift; psql -X -q -At -d $db -v ON_ERROR_STOP=1 "$@" -f $A/viejo.sql >sal 2>&1; echo "   viejo: código $?; siguen = $(tail -1 sal)"; }

echo "== 0. caso correcto, y otra vez"; buena; nueva r; estado r; nuevo r 2 {}; estado r; nuevo r 2 {}
echo "   alta nueva:"; q r -c "insert into clientes(email,creado) values ('elsa@ejemplo.com','2026-06-21') returning id"
echo "   otro sistema recrea a beto:"; q r -c "insert into clientes(email,creado) values ('beto@ejemplo.com','2026-06-22') returning id"; nuevo r 2 {}; estado r

echo "== 1. alta y baja el mismo día (fito, 7, creado el 5 a las 10)"
fito(){ nueva r; q r -c "insert into clientes values (7,'fito@ejemplo.com','2026-06-05 10:00-03')"; }
echo " a. lista con fecha sin hora"; lista '7,2026-06-05'; fito; viejo r; estado r; fito; nuevo r 1 {}; estado r
echo " b. fecha rellenada con hora cero"; lista '7,2026-06-05 00:00-03'; fito; nuevo r 1 {}; estado r
echo " c. hora real"; lista '7,2026-06-05 11:00-03'; fito; nuevo r 1 {}; estado r

echo "== 2. rol al que una política le oculta filas"; buena
q postgres -c "create role op login"
rls(){ nueva r; q r -c "grant select,delete on clientes to op; grant select on visitas, facturas to op; grant usage,update,select on sequence clientes_id_seq to op; grant temp on database r to op; alter table clientes enable row level security; create policy p on clientes using (email not like 'beto%')"; }
rls; viejo r -U op; estado r; rls; nuevo r 2 {} -U op; estado r
echo "   con BYPASSRLS"; q postgres -c "alter role op bypassrls"; rls; nuevo r 2 {} -U op; estado r; q postgres -c "alter role op nobypassrls"

echo "== 3. lista truncada"
echo " a. solo encabezado"; lista; sed -i '/^$/d' supresiones.csv; nueva r; viejo r; estado r; nueva r; nuevo r 2 {}; estado r
echo " b. falta la última fila"; lista '4,2026-06-05 11:00-03'; nueva r; viejo r; nueva r; nuevo r 2 {}; estado r
echo " c. cortada a mitad de la última fila"; buena; truncate -s -4 supresiones.csv; tail -1 supresiones.csv; nueva r; nuevo r 2 {}; estado r
echo " d. falta el archivo"; rm supresiones.csv; nueva r; nuevo r 2 {}; estado r
echo " e. filas=0 con lista vacía"; lista; sed -i '/^$/d' supresiones.csv; nuevo r 0 {}
echo " f. sin pasar filas"; buena; psql -X -d r -f $A/reaplicar.sql 2>&1 | grep -m1 ERROR

echo "== 4. el DELETE no borra y el control lo ve"; buena
trg(){ nueva r; q r -c "create function no() returns trigger language plpgsql as 'begin return null; end'; create trigger t before delete on clientes for each row execute function no()"; }
echo " a. disparador que anula el borrado"; trg; viejo r; trg; nuevo r 2 {}; estado r
echo " b. creado nulo"; nueva r; q r -c 'update clientes set creado=null where id=2'; viejo r; nuevo r 2 {}; estado r

echo "== 5. identificador reutilizado antes de aplicar la lista"
nueva r; q r -c "insert into clientes(email,creado) values ('elsa@ejemplo.com','2026-06-21')"; nuevo r 2 {}; nuevo r 2 {4}; estado r

echo "== 6. lo que pasa igual"
echo " a. base equivocada, tabla vacía"; nueva r; q r -c 'delete from clientes'; nuevo r 2 {}
echo " b. clientes es una vista que filtra"; nueva r; q r -c "alter table clientes rename to clientes_todos; create view clientes as select * from clientes_todos where email not like 'beto%'"; nuevo r 2 {}; q r -c 'select id,email from clientes_todos order by id'
echo " c. copia sin clave foránea"; nueva r; q r -c "create table envios as select id, email from clientes"; nuevo r 2 {}; q r -c "select * from envios where id=2"
echo " d. lista vieja con su cuenta vieja"; lista '4,2026-06-05 11:00-03'; nueva r; nuevo r 1 {}; estado r

echo "== 7. bytes tras DELETE y VACUUM, según la fila borrada"
for n in 3 5; do q postgres -c "create database b$n"; q b$n -c "create table t(id int, email text)" -c "insert into t select g, 'persona'||g||'@ejemplo.com' from generate_series(1,5) g"
c(){ q b$n -c checkpoint; echo "   fila $n, $1: archivo=$(grep -c persona$n@ -a d/$(q b$n -c "select pg_relation_filepath('t')")) wal=$(cat d/pg_wal/0* | grep -c -a persona$n@)"; }
c antes; q b$n -c "delete from t where id=$n"; c DELETE; q b$n -c 'vacuum t'; c VACUUM; q b$n -c 'vacuum full t'; c 'VACUUM FULL'; done

echo "== 8. réplica lógica que no publica borrados"
q postgres -c 'create database pubd' -c 'create database subd'
q pubd -c 'create table t(id int primary key)' -c "create publication p for table t with (publish='insert,update')" -c "select 1 from pg_create_logical_replication_slot('s','pgoutput')" >/dev/null
q subd -c 'create table t(id int primary key)' -c "create subscription sub connection 'host=$W dbname=pubd user=postgres' publication p with (create_slot=false, slot_name='s')"
q pubd -c 'insert into t values (1),(2)'; sleep 3; q pubd -c 'delete from t where id=2'; sleep 3; echo "   origen: $(q pubd -c 'select * from t' | tr '\n' ' ') destino: $(q subd -c 'select * from t' | tr '\n' ' ')"; q subd -c 'drop subscription sub' >/dev/null
```
