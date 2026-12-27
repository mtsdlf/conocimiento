# Clasificación y finalidad, control de acceso y auditoría de acceso: informe de investigación

Fecha de lectura de todo lo web: 2026-12-26. Las citas entre «» son **literales**, copiadas del texto bajado, salvo donde dice «paráfrasis» o la marca es [S]. «Lectura:» señala inferencia propia, sin fuente.

Marcas: **[L]** sección citada leída entera · **[F]** texto completo bajado, leídos los fragmentos pertinentes · **[M]** resumen o metadatos · **[S]** resumen de buscador o fuente secundaria.
Puntaje: A autoridad, P profundidad, E ejemplos, U unicidad (1 a 3).

No repetido aquí: seguridad por fila en PostgreSQL (roles, `FORCE`, `set_config`, `security_invoker`, `SECURITY DEFINER`, conexiones reutilizadas) ya está en `IA/Agentes/identidad-delegada.md`; credential vending básico, en `Ingenieria-de-datos/Tablas-abiertas/catalogo-de-tablas.md`; ley 25.326, en `privacidad-de-datos-personales.md` (falta ahí el art. 4 inc. 3, ver 1.4).

## Desvíos del árbol

- La división en tres notas sirve. La **revisión de permisos** cae entre acceso y auditoría: la pondría en `control-de-acceso-a-datos` (sección «los permisos se acumulan») y en auditoría solo la revisión de *registros*.
- «Etiquetas que viajan con el linaje» es el puente entre clasificación y acceso: explicarlo en clasificación y enlazarlo desde acceso.
- El campo separa **control de acceso** (quién puede leer) de **control de flujo de información** (adónde puede ir lo leído). La limitación de finalidad necesita lo segundo (Meta, Bing). Conviene decirlo en la nota de finalidad.

---

# 1. Clasificación y finalidad

## Fuentes

