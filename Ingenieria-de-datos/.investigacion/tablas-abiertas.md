# Investigación: vertical Tablas-abiertas

Fecha de acceso de todas las páginas: 2026-12-26.

**Marcas.** [L] leí la sección o el pasaje citado; [M] metadatos; [S] resumen secundario o buscador. **Puntaje** A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1 a 3); R = recencia en lo volátil. **P/S** = primaria o secundaria. «Lectura propia» = inferencia mía, sin fuente.

No repito lo que ya dicen `Datos/Modelado-y-almacenamiento/almacenes-analiticos.md` (lake, warehouse, lakehouse) y `oltp-y-olap.md` (por qué se guarda por columnas).

## Cómo divide el campo esta vertical (desvíos del árbol)

1. **`commit-concurrente` y `catalogo-de-tablas` comparten el mecanismo central**: el swap atómico del puntero. En Iceberg el puntero vive en el catálogo; en Delta, en el nombre del próximo archivo del log, salvo en tablas *catalog-managed*. Sugiero: el control optimista (conflictos, reintentos) en commit; el servicio (API, credenciales, disponibilidad) en catálogo.
2. **Falta casa para el diseño físico** (particionado, ordenamiento, clustering, Z-order). De él depende que las estadísticas sirvan y que dos escritores no choquen. Propongo una sección en `formato-columnar` o en `mantenimiento-de-tablas`.
3. **`cambios-por-fila` se queda corto en Iceberg v4** (borrador), que suma *column files*: reemplazar columnas sin reescribir el archivo base.
4. **La interoperabilidad entre formatos** (Delta UniForm genera metadatos Iceberg/Hudi) no está en el árbol; cabe en la ficha.

---

## 1. almacenamiento-de-objetos

