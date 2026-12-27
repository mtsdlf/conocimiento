---
resumen: >-
  Versiones, límites y valores por defecto de las herramientas con que se clasifica, limita, audita, borra y
  anonimiza un dato, leídos en sus fuentes el 2026-12-26.
estado: vigente
estabilidad: volatil
fuentes:
  - "PostgreSQL, versiones con soporte y avisos de seguridad: https://www.postgresql.org/support/versioning/ y https://www.postgresql.org/support/security/"
  - "PostgreSQL, avisos CVE-2026-116327, CVE-2026-120154, CVE-2026-16237, CVE-2026-14666, CVE-2026-116311 y CVE-2025-8713: https://www.postgresql.org/support/security/CVE-2026-116327/ y las páginas hermanas"
  - "PostgreSQL, Error Reporting and Logging, pasajes: https://www.postgresql.org/docs/current/runtime-config-logging.html"
  - "pgAudit, README y releases: https://github.com/pgaudit/pgaudit"
  - "Presidio, README y releases: https://github.com/data-privacy-stack/presidio"
  - "Apache Ranger, sitio y releases: https://ranger.apache.org/ y https://github.com/apache/ranger/releases"
  - "Open Policy Agent, README y releases: https://github.com/open-policy-agent/opa"
  - "Trino, control de acceso con OPA y con Ranger, pasajes: https://trino.io/docs/current/security/opa-access-control.html y https://trino.io/docs/current/security/ranger-access-control.html"
  - "OpenMetadata, README, releases y guía de clasificación, pasajes: https://github.com/open-metadata/OpenMetadata y https://docs.open-metadata.org/latest/how-to-guides/data-governance/classification"
  - "OpenDP y ARX, README y releases: https://github.com/opendp/opendp y https://github.com/arx-deidentifier/arx"
  - "SQL Server, Dynamic Data Masking, pasajes: https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking"
  - "Snowflake, Column-level Security, clasificación y ACCESS_HISTORY, pasajes: https://docs.snowflake.com/en/user-guide/security-column-intro, https://docs.snowflake.com/en/user-guide/classify-intro y https://docs.snowflake.com/en/sql-reference/account-usage/access_history"
  - "Databricks, filtros y máscaras, y cross-engine ABAC, pasajes: https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/ y https://docs.databricks.com/aws/en/external-access/cross-engine-abac"
  - "BigQuery, seguridad por fila y time travel, pasajes: https://cloud.google.com/bigquery/docs/best-practices-row-level-security y https://docs.cloud.google.com/bigquery/docs/time-travel"
  - "Google Cloud, Data Access audit logs, pasajes: https://cloud.google.com/logging/docs/audit/configure-data-access"
  - "Snowflake, propagación de etiquetas, y Databricks, conceptos de ABAC, pasajes: https://docs.snowflake.com/en/user-guide/object-tagging/propagation y https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/core-concepts"
  - "Azure Key Vault, soft-delete, pasajes: https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview"
  - "AWS, CloudTrail, S3, KMS y Backup Vault Lock, pasajes (cada URL en su fila)"
  - "Datos/.investigacion/acceso-y-auditoria.md y Datos/.investigacion/borrado-y-anonimizacion.md (secciones volátiles)"
aliases: [herramientas de gobierno, data governance tools, Presidio, Apache Ranger, OPA, Open Policy Agent, OpenMetadata, pgAudit, OpenDP, ARX]
creado: 2026-12-26
revisado: 2026-12-27
---

# Herramientas de gobierno de datos

Versiones, límites y valores por defecto de las herramientas con que se clasifica, limita, audita, borra y
anonimiza un dato, leídos en sus fuentes el 2026-12-26.

La lista es corta a propósito: entra lo que se comprobó, y no es un ranking. Ninguna de las herramientas abiertas se instaló
para esta ficha, salvo PostgreSQL. Los catálogos de tablas, que también reparten permisos, están en
[formatos de tabla y catálogos](../../../Ingenieria-de-datos/Tablas-abiertas/formatos-de-tabla-y-catalogos.md).

## Herramientas abiertas, con su versión