| Fuente | Tipo | Marca | A | P | E | U |
|---|---|---|---|---|---|---|
| Hulsebos et al., GitTables (SIGMOD 2023), https://arxiv.org/pdf/2106.07258 | primaria | F | 3 | 2 | 2 | 3 |
| Hulsebos et al., Sherlock (KDD 2019), https://arxiv.org/pdf/1905.10688 | primaria | F | 3 | 2 | 2 | 2 |
| Agisha Ntwali, Rück, Heckmann, detección de datos personales con LLM (taller LLM-DPM 2025), https://arxiv.org/pdf/2506.22305 | primaria, taller | F | 2 | 2 | 3 | 3 |
| Basak et al., detectores de secretos (ESEM 2023), https://arxiv.org/pdf/2307.00714 (analogía: secretos, no datos personales) | primaria | M | 3 | 2 | 2 | 2 |
| Presidio, README, https://github.com/microsoft/presidio (parte interesada) | primaria | F | 2 | 1 | 1 | 2 |
| Snowflake, clasificación, https://docs.snowflake.com/en/user-guide/classify-intro y propagación de etiquetas, https://docs.snowflake.com/en/user-guide/object-tagging/propagation (proveedor) | primaria | F | 2 | 2 | 2 | 2 |
| Byun y Li, Purpose Based Access Control (VLDB Journal 2008), https://www.cs.purdue.edu/homes/ninghui/papers/pbac_vldbj.pdf | primaria | M/F | 3 | 3 | 2 | 2 |
| Sen et al., Bootstrapping Privacy Compliance in Big Data Systems (S&P 2014), https://www.cs.columbia.edu/~wing/publications/Sen-Wing14.pdf | primaria | F (resumen e intro) | 3 | 3 | 3 | 3 |
| Meta, Privacy Aware Infrastructure (2024), https://engineering.fb.com/2024/08/27/security/privacy-aware-infrastructure-purpose-limitation-meta/ (practicante, habla de sí misma) | primaria | L | 2 | 2 | 2 | 3 |
| Grupo del art. 29, Opinion 03/2013 on purpose limitation, https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2013/wp203_en.pdf | guía oficial | F | 3 | 3 | 3 | 2 |
| RGPD art. 5 (copia en https://gdpr-info.eu/art-5-gdpr/; EUR-Lex no respondió) | norma, copia | L | 2 | 1 | 1 | 1 |
| Ley 25.326, art. 4, https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/norma.htm | norma | L | 3 | 1 | 1 | 2 |

## 1.1 Qué es y qué problema resuelve

Lectura: clasificar es anotar, por columna (y por archivo o texto libre), qué tipo de dato es y qué sensibilidad tiene, para que las reglas de acceso, borrado y registro se apliquen solas. Descubrir es encontrar dónde hay datos personales que nadie declaró. Sin inventario no se puede ni enmascarar ni borrar ni saber quién vio qué. Se confunde con: el catálogo (dónde se anota), y la anonimización (otra nota).

Dónde aparece lo no declarado (lectura): campos de texto libre, JSON, logs de aplicación, parámetros de consultas en los logs del motor, exportaciones a planillas, copias de entornos de prueba, índices de búsqueda, cachés, datos de entrenamiento, respaldos.

## 1.2 Mecanismo de los detectores y cuánto se equivocan

Mecanismos: expresiones regulares y sumas de control; diccionarios; modelos sobre el nombre de la columna y una muestra de valores (Sherlock); reconocimiento de entidades en texto (Presidio); LLM con contexto de la tabla.

- Sherlock logra «a support-weighted F1 score of 0.89» sobre 78 tipos semánticos, con datos de la web. Tiene tipos muy buenos (ISBN 0,986) y la media esconde los malos. https://arxiv.org/pdf/1905.10688
- **El número del benchmark no se traslada.** GitTables: un modelo entrenado en tablas web (VizNet) da F1 macro 0,77 sobre VizNet, «the macro F1 score drops to 0.66 (± 0.03)» sobre tablas de GitHub. https://arxiv.org/pdf/2106.07258
- **Detección de datos personales en columnas** (F1 macro, clasificación personal / no personal). En el conjunto sintético con el que se entrenó CASSED: CASSED 0,996, Presidio 0,793, GPT-4o 0,766. En conjuntos de Kaggle: CASSED 0,349, Presidio 0,293, GPT-4o 0,902. En OpenML: 0,501, 0,684, 0,964. En datos de pacientes (MIMIC-Demo-Ext): 0,724, 0,662, 0,865. https://arxiv.org/pdf/2506.22305 . Límite: taller, conjuntos chicos (246, 258 y 163 columnas), los autores proponen el método que gana, y la adaptación de Presidio (pensado para texto) es de ellos. No está replicado.
- Proveedor, sobre sí mismo: «there is no guarantee that Presidio will find all sensitive information. Consequently, additional systems and protections should be employed.» https://github.com/microsoft/presidio
- Analogía con secretos en repositorios (818 repos, 9 herramientas): las mejores en precisión llegan a 75 %, 46 % y 25 %; en exhaustividad, 88 %, 67 % y 52 %; los falsos positivos vienen de «generic regular expressions and ineffective entropy calculation». https://arxiv.org/pdf/2307.00714

Cómo se diagnostica (lectura): tomar una muestra de columnas etiquetadas a mano **de la propia base** y medir precisión y exhaustividad; contar aparte lo que el detector no puede mirar (texto libre, binarios, imágenes, tablas excluidas por tipo); revisar las columnas nuevas. Un falso negativo no avisa: la columna queda sin máscara. Un falso positivo enmascara una clave y rompe uniones o tableros, y la gente pide excepciones.

## 1.3 Etiquetas que viajan con el linaje

- Snowflake puede propagar una etiqueta a vistas y tablas derivadas, por dependencia de objetos o por movimiento de datos. Las propagadas por movimiento, a diferencia de las de dependencia, no se actualizan continuamente (paráfrasis de «Unlike tag propagation for object dependencies, tags applied to target objects when there is data movement are not continuously updated…»). Ante conflicto de valores, el predeterminado es reemplazar por la cadena `CONFLICT`. https://docs.snowflake.com/en/user-guide/object-tagging/propagation
- Snowflake permite combinar clasificación, etiqueta y máscara: lo clasificado como sensible queda enmascarado solo. https://docs.snowflake.com/en/user-guide/classify-intro . Lectura: entonces el error del detector es directamente un error de control de acceso.
- Databricks Unity Catalog: las tablas heredan etiquetas del catálogo y el esquema, pero «column tags do not inherit from the parent table and must be applied directly.» https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/core-concepts
- Lectura: la propagación se corta donde se corta el linaje (exportación, script fuera de la plataforma, carga manual, otro motor).

## 1.4 Limitación de finalidad

Norma:
- Ley 25.326, art. 4 inc. 3: «Los datos objeto de tratamiento no pueden ser utilizados para finalidades distintas o incompatibles con aquellas que motivaron su obtención.»
- RGPD art. 5.1.b: «collected for specified, explicit and legitimate purposes and not further processed in a manner that is incompatible with those purposes». No pide la misma finalidad, pide compatibilidad.
- La Opinion 03/2013 da factores para evaluarla; el primero: «the relationship between the purposes for which the data have been collected and the purposes of further processing» (los otros, paráfrasis: contexto y expectativas razonables, naturaleza del dato e impacto, salvaguardas).

Aplicación técnica, de menos a más:
1. **Declarar** la finalidad por conjunto de datos (lectura).
2. **Separar físicamente o por vistas** según finalidad, con un rol por finalidad.
3. **Acceso por propósito**: el dato lleva las finalidades permitidas y prohibidas, la consulta declara una, y el motor reescribe. Byun y Li: «it allows multiple purposes to be associated with each data element and also supports explicit prohibitions»; la finalidad de acceso se determina a partir de roles condicionales, o sea, de quién es y en qué contexto, no de lo que dice querer. https://www.cs.purdue.edu/homes/ninghui/papers/pbac_vldbj.pdf . Trabajo académico; no encontré un motor comercial que lo implemente tal cual.
4. **Control de flujo**: Meta explica por qué el control de acceso no alcanza. Los controles puntuales son frágiles; las ACL exigen «physical separation of data into distinct assets to ensure each maintains a single purpose»; con requisitos que cruzaban decenas de sistemas «these point checking controls did not scale». Su respuesta, Policy Zones: etiquetas evaluadas en ejecución que viajan entre sistemas y bloquean el flujo prohibido; el linaje sirve para descubrir dónde poner las zonas. Costo declarado: «It took us years to overcome these challenges.» https://engineering.fb.com/2024/08/27/security/privacy-aware-infrastructure-purpose-limitation-meta/
5. **Análisis del código**: en Bing, un lenguaje de políticas (Legalease) y un inventario con linaje (Grok) revisaban a diario «millions of lines of ever-changing source code written by several thousand developers». El mismo texto dice que lo usual en la industria eran revisiones manuales. https://www.cs.columbia.edu/~wing/publications/Sen-Wing14.pdf

Qué se paga: 3 a 5 exigen etiquetas completas y que todo pase por motores que las entiendan. Cómo se decide (lectura): para una empresa chica, 1 y 2; el resto se justifica con muchos equipos reutilizando los mismos datos. Cómo falla: la finalidad declarada por quien consulta es un campo que se completa con cualquier cosa (igual que los motivos de «romper el vidrio», ver 3.5); un modelo entrenado, un índice o una exportación ya no llevan la etiqueta.

## Recurso canónico

- Finalidad: Opinion 03/2013, parte III.2 y anexo 4 (ejemplos); fijarse en la prueba de compatibilidad.
- Aplicación técnica: artículo de Meta (por qué ACL y controles puntuales no alcanzan) y Sen et al., introducción y sección de Grok.
- Detectores: la tabla 2 de arXiv 2506.22305 junto con la tabla 7 de GitTables: medir en los datos propios.

---

# 2. Control de acceso a datos

## Fuentes

| Fuente | Tipo | Marca | A | P | E | U |
|---|---|---|---|---|---|---|
| NIST SP 800-162, Guide to ABAC, https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-162.pdf | guía | F | 3 | 3 | 2 | 3 |
| NIST SP 800-53 r5, AC-6(7), https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf | norma | L | 3 | 1 | 1 | 1 |
| PostgreSQL, rules and privileges, https://www.postgresql.org/docs/current/rules-privileges.html y row security, https://www.postgresql.org/docs/current/ddl-rowsecurity.html | documentación | F | 3 | 3 | 3 | 3 |
| PostgreSQL, avisos CVE-2019-10130, 2023-2455, 2024-10976, 2025-8713, https://www.postgresql.org/support/security/ | primaria | L | 3 | 2 | 2 | 3 |
| SQL Server, RLS, https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security | documentación | F | 3 | 3 | 3 | 3 |
| SQL Server, Dynamic Data Masking, https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking | documentación | F | 3 | 2 | 3 | 3 |
| BigQuery, best practices RLS, https://cloud.google.com/bigquery/docs/best-practices-row-level-security | documentación | L | 3 | 3 | 3 | 3 |
| Snowflake, secure views, https://docs.snowflake.com/en/user-guide/views-secure | documentación | F | 3 | 2 | 3 | 2 |
| Databricks, row filters and column masks, https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/ | documentación | L | 3 | 3 | 3 | 3 |
| Databricks, cross-engine ABAC, https://docs.databricks.com/aws/en/external-access/cross-engine-abac ; credential vending, https://docs.databricks.com/aws/en/external-access/credential-vending | documentación | F | 3 | 2 | 2 | 3 |
| Apache Iceberg, REST spec (`ReadRestrictions`), https://raw.githubusercontent.com/apache/iceberg/main/open-api/rest-catalog-open-api.yaml y commit «Spec: Add finer grained read restrictions» (#13879, 2026-09-03) | especificación | L | 3 | 3 | 2 | 3 |
| AWS Lake Formation, roles en integración de terceros, https://docs.aws.amazon.com/lake-formation/latest/dg/roles-and-responsibilities-for-third-party-integration.html | documentación | L | 3 | 2 | 1 | 3 |
| AWS IAM, revocar credenciales de rol, https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html | documentación | F | 3 | 2 | 1 | 2 |
| Bauer et al., Real Life Challenges in Access-Control Management (CHI 2009), https://reitermk.github.io/papers/2009/CHI.pdf | primaria | F | 3 | 2 | 3 | 3 |
| Baumer et al., nudges en revisiones de acceso (SOUPS 2024), https://www.usenix.org/system/files/soups2024-baumer.pdf | primaria | F | 3 | 2 | 2 | 3 |

## 2.1 Modelos: RBAC, ABAC, etiquetas

- ABAC, definición de NIST: «An access control method where subject requests to perform operations on objects are granted or denied based on assigned attributes of the subject, assigned attributes of the object, environment conditions, and a set of policies that are specified in terms of those attributes and conditions.»
- Límite de RBAC: meter condiciones en roles lleva a crear muchos roles chicos, «what is often termed “role explosion”».
- **NIST advierte contra ABAC**: «the cost of development, deployment, and maintenance of ABAC may exceed its benefits in the long term» y «ABAC is not the right solution for every access control problem».
- **Lo que se pierde**: saber quién puede ver algo. «An ABAC system may not lend itself well to conducting these audits efficiently»: determinar quién accede a un objeto puede requerir simular el pedido para cada sujeto. Es el problema de la revisión de permisos.
- Políticas por etiqueta: ABAC donde el atributo del objeto es una etiqueta. Databricks las ata a catálogo o esquema y se aplican solas a lo etiquetado; las definen administradores de más arriba, así el dueño de la tabla no las puede quitar. https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/ . Lectura: quien puede poner o sacar la etiqueta controla el acceso; ese permiso es tan sensible como el `GRANT`.

Cómo se decide (lectura): RBAC con pocos roles hasta que las condiciones se multipliquen; filtros por fila cuando las filas tienen dueños distintos; tablas o esquemas separados cuando la separación es fuerte (otro cliente, datos sensibles).

## 2.2 Filtros y máscaras: qué hacen y por dónde se escapa

Mecanismo: el motor agrega el filtro a toda consulta y reemplaza el valor de la columna en la salida. El filtro y la consulta del usuario se optimizan juntos, y ahí está el problema.

**a) Máscara: el valor real sigue disponible para filtrar.** SQL Server: «unprivileged users with ad hoc query permissions can apply techniques to gain access to the actual data». Ejemplo de la documentación: con `Salary` enmascarado, `WHERE Salary > 99999 and Salary < 100001` devuelve quién gana eso. «dynamic data masking shouldn't be used alone to fully secure sensitive data from users running ad hoc queries». Sirve contra la exposición accidental. https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking

