---
resumen: >-
  La identidad delegada hace que un agente llame a cada sistema en nombre del usuario que pregunta, con un
  permiso corto y acotado, para que el sistema de destino decida qué puede ver y un modelo engañado no
  alcance más que ese usuario.
estado: borrador
estabilidad: semi
fuentes:
  - "RFC 8693, OAuth 2.0 Token Exchange, secciones 1.1 y 4.1: https://www.rfc-editor.org/rfc/rfc8693.html"
  - "RFC 8707, Resource Indicators for OAuth 2.0, pasajes: https://www.rfc-editor.org/rfc/rfc8707.html"
  - "RFC 9700, Best Current Practice for OAuth 2.0 Security, sección 2.3: https://www.rfc-editor.org/rfc/rfc9700.html"
  - "RFC 9068, perfil JWT para tokens de acceso, sección 4: https://www.rfc-editor.org/rfc/rfc9068.html#section-4"
  - "MCP, especificación 2026-07-28, Authorization: https://modelcontextprotocol.io/specification/latest/basic/authorization"
  - "MCP, Authorization Security Considerations, pasajes: https://modelcontextprotocol.io/specification/latest/basic/authorization/security-considerations"
  - "PostgreSQL, Row Security Policies, pasajes: https://www.postgresql.org/docs/current/ddl-rowsecurity.html"
  - "PostgreSQL, funciones de configuración (set_config): https://www.postgresql.org/docs/current/functions-admin.html"
  - "PostgreSQL, CREATE VIEW (security_invoker) y CREATE FUNCTION (SECURITY DEFINER), notas: https://www.postgresql.org/docs/current/sql-createview.html y https://www.postgresql.org/docs/current/sql-createfunction.html"
  - "PostgreSQL, avisos CVE-2026-120154 y CVE-2026-116327: https://www.postgresql.org/support/security/"
  - "PostgreSQL, User Name Maps: https://www.postgresql.org/docs/current/auth-username-maps.html"
  - "Hardy, The Confused Deputy, pasajes: https://css.csail.mit.edu/6.858/2015/readings/confused-deputy.html"
  - "Microsoft, Azure AI Search, filtros de seguridad y acceso por documento, pasajes: https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search"
  - "General Analysis, demostración sobre Supabase MCP, y respuesta de Supabase, pasajes: https://generalanalysis.com/blog/supabase-mcp-blog y https://supabase.com/blog/defense-in-depth-mcp"
  - "Invariant Labs, demostración sobre GitHub MCP (vende una solución), pasajes: https://invariantlabs.ai/blog/mcp-github-vulnerability"
  - "NVD, CVE-2025-32711 (EchoLeak): https://nvd.nist.gov/vuln/detail/CVE-2025-32711"
  - "Google Threat Intelligence, robo de datos por Salesloft Drift, pasajes: https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift"
  - "BleepingComputer, falla del servidor MCP de Asana, pasajes: https://www.bleepingcomputer.com/news/security/asana-warns-mcp-ai-feature-exposed-customer-data-to-other-orgs/"
  - "IA/.investigacion/agentes-identidad-y-regulacion.md (sección 2)"
  - "IA/.investigacion/simulaciones.md (identidad delegada: los ataques y su resultado)"
aliases: [delegated identity, delegación, on-behalf-of, token exchange, intercambio de tokens, confused deputy, diputado confundido, permisos de un agente, seguridad por fila, row-level security, RLS]
creado: 2026-12-26
revisado:
---

# Identidad delegada

La identidad delegada hace que un agente llame a cada sistema en nombre del usuario que pregunta, con un
permiso corto y acotado, para que el sistema de destino decida qué puede ver y un modelo engañado no
alcance más que ese usuario.

El atajo habitual es darle al [agente](agente.md) una cuenta que lee todo y pedirle en el prompt que muestre
solo lo del usuario. El único freno es el modelo, y se lo puede engañar con una [inyección de
prompt](../Contexto/inyeccion-de-prompt.md).