| Herramienta | Para qué | Última versión | Qué conviene saber |
|---|---|---|---|
| [PostgreSQL](https://www.postgresql.org/support/versioning/) | [permisos](control-de-acceso-a-datos.md) por columna y por fila, vistas con barrera | 19.0 (19-nov-2026); 18.7 en la rama anterior | la 14 dejó de tener soporte el 12-nov-2026; los ejemplos de esta parte se corrieron en 18.4, que tiene [fallas ya corregidas](#parches-que-cambian-quién-ve-qué) |
| [pgAudit](https://github.com/pgaudit/pgaudit/releases) | [registrar](auditoria-de-acceso.md) sentencias de PostgreSQL | 19.0 y 18.1 (17-nov-2026) | una rama por versión mayor de PostgreSQL, de la 14 a la 19; no audita de forma confiable a superusuarios |
| [Presidio](https://github.com/data-privacy-stack/presidio/releases) | [detectar](clasificacion-y-finalidad.md) datos personales en texto, imágenes y tablas | 2.2.366 (27-oct-2026) | el repositorio se mudó: `microsoft/presidio` redirige a `data-privacy-stack/presidio`; licencia MIT |
| [OpenMetadata](https://github.com/open-metadata/OpenMetadata/releases) | [catálogo de datos](../metadatos-y-linaje.md) con linaje y etiquetas; sugiere o pone la de datos personales | 2.1.2 (16-dic-2026) | mantiene también las ramas 2.0, 1.13 y 1.12; licencia Apache 2.0 |
| [Apache Ranger](https://github.com/apache/ranger/releases) | permisos y auditoría centrales para el ecosistema Hadoop | 2.9.0 (5-ago-2026) | en Trino da filtros por fila, máscaras y registro; licencia Apache 2.0 |
| [Open Policy Agent](https://github.com/open-policy-agent/opa/releases) | motor de políticas de uso general, fuera de la base | 1.23.3 (16-dic-2026) | en Trino, filtros y máscaras vienen apagados hasta configurar su dirección |
| [OpenDP](https://github.com/opendp/opendp/releases) | estadísticas con [privacidad diferencial](anonimizacion.md) | 0.17.0 (17-dic-2026) | su README se declara «a work in progress»; licencia MIT |
| [ARX](https://github.com/arx-deidentifier/arx/releases) | [anonimizar](anonimizacion.md) tablas y medir el riesgo de reidentificar | 3.9.3 (25-dic-2026) | la versión anterior es de septiembre de 2025 |

Ranger y OPA deciden, pero el que filtra es el motor que los consulta. Un motor sin esa integración no se entera de la regla
(lectura de la base).

## Filtros y máscaras de los motores administrados

| Motor | Dónde vale la máscara o el filtro | Límites |
|---|---|---|
| [SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking) | la máscara tapa la salida; el `WHERE` compara el valor real | desde la versión 2022, el permiso `UNMASK` se da por base, esquema, tabla o columna |
| [Snowflake](https://docs.snowflake.com/en/user-guide/security-column-intro) | la máscara vale en toda la consulta, incluidos `WHERE` y cruces | edición Enterprise o superior |
| [Databricks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/) | funciones por tabla, o políticas por etiqueta desde el catálogo | Runtime 12.2 LTS o superior; con reglas por tabla no hay consulta de versiones pasadas ni clones; negar por política y atributos de la persona están en Beta |
| [BigQuery](https://cloud.google.com/bigquery/docs/best-practices-row-level-security) | filtro por fila; oculta bytes procesados y etapas del plan | la duración y la factura todavía dejan inferir |

Databricks puede filtrar para motores externos con un cómputo propio, que cobra aparte. Pide Spark con el conector de Delta
4.1 o de Iceberg 1.11 como mínimo ([página](https://docs.databricks.com/aws/en/external-access/cross-engine-abac) del
20-nov-2026).

La especificación REST de Iceberg sumó `read-restrictions` en su rama principal el 3-sep-2026. La última versión publicada es
la 1.12.0.

> [!NOTE]
> Sin fuente todavía: qué catálogos y motores implementan `read-restrictions`.

## Hasta dónde viaja una etiqueta

Es la herencia que necesita la [clasificación](clasificacion-y-finalidad.md):

- **[Snowflake](https://docs.snowflake.com/en/user-guide/object-tagging/propagation)** la propaga a vistas y tablas derivadas. Si dos orígenes traen valores distintos, por defecto queda la palabra `CONFLICT`. La que se copió junto con los datos no se actualiza de manera continua.
- **[Databricks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/core-concepts)** hace que una tabla herede las etiquetas de su esquema, pero «column tags do not inherit from the parent table».

## Qué se registra sin tocar nada

| Fuente del registro | Por defecto | Límite documentado |
|---|---|---|
| [PostgreSQL](https://www.postgresql.org/docs/current/runtime-config-logging.html) | `log_statement` en `none` | si se activa, los parámetros salen enteros (`log_parameter_max_length = -1`) |
| [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) | no registra lecturas de objetos | se activan como *data events* y se cobran |
| [Registro de accesos de S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html) | apagado | «The completeness and timeliness of server logging is not guaranteed» |
| [Google Cloud, acceso a datos](https://cloud.google.com/logging/docs/audit/configure-data-access) | apagado, salvo algunos servicios de BigQuery | hay que activarlo por servicio |
| [Snowflake `ACCESS_HISTORY`](https://docs.snowflake.com/en/sql-reference/account-usage/access_history) | en edición Enterprise o superior | 365 días, hasta 180 minutos de demora; sin consultas fallidas; trunca los registros grandes |

## Lo que queda después de borrar

Estos plazos se suman al propio cuando se promete un [borrado](retencion-y-borrado.md). *Time travel* es poder consultar la
tabla como estaba en una fecha pasada; *fail-safe*, una copia posterior que solo recupera el proveedor:

| Producto | Qué retiene |
|---|---|
| [BigQuery](https://docs.cloud.google.com/bigquery/docs/time-travel) | versiones pasadas por 7 días (configurable, ese es el máximo) y después 7 días más de *fail-safe*, no configurables |
| [Snowflake](https://docs.snowflake.com/en/user-guide/data-failsafe) | 7 días de *fail-safe*, no configurables, después del *Time Travel* |
| [S3 con versionado](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html) | un borrado simple deja una marca; hay que borrar cada versión o usar una regla de ciclo de vida |
| [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html), modo *compliance* | la versión no se borra ni con la cuenta raíz hasta que vence, y el plazo no se acorta |
| [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html), modo *compliance* | pasada la gracia, nadie borra las copias hasta que vencen, tampoco AWS |
| [AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html) | una clave se destruye tras una espera de 7 a 30 días; 30 por defecto |
| [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview) | una clave borrada se puede recuperar entre 7 y 90 días; 90 por defecto. Con protección contra purga, nadie la elimina antes de ese plazo. Los permisos están en [identidad y acceso en Azure](../../../Cloud/Gobernanza-e-identidad/identidad-y-acceso-en-azure.md) |
| [Elasticsearch](https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-forcemerge) | el documento queda marcado hasta que se fusionan los segmentos |

El respaldo que nadie puede borrar protege de un ataque y a la vez fija el plazo real de supresión. Se decide antes de
activarlo.

## Parches que cambian quién ve qué

En PostgreSQL, al 2026-12-26, una vista con barrera o una política de filas pide **18.7, 17.12, 16.16 o 15.20 como mínimo**.
La 14.25 trae los mismos arreglos y es la última de su rama. Una versión mayor nueva incluye los parches anteriores, así que
19.0 también los tiene.

| Falla | Qué permitía | Corregida en | En 18.4 |
|---|---|---|---|
| [CVE-2026-116327](https://www.postgresql.org/support/security/CVE-2026-116327/) | ver valores ocultos por una vista con `security_barrier`, con una función dentro de un `CASE` | 18.7, 17.12, 16.16, 15.20 y 14.25 | reproducida |
| [CVE-2026-120154](https://www.postgresql.org/support/security/CVE-2026-120154/) | leer filas prohibidas por una política con `INSERT … ON CONFLICT DO UPDATE`; pide permiso de insertar, actualizar y leer | las mismas | reproducida |
| [CVE-2026-16237](https://www.postgresql.org/support/security/CVE-2026-16237/) | lo mismo a través de una vista actualizable, con barrera o sin ella, y además modificar | las mismas | reproducida |
| [CVE-2026-116311](https://www.postgresql.org/support/security/CVE-2026-116311/) | que un rol se saque de una política restrictiva con `DROP OWNED` | las mismas | sin probar |
| [CVE-2026-14666](https://www.postgresql.org/support/security/CVE-2026-14666/) | que una sesión abierta siga con la política anterior después de quitarle un permiso al rol | 18.6, 17.11, 16.15, 15.19 y 14.24 | sin probar |
| [CVE-2025-8713](https://www.postgresql.org/support/security/CVE-2025-8713/) | leer valores ocultos en las estadísticas del optimizador | 17.6, 16.10, 15.14, 14.19 y 13.22 | no la afecta |

Los ataques reproducidos se corrieron solo en 18.4: que 18.7 los cierra lo dice el proyecto. Comprobá la versión con `SELECT
version()` y mirá la [lista de avisos](https://www.postgresql.org/support/security/), que trae además fallas de ejecución de
código.

## Lo que no se relevó

- Productos comerciales de acceso y clasificación entre varias plataformas.
- Herramientas que coordinan pedidos de supresión entre sistemas.
- Precios.
- Detectores con soporte probado para DNI o CUIT.