**b) Errores.** SQL Server, con RLS activa: `SELECT 1/(SALARY-100000) FROM PAYROLL WHERE NAME='John Doe';` revela el sueldo si da división por cero. https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security . Snowflake muestra lo mismo con vistas comunes: el optimizador puede evaluar el predicado del usuario antes que el filtro. https://docs.snowflake.com/en/user-guide/views-secure

**c) Orden de evaluación y vistas.** PostgreSQL: las vistas «cannot be used to reliably conceal the data in unseen rows unless the security_barrier flag has been set»; una función barata del usuario puede ejecutarse antes que el filtro. «most casting functions include their input values in the error messages they produce». Con `security_barrier` es seguro pero «may perform far worse»: «the fastest possible plan must be rejected if it may compromise security. For this reason, this option is not enabled by default.» Solo las funciones `LEAKPROOF` pueden adelantarse; por eso un índice puede dejar de usarse. https://www.postgresql.org/docs/current/rules-privileges.html

**d) Planes, tiempos, estadísticas, facturación.** PostgreSQL: aun con `security_barrier`, se puede mirar `EXPLAIN` o medir tiempos; «If these types of "covert channel" attacks are of concern, it is probably unwise to grant any access to the data at all.» BigQuery oculta bytes procesados, bytes facturados y etapas del plan en tablas con RLS, y aun así admite inferir por duración, por errores de límite de bytes y por la factura; recomienda tablas separadas si importa, no usar RLS entre organizaciones y no dar escritura a quien solo ve filas filtradas. https://cloud.google.com/bigquery/docs/best-practices-row-level-security . Snowflake tampoco expone bytes ni micropartitions en vistas seguras, y advierte que una clave secuencial expuesta deja deducir cantidades.