## De la sesión de Ana a las filas que devuelve la base

Ana atiende clientes y le pregunta al asistente: «¿qué tickets tengo abiertos?».

```mermaid
sequenceDiagram
  participant A as Ana
  participant G as Aplicación del agente
  participant M as Modelo
  participant I as Servidor de autorización
  participant T as Servicio de tickets
  participant B as Base de datos
  A->>G: pregunta, con su sesión iniciada
  G->>M: pregunta y herramientas
  M-->>G: listar_tickets(estado="abierto")
  G->>I: cambia la credencial de Ana por una para tickets
  I-->>G: token de acceso: Ana, vía agente, solo lectura
  G->>T: llamada con ese token de acceso
  T->>B: se conecta con el rol de Ana y consulta
  B-->>T: solo las filas de Ana
  T-->>G: resultado
  G->>M: resultado, ya filtrado
```

1. **Ana inicia sesión.** La aplicación sabe quién es por el proveedor de identidad, el sistema que verifica a las personas, y no por lo que escriba en el chat.
2. **El modelo pide la herramienta sin decir para quién.** `listar_tickets` no tiene un parámetro `usuario`. Si lo tuviera, un texto hostil podría cambiarlo.
3. **La aplicación cambia la credencial.** Le presenta al servidor de autorización la de Ana y la propia, y recibe un **token de acceso** nuevo: una credencial firmada que dice quién pide y qué puede hacer, por unos minutos y solo en el servicio de tickets.
4. **El servicio valida** emisor, firma, vencimiento, destinatario y alcance. Si algo no coincide, rechaza el pedido. Ana es el par `iss` y `sub`: otro emisor puede tener su propia «ana».
5. **El servicio busca ese par en una tabla propia, que da el rol de base de Ana, y se conecta con ese rol.** No arma el nombre del rol con el texto del token. La base aplica su regla por fila.
6. **Al modelo llegan solo las filas de Ana.** Lo prohibido no entra en su contexto.

El contenido del token de acceso del paso 3, en un ejemplo armado sobre la estructura del RFC 8693:

```json
{
  "iss": "https://auth.interno",
  "sub": "ana",
  "act": { "sub": "agente-soporte" },
  "aud": "https://tickets.interno",
  "scope": "tickets:read",
  "exp": 1798300800
}
```

`iss` es quien emitió el token; `sub`, la persona en cuyo nombre se actúa, y `act`, quien actúa.

## La última barrera está en la base

En PostgreSQL, el paso 5 se escribe con seguridad por fila (*row-level security*): una condición que la base agrega a
toda consulta. Cada persona tiene un rol, y la condición lo compara con el responsable:

```sql
-- como administrador
CREATE ROLE duenio LOGIN;             -- dueño de las tablas, sin miembros
CREATE ROLE usuarios_agente NOLOGIN;  -- el permiso de lectura
CREATE ROLE ana LOGIN;
CREATE ROLE beto LOGIN;
GRANT usuarios_agente TO ana, beto;

-- como duenio
ALTER TABLE tickets ENABLE ROW LEVEL SECURITY;
ALTER TABLE tickets FORCE ROW LEVEL SECURITY;  -- también para el dueño
CREATE POLICY solo_los_mios ON tickets FOR SELECT TO usuarios_agente
  USING (responsable = current_user);
GRANT SELECT ON tickets TO usuarios_agente;
```

Cada conexión se autentica como una persona y no se comparte con otra. El servicio, que acá corre en la misma
máquina con la cuenta `tickets`, puede entrar solo como miembro del grupo:

```text
# pg_hba.conf: ninguna otra línea admite a esa cuenta
local  soporte  +usuarios_agente  peer  map=servicio
# pg_ident.conf
servicio  tickets  +usuarios_agente
```

