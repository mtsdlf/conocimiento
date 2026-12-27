# Investigación: ejecución durable, identidad delegada y regulación de IA

Fecha de consulta: 2026-12-26. Componentes: `IA/Agentes/ejecucion-durable`, `IA/Agentes/identidad-delegada`, `IA/Fundamentos/regulacion-de-ia`.

**Marcas**: [L] leí la sección citada entera en el texto descargado; [P] lectura parcial (búsqueda dentro del documento y pasajes alrededor); [M] abstract o metadatos; [S] resumen secundario o fragmento de buscador. Las frases entre comillas en inglés, y las de normas en castellano, están **copiadas literales** salvo que diga lo contrario. Puntajes: A autoridad, P profundidad, E ejemplos, U unicidad (1 a 3).

**Ya explicado en la base (enlazar, no repetir)**: el circuito de herramientas y MCP (`uso-de-herramientas`), workflow frente a agente (`patrones-de-flujo`), aprobación humana como mitigación y *excessive agency* (`fallas-de-agentes`), inyección y trifecta letal (`inyeccion-de-prompt`), memoria del agente (`memoria`), clave de idempotencia, saga y outbox (Arquitectura), Ley 25.326 (`Datos/.../privacidad-de-datos-personales`).

---

# 1. Ejecución durable

## Fuentes

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Temporal, Workflow Definition. https://docs.temporal.io/workflow-definition | doc oficial (proveedor) | [L] | 3/3/3/3 |
| Temporal, Activity Definition. https://docs.temporal.io/activity-definition | doc oficial | [P] | 3/2/2/3 |
| Temporal, Versioning (Python). https://docs.temporal.io/develop/python/workflows/versioning y Worker Versioning. https://docs.temporal.io/production-deployment/worker-deployments/worker-versioning | doc oficial | [P] | 3/2/3/2 |
| Temporal, límites. https://docs.temporal.io/workflow-execution/limits | doc oficial | [P] | 3/1/1/2 |
| Microsoft, restricciones de código y versionado. https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-code-constraints ; https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-versioning ; eventos externos https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-external-events | doc oficial (proveedor) | [P] | 3/2/2/2 |
| AWS Step Functions, tipos de flujo y callbacks. https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html ; https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html | doc oficial (proveedor) | [P] | 3/2/2/3 |
| LangGraph, interrupts. https://docs.langchain.com/oss/python/langgraph/interrupts | doc oficial (proveedor) | [P] | 3/2/3/3 |
| Burckhardt et al., *Durable Functions: Semantics for Stateful Serverless* (OOPSLA 2021; arXiv 2103.00033; autores de Microsoft entre ellos) | paper | [P] | 3/3/2/3 |
| Zhang et al., *Fault-tolerant and Transactional Stateful Serverless Workflows* (Beldi, OSDI 2020). https://www.usenix.org/system/files/osdi20-zhang_haoran.pdf | paper | [P] | 3/3/2/2 |
| Vanlightly, *The Durable Function Tree, part 2* (2025). https://jack-vanlightly.com/blog/2025/12/4/the-durable-function-tree-part-2 | practicante | [P] | 2/3/2/3 |
| ZenML, *Where durable execution is headed*. https://www.zenml.io/blog/where-durable-execution-is-headed | proveedor competidor | [P] | 1/2/2/2 |

## Qué es y qué problema resuelve
Un agente de varios pasos vive en un proceso que puede morir a la mitad. La ejecución durable guarda cada paso terminado en un historial persistente y, al recuperar, reconstruye el estado sin volver a hacer lo ya hecho. Se distingue de la **memoria** del agente (lo que vuelve a la ventana del modelo): el historial es para el motor, no para el modelo (lectura mía). Se distingue de la **saga** (cómo se compensa) y del **outbox** (cómo se publica): un motor durable puede ejecutar una saga.

## Mecanismo: repetición determinista del historial
En Temporal y Azure Durable Functions el código del flujo **se vuelve a ejecutar desde el principio**; las llamadas ya hechas devuelven el resultado registrado.

- Temporal: "you must take care to ensure that any time your Workflow code is executed it makes the same Workflow API calls in the same sequence, given the same input." Las llamadas al modelo van en actividades: "To handle non-deterministic operations like API calls, LLM/AI invocations, database queries, and other external interactions, put them in Activities."
- Al repetir, "the Commands that are emitted are compared with the existing Event History"; si no coinciden, "the Workflow Execution returns a non-deterministic error".
- Azure: "orchestrator functions must be deterministic: an orchestrator function replays multiple times, and it must produce the same result each time." Prohíbe hora, GUID y aleatorios directos; hay APIs seguras equivalentes.

Consecuencia para agentes (lectura mía): la respuesta del modelo, no determinista, queda grabada como resultado de una actividad; la repetición no vuelve a preguntar al modelo, así que las ramas que dependieron de esa respuesta se reproducen.

**Ejemplo**: el flujo es `plan = actividad(llamar_modelo)`, `actividad(crear_ticket)`, `esperar_aprobación`, `actividad(reembolsar)`. Si el worker muere durante la espera, otro repite el código: las dos primeras actividades devuelven lo grabado y el ticket no se duplica.

**No es el único diseño**: LangGraph repite **el nodo entero**, no el flujo: "the runtime restarts the entire node from the beginning—it does not resume from the exact line where interrupt was called." Motores por puntos de control (según ZenML sobre Absurd, de Armin Ronacher) solo restauran pasos terminados; el código fuera de ellos puede correr de nuevo con otros valores. ZenML: "Deterministic replay buys you a stronger and more uniform execution model, but only by asking the framework to mediate much more of what workflow code is allowed to do."