| Fuente | Tipo | A/P/E/U/R | Marca |
|---|---|---|---|
| [S3, modelo de consistencia](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) | P (proveedor) | 3/2/3/2/3 | [L] |
| [S3, escrituras condicionales](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html) | P | 3/3/3/2/3 | [L] |
| [S3, listado](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ListingKeysUsingAPIs.html) y [rendimiento](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html) | P | 3/2/2/1/3 | [L] |
| [GCS, consistencia](https://docs.cloud.google.com/storage/docs/consistency) | P | 3/2/2/2/3 | [L] |
| [Azure Blob, concurrencia](https://learn.microsoft.com/en-us/azure/storage/blobs/concurrency-manage) | P | 3/2/3/1/2 | [L] |
| [Armbrust et al., Delta Lake, VLDB 2020](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf) §1-3 | P (parte interesada: Databricks) | 3/3/3/3/1 | [L] |
| [Hadoop S3A committers](https://hadoop.apache.org/docs/stable/hadoop-aws/tools/hadoop-aws/committers.html) (rename) | P | 3/3/2/3/2 | [L] pasaje |

**Qué es.** Un almacén clave-valor de objetos inmutables: se reemplaza el objeto entero, se puede leer por rango de bytes, no hay directorios reales ni rename barato. «cloud object stores do not provide cheap renames of objects or of “directories”» ([Delta paper](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf)).

**Qué garantiza hoy.**
- S3: «strong read-after-write consistency for PUT and DELETE requests», también en LIST; «Updates to a single key are atomic» y nunca se ve un objeto parcial ([S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)). Desde el 1 de diciembre de 2020 ([anuncio](https://aws.amazon.com/about-aws/whats-new/2020/12/amazon-s3-now-delivers-strong-read-after-write-consistency-automatically-for-all-applications/)).
- Lo que no: «There is no way to make atomic updates across keys»; entre dos PUT simultáneos «the request with the latest timestamp wins»; la configuración de bucket sigue siendo eventual ([S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)).
- GCS: consistencia fuerte global en lectura tras escritura y listado; son eventuales los permisos; los objetos públicos cacheados «might not exhibit strong consistency» (caché por defecto de hasta 60 minutos) ([GCS](https://docs.cloud.google.com/storage/docs/consistency)).
- Azure: «by default the last writer wins»; ofrece optimista (ETag + `If-Match`, 412) y pesimista (lease) ([Azure](https://learn.microsoft.com/en-us/azure/storage/blobs/concurrency-manage)).

**Mecanismo: escritura condicional.** Es un compare-and-swap sobre una clave.
- `If-None-Match: *` crea solo si no existe (S3, [20-ago-2024](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-conditional-writes/)); `If-Match: <ETag>` reemplaza solo si no cambió ([25-nov-2024](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-s3-functionality-conditional-writes/)).
- «the first write operation to finish succeeds. Amazon S3 then fails subsequent writes with a 412 Precondition Failed». También puede devolver 409 (reintentar; en multipart hay que reiniciar la subida) y, con `If-Match`, 404 si hubo un borrado concurrente ([S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)).
- GCS usa `ifGenerationMatch` (con 0 = crear si no existe) y 412 ([precondiciones](https://docs.cloud.google.com/storage/docs/request-preconditions)).

**Ejemplo.** Dos escritores leen la versión 7 y ambos intentan `PUT …/00008.json` con `If-None-Match: *`: uno recibe 200, el otro 412 y debe releer.

**Por qué listar no alcanza.**
1. No da un corte consistente de varias claves: «multi-object updates are not atomic, there is no isolation between queries»; un proceso que cae deja la tabla corrupta ([Delta paper](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf)). Un LIST fuertemente consistente muestra bien los objetos que hay, pero no dice cuáles forman una versión confirmada (lectura propia apoyada en lo anterior).
2. Cuesta: «S3's LIST only returns up to 1000 keys per call, and each call takes tens to hundreds of milliseconds, so it can take minutes to list a dataset with millions of objects» (mismo paper). Páginas de hasta 1.000 claves siguen vigentes ([S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ListingKeysUsingAPIs.html)).
3. El rename de «directorios» como commit no sirve: S3A lo imita copiando y borrando, «This can fail partway through»; «the rename problem exists: committing work by renaming directories is unsafe as well as horribly slow» ([Hadoop](https://hadoop.apache.org/docs/stable/hadoop-aws/tools/hadoop-aws/committers.html)).

**Fallas y diagnóstico.** 503 *Slow Down* mientras S3 escala un prefijo: al menos 3.500 escrituras y 11.000 lecturas por segundo por prefijo particionado; «/» no es especial ([rendimiento](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)). Latencia base por lectura de 5 a 10 ms y 50 a 100 MB/s por stream (cifra de 2020, [Delta paper](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf)). Subidas multipart incompletas cuestan: AWS recomienda `AbortIncompleteMultipartUpload`.

**Decisión / confusión.** Se confunde con un sistema de archivos (HDFS y ADLS Gen2 sí tienen rename atómico) y se cree que S3 sigue siendo eventual. **Discrepancia fechada:** el paper de 2020 afirma que S3 LIST es «always eventually consistent» y que no tiene put-if-absent; ambas cosas dejaron de ser ciertas (dic-2020 y 2024). Usar el paper por el razonamiento, no por las garantías.

**Recurso canónico.** Delta paper §2 (características de los object stores), leído junto con la página de escrituras condicionales de S3.

---

## 2. formato-columnar

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| [Parquet, README de parquet-format](https://raw.githubusercontent.com/apache/parquet-format/master/README.md) | P | 3/3/2/2 | [L] |
| [Encodings.md](https://raw.githubusercontent.com/apache/parquet-format/master/Encodings.md) | P | 3/3/3/2 | [L] diccionario, RLE, delta (inicio) |
| [PageIndex.md](https://raw.githubusercontent.com/apache/parquet-format/master/PageIndex.md) | P | 3/2/2/2 | [L] |
| [parquet.thrift](https://raw.githubusercontent.com/apache/parquet-format/master/src/main/thrift/parquet.thrift) (`Statistics`, Bloom) | P | 3/2/1/2 | [L] estructuras |
| [Zeng et al., VLDB 2023/24, evaluación de Parquet y ORC](https://www.vldb.org/pvldb/vol17/p148-zeng.pdf) | P (independiente) | 3/3/3/3 | [L] intro, §3.4, §6 |
| [Spark, fuente Parquet](https://spark.apache.org/docs/latest/sql-data-sources-parquet.html) | P | 3/1/1/1 | [L] tabla de opciones |

**Qué es.** Formato de archivo que parte las filas en bloques y guarda cada columna contigua, para leer solo lo necesario.

**Mecanismo.** «a file consists of one or more row groups. A row group contains exactly one column chunk per column. Column chunks contain one or more pages». Unidad de paralelismo: row group/archivo; de I/O: column chunk; de codificación y compresión: página. Los metadatos van al final («File Metadata is written after the data to allow for single pass writing»): el lector lee primero el footer y después pide solo los chunks que necesita ([README](https://raw.githubusercontent.com/apache/parquet-format/master/README.md)). Anidados: niveles de definición y repetición (Dremel); los NULL solo se codifican en los niveles.

**Codificaciones** ([Encodings.md](https://raw.githubusercontent.com/apache/parquet-format/master/Encodings.md)):
- Diccionario: un diccionario por column chunk, ids en RLE/bit-packing; «If the dictionary grows too big… the encoding will fall back to the plain encoding».
- RLE/bit-packing híbrido para repetidos; delta (`DELTA_BINARY_PACKED`) para enteros; `BYTE_STREAM_SPLIT`; y `ALP` para flotantes, nueva en parquet-format 2.14.0 ([blog, 11-sep-2026](https://parquet.apache.org/blog/)) [L del anuncio].
- Encima, compresión por bloque (snappy, zstd, etc.).

**Estadísticas y pushdown.** `min_value`, `max_value`, `null_count`, `distinct_count`, `nan_count` por chunk y página; los límites pueden ser aproximados (`is_max_value_exact`); si falta `null_count` el lector «MUST NOT assume null_count == 0» ([thrift](https://raw.githubusercontent.com/apache/parquet-format/master/src/main/thrift/parquet.thrift)). El *page index* (ColumnIndex + OffsetIndex, junto al footer) permite saltar páginas sin leer sus cabeceras ([PageIndex.md](https://raw.githubusercontent.com/apache/parquet-format/master/PageIndex.md)). Bloom filters opcionales, a nivel de column chunk. En Spark `spark.sql.parquet.filterPushdown` es `true` por defecto ([Spark](https://spark.apache.org/docs/latest/sql-data-sources-parquet.html)).

**Ejemplo (propio).** `WHERE fecha = '2026-03-01' AND pais = 'AR'` sobre un archivo de 20 columnas: el motor descarta row groups cuyo rango de `fecha` no contiene el valor y lee solo los chunks de las columnas pedidas. Con fechas mezcladas al azar, todos los rangos se solapan y no se salta nada: «Zone maps are only effective when the values are clustered (e.g., mostly sorted)» ([Zeng](https://www.vldb.org/pvldb/vol17/p148-zeng.pdf)).

**Qué se gana / paga.** Row groups grandes dan I/O secuencial pero exigen memoria al escribir; páginas chicas permiten lectura fina con más cabeceras ([README](https://raw.githubusercontent.com/apache/parquet-format/master/README.md)). **Discrepancia:** el README recomienda row groups de «512MB - 1GB» y páginas de 8KB (contexto HDFS); Iceberg usa por defecto 128 MB, páginas de 1 MB y `zstd` ([configuración](https://raw.githubusercontent.com/apache/iceberg/main/docs/docs/configuration.md)).

**Evidencia independiente** ([Zeng](https://www.vldb.org/pvldb/vol17/p148-zeng.pdf)): el diccionario rinde porque los datos reales tienen pocos valores distintos (Lección 1); «Future formats should limit the use of block compression» en CPU (Lección 3), pero en GPU la compresión agresiva sí paga; Parquet y ORC sin ganador claro; tablas anchas de ML y GPU mal atendidas.

**Fallas y diagnóstico.** «If the file metadata is corrupt, the file is lost»; un archivo truncado no tiene footer ([README](https://raw.githubusercontent.com/apache/parquet-format/master/README.md)). Lecturas lentas: archivos chicos, estadísticas solapadas, filtros que no se empujan (verificar en el plan; lectura propia). Las codificaciones nuevas exigen lectores que las conozcan (lectura propia).

**Confusiones.** Parquet (archivo) no es la tabla; Arrow es formato en memoria ([Zeng §2](https://www.vldb.org/pvldb/vol17/p148-zeng.pdf)); partición ≠ row group.

**Canónico.** README + PageIndex.md (cómo se salta); Zeng §3 y §6 para juzgar.

---

## 3. formato-de-tabla

| Fuente | Tipo | A/P/E/U/R | Marca |
|---|---|---|---|
| [Iceberg spec (main)](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md) | P | 3/3/2/3/3 | [L] versiones, overview, manifiestos, planificación, commit, borrados, apéndice E |
| [Iceberg, fiabilidad](https://iceberg.apache.org/docs/latest/reliability/) | P | 3/2/2/2/2 | [L] |
| [Delta PROTOCOL.md](https://raw.githubusercontent.com/delta-io/delta/master/PROTOCOL.md) | P | 3/3/3/3/3 | [L] overview, DV, column mapping, protocol, catalog-managed (inicio) |
| [Delta paper](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf) §3 | P (Databricks) | 3/3/3/2/1 | [L] |
| [Jain et al., CIDR 2023, LHBench](https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf) | P (coautores de Databricks) | 3/3/2/3/1 | [L] §1-3.2 |
| [Hudi, timeline](https://hudi.apache.org/docs/timeline/) y [tipos de tabla](https://hudi.apache.org/docs/table_types/) (v1.2.1) | P | 3/2/2/2/3 | [L] |
| [DuckLake, manifiesto](https://ducklake.select/manifesto/) | P (autores del producto; posición contraria) | 2/2/2/3/3 | [L] |

**Qué es.** Metadatos que dicen qué archivos forman cada versión de la tabla: la unidad deja de ser el directorio. «This table format tracks individual data files in a table instead of directories… only adds files to the table in an explicit commit» ([spec](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md)).

**Iceberg (v1-v3).** Archivo de metadatos JSON (esquemas, specs de partición, snapshots) → *manifest list* (un archivo por snapshot, con estadísticas de partición por manifiesto) → *manifests* (Avro, una fila por archivo con partición y métricas) → datos. «Manifest files are reused across snapshots». El catálogo apunta al metadata actual. Objetivo: «O(1) remote calls to plan the files for a scan». Cada commit recibe un *sequence number* que ordena datos y borrados ([spec](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md)).
- **v4 (borrador):** «Version 4 is under active development and has not been formally adopted». Reemplaza la manifest list por un *root manifest* en Parquet (árbol adaptativo, commits chicos baratos), rutas relativas, column files, restricciones; prohíbe escribir equality deletes. Versiones 1, 2 y 3 «are complete and adopted».

**Delta.** Directorio `_delta_log/` con un JSON por versión, numeración contigua, con acciones (`add`, `remove`, `metaData`, `protocol`, `txn`, `commitInfo`); *checkpoints* Parquet que resumen el log (el paper: cada 10 transacciones) y `_last_checkpoint`. El estado = `add` sin `remove` posterior; `remove` queda como *tombstone* hasta vencer la retención; `add` lleva min/max y nulos por columna ([paper §3](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf), [protocolo](https://raw.githubusercontent.com/delta-io/delta/master/PROTOCOL.md)). Compatibilidad por *table features* de lector y escritor. Con *catalog-managed*, «the catalog… becomes the source of truth for whether a given commit attempt succeeded» y no se admite acceso por sistema de archivos.

**Hudi.** *Timeline* de acciones con estados REQUESTED → INFLIGHT → COMPLETED («a source of truth for the state of the table») ([timeline](https://hudi.apache.org/docs/timeline/)); las filas se agrupan en *file groups* y *file slices*, y una clave de registro queda asociada a un file group ([índices](https://hudi.apache.org/docs/indexes/)). Orientado a upserts por clave.

**Ejemplo (propio).** Snapshot 1 = {A, B}; append de C → snapshot 2 reutiliza el manifiesto de A y B y suma uno nuevo; compactar {A,B,C} → D genera el snapshot 3, y el 2 sigue legible (*time travel*) hasta que venza.

**Gana / paga.** Gana atomicidad, aislamiento de lectores, poda sin listar. Paga metadatos que crecen y hay que mantener. Cómo se guarda: Delta y Hudi en forma tabular (planificación distribuida), Iceberg jerárquica (planificación en un nodo, mejor en consultas chicas) ([LHBench](https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf)). LHBench midió TPC-DS 3 TB con Delta 2.2.0, Hudi 0.12.0, Iceberg 1.1.0: Delta 1,4× y 1,7× más rápido que Hudi e Iceberg, por tamaño de archivo y lector Parquet. **Vieja y de parte:** no usar para elegir hoy; sirve para ver que las diferencias vienen de defaults e implementación.

**Posición contraria.** DuckLake: ya que hace falta una base para el catálogo, poner ahí todos los metadatos («use a standard SQL database for all metadata»); critica que cada cambio reescribe un archivo raíz con todo el historial de snapshots. BigQuery y Snowflake guardan metadatos en bases (según DuckLake).

**Fallas.** Cliente sin soporte de una feature no puede leer o escribir (Delta deletion vectors suben el protocolo; [docs](https://docs.delta.io/delta-deletion-vectors/)). Commits chicos frecuentes inflan metadatos ([mantenimiento](https://iceberg.apache.org/docs/latest/maintenance/)).

**Confusiones.** Formato de tabla ≠ formato de archivo ≠ catálogo ≠ motor. Delta `_delta_log` es un log de commits sobre archivos, no el WAL de una base ni un log de eventos (lectura propia).

**Canónico.** Spec de Iceberg: *Overview*, *Optimistic Concurrency*, *Scan Planning*. Delta paper §3 para entender un log.

---

## 4. commit-concurrente

| Fuente | Tipo | A/P/E/U/R | Marca |
|---|---|---|---|
| [Iceberg spec, Commit Conflict Resolution](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md) | P | 3/2/2/2/3 | [L] |
| [Delta, concurrency control](https://docs.delta.io/concurrency-control/) | P | 3/2/3/2/3 | [L] |
| [Delta, storage](https://docs.delta.io/delta-storage/) y [release 4.5.0](https://github.com/delta-io/delta/releases) | P | 3/2/2/2/3 | [L] |
| [Vanlightly, consistencia de Iceberg, parte 2](https://jack-vanlightly.com/analyses/2024/8/5/apache-icebergs-consistency-model-part-2) y [parte 3](https://jack-vanlightly.com/analyses/2024/8/6/apache-icebergs-consistency-model-part-3) | S (practicante, independiente) | 2/3/3/3/2 | [L] pasajes citados |
| [AWS, conflictos en Iceberg](https://aws.amazon.com/blogs/big-data/manage-concurrent-write-conflicts-in-apache-iceberg-on-the-aws-glue-data-catalog/) | S (proveedor) | 2/2/3/1/2 | [L] pasajes |
| [Hudi, control de concurrencia](https://hudi.apache.org/docs/concurrency_control/) | P | 3/2/2/2/3 | [L] inicio y locks |
| Issues [iceberg#4686](https://github.com/apache/iceberg/issues/4686), [#18902](https://github.com/apache/iceberg/issues/18902), [PR 2328](https://github.com/apache/iceberg/pull/2328) | P | 3/2/3/3/3 | [L] |

**Mecanismo (control optimista).** Delta lo describe en tres etapas: leer la versión, escribir archivos nuevos, validar y confirmar; «if there are conflicts, the write operation fails with a concurrent modification exception rather than corrupting the table» ([Delta](https://docs.delta.io/concurrency-control/)). Iceberg: «commits by swapping the table's metadata file pointer from the base version to the new version»; con metastore, *check-and-put*; si falla, se rehacen metadatos sobre la versión nueva ([spec](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md)). El esquema por rename en sistema de archivos está **deprecado**: «The scheme is **unsafe** in object stores and local file systems».

**Dos fallas distintas.**
1. *Perder la carrera del puntero*: se reintenta solo, reusando datos.
2. *Conflicto de datos*: la validación dice que lo nuevo invalida la operación; falla y decide la aplicación. AWS los separa como «Catalog Commit Conflict (Automatically retryable)» y «Data Conflict (Non-retryable)» ([AWS](https://aws.amazon.com/blogs/big-data/manage-concurrent-write-conflicts-in-apache-iceberg-on-the-aws-glue-data-catalog/)).

**Reglas de reintento (spec):** «Append operations have no requirements and can always be applied» (salvo constraints en v4); reemplazos (compactación) verifican que los archivos a borrar sigan; cambios de esquema o partición verifican que no hayan cambiado. Delta: INSERT con INSERT no choca; UPDATE/DELETE/MERGE pueden chocar entre sí y con compactación; excepciones `ConcurrentAppendException`, `ConcurrentDeleteReadException`, `MetadataChangedException`, etc. Mitigación: particiones disjuntas **y** predicados explícitos en la condición del MERGE ([Delta](https://docs.delta.io/concurrency-control/)).

**Aislamiento.** Iceberg: `write.{delete,update,merge}.isolation-level` = `serializable` por defecto; reintentos: 4, espera 100 ms a 60 s, total 30 min ([configuración](https://raw.githubusercontent.com/apache/iceberg/main/docs/docs/configuration.md)). Las validaciones las activa el motor: Vanlightly halló con *model checking* una anomalía en un caso de RowDelta y concluye que dejar las validaciones al motor «is a little risky»; su modelo no cubre equality deletes, particiones ni filtros de conflicto ([parte 3](https://jack-vanlightly.com/analyses/2024/8/6/apache-icebergs-consistency-model-part-3)). También: Iceberg no tiene claves primarias aplicadas; dos appends iguales dejan filas duplicadas ([parte 2](https://jack-vanlightly.com/analyses/2024/8/5/apache-icebergs-consistency-model-part-2)).
**Discrepancia:** LHBench (2023) dice que Iceberg y Hudi usan «table-level locks» (ZooKeeper, Hive Metastore, DynamoDB) y que con HMS puede haber un *dirty write* si vence el lock ([CIDR](https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf)); la spec vigente define swap/CAS. Depende del catálogo concreto.

**Estado desconocido (la falla más peligrosa).** Si el commit pudo haber entrado y el cliente no lo sabe, borrar «sus» archivos corrompe la tabla. Pasó: «Iceberg is currently treating all failures during commit as full commit failures. This can lead to an unstable/corrupt table» ([PR 2328](https://github.com/apache/iceberg/pull/2328), 2021; [#4686](https://github.com/apache/iceberg/issues/4686), 2022). Abierto en 1.12.0: si se corta la conexión con un REST catalog, el cliente Java informa fallo común, y «An application or scheduler that retries the failed operation writes the data twice» ([#18902](https://github.com/apache/iceberg/issues/18902), nov-2026; reporte de un usuario, no confirmado por mí). Delta ofrece la acción `txn` (appId, version) para idempotencia ([paper](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf)).

**Delta sobre S3 (discrepancia vigente).** La doc de storage aún dice que S3 «does not provide mutual exclusion» y que escribir desde varios drivers «can lead to data loss», con DynamoDB como solución ([storage](https://docs.delta.io/delta-storage/)). Delta 4.5.0 (12-dic-2026) usa put-if-absent nativo de S3 en varios drivers, con Hadoop 3.4.2+ (p. ej. Spark 4.2+) ([releases](https://github.com/delta-io/delta/releases)).

**Hudi.** OCC entre escritores con proveedor de locks (ZooKeeper, HMS, DynamoDB, o uno basado en escrituras condicionales del storage), MVCC entre escritores y servicios, y *non-blocking concurrency control* ([Hudi](https://hudi.apache.org/docs/concurrency_control/)).

**Límite.** El paper de Delta: «limiting the write transaction rate to several transactions per second» (latencia del put; dato de 2020). Multi-tabla: Delta paper y LHBench: solo transacciones de una tabla; el REST catalog define `/transactions/commit` atómico para varias (sección 8).

**Canónico.** Vanlightly parte 2 (operaciones y validaciones) + tabla de conflictos de Delta.

---

## 5. cambios-por-fila

| Fuente | Tipo | A/P/E/U/R | Marca |
|---|---|---|---|
| [Iceberg spec: Delete Formats, Scan Planning, App. E](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md) | P | 3/3/3/3/3 | [L] |
| [Hudi, tipos de tabla](https://hudi.apache.org/docs/table_types/) | P | 3/2/3/2/3 | [L] |
| [Delta, deletion vectors](https://docs.delta.io/delta-deletion-vectors/) | P | 3/2/2/2/2 | [L] |
| [Iceberg, escrituras Flink](https://iceberg.apache.org/docs/latest/flink-writes/) | P | 3/2/2/2/3 | [L] upsert |
| [Lista dev de Iceberg, hilo upserts, ene-2026](https://go.mail-archive.com/dev@iceberg.apache.org/msg12381.html) | P (mantenedores) | 3/2/2/3/3 | [L] |
| [Hudi vs Iceberg para CDC](https://hudi.apache.org/blog/2026/08/06/hudi-vs-iceberg-for-cdc-workloads/) | S (competidor) | 1/2/2/2/3 | [L] pasaje |

**Problema.** Los archivos son inmutables; cambiar una fila es o reescribir o anotar.

**Dos estrategias.**
- *Copy-on-write*: reescribe los archivos afectados; «high write amplification but no read amplification».
- *Merge-on-read*: escribe la diferencia y reconcilia al leer ([LHBench](https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf)). En Hudi MoR los cambios van a *log files* por file group, y hay dos consultas: *snapshot* (fresca, fusiona) y *read optimized* (solo base, atrasada) ([Hudi](https://hudi.apache.org/docs/table_types/)).

**Iceberg por versión de la spec** ([spec](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md)):

| Versión | Position delete files | Equality delete files | Deletion vectors (DV) |
|---|---|---|---|
| v1 | no hay borrado por fila | no | no |
| v2 | sí (ruta + posición) | sí (valores de columnas) | no |
| v3 | **no se pueden agregar**; los existentes siguen válidos y se fusionan al DV | permitidos | sí, en Puffin (bitmap Roaring), «at most one DV per data file», mantenidos sincrónicamente |
| v4 (borrador) | heredados | **prohibido escribirlos** («Writers must not add equality delete files to v4 tables»); los heredados se siguen aplicando | DV en la misma entrada de manifiesto que el archivo de datos («removing the need for two-phase planning»); además *manifest DVs* sobre los metadatos |

Matiz interno: la spec dice de los position delete files «**deprecated** in v3» y en otra lista «**prohibited** in v3» (prohibido escribir nuevos).

**Reglas de aplicación.** Un position delete/DV aplica a archivos con sequence number menor **o igual** (permite borrar filas del mismo commit); un equality delete, a **estrictamente menores** y misma partición (global si es no particionado).

**Ejemplo.** `equality_ids=[1]`, fila `3`: borra toda fila con `id = 3` en archivos anteriores, sin saber dónde está. Un DV dice «archivo F, posiciones {17, 903}», pero hubo que buscarlas.

**Delta.** Sin DV, borrar una fila reescribe el Parquet entero; con DV se marca. Soporte: SCAN 2.3.0, DELETE 2.4.0, UPDATE/MERGE 3.0/3.1. La página aún dice «experimental support mode» mientras da versiones «enabled by default» ([docs](https://docs.delta.io/delta-deletion-vectors/)): posible texto viejo. Requiere Reader Version 3 / Writer 7 ([protocolo](https://raw.githubusercontent.com/delta-io/delta/master/PROTOCOL.md)).

**Defaults que sorprenden.** Iceberg: `format-version` por defecto **2** y `write.delete/update/merge.mode` = **copy-on-write** ([configuración](https://raw.githubusercontent.com/apache/iceberg/main/docs/docs/configuration.md)). No todos los motores eligen igual: DuckDB solo escribe merge-on-read y falla si la tabla pide otro modo ([DuckDB](https://duckdb.org/docs/2.0/core_extensions/iceberg/writing_to_iceberg.html)).

**Fallas.**
- Acumulación de equality deletes (upsert de Flink, v2): «equality deletes potentially require a full table scan to be materialized. Constant snapshot compaction is required» (Maximilian Michels, [lista](https://go.mail-archive.com/dev@iceberg.apache.org/msg12381.html)); Steven Wu: «not all engines can read equality deletes». Snowflake no soporta equality deletes de tablas externas ([Snowflake](https://docs.snowflake.com/en/user-guide/tables-iceberg)). Flink en 1.12.0 ofrece `convertEqualityDeletes()` a DV (v3+) ([Flink](https://iceberg.apache.org/docs/latest/flink-writes/)).
- Upsert Flink en tablas particionadas exige que las columnas fuente de partición estén en la clave de igualdad.
- **Borrado ≠ eliminación física**: con DV los datos siguen en el archivo hasta reescribir (`REORG TABLE … APPLY (PURGE)`) **y** hacer VACUUM ([Delta](https://docs.delta.io/delta-deletion-vectors/)). Importa para privacidad.
- Diagnóstico (propio): contar delete files y DV por archivo en las tablas de metadatos; el resumen de snapshot trae `total-equality-deletes`, `total-position-deletes` ([ejemplo en Trino](https://trino.io/docs/current/connector/iceberg.html)).

**Decisión (síntesis propia).** Pocas escrituras y muchas lecturas → CoW; cambios frecuentes y dispersos (CDC) → MoR con compactación presupuestada, o tabla cruda append-only más fusión periódica (patrón recomendado en el hilo, a costa de latencia).

**Canónico.** Tipos de tabla de Hudi (concepto y tabla de costos) + *Delete Formats* de la spec.

---

## 6. evolucion-de-tabla

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| [Iceberg, evolution](https://iceberg.apache.org/docs/latest/evolution/) | P | 3/2/2/3 | [L] |
| [Iceberg, partitioning](https://iceberg.apache.org/docs/latest/partitioning/) | P | 3/2/3/3 | [L] |
| [Spec: Column Projection, Schema Evolution, Partitioning](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md) | P | 3/3/2/2 | [L] |
| [Delta protocolo, Column Mapping](https://raw.githubusercontent.com/delta-io/delta/master/PROTOCOL.md) | P | 3/2/2/2 | [L] introducción |

**Ids de columna.** «Columns in Iceberg data files are selected by field id». Por eso renombrar o reordenar no reescribe datos. «Formats that track columns by name can inadvertently un-delete a column if a name is reused»; «by position cannot delete columns without changing the names» ([evolution](https://iceberg.apache.org/docs/latest/evolution/)). Promociones válidas: `int`→`long`, `float`→`double`, ampliar precisión decimal; v3 suma `date`→`timestamp` y `unknown`→cualquiera. Archivos importados sin ids usan `schema.name-mapping.default`.
**Ejemplo (spec):** escrito como `1:a, 2:b, 3:c`, leído como `3: measurement, 2: name, 4: a` → `c` renombrada, `b` renombrada y una `a` nueva toda NULL.

**Partición oculta.** La partición es una transformación de una columna (`identity`, `bucket[N]`, `truncate[W]`, `year/month/day/hour`, `void`); el motor deriva el filtro: `ts > X` → `ts_day >= day(X)` (*inclusive projection*). En Hive el usuario debe filtrar además por `event_date`, y un formato o zona horaria errados dan «silently incorrect results, not failures» ([partitioning](https://iceberg.apache.org/docs/latest/partitioning/)).
**Evolución de partición.** Es solo metadato: los datos viejos conservan su layout y cada spec planifica aparte. Cambiar la partición no reorganiza la historia.

**Delta.** *Column mapping* (`name` o `id`): nombre físico e id por columna para renombrar o borrar sin reescribir; exige Reader 2 / Writer 5+ (o table feature). Hay *type widening* como feature. El paper describe particiones estilo Hive; hoy existe *clustered table* en el protocolo.

**Fallas.** Cambio de esquema concurrente aborta escritores (`MetadataChangedException`); activar features deja afuera clientes viejos; la evolución no protege a consumidores que dependen del nombre (ver `contrato-de-datos`).
**Confusión.** Evolución sin reescritura ≠ cambio compatible para lectores; partición oculta ≠ ausencia de diseño de partición.
**Canónico.** Páginas *Evolution* y *Partitioning* de Iceberg.

---

## 7. mantenimiento-de-tablas

| Fuente | Tipo | A/P/E/U/R | Marca |
|---|---|---|---|
| [Iceberg, maintenance](https://iceberg.apache.org/docs/latest/maintenance/) | P | 3/2/3/3/3 | [L] |
| [Iceberg, procedimientos Spark](https://iceberg.apache.org/docs/latest/spark-procedures/) | P | 3/2/3/2/3 | [L] pasajes |
| [Delta, utility commands (VACUUM)](https://docs.delta.io/delta-utility/) | P | 3/2/3/3/3 | [L] |
| [AWS Glue, orphan files](https://docs.aws.amazon.com/glue/latest/dg/orphan-file-deletion.html) | P (proveedor) | 2/2/1/3/3 | [L] |
| [AWS Glue, compactación](https://docs.aws.amazon.com/glue/latest/dg/compaction-management.html) | P (proveedor) | 2/1/1/1/3 | [L] |

**Cuatro tareas distintas.**
1. **Compactar** datos (`rewriteDataFiles` / `OPTIMIZE`): menos archivos, menos metadatos y aperturas; estrategias de orden o z-order. Target Iceberg por defecto 512 MB. Glue dispara con más de 100 archivos, cada uno menor que el 75 % del target.
2. **Vencer snapshots**: «Expiring old snapshots removes them from metadata, so they are no longer available for time travel»; recién entonces se borran datos no referenciados. Iceberg: `history.expire.max-snapshot-age-ms` 5 días, mínimo 1 snapshot (son defaults de la operación; **nada corre solo** salvo que el servicio lo haga; lectura propia). Algoritmo de retención por ramas y tags en la spec.
3. **Metadatos viejos y manifiestos**: `write.metadata.delete-after-commit.enabled` = `false` por defecto; `previous-versions-max` = 100. Los que salieron del log de metadatos solo salen como huérfanos. `rewriteManifests`.
4. **Huérfanos** (restos de tareas fallidas) y *dangling deletes*.

**Riesgos (lo central).**
- Iceberg: «It is dangerous to remove orphan files with a retention interval shorter than the time expected for any write to complete because it might corrupt the table». Default 3 días ([maintenance](https://iceberg.apache.org/docs/latest/maintenance/)). El procedimiento Spark rechaza menos de 24 horas ([código](https://raw.githubusercontent.com/apache/iceberg/main/spark/v4.1/spark/src/main/java/org/apache/iceberg/spark/procedures/RemoveOrphanFilesProcedure.java)) y tiene `dry_run`.
- Rutas como texto: si cambia la autoridad o el esquema (`s3` vs `s3a`), los archivos vivos no coinciden y «This will lead to data loss»; hay `prefix_mismatch_mode`, `equal_schemes`, `equal_authorities`.
- Ubicaciones compartidas: «If your table location overlaps with other data sources, the service might identify and delete unrelated files»; y un commit demorado o reintentado aún no está referenciado, así que puede borrarse ([Glue](https://docs.aws.amazon.com/glue/latest/dg/orphan-file-deletion.html)).
- Delta VACUUM: no corre solo; retención 7 días (log: 30 días); borra también no referenciados del directorio; «concurrent readers can fail or, worse, tables can be corrupted»; el intervalo debe superar la transacción más larga y el mayor atraso de un stream; el chequeo de seguridad se puede apagar (`retentionDurationCheck.enabled`), y no se debe. `DRY RUN` y modo `LITE` (3.3+) ([Delta](https://docs.delta.io/delta-utility/)).
- Compactación contra escritura: puede haber conflicto (sección 4); Iceberg ofrece `partial-progress.enabled` para confirmar por grupos.

**Ejemplo (propio).** Un job de 30 h con limpieza de huérfanos a 24 h: sus primeros archivos se borran antes del commit; el commit entra y la tabla referencia archivos inexistentes (error *file not found* al leer).
**Orden sugerido (lectura propia):** compactar → vencer → huérfanos (con dry run) → manifiestos.
**Confusiones.** Vencer snapshots ≠ borrar huérfanos; compactar **aumenta** almacenamiento hasta vencer; VACUUM de Delta ≠ VACUUM de PostgreSQL.
**Canónico.** Página *Maintenance* de Iceberg + la advertencia de VACUUM de Delta.

---

## 8. catalogo-de-tablas

| Fuente | Tipo | A/P/E/U/R | Marca |
|---|---|---|---|
| [REST catalog OpenAPI](https://raw.githubusercontent.com/apache/iceberg/main/open-api/rest-catalog-open-api.yaml) | P | 3/3/2/3/3 | [L] commit, credentials, transactions, headers, storage-credentials |
| [Apache Polaris 1.7.0, overview](https://polaris.apache.org/releases/1.7.0/) | P | 3/1/1/2/2 | [L] credential vending |
| [ASF, Polaris TLP](https://news.apache.org/foundation/entry/the-apache-software-foundation-graduates-two-open-source-projects-from-incubator) | P | 3/1/1/1/3 | [L] |
| [Google, DR del catálogo](https://docs.cloud.google.com/lakehouse/docs/about-managed-disaster-recovery) | P (proveedor; Preview) | 2/2/1/3/3 | [L] pasajes |
| [Delta paper §2.4](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf) | P | 3/2/1/2/1 | [L] |

**Qué es.** El servicio que mapea nombre de tabla → metadato vigente y hace el swap atómico.

**REST catalog.** Un commit es «requirements and updates»: aserciones (`assert-ref-snapshot-id`, `assert-table-uuid`, `assert-current-schema-id`…) y cambios; 409 = `CommitFailedException`, «The client may retry»; 500, 502 y 504 = «the commit state is unknown». Hay cabecera de idempotencia (ejemplo de vida `PT30M`) y `/transactions/commit` para «multiple tables in an atomic operation». Iceberg 1.12.0: el cliente reintenta POST con `Idempotency-Key` ante 408/500/502/503/504 ([releases](https://iceberg.apache.org/releases/)). Que un servidor concreto implemente multi-tabla o idempotencia hay que verificarlo.

**Credenciales temporales.** El cliente pide con `X-Iceberg-Access-Delegation`: `vended-credentials` o `remote-signing`; el servidor «may choose to supply access via any or none». Las credenciales llegan en `storage-credentials` al cargar la tabla, o por `GET …/credentials` ([OpenAPI](https://raw.githubusercontent.com/apache/iceberg/main/open-api/rest-catalog-open-api.yaml)). Polaris: «vends temporary storage credentials to the query engine during query execution», sin acceso propio del motor al storage.
Falla típica: una herramienta que lista el storage por otra vía no recibe esas credenciales (`remove_orphan_files` con Hadoop; usar `prefix_listing => true`, desde 1.10) ([Polaris](https://polaris.apache.org/releases/1.7.0/)). La expiración en jobs largos requiere refresco (lectura propia).

**Disponibilidad.** El catálogo está en la ruta de carga y de commit: caído, no se confirma y en general no se descubre la versión (lectura propia). El paper de Delta argumenta contra un servicio de metadatos: toda I/O debe contactarlo, afecta disponibilidad y ata al proveedor; diseño Delta: «no servers need to be running». LHBench: un catálogo externo «adds more operational dependencies». Contrapeso: catalog-managed de Delta va hacia el catálogo. Ejemplo de DR: Google replica los metadatos a una región secundaria; *soft failover* sin pérdida, *hard failover* prioriza restaurar ([doc](https://docs.cloud.google.com/lakehouse/docs/about-managed-disaster-recovery)); replicar el catálogo no replica solo los datos.

**Decisión (propia).** Criterios: protocolo estándar (IRC), vending, permisos, multi-tabla, quién opera y respalda su base, y cómo se sale (registrar tablas en otro). **Confusiones:** catálogo técnico ≠ catálogo de datos/gobierno; Hive Metastore ≠ REST catalog; dos catálogos escribiendo la misma tabla rompen la exclusión mutua (lectura propia).
**Canónico.** La descripción de `updateTable` y `X-Iceberg-Access-Delegation` en el OpenAPI.

---

## 9. ficha: formatos-de-tabla-y-catalogos (volátil, al 2026-12-26)

### Versiones
| Pieza | Vigente | Fuente viva |
|---|---|---|
| Iceberg spec | v1-v3 adoptadas; v4 borrador | [spec](https://iceberg.apache.org/spec/) (leí el [md de main](https://raw.githubusercontent.com/apache/iceberg/main/format/spec.md)) |
| Iceberg (Java) | 1.12.0 (29-sep-2026) | [releases](https://iceberg.apache.org/releases/) |
| PyIceberg / Rust / Go / C++ | 0.12.0 / 0.11.0 / 0.8.0 / 0.4.0 | [status](https://iceberg.apache.org/status/) |
| Delta Lake | 4.5.0 (12-dic-2026), Spark 4.1-4.3 | [releases](https://github.com/delta-io/delta/releases) |
| Hudi | 1.2.1 (table version 9) | [download](https://hudi.apache.org/releases/download/), [notas](https://hudi.apache.org/releases/release-1.2/) |
| parquet-format / parquet-java | 2.14.0 (11-sep-2026) / 1.18.2 (11-nov-2026) | [blog](https://parquet.apache.org/blog/), [releases](https://github.com/apache/parquet-java/releases) (API de GitHub) |
| Polaris | 1.10.0 (25-dic-2026); TLP (anuncio 5-mar-2026) | [releases](https://github.com/apache/polaris/releases) |
| Unity Catalog OSS | 0.8.0 (10-dic-2026) | [releases](https://github.com/unitycatalog/unitycatalog/releases) |
| Nessie | 0.110.2 (18-dic-2026) | [releases](https://github.com/projectnessie/nessie/releases) |
| Gravitino | 2.0.0 (7-dic-2026) | [releases](https://github.com/apache/gravitino/releases) |

Fechas de Polaris, Unity, Nessie, Gravitino y parquet-java: [M] (API de releases).

### Soporte por motor (Iceberg salvo indicación)
| Motor | Lo que dice su página | Fuente |
|---|---|---|
| Spark | conectores mantenidos 3.5, 4.0, 4.1 (3.4 fin de vida) | [matriz](https://iceberg.apache.org/multi-engine-support/) |
| Flink | runtimes 1.20, 2.1, 2.2, 2.3 en 1.12.0 | [releases](https://iceberg.apache.org/releases/) |
| Trino (doc «current», release 484 del 15-oct-2026) | v1 y v2; «Support for format version 3 is experimental»; default 2; v3 no permite escribir tablas cifradas | [conector](https://trino.io/docs/current/connector/iceberg.html) |
| Trino + Delta | lee tablas con DV | [conector](https://trino.io/docs/current/connector/delta-lake.html) |
| Athena | «creates and operates on Iceberg v2 tables» | [doc](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) |
| AWS Spark/EMR, Glue, S3 Tables | v3 (DV, row lineage, defaults) | [S3 v3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-apache-iceberg-v3.html) |
| Snowflake | v1, v2, v3, «excluding» equality deletes (externas) | [doc](https://docs.snowflake.com/en/user-guide/tables-iceberg) |
| Databricks | v3 en tablas administradas, DBR 18 LTS+; DV por defecto en tablas v3 nuevas (actualizada 23-dic-2026) | [doc](https://docs.databricks.com/aws/en/iceberg/iceberg-v3) |
| BigQuery Lakehouse (REST catalog) | «V2 tables (GA) and V3 tables (Preview)»; sin v1 | [doc](https://docs.cloud.google.com/lakehouse/docs/set-up-lakehouse-iceberg-rest-catalog) |
| DuckDB 2.0 | lee y escribe v3 (DV); solo merge-on-read | [doc](https://duckdb.org/docs/2.0/core_extensions/iceberg/writing_to_iceberg.html) |

Librerías (status, 1.12.0): VARIANT en Java y Go, no en PyIceberg, Rust ni C++; *multi-argument transforms* en ninguna; PyIceberg no escribe row lineage y solo persiste v3 vía REST catalog. **«La spec lo permite» ≠ «mi motor lo hace».**

**Interoperabilidad.** UniForm genera metadatos Iceberg de forma asíncrona tras el commit Delta (Hudi en *preview*) ([doc](https://docs.delta.io/delta-uniform/)); 4.5.0 no publica `delta-hudi` y `delta-iceberg` solo soporta Spark 4.1.

---

## Huecos

1. **Sin postmortem público** de pérdida de datos por huérfanos, VACUUM o compactación; la evidencia de falla son advertencias oficiales e issues.
2. **Libros de texto abiertos**: no busqué ni usé ninguno. Paper de **Dremel** no abierto (la URL devolvió HTML, no el PDF): la codificación anidada queda citada vía Parquet. Sin paper propio de Iceberg o Hudi.
3. **Sin benchmark independiente y reciente** entre formatos ni de CoW vs MoR con cifras vigentes (LHBench es de 2023 y con coautores de Databricks).
4. **Disponibilidad del catálogo**: sin fuente primaria sobre HA de catálogos abiertos (Polaris, Nessie, Unity) ni sobre qué siguen haciendo los motores con el catálogo caído.
5. **Almacenes compatibles con S3** (MinIO, Ceph, R2): no verifiqué su soporte de escrituras condicionales.
6. **ORC** y formatos nuevos (Lance, Vortex, Nimble) y **Paimon** como cuarto formato de tabla: sin cubrir.
7. **Hudi**: la spec técnica 1.0 no se pudo extraer (página vacía); compactación/cleaning de Hudi sin leer.
8. **Estado de v4**: solo por el texto de la spec; no hay fecha de adopción confirmada.
9. **Motores**: no verifiqué v3 en Flink, Redshift, StarRocks, ClickHouse; la matriz de Delta por motor es mínima.
10. **Diagnóstico**: no leí la documentación de tablas de metadatos de Iceberg (`files`, `snapshots`); las pautas de diagnóstico marcadas como propias necesitan esa fuente.