**e) Fallas reales del motor (no teóricas), PostgreSQL:**
- CVE-2019-10130: «a user able to execute SQL queries with permissions to read a given column could craft a leaky operator that could read whatever data had been sampled from that column», incluidas filas prohibidas.
- CVE-2025-8713: las estadísticas del optimizador (histogramas, valores más comunes) volvían a filtrar en particiones, herencia y vistas; corregido en 17.6, 16.10, 15.14, 14.19 y 13.22.
- CVE-2023-2455 y CVE-2024-10976: un plan reutilizado aplicaba la política del rol con que se planificó, no la del que ejecutaba.

**f) Canales laterales del propio producto.** Integridad referencial y claves únicas «always bypass row security» (PostgreSQL): un error de duplicado revela que la fila existe. `TRUNCATE` no está sujeto a RLS. SQL Server: Change Data Capture «can leak entire rows that should be filtered» a `db_owner` y al rol habilitado; Change Tracking filtra claves primarias. Las políticas con subconsultas pueden tener carreras entre transacciones (ejemplo completo en la página de row security de PostgreSQL).

**g) Falla abierta por configuración.** Databricks: con ANSI desactivado, un parámetro mal tipado en la función de filtro convierte a `NULL` en silencio y puede devolver **todas** las filas. BigQuery: borrar la última política de filas de una tabla puede «inadvertently grant unfiltered access to a wider-than-intended audience».

**h) Respaldos.** PostgreSQL: es «disastrous» que la RLS omita filas de un respaldo en silencio; `row_security = off` hace que dé error en vez de filtrar.