## Efectos «exactamente una vez» y su límite (discrepancia de vocabulario a mostrar)
- Temporal: "Temporal guarantees that the Activity will be observed as completed exactly once. However, the Activity may be executed multiple times and may even partially complete more than once during this process." El caso: "The Activity function completes successfully, but the Worker crashes just before it notifies the Temporal Service. In this case, the Event History won't reflect the successful completion of the Task, so the Activity will be retried." La clave de idempotencia la hace cumplir el destino: "These are enforced by the service you are calling from your Activity, not by the Activity itself." Sugieren armarla con Run ID + Activity ID, "consistent across retry attempts but unique among Workflow Executions".
- AWS Step Functions Standard: "exactly-once model, where your tasks and states are never run more than once, unless you have specified Retry behavior in ASL", apto para "orchestrating non-idempotent actions, such as ... processing payments". Express asíncrono: "at-least-once"; Express síncrono: "at-most-once".
- Burckhardt et al.: "Ideally, faults would be invisible. This is sometimes called an "exactly-once" guarantee ... In general it is unfortunately not possible to implement this guarantee. The reason is that, when recovering from a crash, some progress may be lost, and some code must therefore be re-executed, possibly re-performing an irrevocable effect on an external service." Además, al menos una vez más idempotencia **no alcanza si hay no determinismo**: "if re-processing a message produces different effects ... the effects of both executions remain, instead of being deduplicated." Ese es exactamente el caso de un LLM cuya respuesta no se grabó antes de actuar (conexión mía).
- Posición contraria en apariencia: Beldi promete "exactly-once execution semantics in the presence of SSF or worker crash failures", pero lo logra registrando y ejecutando atómicamente sobre su propio almacenamiento ("requires atomically logging and executing operations").

Síntesis (lectura mía): «exactamente una vez» vale **dentro** de lo que el motor registra atómicamente. Contra un servicio externo (correo, cobro, API de terceros) se obtiene al menos una vez más deduplicación del destino. Si el destino no acepta clave ni permite consultar si ya ocurrió, no hay garantía: elegir entre posible duplicado y posible omisión, o pedir confirmación humana.