Se probó en PostgreSQL 18.4, con los tickets 1 y 3 de Ana, el 2 de Beto y el 4 con el responsable vacío. La
columna del medio es el diseño habitual: una cuenta común y una variable de sesión, `app.usuario`, que la
política lee. Cada celda dice qué tickets se vieron. Lo correcto es 1 y 3, o ninguno; en negrita, las fugas.

| Intento, en nombre de Ana | Cuenta común y variable | Un rol por persona |
|---|---|---|
| `WHERE id = 2 OR 1=1` | 1 y 3 | 1 y 3 |
| `set_config('app.usuario', 'beto', …)` | **el 2** | 1 y 3 |
| `SET ROLE beto`, o `RESET ROLE` antes | **pasa a ser Beto** | error; sigue siendo Ana |
| vista común, vista materializada o función `SECURITY DEFINER` del dueño | **los cuatro** | ninguno |
| conexión reutilizada, sin usuario | **el 4** | no hay conexión sin persona |

Cuatro condiciones sostienen la última columna:

- **El motor tiene los parches: 18.7, 17.12, 16.16 o 15.20 como mínimo** (al 2026-12-26). En 18.4, con permiso de insertar y actualizar, que acá el grupo no tiene, un `INSERT … ON CONFLICT` leyó filas de otro pese a la regla (CVE-2026-120154). También falló `security_barrier` (CVE-2026-116327). La 18.7 no se probó; el resto de los avisos está en la [ficha](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/herramientas-de-gobierno-de-datos.md#parches-que-cambian-quién-ve-qué).
- **El rol de Ana no es miembro del dueño.** En la prueba, un rol que sí lo era apagó la regla y vio todo.
- **El grupo recibe solo tablas con esta regla y vistas revisadas.** Los superusuarios y los roles con `BYPASSRLS` saltean la regla siempre, y sus vistas y funciones también: devolvieron las cuatro filas. Las vistas se crean `WITH (security_invoker = true)`, que aplica los permisos de quien consulta. La excepción es la que calcula algo con una columna prohibida, como un tramo de sueldo: corre con los permisos de su dueño, repite el filtro de filas y lleva `security_barrier`; con `FORCE`, además, el dueño necesita una política propia ([las dos variantes, probadas](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/control-de-acceso-a-datos.md)). Las materializadas no se comparten. A las funciones `SECURITY DEFINER` se les quita la ejecución, que por defecto tienen todos.
- **El mantenimiento usa otro rol.** Con `FORCE`, el dueño tampoco ve filas; las copias de respaldo necesitan uno con `BYPASSRLS`, que el agente nunca recibe.

Si un rol por persona no es viable, la variable sirve **solo cuando todas las consultas las escribe el servicio, con
parámetros**. Se fija por transacción, con `set_config('app.usuario', …, true)`, y la política compara contra
`nullif(current_setting('app.usuario', true), '')`, porque en una conexión reutilizada queda vacía, no nula. Si el modelo
redacta SQL, no sirve: un `set_config` dentro del `WHERE` alcanzó para ver el ticket de Beto.

## Delegar deja rastro; suplantar lo borra

El RFC 8693 distingue dos formas. En la **suplantación**, quien actúa es «indistinguishable from B»: el destino
ve a Ana y nada más. En la **delegación**, el agente «still has its own identity separate from B». Para auditar
conviene la segunda. La norma no obliga a emitir las dos identidades: hay que comprobar que el servidor propio
lo haga.

Tres controles se suman:

| Control | Pregunta | Ejemplo |
|---|---|---|
| Audiencia (`aud`) | ¿para qué servicio vale? | solo tickets, no facturación |
| Alcance (`scope`) | ¿qué se puede hacer? | leer, no cerrar |
| Permiso por objeto | ¿sobre cuáles? | los de Ana |

## Reenviar el token de acceso rompe la cadena

Si el servicio de tickets llama a otro, no reenvía el token de acceso que recibió: pide uno para ese destino. La
especificación de [MCP](uso-de-herramientas.md#mcp-escribir-la-herramienta-una-vez) lo exige: el servidor «MUST
NOT pass through the token it received from the MCP client», y tampoco acepta los emitidos para otros.

En MCP la autorización es opcional, y los permisos por objeto quedan a cargo de cada servidor (lectura de la base).

El problema de fondo se llama *confused deputy*, el diputado confundido. En el caso de Hardy, un compilador con
permiso sobre su directorio recibió como archivo de salida el de facturación, y lo pisó. Un agente con cuenta
amplia que lee textos de terceros está en ese lugar.

## Documentos, índices y cachés también llevan permisos

Cuando el agente busca en documentos, el permiso va **en la consulta de recuperación**. Filtrar la respuesta
llega tarde: el modelo ya leyó lo prohibido. Cómo se filtra dentro de un índice aproximado, y por qué puede
devolver menos resultados, está en [índice vectorial](../Contexto/indice-vectorial.md).

Hay dos descuidos (lectura de la base). El índice copia los permisos, y una baja en el original no rige hasta
que se sincroniza. El otro es la clave de lo guardado. Una caché, un resumen o una
[memoria](../Contexto/memoria.md) armados con datos de Ana no se le pueden servir a Beto: la clave incluye al
usuario. Un grupo sirve de clave solo si todos sus miembros ven exactamente lo mismo; Ana y Beto son de soporte
y no lo ven. Los tokens de acceso ya cambiados se guardan por usuario, destino y alcance, y nunca más allá de su
vencimiento.

La prueba: hacer la misma pregunta como dos usuarios y comparar en la
[traza](../Produccion/observabilidad-de-modelos.md) qué se recuperó, no qué contestó el modelo.

## Lo que pasó y lo que solo se demostró

| Caso | Qué fue | Qué enseña |
|---|---|---|
| Supabase MCP, 2025 | **Demostración** con datos ficticios: un ticket hostil hizo que el asistente, con un rol que saltea la seguridad por fila, copiara secretos a una respuesta. La empresa dice no conocer clientes afectados | credencial amplia más texto ajeno |
| GitHub MCP, 2025 | **Demostración** de una empresa que vende defensas: un issue público hizo publicar datos de repositorios privados | un permiso para todos los repositorios |
| EchoLeak, 2025 | **Vulnerabilidad corregida** en un asistente de oficina: un correo podía hacerle filtrar datos | respetar los permisos no alcanza |
| Salesloft Drift, 2025 | **Incidente real**: con tokens OAuth robados a una integración se extrajeron datos de muchas empresas. No fue un ataque a un modelo | credenciales de integración amplias |
| Asana MCP, 2025 | **Incidente real**, según la prensa: un error pudo exponer datos entre organizaciones; no se leyó un informe técnico | aislar clientes también en la capa nueva |

La delegación acota el daño a lo que Ana puede ver, pero un atacante todavía puede llevarse eso, como en
EchoLeak. Para esa parte hay que cortar la salida, como explica la [trifecta
letal](../Contexto/inyeccion-de-prompt.md#la-trifecta-letal).

## Qué identidad usar en cada caso

Es una guía de la base:

- **Solo datos públicos**: una cuenta de servicio de lectura.
- **Datos que cambian según quién pregunta**: delegación.
- **Acciones**: delegación, alcance estrecho y, si son de alto impacto, aprobación humana.
- **Tareas sin usuario**: una cuenta propia por agente y tarea, con el mínimo permiso, y no la de quien la programó.
- **Tareas que esperan días**: el token de acceso vence. Al reanudar se consigue otro con un *refresh token* (una credencial más larga, que solo sirve para pedir tokens de acceso) o volviendo a autenticar al usuario, nunca con la cuenta del agente ([ejecución durable](ejecucion-durable.md)).

Se paga con un servidor de autorización que cambie credenciales, una llamada más por destino, conexiones que no
se comparten y roles que alguien mantiene.

> [!NOTE]
> Sin fuente todavía: un caso real y documentado de *confused deputy* explotado en un servidor MCP. No se leyeron los
> borradores del IETF sobre identidad de agentes.