**i) Copias derivadas.** Databricks, con filtros a nivel de tabla: no hay time travel, ni clones, ni índice de búsqueda IA sobre la tabla; en configuraciones ABAC, los usuarios excluidos de la política sí pueden clonar los datos. Snowflake no deja crear una vista materializada sobre una tabla con política de filas (https://docs.snowflake.com/en/user-guide/security-row-intro). Lectura: toda copia hecha por quien ve todo (export, extracto de BI, índice, conjunto de entrenamiento, planilla) sale sin filtro ni máscara.

Cómo se diagnostica (lectura): probar como el usuario restringido (no como administrador) los ataques a, b y la comparación de conteos; buscar en el registro consultas con muchos rangos sobre columnas enmascaradas o errores repetidos; vigilar cambios de políticas (SQL Server y BigQuery lo recomiendan).

**La conclusión que comparten los manuales**: filtros y máscaras protegen bien cuando las consultas las escribe una aplicación o un tablero; con SQL libre son una barrera parcial.

## 2.3 Varios motores sobre los mismos archivos

Lectura del mecanismo: el filtro por fila no está en el archivo Parquet; lo aplica quien lee. Quien recibe permiso sobre los archivos recibe todas las filas y columnas.

Las tres salidas que hay hoy:
1. **Negar la credencial.** Unity Catalog no entrega credenciales para «Tables with row filters or column masks», ni para vistas o vistas materializadas; el acceso por ruta a tablas con políticas no está soportado.
2. **Filtrar del lado del servidor.** Databricks «uses a specialized serverless compute layer to filter and return sanitized data to the external engine»; se cobra aparte. La escritura externa exige que el principal esté **exceptuado** de las políticas. https://docs.databricks.com/aws/en/external-access/cross-engine-abac
3. **Confiar en el motor.** Lake Formation: el tercero «Enforces permissions based on supported capabilities and returns only filtered data to users» y «Fails the query when unable to properly enforce required permissions»; el cliente registra y audita a ese tercero. Iceberg REST agregó `read-restrictions` a `loadTable` (commit del 2026-09-03): filtro de filas y acciones de máscara (`show-last-4`, `replace-with-null`, `sha-256-global`, etc.). El lector que no pueda aplicarlas «must fail the query and must not silently return raw, partial, or empty results». El mensaje del commit lo dice: «The restrictions are enforced by the client, which requires a trust relationship between the engine and the catalog; how that trust is established is out of scope for this change.»

Con qué se confunde: que la especificación lo defina no implica que el catálogo lo envíe ni que el motor lo aplique; un lector que no conoce el campo puede ignorarlo (lectura: la obligación de fallar rige para «a reader that supports read restrictions»).

Además, cada motor tiene su propio sistema de permisos. Trino, por ejemplo, evalúa sus propios controles (archivos, Ranger, OPA), que hay que mantener iguales a los del warehouse (lectura). https://trino.io/docs/current/security/built-in-system-access-control.html

## 2.4 Credenciales temporales

- Unity Catalog entrega credenciales «short-lived, scoped», con los privilegios del principal configurado. Lectura: si todos los usuarios de un motor externo entran con la misma identidad de servicio, el catálogo y el registro ven uno solo.
- Acotan el tiempo, pero no se anulan solas al quitar un permiso. En AWS se puede denegar todo lo emitido antes de un momento: AWS agrega al rol una política que niega todas las acciones a quien lo asumió antes; afecta a **todas** las sesiones del rol, y no vale para roles vinculados a servicios. https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html
- Lectura: el permiso es por prefijo de almacenamiento, no por fila; y lo ya descargado no se revoca.

## 2.5 Los permisos se acumulan

- Bauer et al. (entrevistas a 13 personas en 5 organizaciones): los accesos cambian con altas, bajas y cambios de puesto; la introducción cita a Société Générale 2008, donde un empleado pasó de control a operaciones conservando accesos. Hallazgos: la política la gestionan varias personas y algunas políticas deseadas no se pueden expresar, lo que lleva a «cumbersome workarounds». https://reitermk.github.io/papers/2009/CHI.pdf
- Control formal (NIST 800-53, AC-6(7)): revisar con la frecuencia que defina la organización y «Reassign or remove privileges, if necessary».
- **La revisión suele ser un sello de goma.** Baumer et al. (SOUPS 2024): los expertos entrevistados (n = 10) esperan 22,8 % de autorizaciones excesivas; citando un caso real de un trabajo previo, los revisores «only revoke 1.2% of the reviewed authorizations instead of the expected one-fifth». Su experimento (n = 102, con opciones preseleccionadas) sube las revocaciones y baja el tiempo, pero «improving the overall quality requires more advanced means». El 1,2 % es de un solo caso, citado.
- Lectura: revisar por excepción (lo no usado en N días, según el registro de accesos), vencimiento por defecto para permisos temporales, y la baja de personas conectada al directorio. Las cuentas de servicio y los tokens no tienen quien se vaya: necesitan dueño.

## Recurso canónico

- Modelos: NIST SP 800-162, secciones 2 (definición) y 3.1.2 (costos y revisión).
- Fugas: PostgreSQL «Rules and Privileges», sección sobre `security_barrier` (vale para cualquier motor); después las «Security note» de SQL Server RLS y DDM, y BigQuery.
- Varios motores: esquema `ReadRestrictions` de Iceberg REST y la tabla de responsabilidades de Lake Formation.

---

# 3. Auditoría de acceso

## Fuentes

| Fuente | Tipo | Marca | A | P | E | U |
|---|---|---|---|---|---|---|
| NIST SP 800-92 (2006), https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf | guía (vieja, vigente como final) | F | 3 | 3 | 2 | 2 |
| NIST SP 800-92r1, borrador inicial (oct. 2023), https://csrc.nist.gov/pubs/sp/800/92/r1/ipd | borrador | M | 3 | 2 | 1 | 1 |
| NIST SP 800-53 r5, AU-3, AU-8, AU-9, AU-11 | norma | L | 3 | 2 | 1 | 2 |
| pgAudit, README, https://github.com/pgaudit/pgaudit | documentación | L (Caveats) | 3 | 2 | 2 | 3 |
| PostgreSQL, logging, https://www.postgresql.org/docs/current/runtime-config-logging.html | documentación | F | 3 | 2 | 2 | 2 |
| AWS CloudTrail: data events, https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html ; integridad, https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html | documentación | F | 3 | 2 | 2 | 2 |
| S3 server access logs, https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html ; Object Lock, https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html | documentación | F | 3 | 1 | 1 | 2 |
| Google Cloud, Data Access audit logs, https://cloud.google.com/logging/docs/audit/configure-data-access | documentación | F | 3 | 2 | 1 | 2 |
| Snowflake, ACCESS_HISTORY, https://docs.snowflake.com/en/sql-reference/account-usage/access_history | documentación | F | 3 | 3 | 2 | 3 |
| Fabbri y LeFevre, Explanation-Based Auditing (PVLDB 5, 2011), http://vldb.org/pvldb/vol5/p001_danielfabbri_vldb2012.pdf | primaria | F | 3 | 3 | 3 | 3 |
| Røstad y Edsberg (ACSAC 2006), DOI 10.1109/ACSAC.2006.8 | primaria | **S** (no se pudo abrir) | 3 | 2 | 3 | 3 |
| AAIP, Resolución 47/2018, https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-47-2018-312662/texto | norma recomendatoria | F | 3 | 1 | 1 | 2 |
| Mandiant, UNC5537, https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion | respuesta a incidentes (parte interesada) | F | 3 | 3 | 3 | 3 |
| FTC, Uber (2017), https://www.ftc.gov/news-events/news/press-releases/2017/08/uber-settles-ftc-allegations-it-made-deceptive-privacy-data-security-claims | oficial | F | 3 | 2 | 3 | 3 |
| NY AG, Uber (2016), https://ag.ny.gov/press-release/2016/ag-schneiderman-announces-settlement-uber-enhance-rider-privacy | oficial | F | 3 | 2 | 3 | 3 |
| OCC, consent order Capital One (2020), https://www.occ.gov/static/enforcement-actions/ea2020-036.pdf ; DOJ, https://www.justice.gov/usao-wdwa/united-states-v-paige-thompson | oficial | F | 3 | 2 | 2 | 2 |
| HHS OCR, Montefiore (2024), https://www.hhs.gov/about/news/2024/02/06/hhs-office-civil-rights-settles-malicious-insider-cybersecurity-investigation.html | oficial | **S** (403) | 3 | 2 | 2 | 2 |
| Autoriteit Persoonsgegevens, HagaZiekenhuis (2019) | oficial | **S** (cobertura: https://www.dutchnews.nl/2019/07/hospital-fined-e460000-for-privacy-breaches-after-barbie-case/) | 2 | 1 | 2 | 2 |

## 3.1 Qué tiene que tener un registro para servir como prueba

- Contenido (NIST 800-53 AU-3, literal): «What type of event occurred; When the event occurred; Where the event occurred; Source of the event; Outcome of the event; and Identity of any individuals, subjects, or objects/entities associated with the event.» Para datos (lectura): persona final (no solo la cuenta de servicio), tablas y columnas, filtro o identificadores alcanzados, cantidad de filas, finalidad o ticket, éxito o rechazo, y la versión de la política.
- **Relojes** (AU-8): marcas en UTC o con desfase explícito y granularidad definida. NIST 800-92 pide NTP y da el ejemplo de registros que dicen que A pasó 45 segundos antes que B cuando en realidad fue dos minutos después.
- **Integridad**: proteger de modificación y borrado y alertar (AU-9); mejoras: medios de escritura única, **almacenar en un sistema distinto del auditado**, hashes firmados, acceso solo para un subconjunto de privilegiados. 800-92: un resumen criptográfico detecta cambios solo si el resumen se guarda protegido (si no, se recalcula). Recomienda SHA-256 (menciona MD5 y SHA-1 como comunes en 2006).
  - CloudTrail: validación de integridad con SHA-256 y archivos *digest* firmados cada hora, «deleted or changed, or assert positively that no log files were delivered». Hay que activarla y verificarla.
  - S3 Object Lock en modo *compliance*: nadie, ni la cuenta raíz, puede sobrescribir o borrar la versión durante la retención.
- **Retención** (AU-11): según la política de registros, «to provide support for after-the-fact investigations»; no fija plazo, y hay que asegurar que se puedan leer años después.
- **Completitud**: es lo que casi nunca se cumple (3.2).
- Argentina: la Res. AAIP 47/2018 es de medidas **recomendadas**; incluye control de acceso (autenticación, «segregación de roles y funciones») y menciona «registro, trazabilidad y verificación» dentro de gestión de vulnerabilidades. La página leída no detalla campos ni plazos. La ley (art. 9) pide medidas «que permitan detectar desviaciones, intencionales o no, de información».

## 3.2 Lo que los motores no registran

- PostgreSQL: `log_statement` por defecto es `none`. Para auditar, `log_statement = all` «does not provide the level of detail generally required» (pgAudit). pgAudit es **best-effort**: «There is no guarantee that a committed transaction will have a corresponding audit log entry»; si se llena el disco del log o se cae el servidor se pierden entradas. «It is not possible to reliably audit superusers with pgAudit.» Puede registrar la cantidad de filas (`log_rows`), no las filas. https://github.com/pgaudit/pgaudit
- AWS: «By default, trails and event data stores do not log data events»: leer un objeto de S3 no queda en CloudTrail salvo que se active, y se paga. Los server access logs de S3 son «best-effort»; «The completeness and timeliness of server logging is not guaranteed.»
- Google Cloud: los Data Access audit logs están «disabled by default for all services except some BigQuery services».
- Snowflake `ACCESS_HISTORY` (Enterprise o superior): demora de hasta 180 minutos; 365 días; «Failed queries … will _not_ be logged»; no registra `RESULT_SCAN` sobre resultados previos, ni el movimiento por replicación, ni las vistas intermedias; no todo lo que está en `QUERY_HISTORY` aparece; los registros grandes **se truncan** (primero las columnas), con `-1` o `TRUNCATED`. Lectura: las consultas fallidas son justo las de la inferencia por errores (2.2 b); hay que cruzar con `QUERY_HISTORY`.
- Con credenciales temporales y lectura directa de archivos (lectura): el catálogo registra que entregó la credencial; qué se leyó solo está en el registro del almacenamiento, que hay que activar. Lo que pasa después (cachés, extractos, planillas) no lo registra nadie.
- Lectura: el texto de la consulta no dice qué filas devolvió. Reconstruirlo exige el estado del dato en ese momento.

## 3.3 El registro contiene datos personales

- PostgreSQL registra los valores de los parámetros (`log_parameter_max_length`, por defecto -1: enteros), y «Logged statements might reveal sensitive data and even contain plaintext passwords.» Los archivos se crean 0600.
- 800-53 AU-3: el registro puede revelar información personal, «especially if the trail records inputs or is based on patterns or time of usage»; AU-3(3) pide limitar los datos personales a lo que la evaluación de riesgo identifique. 800-92 pide proteger la confidencialidad y consultar a los responsables de privacidad.
- Tensión (lectura): para probar quién vio a una persona hace falta su identificador en el registro; para borrar a esa persona, hay un registro inmutable que la nombra. Salidas: identificadores internos en vez de datos, parámetros omitidos o cifrados, plazo propio para el registro, y el acceso al registro también registrado. Enlazar con `retencion-y-borrado`.

## 3.4 Registrar no es revisar

- FTC sobre Uber: tras las denuncias de 2014 la empresa anunció monitoreo estrecho; armó en diciembre de 2014 un sistema automático, «but the company stopped using it less than a year after it was put in place», y por más de nueve meses «rarely monitored internal access». https://www.ftc.gov/news-events/news/press-releases/2017/08/uber-settles-ftc-allegations-it-made-deceptive-privacy-data-security-claims
- Hospitales que prefieren registrar a prohibir: Fabbri y LeFevre dicen que, por lo difícil de definir políticas de antemano, «hospitals often err on the side of maintaining an access log in hopes of detecting misuse after the fact», con pocas herramientas para revisarlo. Su método cruza cada acceso con otros datos (un turno explica que la médica abra la historia) y explica «over 94% of accesses» en el registro de un hospital; queda para revisar el resto. http://vldb.org/pvldb/vol5/p001_danielfabbri_vldb2012.pdf . Lectura: es la receta práctica para un BI o un CRM: cruzar accesos con tickets o asignaciones y mirar lo no explicado.
- HagaZiekenhuis [S]: decenas de empleados (una fuente dice 197) miraron la historia de una persona conocida; la autoridad neerlandesa multó con 460.000 € en 2019 por autenticación y control de registros insuficientes; según el resumen del buscador, se revisaban al azar unas pocas historias por año. No verificado en el texto oficial ni el resultado de la apelación.
- Montefiore [S]: un empleado accedió durante casi seis meses a datos de 12.517 pacientes y los vendió; la empresa se enteró por la policía; acuerdo de 4.750.000 USD (2024). La lista oficial de incumplimientos no se pudo leer.

## 3.5 «Romper el vidrio» [S]

Røstad y Edsberg estudiaron los registros de un sistema de historias clínicas con acceso por excepción: según el resumen del buscador, las excepciones se usaban demasiado para ser excepciones y el tamaño del registro y los motivos predefinidos o poco informativos hacían inviable auditarlo. No se obtuvo el texto: no usar porcentajes.

## 3.6 Casos públicos, para una tabla en la nota

| Caso | Qué pasó (fuente) | Qué enseña (lectura) |
|---|---|---|
| Uber «God View» (NY AG, 2016) | Ejecutivos con acceso a la ubicación de pasajeros; un gerente dijo a una periodista «I was tracking you». El acuerdo exige limitar la geolocalización a empleados con «a legitimate business purpose», con controles técnicos y aprobación formal, y MFA. **La multa de 20.000 USD fue por avisar tarde otra brecha** (credencial de almacenamiento publicada en GitHub), no por God View. | acceso interno sin finalidad ni control |
| Uber (FTC, 2017) | Una sola clave con «full administrative access to all the data», sin MFA; respaldos con geolocalización en texto plano; monitoreo abandonado. | copias y clave compartida |
| Capital One (DOJ; OCC 2020) | DOJ: intrusión «through a misconfigured web application firewall». OCC (multa de 80 millones de USD, https://www.occ.gov/news-issuances/news-releases/2020/nr-occ-2020-101.html): no hubo evaluación de riesgo eficaz al migrar a la nube; controles de prevención de fuga y manejo de alertas deficientes; la auditoría interna no detectó debilidades y el directorio no actuó sobre algunas que sí se plantearon. | el permiso de una pieza de infraestructura es acceso a datos |
| Snowflake, clientes (Mandiant, 2024) | Sin brecha de Snowflake: credenciales de clientes robadas por *infostealers*, algunas de 2020 y sin rotar; cuentas sin MFA y sin lista de redes permitidas; «at least 79.7% of the accounts» ya estaban expuestas; unas 165 organizaciones notificadas; a veces desde equipos de contratistas usados para lo personal. | el control fino no sirve si la cuenta legítima la usa otro; alertar exportaciones masivas |

## Recurso canónico

- NIST 800-92, secciones 2.3 (problemas y protección) y 3 (arquitectura), con 800-53 familia AU como lista de control.
- La sección *Caveats* de pgAudit y las *usage notes* de `ACCESS_HISTORY`: enseñan a preguntar «qué no queda».
- Fabbri y LeFevre, introducción, para revisar registros.

---

# 4. Posición contraria

- **ABAC puede costar más de lo que protege** y empeora saber quién accede (NIST 800-162, 2.1 arriba). Meta: años de trabajo para control de flujo.
- **Los controles que frenan se rodean.** Herley (NSPW 2009) sostiene que rechazar consejos de seguridad es racional cuando el costo en esfuerzo supera el daño evitado: «most security advice simply offers a poor cost-benefit tradeoff to users and is rejected». Trata consejos a usuarios finales (contraseñas, certificados), no control de acceso a datos: citar como analogía. https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/SoLongAndNoThanks.pdf [F]. Bauer et al.: políticas inexpresables terminan en rodeos.
- **Seguridad de barrera contra rendimiento**: PostgreSQL deja `security_barrier` apagado por defecto por eso. Databricks: ante la duda «it always makes the secure choice, which can affect query performance».
- **Máscaras y filtros con SQL libre dan sensación de protección** (2.2). Para lo sensible: no copiar la columna, o separar tablas (lo dice BigQuery).
- **Programas de gobierno que fallan: la evidencia es floja.** Gartner predijo (28-02-2024) que «80% of data and analytics governance initiatives will fail by 2027» por falta de una crisis real o fabricada [S, gartner.com devolvió 403]. Es un **pronóstico**, sin método publicado, de quien vende asesoramiento: no usar como dato. No encontré un estudio con datos sobre fracaso de programas de gobierno o de clasificación. https://www.gartner.com/en/newsroom/press-releases/2024-02-28-gartner-predicts-80-percent-of-data-and-analytics-governance-initiatives-will-fail-by-2027-due-to-a-lack-of-a-real-or-manufactured-crisis-
- Criterio propuesto (lectura): primero MFA, credenciales que vencen, identidad por persona, no copiar lo que no hace falta y registrar lecturas de las pocas tablas sensibles; después filtros y máscaras; ABAC, finalidad automática y clasificación masiva solo con escala. El caso Snowflake apoya el orden.

---

# Volátil (para la ficha), fecha 2026-12-26

| Tema | Valor |
|---|---|
| PostgreSQL `log_statement` | `none` por defecto; parámetros completos en el log (`log_parameter_max_length = -1`) |
| PostgreSQL, fuga por estadísticas CVE-2025-8713 | corregida en 17.6, 16.10, 15.14, 14.19, 13.22 |
| PostgreSQL vistas | `security_barrier` apagado por defecto |
| pgAudit | extensión; best-effort |
| CloudTrail | data events desactivados por defecto, con costo |
| S3 server access logs | entrega sin garantía de completitud |
| Google Cloud Data Access logs | desactivados salvo algunos de BigQuery |
| Snowflake ACCESS_HISTORY / clasificación | Enterprise o superior; 365 días; hasta 180 min de demora |
| Databricks filtros y máscaras | ≥ 12.2 LTS; sin time travel ni clones con políticas de tabla (time travel con ABAC en Beta); ABAC por metastore, atributos de identidad y políticas DENY en Beta |
| Databricks cross-engine ABAC | página del 2026-11-20; Spark + Delta 4.1 o Iceberg 1.11 o superior; tabla administrada con catalog commits; cómputo serverless pago |
| Iceberg | última versión publicada 1.12.0; `read-restrictions` está en la especificación de la rama principal (commit del 2026-09-03). **No verifiqué** qué versión, catálogo o motor lo implementa |
| Trino | documentación 484 |
| NIST 800-92 | final de 2006; la revisión 1 sigue en borrador de octubre 2023 |
| NIST 800-162 | 2014, con actualización del 2019-08-02 |

Herramientas para la ficha: motores con políticas propias (PostgreSQL, SQL Server, BigQuery, Snowflake, Databricks/Unity, Lake Formation), motores de política externos (Apache Ranger y OPA, vistos solo como plugins de Trino), detectores (Presidio, clasificación nativa de Snowflake y Databricks), auditoría (pgAudit, logs de nube). No investigué catálogos abiertos (Polaris, Gravitino, OpenMetadata) ni productos comerciales de acceso: hueco.

# Huecos

1. Sin evaluación independiente, revisada por pares y con datos empresariales reales, de detectores comerciales de datos personales (Macie, Purview, Google Sensitive Data Protection, clasificación de Snowflake/Databricks). Nada en español ni con identificadores argentinos (DNI, CUIT).
2. Røstad y Edsberg, comunicado de HHS y decisión de la autoridad neerlandesa: no abiertos. Buscar los textos oficiales antes de poner cifras.
3. Sin fuente oficial leída sobre casos argentinos de acceso indebido interno.
4. No se leyó BigQuery column-level security/data masking en lo relativo a fugas, ni OpenLineage sobre etiquetas, ni Polaris/Unity OSS sobre credenciales, ni la duración por defecto de las credenciales entregadas.
5. No verifiqué en una instalación ninguno de los ataques: los ejemplos son de la documentación.
6. Retención de registros de acceso: ningún plazo legal verificado para Argentina.
7. Sin evidencia sobre fracaso de programas de gobierno o de clasificación más allá de pronósticos.
8. CNIL, AEPD y Garante (registro de accesos bancarios) no se consultaron.

# Corrección posterior (2026-12-26)

- La lista de fallas de PostgreSQL estaba incompleta. Faltaban las del 12-nov-2026 (CVE-2026-116327, 120154, 16237 y 116311, corregidas en 18.7, 17.12, 16.16, 15.20 y 14.25) y la del 13-ago-2026 (CVE-2026-14666, corregida en 18.6, 17.11, 16.15, 15.19 y 14.24). Leídas en https://www.postgresql.org/support/security/. Las tres primeras se reprodujeron en 18.4 (`simulaciones-gobierno-acceso.md`).
- El hueco 5 quedó cerrado en parte: los ataques de PostgreSQL se corrieron; los de otros motores, no.