## Aprobación humana como espera larga
La espera se persiste; no queda un hilo ni un proceso bloqueado esperando.
- Step Functions: "might need to wait for a human approval"; el flujo puede esperar "until the workflow execution reaches the one year service quota" con un *task token* que se devuelve por `SendTaskSuccess` o `SendTaskFailure`; hay *heartbeat timeout* configurable. Standard dura hasta un año; Express, cinco minutos.
- Azure: `WaitForExternalEvent("Approval")`, para "human interaction or other external triggers".
- LangGraph: "saves the graph state using its persistence layer and waits indefinitely until you resume execution", y necesita *checkpointer* persistente (el `InMemorySaver` se pierde al reiniciar: página de persistencia, https://docs.langchain.com/oss/python/langgraph/persistence).
- MCP 2026-07-28: las tareas pasaron a una extensión (`tasks/get`, `tasks/update`) y los pedidos de datos al usuario son *Multi Round-Trip Requests* (`input_required`). https://modelcontextprotocol.io/specification/latest/changelog

Trampa de LangGraph, literal: "side effects called before interrupt should (ideally) be idempotent"; "If a node fails after committing a side effect but before completing, retrying the node can repeat the effect."

Decisiones de diseño (mías): poner vencimiento y camino por defecto (rechazar); ejecutar exactamente la acción y argumentos aprobados, no volver a pedirle al modelo que los genere; revalidar permisos y estado al reanudar (pasaron días).

**La aprobación humana no es gratis ni confiable** (posición contraria a «poné un humano»). Anthropic, parte interesada que vende un clasificador que la reemplaza: "users approve 97% of permission prompts in Claude Code"; en un experimento con "1,053 paid professional testers, human review caught just 13.6% of dangerous commands, while auto mode caught 89%"; los humanos pasaron de bloquear cerca de 17% al principio a cerca de 5% tras 50 pedidos. https://claude.com/blog/auto-mode-default-in-claude-code [P]. Discrepancia: su post anterior decía "users accept 93% of them anyway" y reporta 17% de falsos negativos del clasificador sobre acciones reales ("The 17% false-negative rate on real overeager actions is the honest number"), con la advertencia de que no reemplaza la revisión humana cuidadosa. https://www.anthropic.com/engineering/claude-code-auto-mode [P]. Es medición propia, de un solo dominio, no replicada. Cubre en parte el hueco «fatiga de aprobación» que `fallas-de-agentes` declara.

## Versionado del flujo
Cambiar el código con ejecuciones en vuelo rompe la repetición.
- Temporal: agregar, quitar o reordenar actividades y timers exige versionado. Cambiar **argumentos** de una actividad no da error: la ya programada usa los grabados. (Para agentes: cambiar el prompt pasado como argumento es seguro para la repetición pero cambia el comportamiento solo en lo no programado; lectura mía.)
- Dos métodos: **parches** (`patched()` deja un marcador; tres pasos: parchear, `deprecate_patch`, quitar) y **Worker Versioning**: flujos *Pinned* terminan en la versión donde empezaron; *Auto-Upgrade* "need to be kept replay-safe manually". "For most teams, Worker Versioning should be the default recommendation."
- Azure: sin estrategia, "can cause orchestrations to fail with nondeterministic orchestration errors, get stuck indefinitely in a Running status, or trigger low-level runtime failures". Opciones: versionado de orquestación (recomendado), despliegue aislado, frenar las instancias en curso (solo prototipos).
- Probar el cambio repitiendo historiales reales antes de desplegar (Temporal: "test it with replay before you deploy").

## Qué se paga, cómo falla, cómo se decide
- Costos: restricciones de determinismo, ramas de versión, infraestructura del motor, historial acotado. Temporal: "limited to 51,200 Events or 50 MB and will warn you after 10,240 Events or 10 MB"; un agente que mete contextos completos en entradas y salidas llega antes (inferencia mía; guardar referencias).
- Críticas: ZenML dice que el versionado de Temporal "is one of the parts of Temporal that teams complain about most" (proveedor competidor, sin datos). Vanlightly habla del "curse of determinism" y del acoplamiento, pero concede que sin memoización toda la secuencia de efectos tiene que ser idempotente, "This can be more difficult to handle".
- Diagnóstico: error de no determinismo tras un despliegue (comparar historial con código); actividad duplicada (falta clave en el destino); flujo que nunca avanza (evento no enviado, token perdido, sin vencimiento).
- Cuándo sí (mío): tareas de minutos a días, con efectos o aprobaciones. Cuándo no: una llamada con respuesta síncrona, o pasos todos de lectura que se pueden rehacer barato (ahí alcanza reintentar; o una tabla de estado y una cola).
- Confusiones: reintento de cliente HTTP, checkpoint de estado conversacional, cron/orquestador de datos (Airflow), memoria.

**Recurso canónico**: Temporal «Workflow Definition» (sección de determinismo) más la subsección de idempotencia de «Activity Definition»; para el límite teórico, Burckhardt et al., la discusión de «Causally Consistent Commit». Fijarse en que la garantía se enuncia sobre lo *observado*, no sobre lo ejecutado.

---

# 2. Identidad delegada

## Fuentes

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| RFC 8693, Token Exchange. https://www.rfc-editor.org/rfc/rfc8693.txt | norma | [L] §1.1 y §4.1 | 3/3/3/3 |
| RFC 8707, Resource Indicators. https://www.rfc-editor.org/rfc/rfc8707.txt | norma | [P] | 3/2/2/2 |
| RFC 9700, OAuth Security BCP. https://www.rfc-editor.org/rfc/rfc9700.txt | norma | [P] §2.3 | 3/3/2/2 |
| MCP 2026-07-28, Authorization. https://modelcontextprotocol.io/specification/latest/basic/authorization | especificación | [L] | 3/3/2/3 |
| MCP, Security considerations y Security Best Practices. https://modelcontextprotocol.io/specification/latest/basic/authorization/security-considerations ; https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices | especificación y guía | [P] | 3/3/3/3 |
| MCP, Enterprise-Managed Authorization. https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization | extensión oficial | [P] | 3/2/2/3 |
| IETF draft-ietf-oauth-identity-assertion-authz-grant (ID-JAG). https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/ | borrador | [M] | 2/2/1/2 |
| Hardy, *The Confused Deputy*. https://css.csail.mit.edu/6.858/2015/readings/confused-deputy.html | artículo original | [P] | 3/2/3/3 |
| AWS IAM, confused deputy. https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html | doc oficial | [P] | 3/2/2/1 |
| PostgreSQL, Row Security. https://www.postgresql.org/docs/current/ddl-rowsecurity.html | doc oficial | [P] | 3/3/2/2 |
| pgvector README. https://github.com/pgvector/pgvector | doc del proyecto | [P] | 3/2/3/3 |
| Azure AI Search, filtros de seguridad y acceso por documento. https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search ; https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview | doc oficial (proveedor) | [P] | 3/2/2/2 |
| Patel et al., ACORN (búsqueda híbrida). https://arxiv.org/abs/2403.04871 | paper | [M] | 3/3/1/2 |
| Pinecone, filtered search. https://www.pinecone.io/learn/vector-search-filtering/ | proveedor | [P] | 1/2/2/1 |
| Microsoft 365 Copilot, privacidad. https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy | proveedor | [P] | 2/1/1/1 |
| OWASP LLM08:2025 (https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/) y NHI5:2025 (https://owasp.org/www-project-non-human-identities-top-10/2025/5-overprivileged-nhi/) | guía comunitaria | [P] | 2/1/2/2 |
| Casos: General Analysis, Supabase (https://generalanalysis.com/blog/supabase-mcp-blog) y respuesta de Supabase (https://supabase.com/blog/defense-in-depth-mcp); Invariant Labs, GitHub MCP (https://invariantlabs.ai/blog/mcp-github-vulnerability); NVD CVE-2025-32711 (https://nvd.nist.gov/vuln/detail/CVE-2025-32711) y Reddy y Gujral (arXiv 2509.10540); Google Threat Intelligence, Salesloft Drift (https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift); Asana en The Register (https://www.theregister.com/security/2025/06/18/asana-mcp-server-back-online-after-plugging-a-data-leak-hole/1199951) y BleepingComputer (https://www.bleepingcomputer.com/news/security/asana-warns-mcp-ai-feature-exposed-customer-data-to-other-orgs/) | mixtas | [P] | 2/2/3/3 |

## Problema
El agente actúa en sistemas con *alguna* credencial. Si es la de la aplicación (cuenta de servicio amplia), ve más que el usuario que pregunta, y el único freno es el modelo, que se puede engañar. La regla ya en la base («autorización en el sistema de destino») necesita mecanismo: que la identidad del usuario llegue hasta el destino.

## Delegación frente a suplantación (RFC 8693)
- Suplantación: "When principal A impersonates principal B, A is given all the rights that B has within some defined rights context and is indistinguishable from B in that context."
- Delegación: "principal A still has its own identity separate from B, and it is explicitly understood that while B may have delegated some of its rights to A, any actions taken are being taken by A representing B. In a sense, A is an agent for B."
- Mecanismo: el cliente pide al servidor de autorización cambiar un `subject_token` (el usuario), opcionalmente con un `actor_token` (quien actúa), por un token nuevo. El claim `act` expresa el actor y se anida para cadenas; para decidir acceso, "MUST only consider the token's top-level claims and the party identified as the current actor"; los actores anteriores son informativos. `may_act` declara quién está autorizado a actuar por otro.
- `audience`: "The logical name of the target service where the client intends to use the requested security token."
- Matiz: la norma permite el intercambio, no obliga a emitir el token compuesto ("at the discretion of the authorization server").

**Ejemplo** (mío sobre la estructura de la norma): token al CRM con `sub: ana`, `act: {sub: agente-soporte}`, `aud: https://crm.interno`, `scope: tickets:read`, vida de minutos. El log del CRM dice quién pidió y quién ejecutó.

## Alcance y audiencia
Alcance (*scope*) = qué se puede hacer; audiencia (*aud*) = contra qué servidor vale. Ninguno sustituye el permiso por objeto: `tickets:read` no dice *cuáles* tickets (lectura mía; confusión más común).
- RFC 9700: "The privileges associated with an access token SHOULD be restricted to the minimum required"; "access tokens SHOULD be audience-restricted to a specific resource server", y el servidor de recursos que no sea el destinatario "MUST refuse to serve the respective request".
- RFC 8707 agrega el parámetro `resource` para que el cliente diga dónde va a usar el token.

## Confused deputy
Hardy: un compilador con permiso para escribir en su directorio recibió como nombre de archivo de depuración el de la facturación, y la pisó: "The billing information was lost." AWS: "an entity that doesn't have permission to perform an action can coerce a more-privileged entity to perform the action." El agente es el diputado: tiene autoridad propia y recibe instrucciones de texto ajeno. El NCSC, ya citado en la base, lo llama "inherently confusable deputy".

## MCP vigente (2026-07-28)
- "Authorization is **OPTIONAL**". HTTP: SHOULD seguir la especificación; STDIO: SHOULD NOT, toma credenciales del entorno (ahí la delegación no la resuelve MCP).
- El servidor MCP es *resource server* OAuth 2.1; MUST publicar metadatos RFC 9728.
- El cliente MUST mandar `resource` (RFC 8707) en autorización y token, "regardless of whether authorization servers support it".
- El servidor MUST validar que el token fue emitido para él; "MCP servers **MUST NOT** accept or transit any other tokens." Si llama a una API de atrás, usa **otro** token; "MUST NOT pass through the token it received from the MCP client."
- Confused deputy en proxies con ID de cliente estático: MUST pedir consentimiento por cliente antes de reenviar al tercero. El ataque combina ID estático, registro dinámico y cookie de consentimiento. El registro dinámico quedó obsoleto en esta versión.
- Alcances: empezar mínimo y subir con `403 insufficient_scope` (*step-up*); el antipatrón es `files:*`, `db:*`, `admin:*` de entrada.
- Límite (mío): la especificación llega hasta «el token es para este servidor, con estos alcances». Los permisos por objeto son del servidor. Y que la protección de audiencia depende del servidor de autorización: "**when the Authorization Server supports the capability**".
- Extensión empresarial: el IdP decide qué servidores usa cada empleado vía ID-JAG (borrador IETF, no RFC). "Access tokens already issued keep working until they expire or are revoked."

`versiones-de-mcp` ya cuenta el historial; no repetir.

## Filtrar en la recuperación, no después
Regla (lectura mía, apoyada en las fuentes): el permiso se aplica **en la consulta**, antes de que el texto llegue al contexto; pedirle al modelo que no muestre algo, o filtrar la respuesta, llega tarde. También hay que filtrar citas, cachés, resúmenes y memoria derivada (una respuesta cacheada de un usuario servida a otro; inferencia).

Dos sentidos de «después» que conviene separar, porque se confunden:
1. **Seguridad**: filtrar la salida del modelo = mal.
2. **Rendimiento del índice**: *post-filtering* dentro del motor (el índice aproximado devuelve candidatos y después se descartan los no permitidos) es seguro, pero puede devolver menos de k resultados o ninguno. Pinecone resume el dilema: "Slow search with pre-filtering, or unreliable results with post-filtering" (proveedor; dice resolverlo con filtrado de una etapa). ACORN ataca el mismo problema sobre HNSW.

pgvector [P]: recomienda índice sobre la columna del filtro (búsqueda exacta) cuando coincide poca proporción de filas; índice parcial o particionado para otros casos; los *iterative index scans* atacan que vengan menos resultados. Y para varios clientes: "sharing an approximate index between tenants means vectors from one tenant can affect recall (and speed) for other tenants. For tenant isolation, use list partitioning or separate tables." (Posible solapamiento con `Contexto/indice-vectorial`: que el mecanismo del índice viva allá.)

Azure distingue control nativo por ACL con token del usuario de un «patrón de filtro» donde "There's no authentication or authorization through the security principal. The principal is just a string"; la aplicación MUST-equivalente: "apply filters to every query, and prevent bypasses". Los permisos sincronizados al índice valen "as long as the document ACL metadata is synchronized to the index": revocaciones con retraso. Además el filtro "doesn't change the statistics used for BM25 relevance scoring" (documentos prohibidos influyen en el puntaje; que eso sea canal lateral es inferencia mía).

## Permisos por fila
PostgreSQL RLS: con RLS activado y sin política, "a default-deny policy is used". Trampas literales: "Superusers and roles with the BYPASSRLS attribute always bypass the row security system"; "Table owners normally bypass row security as well" salvo `FORCE ROW LEVEL SECURITY`; las restricciones de unicidad y claves foráneas "always bypass row security" (canal encubierto). Corolario (mío): el agente no debe conectarse como dueño de la tabla ni con un rol con BYPASSRLS; y la identidad del usuario debe fijarla la aplicación, nunca un argumento generado por el modelo. Prueba de diagnóstico: hacer la misma pregunta como dos usuarios y comparar los documentos recuperados en la traza.

## Cuentas de servicio con demasiado permiso
OWASP NHI5: "Non-human identities (NHIs)—such as service accounts, API tokens, and workload identities ... developers or administrators may inadvertently assign NHIs excessive privileges beyond their functional requirements". OWASP LLM08 pide bases vectoriales conscientes de permisos y señala fugas entre contextos en bases compartidas.

## Casos documentados (decir qué es cada uno)

| Caso | Qué fue | Lección | Naturaleza |
|---|---|---|---|
| Supabase MCP (jul 2025) | Un ticket con instrucciones hizo que el asistente del desarrollador, con `service_role` (salta RLS), copiara tokens a la respuesta visible | Credencial amplia + texto ajeno | **Demostración** con datos ficticios. Supabase: "There has been no reported incident of any Supabase customer suffering a data leak via MCP"; recomienda no conectar producción |
| GitHub MCP (may 2025) | Un issue en repo público llevó al agente a publicar datos de repos privados en un PR | Token con alcance a todos los repos | **Demostración** de Invariant (vende la solución). "not a flaw in the GitHub MCP server code itself" |
| EchoLeak, CVE-2025-32711 (jun 2025) | Un correo, sin clic, hacía que M365 Copilot filtrara datos internos | El control de permisos no impide que se use lo que el usuario sí puede ver | **Vulnerabilidad corregida**. CVSS discrepa: 9.3 (Microsoft) vs 7.5 (NVD). No se verificó explotación real; el paper dice que es el primer caso conocido de exfiltración concreta por inyección en producción (afirmación suya) |
| Salesloft Drift (ago 2025) | Robo de tokens OAuth de una integración; extracción masiva de instancias Salesforce de "numerous corporate" | Tokens de integración de larga vida y amplios | **Incidente real**. No es un ataque al modelo: es la identidad no humana. GTIG recomienda revisar alcances y evitar "overly permissive scopes like full access" |
| Asana MCP (jun 2025) | Fallo lógico expuso datos de una organización a usuarios MCP de otras; unos 1.000 clientes según portavoz (BleepingComputer) | Aislamiento entre inquilinos en la capa MCP, no inyección | **Incidente real**, sin informe técnico público leído; The Register: "could have potentially exposed" |

Copilot como contraejemplo de «heredar permisos»: "only surfaces organizational data to which individual users have at least view permissions", y Microsoft pide revisar los permisos porque se heredan: si SharePoint comparte de más, el asistente lo hace visible (la última frase es lectura mía). Heredar permisos es necesario pero no suficiente: EchoLeak ocurre dentro de ellos.

## Qué se gana, qué se paga, cómo se decide
Gana: el daño de un modelo engañado queda acotado a lo que ese usuario podía; auditoría. Paga: servidor de autorización con intercambio de tokens (no todos lo soportan), latencia y caché de tokens, sincronizar ACL al índice, menos *recall* al filtrar, tareas sin usuario (programadas) que necesitan identidad propia mínima; y en esperas largas el token delegado vence: guardar la intención y pedir token nuevo al reanudar, revalidando (mío; enlaza con ejecución durable).
Decisión (mía): solo datos públicos → cuenta de servicio de lectura; datos por usuario → delegación; acciones → delegación + alcance estrecho + aprobación; sin usuario → cuenta propia por agente y tarea.
Confusiones: autenticación vs autorización; *scope* vs permiso por objeto; suplantación vs delegación; guardrail vs control de acceso.

**Recurso canónico**: RFC 8693 §1.1 y §4.1; la página de autorización de MCP («Resource Parameter» y «Token Handling») con «Token Passthrough» y «Confused Deputy» de las buenas prácticas; Hardy (una página).

---

# 3. Regulación de IA

> Información general, no asesoramiento legal. La aplicabilidad a un caso concreto la decide un abogado.

## Fuentes

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Reglamento (UE) 2024/1689, texto original (OJ). http://publications.europa.eu/resource/celex/32024R1689 (ELI https://eur-lex.europa.eu/eli/reg/2024/1689/oj) | norma | [P] arts. 2, 3, 5, 6, 12, 14, 25, 26, 50, 99, 101, anexo III | 3/3/2/3 |
| **Reglamento (UE) 2026/1744** (Digital Omnibus on AI), 8-7-2026, DO L 24-7-2026. http://publications.europa.eu/resource/celex/32026R1744 | norma modificatoria | [P] art. 4, 5, 111, 113 nuevos | 3/3/1/3 |
| Comisión, marco regulatorio. https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai ; cronograma del AI Act Service Desk https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act | oficial | [P] | 3/1/1/1 |
| NIST AI 100-1 (AI RMF 1.0). https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf ; AI 600-1 (perfil GenAI) https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf | marco voluntario | [P] / no leído | 3/3/2/2 |
| NIST SP 2400-101 ipd (SI RMF 2.0, borrador). https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf ; https://www.nist.gov/itl/si-risk-management-framework | borrador oficial | [P] | 3/2/1/3 |
| IEC webstore, ISO/IEC 42001:2023. https://webstore.iec.ch/en/publication/90574 (iso.org devolvió 403) | ficha oficial de la norma | [M] | 3/1/1/1 |
| Disposición 2/2023 (Argentina). https://www.argentina.gob.ar/normativa/nacional/disposici%C3%B3n-2-2023-384656/texto | oficial | [P] | 3/2/1/2 |
| Resolución AAIP 161/2023. https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-161-2023-389231/texto | oficial | [P] | 3/2/1/2 |
| Guía AAIP de IA responsable. https://www.argentina.gob.ar/sites/default/files/aaip-argentina-guia_para_usar_la_ia_de_manera_responsable.pdf y nota https://www.argentina.gob.ar/noticias/guia-de-la-aaip-para-usar-la-inteligencia-artificial-de-manera-responsable | oficial | [P] | 3/2/2/2 |
| Biblioteca del Congreso, dossier 336 (actualizado a mayo 2026). https://bcn.gob.ar/uploads/adjuntos/Dossier-336-legis-nacional-ciencia-tecnologia-innovacion-may-2026.pdf | oficial | [P] | 3/1/1/2 |
| AAIP, nota del 14-12-2026 sobre actualización de la ley de datos (enlazada desde la portada de noticias de argentina.gob.ar, slug `la-aaip-promovio-el-dialogo-para-la-actualizacion-de-la-ley-de-proteccion-de-datos`) | oficial | [L] | 3/1/1/2 |

## Qué es y para quién (Reglamento UE)
Se define «sistema de IA» (art. 3.1) como "a machine-based system ... that ... infers, from the input it receives, how to generate outputs". **Alcance extraterritorial** (art. 2.1.c): alcanza a proveedores y responsables del despliegue de un tercer país "where the output produced by the AI system is used in the Union". Relevante para una empresa argentina. Roles: **provider** (desarrolla y pone en el mercado con su nombre) y **deployer** (lo usa bajo su autoridad). Art. 25: un tercero pasa a ser proveedor de un sistema de alto riesgo si le pone su marca, lo modifica sustancialmente o cambia su finalidad a una de alto riesgo (incluido partir de un modelo de propósito general). Excluye uso personal no profesional e investigación previa al mercado.

## El mecanismo: según el riesgo del uso
1. **Prohibidas** (art. 5): manipulación dañina, explotación de vulnerabilidades, puntuación social, cierto raspado facial, emociones en trabajo y escuela (con excepciones), etc. El Omnibus agregó (ba) imágenes íntimas sin consentimiento y (bb) material de abuso sexual infantil.
2. **Alto riesgo** (art. 6): (1) componente de seguridad o producto del anexo I con evaluación de terceros; (2) usos del **anexo III**: biometría; infraestructura crítica; educación (admisión, evaluar aprendizajes, vigilar exámenes); **empleo** (filtrar postulaciones, evaluar candidatos, decisiones sobre la relación laboral, asignar tareas); acceso a servicios esenciales (**solvencia crediticia**, salvo detección de fraude; precios de seguros de vida y salud; emergencias); fuerzas de seguridad; y más (migración, justicia: no releídos aquí). Art. 6.3: un caso del anexo III no es de alto riesgo si no plantea riesgo significativo (p. ej. "narrow procedural task"), pero **siempre lo es si perfila personas**; hay que documentarlo y registrarlo.
3. **Transparencia** (art. 50): informar que se habla con una IA "unless this is obvious"; marcar en formato legible por máquina el contenido sintético; avisar en reconocimiento de emociones y *deep fakes*; texto publicado sobre asuntos de interés público, salvo revisión editorial humana.
4. El resto: sin obligaciones específicas de alto riesgo (queda la alfabetización del art. 4 y otras leyes).
Aparte: **modelos de propósito general** (GPAI), con obligaciones propias (cap. V, no leído en detalle).

**Ejemplo**: un chatbot de soporte → art. 50 (avisar). El mismo motor ordenando currículums → anexo III.4(a), alto riesgo (lectura mía del texto).

## Qué exige en alto riesgo (lo que toca a ingeniería)
- Art. 12: "shall technically allow for the automatic recording of events (logs) over the lifetime of the system."
- Art. 14, supervisión humana: que quien supervisa entienda límites, tenga presente el "automation bias", pueda ignorar o revertir la salida e interrumpir "through a 'stop' button or a similar procedure". Conecta con la aprobación como espera y con la evidencia de que aprobar en serie degrada.
- Art. 26 (deployer): usar según instrucciones, asignar personas competentes, controlar datos de entrada, conservar logs "of at least six months", avisar a trabajadores y a las personas afectadas por decisiones.
- Además, para proveedores: gestión de riesgos, gobierno de datos, documentación, exactitud y ciberseguridad, sistema de calidad (arts. 9–17; solo referidos, no releídos).

## Calendario **vigente** (hubo prórroga, verificada en el texto oficial)
El Reglamento 2026/1744 se publicó el 24-7-2026 y entró en vigor al tercer día (27-7-2026). Motivo literal: "the delayed availability of standards, common specifications, and alternative guidance and the delayed establishment of national competent authorities".

| Fecha | Qué rige | Estado al 2026-12-26 |
|---|---|---|
| 1-8-2024 | Entrada en vigor | pasado |
| 2-2-2025 | Definiciones, alfabetización, prohibiciones originales | rige |
| 2-8-2025 | GPAI, gobernanza, sanciones (parte) | rige |
| 27-7-2026 | Omnibus en vigor; arts. 102–110 aplican | rige |
| 2-8-2026 | Aplicación general, incluida transparencia art. 50 | rige |
| 2-12-2026 | Nuevas prohibiciones (ba)(bb); plazo del art. 50(2) para sistemas generativos puestos en el mercado antes del 2-8-2026 | rige |
| 2-8-2027 | Sandboxes nacionales operativos (art. 57) | futuro |
| **2-12-2027** | Alto riesgo del **anexo III** (era 2-8-2026) | futuro |
| **2-8-2028** | Alto riesgo del **anexo I** (producto) (era 2-8-2027) | futuro |
| 2-8-2030 | Alto riesgo preexistente usado por autoridades públicas | futuro |

Sistemas de alto riesgo ya en el mercado antes de esas fechas: quedan alcanzados solo si tienen "significant changes in their designs" (art. 111.2 modificado; excepto autoridades públicas).

Otro cambio del Omnibus: art. 4 ahora pide "take measures to support the development of AI literacy" y aclara que "does not require providers or deployers to guarantee any specific level". También simplifica el registro del art. 6.3, extiende alivios a pymes de capitalización media (SMC) y amplía poderes de la AI Office (art. 75).

**Advertencia para quien escriba**: el texto de 2024 que leí **no es el consolidado**; arts. 2, 3(14), 4, 5, 6, 10, 25, 27, 50.7, 99, 111, 113, entre otros, fueron tocados. Leer ambos.

## Sanciones (texto original, arts. 99 y 101)
Prácticas prohibidas: hasta EUR 35.000.000 o 7 % de la facturación mundial anual, lo mayor; obligaciones de operadores (incl. arts. 26 y 50): 15.000.000 o 3 %; información falsa a autoridades: 7.500.000 o 1 %; pymes: lo **menor**. GPAI: hasta 3 % o 15.000.000.

## NIST AI RMF
Marco **voluntario** de EE. UU.: "voluntary, rights-preserving, non-sector-specific, and use-case agnostic"; núcleo de cuatro funciones: GOVERN, MAP, MEASURE, MANAGE. **Novedad**: el 9-12-2026 NIST publicó el borrador **SI RMF 2.0** (*Super Intelligence Risk Management Framework*), "the first update to the 2023 AI RMF", con comentarios hasta el 8-2-2027. El cambio de nombre sigue, según el borrador, una orden ejecutiva del 29-9-2026 que manda reemplazar “artificial intelligence”. Lo vigente sigue siendo 1.0; 2.0 es borrador. Menciona IA agéntica y generativa. El portal de NIST ya usa «SI» también al describir 1.0: no confundirse.

## ISO/IEC 42001:2023
Norma **certificable** de sistema de gestión: "requirements and ... guidance for establishing, implementing, maintaining and continually improving an AI ... management system", para cualquier organización que provea o use IA. Publicada el 2023-12-18, edición 1.0. ISO/IEC 42006:2025 fija requisitos para los organismos que auditan y certifican [S]. No se leyó el texto (es paga). Certificar 42001 **no equivale** a cumplir el Reglamento UE (lectura mía; no verifiqué que esté citada como norma armonizada y no debe afirmarse).

## Estado en Argentina (a 2026-12-26)
- **No encontré ley general de IA sancionada** (búsqueda no exhaustiva; fuentes secundarias coinciden).
- Rige la Ley 25.326 (ver nota de Datos) cuando hay datos personales.
- Disposición 2/2023 (Subsecretaría de TI, JGM): "Apruébanse las “Recomendaciones para una Inteligencia Artificial Fiable”"; dirigida al sector público; son recomendaciones.
- Resolución AAIP 161/2023: crea el "PROGRAMA DE TRANSPARENCIA Y PROTECCION DE DATOS PERSONALES EN EL USO DE LA INTELIGENCIA ARTIFICIAL".
- Guía AAIP «para entidades públicas y privadas»: el PDF dice «Versión preliminar»; la nota del 27-9-2024 abrió comentarios hasta el 30-10-2024 "antes de la publicación final". No encontré la versión final. Recomienda, entre otras, evaluación de impacto.
- Decisión Administrativa 750/23: Mesa Interministerial de IA (citada en el dossier BCN; no leída).
- Proyectos en el Congreso, muchos y sin sanción verificada. En el dossier BCN: 0511-S-2025 («Sistemas de Inteligencia Artificial») y 0004-D-2026 («Presupuestos Mínimos para la Promoción del Desarrollo de la IA», Giudici). Textos en HCDN, p. ej. https://rest.hcdn.gob.ar/web/tramites-parlamentarios/render/adjunto/69a578608bd48.pdf
- AAIP (seminario del 3-12-2026) habla de la "necesidad de actualizar" la ley de datos: la reforma sigue pendiente. Un sitio secundario (articula.ar) afirma media sanción de un proyecto de datos el 24-6-2026 y dictamen en Senado: **no verificado** y relevante para la nota de privacidad; chequear en Diputados/Senado.

## Cómo se decide (orientación, mía)
(1) ¿Hay usuarios o salidas usadas en la UE? (2) ¿Sos proveedor o *deployer*? (3) ¿El uso está prohibido, en anexo I/III, en art. 50 o en nada? (4) Aunque no apliquen, NIST o 42001 sirven como lista de control voluntaria; en Argentina, 25.326 y guía AAIP. Fallas típicas: clasificar el *modelo* en vez del *uso*; creer que la prórroga alcanza a art. 50 o a prohibiciones (no); creer que NIST o ISO dan cumplimiento legal.

**Recurso canónico**: el propio Reglamento, arts. 2, 5, 6, anexo III, 14, 26, 50 y 113 **más** el 2026/1744; el cronograma del Service Desk como resumen. NIST AI 100-1, Parte 2 (Core).

---

# Volátil (para la ficha), 2026-12-26
- MCP: vigente 2026-07-28; DCR, Roots, Sampling y Logging obsoletos; extensión empresarial ID-JAG; ID-JAG sigue borrador (vence 4-5-2027).
- IETF: hay varios borradores sobre agentes (grupo WIMSE); `draft-klrc-aiagent-auth` figura reemplazado/archivado. Nada es RFC aún.
- Temporal: Worker Versioning (mínimos: Server v1.29.1, SDK Go 1.35.0, Python 1.11); el versionado experimental previo a 2025 se programó para retirarse en marzo 2026. Historial: 51.200 eventos o 50 MB.
- Step Functions: Standard hasta 1 año; Express 5 minutos.
- pgvector: el README muestra la versión 1.0.0, con *iterative index scans* activados por defecto para HNSW (antes de 1.0 había que activarlos).
- OWASP LLM Top 10: la base ya usa la edición 2026; la página LLM08 leída es la de 2025.
- UE: calendario de arriba. NIST: SI RMF 2.0 en consulta hasta 8-2-2027. ISO 42001 edición 1 (2023).

# Desvíos del árbol
- El árbol encaja. Sugiero que `identidad-delegada` contenga la recuperación con permisos (es control de acceso) y que `indice-vectorial` explique el mecanismo del filtrado en HNSW, con enlace cruzado.
- `regulacion-de-ia` es volátil por fechas: conviene calendario en una ficha aparte o sección fechada.
- `fallas-de-agentes` puede enlazar la evidencia de fatiga de aprobación.

# Huecos
1. Sin medición independiente de fatiga de aprobación en agentes (solo Anthropic).
2. Sin estudio independiente sobre fallas en producción de motores durables ni sobre su uso con agentes; no leí docs de Restate ni DBOS, ni los papers de Netherite (VLDB 2022) y Boki (SOSP 2021).
3. No leí el detalle de `seccons` sobre robo de tokens, RFC 9068, RFC 9449 (tokens ligados al emisor) ni los borradores de *identity chaining* / *transaction tokens*.
4. Sin caso real documentado de *confused deputy* explotado en un servidor MCP; sin informe técnico de Asana.
5. UE: sin texto consolidado; no revisé directrices de la Comisión sobre art. 6 ni códigos de práctica (GPAI, marcado), ni el estado de normas armonizadas, ni autoridades nacionales.
6. ISO 42001 no leída; NIST 600-1 descargado pero no leído.
7. Argentina: búsqueda no exhaustiva del Boletín Oficial 2024-2026; estado de expedientes sin verificar en las páginas de cada Cámara; versión final de la guía AAIP no hallada; no se revisaron normas provinciales ni sectoriales (BCRA, salud). CABA tendría una resolución de junio 2026 sobre gobernanza de IA y agentes [S], no abierta.

## Corrección posterior (2026-12-26)

- **Permisos por fila.** No alcanza con que el agente no sea dueño ni tenga `BYPASSRLS`. Tampoco puede ser miembro del rol dueño, y las vistas comunes, las funciones `SECURITY DEFINER` y las vistas materializadas saltean la política de quien consulta (https://www.postgresql.org/docs/current/sql-createview.html). Una identidad guardada en una variable de sesión la cambia cualquiera que pueda escribir SQL. Pruebas en `simulaciones.md`.
- **Validar el token.** Falta el emisor: el RFC 9068, sección 4, exige que `iss` coincida exactamente. La identidad es el par `iss` y `sub`.
- **Proveedor** (art. 3.3): también lo es quien pone el sistema en servicio con su nombre, no solo quien lo pone en el mercado.
- **Anexo I**: el art. 6.1 pide dos condiciones, y el 6.1 bis, agregado en 2026, excluye lo que solo asiste o da comodidad, salvo riesgo para la salud o la seguridad.
- **Multas**: el tope de EUR 15.000.000 o 3 % vale para la lista del art. 99.4, a la que la modificación suma los arts. 25.2 y 25.4. El art. 99.6 bis extiende «el menor» a las empresas de mediana capitalización, salvo en las prácticas prohibidas. En los sistemas que supervisa la Oficina de IA, el art. 75 quater aplica ese tope también a lo que el 99.4 no lista.
