# Informe: vertical Procesamiento

Fecha de consulta de todas las fuentes: **2026-12-26**.

**Marcas.** [L] leí el texto completo o la sección citada entera (texto bajado de la URL). [L-p] leí solo los pasajes citados y su contexto inmediato (búsqueda dentro del texto bajado): no atribuir al documento más que eso. [M] metadatos o abstract. [S] resumen secundario (buscador).
**Puntaje** A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1-3). R = recencia, solo en lo volátil.
**Tipo**: 1ª primaria, 2ª secundaria. **PI** = parte interesada (vende algo relacionado).
«Lectura mía» marca una inferencia sin fuente; quien escribe debe marcarla igual.

Notas existentes revisadas para no repetir: `Datos/Ingesta-y-transformacion/ingesta.md` (ya explica lote/flujo/CDC, tabla de latencias y «la latencia que hace falta decide»), `Datos/Modelado-y-almacenamiento/oltp-y-olap.md` (OLTP/OLAP, columnar) y `motores-analiticos.md` (licencias y **precios**; la ficha nueva no debe repetirlos).

## 0. Sobre la división del árbol

La división en cuatro componentes es razonable, con tres observaciones:

1. **Sesgo y unión están acoplados.** Spark y Flink documentan el remedio automático al sesgo como «skew **join**» (dividir la partición pesada y replicar el otro lado). Sugerencia: `sesgo-de-datos` explica diagnóstico y remedios generales (agregación, ventanas, nulos); el remedio en joins enlaza a `union-distribuida`, o al revés, pero una sola vez.
2. **Para el campo, «ejecución adaptativa» es parte del optimizador** (Spark la documenta en SQL Performance Tuning; el interior del optimizador va a `Bases-de-datos/Interior-del-motor/optimizador-de-consultas`). Acá conviene solo lo que cambia en tiempo de ejecución distribuida.
3. **`lote-o-flujo` se solapa con `Eventos/` (tiempo-de-evento, estado-y-checkpoints).** El modelo Dataflow es sobre todo tiempo de evento. Acá: la decisión y el eje latencia-costo; ventanas, watermarks y exactamente-una-vez, en Eventos. Además el campo ya no lo parte en dos: hay un continuo (lote programado → lote incremental → microlote → registro a registro), ver §4.

No entra en el árbol y el campo lo trata como pieza propia: el **servicio de shuffle / shuffle desagregado** (Magnet, Dremel). Va bien como sección de `ejecucion-distribuida`.

---

## 1. ejecucion-distribuida

### Fuentes

| # | Fuente | Tipo | A P E U | R | Marca |
|---|---|---|---|---|---|
| E1 | Dean y Ghemawat, *MapReduce*, OSDI 2004: https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf | 1ª | 3 3 3 3 | — | [L-p] §3, §3.6, §4, §5.4-5.5 |
| E2 | Zaharia et al., *Resilient Distributed Datasets*, NSDI 2012: https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf | 1ª | 3 3 3 3 | — | [L-p] §4-5 |
| E3 | Spark 4.3, RDD Programming Guide, «Shuffle operations»: https://spark.apache.org/docs/latest/rdd-programming-guide.html | 1ª | 3 2 2 2 | 3 | [L] sección |
| E4 | Spark 4.3, Cluster Mode Overview (glosario): https://spark.apache.org/docs/latest/cluster-overview.html | 1ª | 3 1 1 1 | 3 | [L] |
| E5 | Spark 4.3, Configuration: https://spark.apache.org/docs/latest/configuration.html | 1ª | 3 2 1 2 | 3 | [L-p] |
| E6 | Spark 4.3, Web UI: https://spark.apache.org/docs/latest/web-ui.html | 1ª | 3 2 2 2 | 3 | [L-p] |
| E7 | Spark 4.3, SQL Performance Tuning (AQE): https://spark.apache.org/docs/latest/sql-performance-tuning.html | 1ª | 3 3 2 2 | 3 | [L] AQE, shuffle y joins |
| E8 | Spark 4.3, Tuning: https://spark.apache.org/docs/latest/tuning.html | 1ª | 3 2 1 1 | 3 | [L-p] |
| E9 | Shen, Zhou, Singh, *Magnet*, PVLDB 13(12) 2020: https://www.vldb.org/pvldb/vol13/p3382-shen.pdf | 1ª | 3 3 2 3 | 2 | [L-p] introducción |
| E10 | Melnik et al., *Dremel: A Decade…*, PVLDB 13(12) 2020: https://www.vldb.org/pvldb/vol13/p3461-melnik.pdf | 1ª (PI: Google) | 3 3 2 3 | 2 | [L-p] disagregación y shuffle |
| E11 | Trino, Fault-tolerant execution: https://trino.io/docs/current/admin/fault-tolerant-execution.html | 1ª | 3 3 2 3 | 3 | [L] hasta «Retry policy» |
| E12 | Trino, Spill to disk: https://trino.io/docs/current/admin/spill.html | 1ª | 3 2 1 2 | 3 | [L] |
| E13 | Snowflake, Queries too large to fit in memory: https://docs.snowflake.com/en/user-guide/performance-query-warehouse-memory | 1ª (PI) | 3 1 2 1 | 3 | [L] |
| E14 | DuckDB, Memory Management (Raasveldt, 2024-07-09): https://duckdb.org/2024/07/09/memory-management | 1ª | 3 2 2 2 | 2 | [L] |

### Qué es y qué problema resuelve

Vocabulario oficial (E4): **Job** «A parallel computation consisting of multiple tasks that gets spawned in response to a Spark action»; **Stage** «Each job gets divided into smaller sets of tasks called stages that depend on each other (similar to the map and reduce stages in MapReduce)»; **Task** «A unit of work that will be sent to one executor». El driver planifica; los *executors* corren las tareas. Trino usa el mismo esquema con otros nombres (https://trino.io/docs/current/overview/concepts.html [L-p]): *coordinator* y *workers*; «stages don't execute on Trino workers», una etapa es «a series of tasks», y las tareas operan sobre **splits**, «sections of a larger data set».

### Mecanismo

- **Dónde se corta una etapa** (E2): dependencias angostas, «each partition of the parent RDD is used by at most one partition of the child RDD», contra anchas, «multiple child partitions may depend on it». «Each stage contains as many pipelined transformations with narrow dependencies as possible. The boundaries of the stages are the shuffle operations required for wide dependencies, or any already computed partitions…».
- **Shuffle** (E3): «Spark's mechanism for re-distributing data so that it's grouped differently across partitions. This typically involves copying data across executors and machines». Es caro «since it involves disk I/O, data serialization, and network I/O». Implementación: «results from individual map tasks are kept in memory until they can't fit. Then, these are sorted based on the target partition and written to a single file. On the reduce side, tasks read the relevant sorted blocks». «Shuffle also generates a large number of intermediate files on disk» y se conservan mientras se usen los RDD.
- **Cuántas particiones**: `spark.sql.shuffle.partitions` = **200** por defecto (E7). Para RDD, «In general, we recommend 2-3 tasks per CPU core» (E8). MapReduce (E1): M tal que cada tarea lea «roughly 16 MB to 64 MB», R «a small multiple» de las máquinas; «We often perform MapReduce computations with M = 200,000 and R = 5,000, using 2,000 worker machines».
- **Combinar antes de enviar** (E1 §4.3): el *combiner* hace agregación parcial en el lado map; sirve si la función es conmutativa y asociativa.
- **Volcado a disco (spill)**: E3: «When data does not fit in memory Spark will spill these tables to disk, incurring the additional overhead of disk I/O and increased garbage collection». Memoria (E8): ejecución (shuffles, joins, sorts, agregaciones) y almacenamiento (caché) comparten una región; `spark.memory.fraction` = 0.6 de (heap − 300MB) (E5). Métricas (E6): «Shuffle spill (memory) is the size of the deserialized form… Shuffle spill (disk) is the size of the serialized form of the data on disk» (son el mismo dato medido dos veces, no dos volúmenes: lectura mía).
  - Snowflake (E13): «Performance degrades drastically when a warehouse runs out of memory… memory bytes must "spill" onto local disk storage. If the query requires even more memory, it spills onto remote cloud-provider storage, which results in even worse performance». Remedios: warehouse más grande o procesar en tandas.
  - Trino (E12): por defecto **mata** la consulta que excede `query_max_memory`; con spill puede seguir, pero «may have a longer execution time by orders of magnitude». Y «enabling spill-to-disk does not guarantee execution of all memory intensive queries». **Aviso:** «The spill to disk feature and implementation are a legacy functionality of Trino. Consider using Fault-tolerant execution with the task retry policy».
  - DuckDB (E14): `memory_limit` por defecto «80% of the physical RAM»; `max_temp_directory_size` «90% of the remaining disk space».

### Reintentos y recuperación

- MapReduce (E1): se reejecutan las tareas en curso del nodo caído y también las **map ya terminadas**, «because their output is stored on the local disk(s) of the failed machine»; las reduce terminadas no, porque su salida está en el almacenamiento global.
- Spark (E2): «If a task fails, we re-run it on another node as long as its stage's parents are still available. If some stages have become unavailable (e.g., because an output from the "map side" of a shuffle was lost), we resubmit tasks to compute the missing partitions». El linaje evita replicar datos, pero «in a lineage graph with wide dependencies, a single failed node might cause the loss of some partition from all the ancestors… requiring a complete re-execution» (de ahí los checkpoints).
- Límites (E5): `spark.task.maxFailures` = **4** («Number of continuous failures of any particular task before giving up on the job»); `spark.stage.maxConsecutiveAttempts` = **4**; fetch de shuffle: `spark.shuffle.io.maxRetries` = 3 con `retryWait` 5s, y agotados, «the task will fail with fetch failure».
- **Tareas rezagadas / especulación.** E1 §3.6: *straggler* = «a machine that takes an unusually long time»; al final se lanzan copias de respaldo de lo que queda; sin ellas el sort «takes 44% longer» (§5.4: 1283 s, con todas menos 5 tareas reduce terminadas a los 960 s). Spark: `spark.speculation` **false** por defecto; `multiplier` = 3 veces la mediana y `quantile` = 0.9 (E5). **La especulación no arregla el sesgo** (ver §2).
- Trino (E11): sin tolerancia a fallos, «the query fails and must be run again manually». Con ella, «intermediate exchange data is spooled and can be re-used by another worker». `retry-policy` = `NONE` por defecto; `QUERY` (muchas consultas chicas) o `TASK` (lotes grandes; exige *exchange manager*; «can result in higher latency for short-running queries», se recomienda clúster separado). No todos los conectores la soportan; no reintenta errores del usuario. La historia: Presto, a fines de 2018, «does not have any meaningful built-in fault tolerance for coordinator or worker node crash failures» (https://trino.io/Presto_SQL_on_Everything.pdf [L-p] §G).
- Snowflake, artículo SIGMOD **2016** (https://www.cs.cmu.edu/~15721-f24/papers/Snowflake.pdf [L-p], copia en curso de CMU): «Worker failures are thus easily contained and routinely resolved by retries. Snowflake does not currently perform partial retries though». Estado actual: no verificado.

### Ejecución adaptativa (AQE)

E7: «re-optimizes the query plan in the middle of query execution, based on accurate runtime statistics»; activa por defecto desde Spark 3.2.0. Hace: (a) **fusionar particiones** chicas tras el shuffle (objetivo `advisoryPartitionSizeInBytes` 64 MB); (b) pasar sort-merge a **broadcast** si un lado resulta chico («not as efficient as planning a broadcast hash join in the first place»); (c) pasar a shuffled hash join; (d) **partir particiones sesgadas**. Trampa: `coalescePartitions.parallelismFirst` = true hace que Spark **ignore** el objetivo de 64 MB y solo respete el mínimo de 1 MB; recomiendan ponerlo en false en un clúster ocupado. Las fronteras de shuffle son donde hay estadísticas reales (lectura mía apoyada en E7 «coalesces… based on the map output statistics»). Dremel hace lo mismo: «the query execution plan can dynamically change during runtime based on the statistics collected» (E10). Flink tiene *Adaptive Batch Execution* (https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/adaptive_batch/ [L-p]): paralelismo automático, broadcast adaptativo y skew join adaptativo.

### Ejemplo concreto (construido; aritmética mía)

`SELECT pais, sum(importe) FROM ventas GROUP BY pais`, 1 TB en bloques de 128 MB (`spark.sql.files.maxPartitionBytes` = 128 MB, E7): ~8.000 tareas en la etapa 1 (leer, filtrar, agregar parcial); shuffle por `pais`; etapa 2 con 200 particiones; con 200 países a lo sumo 200 tienen datos y AQE las fusiona. El agregado parcial hace que viajen pocas filas. Si en cambio es `count(DISTINCT usuario)`, el parcial reduce mucho menos.

### Qué se gana y qué se paga; escalas

- Materializar el shuffle en disco compra recuperación barata a cambio de latencia; transmitirlo en memoria, lo contrario. E9: «Some frameworks such as Presto and Flink streaming materialize intermediate shuffle data in memory for low latency needs, while others such as Spark and Flink batch materialize it on local disks for better fault-tolerance».
- El shuffle crece cuadráticamente en conexiones: Dremel habla de «the quadratic scaling characteristics of shuffle operations as the number of data producers and consumers grew» y lo desacopló en una capa propia: latencia «by an order of magnitude» menor y shuffles un orden de magnitud más grandes (E10). El resultado del shuffle hace de checkpoint y permite apropiar workers.
- A escala LinkedIn, el problema son las lecturas chicas: «The average block size in LinkedIn's Spark clusters is only around 10s of KBs»; Magnet (push-merge shuffle) redujo «nearly 30%» el tiempo de sus jobs (E9).
- Para quitar executores sin perder shuffle: servicio de shuffle externo, *shuffle tracking* o *decommission*; en Kubernetes «Spark on K8s doesn't yet support the external shuffle service» (https://spark.apache.org/docs/latest/job-scheduling.html [L-p]).

### Cómo falla y cómo se diagnostica

Orden práctico (lectura mía sobre E6): UI de Spark → etapa lenta → *Summary metrics*: comparar **mediana contra máximo** de duración, *shuffle read size/records*, *spill*, *GC time*, *fetch wait time*. Máximo ≫ mediana en bytes = sesgo; en tiempo pero no en bytes = máquina lenta; spill en todas = particiones muy grandes o poca memoria; GC alto = presión de memoria; *fetch wait* alto = red o disco del lado que sirve. Para terminadas, el History Server (puerto 18080, requiere event logs): https://spark.apache.org/docs/latest/monitoring.html [L-p]. OOM en reduce (E8): «the working set of one of your tasks… was too large. …The simplest fix here is to increase the level of parallelism».

**Con qué se confunde:** *stage* de Spark con paso del pipeline del orquestador; *task* con partición o con core; spill con falta de disco; reintento de tarea (no visible al usuario, asume salida reemplazable) con reintento del job (puede duplicar efectos: enlazar `reproceso-de-datos`).

**Recurso canónico:** E2, §4-5 (dependencias angostas/anchas, etapas, recuperación; fijarse en la Figura 5 y en por qué una dependencia ancha encarece la falla). Complemento: E1 §3 y §3.6, se lee en una hora y explica el porqué de todo lo demás.

---

## 2. sesgo-de-datos

### Fuentes

| # | Fuente | Tipo | A P E U | R | Marca |
|---|---|---|---|---|---|
| S1 | DeWitt, Naughton, Schneider, Seshadri, *Practical Skew Handling in Parallel Joins*, VLDB 1992: https://www.vldb.org/conf/1992/P027.PDF | 1ª | 3 3 2 3 | — | [L-p] resumen, §2, trabajos relacionados |
| S2 | Kwon et al., *SkewTune*, SIGMOD 2012: https://homes.cs.washington.edu/~magda/papers/kwon-sigmod12.pdf | 1ª | 3 3 2 3 | — | [L-p] abstract e introducción |
| S3 | Spark SQL Tuning, «Optimizing Skew Join» (URL en E7) | 1ª | 3 2 1 2 | 3 | [L] |
| S4 | Código `OptimizeSkewedJoin.scala`: https://raw.githubusercontent.com/apache/spark/master/sql/core/src/main/scala/org/apache/spark/sql/execution/adaptive/OptimizeSkewedJoin.scala y `ShuffledJoin.scala`: https://raw.githubusercontent.com/apache/spark/master/sql/core/src/main/scala/org/apache/spark/sql/execution/joins/ShuffledJoin.scala (rama master) | 1ª | 3 3 2 3 | 3 | [L-p] |
| S5 | AWS, EMR Best Practices, Data Skew: https://aws.github.io/aws-emr-best-practices/docs/bestpractices/Applications/Spark/data_skew/ | 2ª (PI) | 2 2 3 2 | 2 | [L] |
| S6 | UK ONS, Salted Joins: https://best-practice-and-impact.github.io/ons-spark/spark-concepts/salted-joins.html | 2ª | 2 2 3 2 | 2 | [L-p] |
| S7 | Flink, Table tuning (mini-batch, local-global, split distinct): https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/tuning/ | 1ª | 3 2 3 3 | 3 | [L] secciones citadas |
| S8 | Google SRE Book, cap. 25: https://sre.google/sre-book/data-processing-pipelines/ | 1ª práctica | 3 2 1 2 | 1 | [L-p] |

### Qué es

S2: cuando hay sesgo, «some partitions of an operation take significantly longer to process their input data than others, slowing down the entire computation». Dos tipos: distribución desigual de datos entre particiones, y porciones que **tardan más en procesarse** con el mismo volumen. S1 (citando a Walton et al.) separa: sesgo de valores del atributo (está en el dato) y sesgo de partición, que incluye *tuple placement*, *selectivity*, *redistribution skew* («Nodes may receive different numbers of tuples when they are redistributed») y ***join product skew*** (selectividad distinta por nodo: entradas parejas, salidas desparejas). SRE (S8): «in a workload that is partitioned by customer… Because the customer is the point of indivisibility, end-to-end runtime is thus capped to the runtime of the largest customer».

### Mecanismo

Hash de la clave → todas las filas de un valor van a la misma partición. S1: la redistribución por hash «is vulnerable to the presence of skew… load imbalances… will swamp any of the gains due to parallelism». Más particiones separan claves distintas que chocaban, pero **no parten una clave** (Flink adaptive batch, sobre el balanceo automático: «When the data for a single key far exceeds the data for other keys, hotspots may still occur… for the correctness of the data, we cannot split the data for this key»).

### Diagnóstico (ejemplo)

Síntoma del alcance: 199 de 200 tareas en 30 s y una en 40 min (ejemplo mío). 1) En la UI, máximo contra mediana de *shuffle read size/records* (E6). 2) Contar por clave: `GROUP BY clave ORDER BY count(*) DESC LIMIT 20`, **incluyendo NULL** y centinelas (`0`, `-1`, `'unknown'`). S5 muestra un caso de UI con una tarea procesando «25 times more data than other tasks». 3) Si los bytes son parejos pero la salida explota, es *join product skew* (Snowflake lo llama «exploding joins», Query Profile: https://docs.snowflake.com/en/user-guide/ui-snowsight-activity [L-p]). BigQuery expone un *insight* `partition_skew` por etapa: https://docs.cloud.google.com/bigquery/docs/query-insights [L-p].

### Remedios

1. **Arreglar el dato**: filtrar o separar NULL y centinelas. NULL no iguala NULL en `=` (https://spark.apache.org/docs/latest/sql-ref-null-semantics.html [L-p]), así que en un inner join esas filas no cruzan; en outer joins deben conservarse y pueden amontonarse. Spark 4.3.0 agrega, opcional, `spark.sql.shuffle.spreadNullJoinKeys.enabled` «spreading of NULL outer join keys… across shuffle partitions to avoid skew» (SPARK-56903, https://spark.apache.org/releases/spark-release-4-3-0.html [L-p]).
2. **Difundir** el lado chico: sin shuffle del grande, no hay partición pesada (S6: «this issue will not occur if the smaller DataFrame is able to be broadcast»).
3. **AQE skew join** (S3): «dynamically handles skew in sort-merge join by splitting (and replicating if needed) skewed tasks». Una partición es sesgada si supera **5.0 × la mediana** *y además* **256MB**. Límites verificados en S4: el código trata `SortMergeJoinExec` y `ShuffledHashJoinExec` (**discrepa con la doc**, que solo nombra sort-merge); replicar el lado derecho solo vale para inner, left outer, left semi/anti; replicar el izquierdo solo para inner y right outer. **FULL OUTER no se puede partir.** Si arreglarlo exige un shuffle extra, no lo hace salvo `forceOptimizeSkewedJoin`. No actúa sobre agregaciones ni ventanas (lectura de S3: la función se define solo para joins; para `REBALANCE` hay `optimizeSkewsInRebalancePartitions`). Flink publica la misma tabla: FullOuter ❌/❌, LeftOuter solo parte la izquierda (adaptive batch; requiere paralelismo automático).
   - Consecuencia: un caso de 200 MB en una partición con mediana de 1 MB **no se considera sesgado** (deducción mía de los umbrales).
4. **Salado (salting)**: agregar un sufijo aleatorio a la clave en el lado grande y **replicar** el chico por cada valor de sal; en agregaciones, agregar en dos fases (por `clave, sal` y después por `clave`) (S5 da código). Costo (S5): «creating numerous tiny tasks for non-skewed keys»; *isolated salting*: salar solo las claves calientes (conviene «If 80% or more data has a single value»). S6 tiene ejemplo reproducible: 10^7 filas, 99% en la clave «E».
5. **Agregación local-global** (S7, Flink SQL): «Local-Global is proposed to solve data skew problem by dividing a group aggregation into two stages… similar to Combine + Reduce». Depende de mini-batch (p. ej. `allow-latency` 5 s): cambia latencia por caudal. Para `COUNT(DISTINCT)` no alcanza: *split distinct* reparte por `HASH_CODE(distinct_key) % 1024`.
6. **Separar claves calientes** y unir los resultados (S5, *isolated broadcast join*).
7. **Ventanas** (`OVER (PARTITION BY k)`): la clave caliente entera va a una tarea; S5 aclara que partir por hash de la propia clave «will still send all the skewed keys to a single task», evita OOM pero no el sesgo. (Ojo: el ejemplo de S5 con `cast(l_orderkey)%4 = 1..4` pierde el resto 0; no copiarlo.)

### Qué no sirve

- Especulación: S2, «speculative execution… is ineffective because the speculative tasks execute the same code on the same data and therefore do not complete in any less time».
- Más máquinas (una tarea usa un core: S5 «one task uses only one vCPU»); `repartition()` antes de un sort-merge join, porque el join vuelve a redistribuir por la clave (S6).
- Matar y relanzar: S8 describe que la respuesta «por defecto» a un *hanging chunk* empeora las cosas porque sin checkpoint se rehace todo.

**Discrepancia útil:** S1 (1992) sostiene que hay «little or no empirical evidence that extreme degrees of skew occur commonly in practice» y que no conviene penalizar el caso normal; el fleet de Redshift (2024, §5 abajo) reporta colas largas «in essentially all dimensions» y sesgo de datos «high» contra «low» en TPC. No miden lo mismo; presentarlas como lo que son.

**Con qué se confunde:** con nodo lento (bytes parejos); con particionado de tabla en disco o archivos chicos (enlazar `Tablas-abiertas`); con partición caliente en un log (Eventos) o en una base repartida (`Arquitectura/.../particionado`); con los sesgos estadísticos de `Datos/Estadistica/sesgos.md` (homonimia: conviene aclararla).

**Recurso canónico:** S3 más S5 para la práctica; para entender el problema, S1 §2 (fijarse en los cuatro tipos) y la Figura 1 de S2 (línea de tiempo de tareas).

---

## 3. union-distribuida

### Fuentes

| # | Fuente | Tipo | A P E U | R | Marca |
|---|---|---|---|---|---|
| J1 | Blanas et al., *A Comparison of Join Algorithms for Log Processing in MapReduce*, SIGMOD 2010: https://pages.cs.wisc.edu/~jignesh/publ/hadoopjoin.pdf | 1ª | 3 3 3 3 | 1 | [L-p] §3, §4 y árbol de decisión |
| J2 | Spark SQL Tuning (E7) y Join Hints: https://spark.apache.org/docs/latest/sql-ref-syntax-qry-select-hints.html | 1ª | 3 2 3 2 | 3 | [L] |
| J3 | Trino, Cost-based optimizations: https://trino.io/docs/current/optimizer/cost-based-optimizations.html | 1ª | 3 2 2 3 | 3 | [L] |
| J4 | Trino, Dynamic filtering: https://trino.io/docs/current/admin/dynamic-filtering.html | 1ª | 3 2 3 2 | 3 | [L] primera parte |
| J5 | Flink, Adaptive Batch, «Adaptive Broadcast Join» | 1ª | 3 2 2 2 | 3 | [L] sección |
| J6 | Código Spark `joins.scala`: https://raw.githubusercontent.com/apache/spark/master/sql/catalyst/src/main/scala/org/apache/spark/sql/catalyst/optimizer/joins.scala | 1ª | 3 2 1 3 | 3 | [L-p] |

### Qué y cómo

Para unir por clave, las filas que coinciden deben estar en la misma máquina. Dos caminos (J3): **Partitioned** (redistribución): «each node… builds a hash table from only a fraction of the data», exige «redistributing both tables using a hash of the join key»; **Broadcast** (difusión): «each node… builds a hash table from all the data. The data is replicated to each node». La tabla que va al hash es el lado de construcción (*build*), la otra, el de sondeo (*probe*). «Partitioned joins… can be much slower than broadcast joins, but they allow much larger joins overall. Broadcast joins… require that the tables on the build side of the join **after filtering** fit in memory on each node».

Algoritmos tras redistribuir: **sort-merge** (ordenar ambos lados y fusionar; aguanta mejor lo que no entra en memoria: lectura mía) y **shuffled hash**. Sin igualdad en la condición: bucle anidado difundido (J2: «broadcast hash join or broadcast nested loop join depending on whether there is any equi-join key»); `SHUFFLE_REPLICATE_NL` es el producto cartesiano.

### Ejemplo y regla de decisión

J1 (100 nodos, Hadoop): difundir R si «the network cost of broadcasting table R to every node is less expensive than transferring both R and projected L». Aritmética mía: con N nodos, difundir mueve ≈ |R|·N; redistribuir ≈ |R|+|L|. Con R = 50 MB, L = 500 GB, N = 100: 5 GB contra ~500 GB. Con R = 20 GB, además no entra en memoria.

### Umbrales (volátil)

- Spark: `autoBroadcastJoinThreshold` = **10 MB**; -1 lo desactiva; `broadcastTimeout` 300 s (J2). El *hint* `BROADCAST` se prioriza «even if the size… is above the configuration», pero no está garantizado.
- Trino: tamaño replicado máximo «By default… capped to **100MB**» (`join-max-broadcast-table-size`); con estadísticas ausentes, el orden cae a `ELIMINATE_CROSS_JOINS`. Sin optimizador por costo, «loads the right-most table of the join into memory as the build side».
- Son defaults de 2026 en dos motores con supuestos distintos; no presentarlos como regla.

### Qué lado se puede difundir (J6)

`canBuildBroadcastLeft`: inner y right outer. `canBuildBroadcastRight`: inner, left outer, left single, left semi, left anti, existence. Es decir, **no se puede difundir el lado que se preserva** en un outer, y en FULL OUTER ninguno. Flink aplica restricciones análogas por tipo de join (J5).

### Evitar el shuffle o achicarlo

- **Datos ya co-particionados**: en RDD, un join entre padres con el mismo particionador no genera shuffle (E2). Spark *Storage Partition Join* (E7): con tablas particionadas igual (ejemplo con Iceberg, `PARTITIONED BY (dep, bucket(8, id))`) el plan pierde los nodos `Exchange`; requiere varias configuraciones. Buen ejemplo de `EXPLAIN` antes y después.
- **Filtros dinámicos** (J4): Trino junta los valores de la dimensión filtrada y los empuja al escaneo de la tabla de hechos; con Hive, *dynamic partition pruning*.
- **Semi-join**: filtrar R por las claves que aparecen en L; en J1 «was never the best algorithm» en el caso sin preprocesar (su costo de escaneo extra anulaba la ganancia).

### Cómo falla y diagnóstico

- Estadísticas viejas o ausentes → se difunde algo enorme: Flink (J5): «if a large table is mistakenly classified as small… may fail due to an Out of Memory error». Spark (E7): «Missing or inaccurate statistics will hinder Spark's ability to select an optimal plan»; inspeccionar con `DESCRIBE EXTENDED`, `EXPLAIN COST`, y en la UI `Statistics(..., isRuntime=true)`.
- Timeout de broadcast (300 s).
- Claves duplicadas en el lado «dimensión» → multiplica filas (enlazar modelado dimensional).
- Diagnóstico: en el plan, buscar `BroadcastHashJoin`, `SortMergeJoin`, `ShuffledHashJoin`, `BroadcastNestedLoopJoin`, `Exchange`; en Trino `Distribution: REPLICATED` contra particionado.

**Con qué se confunde:** *broadcast join* con *broadcast variable*; unión (join) con `UNION` (**el nombre del componente puede confundir**: «union-distribuida» se lee como `UNION`; sugiero `join-distribuido` o titular «unión (join) distribuida»); con los algoritmos de unión dentro de un nodo (van al optimizador en Bases de datos).

**Recurso canónico:** J3, sección «Join distribution selection» (una pantalla, definición limpia). Para ir a fondo J1 §3 y su árbol de decisión (Figura 9), sabiendo que es MapReduce de 2010.

---

## 4. lote-o-flujo

No repetir lo de `ingesta.md`: acá la decisión, los modelos y el costo de operar.

### Fuentes

| # | Fuente | Tipo | A P E U | R | Marca |
|---|---|---|---|---|---|
| L1 | Akidau et al., *The Dataflow Model*, PVLDB 8(12) 2015: https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf | 1ª (PI: Google) | 3 3 3 3 | — | [L-p] §1, §2.3 |
| L2 | Akidau, *Streaming 101*, 2015-08-05: https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/ | práctica reconocida | 3 2 2 3 | 1 | [L-p] definiciones y Lambda |
| L3 | Kreps, *Questioning the Lambda Architecture*, 2014-07-02: https://www.oreilly.com/radar/questioning-the-lambda-architecture/ | 1ª de la posición | 3 2 2 3 | 1 | [L] |
| L4 | Marz, *How to beat the CAP theorem*, 2011: https://nathanmarz.com/blog/how-to-beat-the-cap-theorem.html | 1ª de la posición | 3 2 2 3 | 1 | [L-p] |
| L5 | Google SRE Book, cap. 25 (URL en S8) | 1ª práctica | 3 2 2 3 | 1 | [L-p] |
| L6 | SRE Workbook, Data Processing: https://sre.google/workbook/data-processing/ | 1ª práctica | 3 2 3 2 | 2 | [L-p] |
| L7 | Spark, Structured Streaming: overview https://spark.apache.org/docs/latest/streaming/index.html ; triggers https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html ; Real-time Mode https://spark.apache.org/docs/latest/streaming/real-time-mode.html ; Continuous https://spark.apache.org/docs/latest/streaming/performance-tips.html | 1ª | 3 3 3 3 | 3 | [L] RTM inicio; resto [L-p] |
| L8 | Flink, Execution Mode: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/execution_mode/ | 1ª | 3 2 2 2 | 3 | [L-p] |
| L9 | Snowflake, Dynamic table target lag: https://docs.snowflake.com/en/user-guide/dynamic-tables/target-lag | 1ª (PI) | 3 2 3 2 | 3 | [L-p] |
| L10 | BigQuery, continuous queries: https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction | 1ª (PI) | 3 1 1 2 | 3 | [L-p] limitaciones |
| L11 | Palantir Foundry, Streaming vs batch: https://www.palantir.com/docs/foundry/building-pipelines/stream-vs-batch | 2ª (PI) | 2 1 1 1 | 2 | [L-p] |
| L12 | A. Merced, dev.to, 2026-02-25: https://dev.to/alexmercedcoder/batch-vs-streaming-choose-the-right-processing-model-hc6 | práctica (PI probable: autor ligado a un proveedor, no verificado) | 1 1 2 1 | 3 | [L-p] |

### Definiciones que ordenan la discusión (L2)

Separar el dato del motor: «**Unbounded data**: A type of ever-growing, essentially infinite data set» contra *bounded*; *streaming* = «a type of data processing engine that is designed with infinite data sets in mind. Nothing more. (…this definition includes both true streaming and micro-batch implementations.)». «repeated runs of batch engines have been used to process unbounded data since batch systems were first conceived». Tiempos: «Event time, which is the time at which events actually occurred. Processing time… observed in the system».

### Modelo Dataflow (L1)

Tesis: dejar de esperar que el dato esté completo: «we will never know if or when we have seen all of our data»; elegir en los ejes «correctness, latency, and cost». Cuatro preguntas: «**What** results are being computed. **Where** in event time they are being computed. **When** in processing time they are materialized. **How** earlier results relate to later refinements». Disparadores y tres modos: *Discarding*, *Accumulating*, *Accumulating & Retracting*. Los *watermarks* solos no alcanzan: «sometimes too fast» (llegan tardíos) y «sometimes too slow» (un dato lento frena todo). Y «batch, micro-batch, and streaming systems can all provide equal levels of correctness» si están bien construidos; difieren en latencia y costo. Ejemplo del paper: facturar anuncios por video visto, con vistas offline. Detalle de ventanas: a `Eventos/tiempo-de-evento`.

Flink en la práctica (L8): el mismo programa acotado «will produce the same final results regardless of the configured execution mode»; «you should be using BATCH execution mode when your program is bounded because this will be more efficient». En STREAMING emite actualizaciones incrementales.

### Latencia útil y el continuo de opciones

No encontré fuente primaria que defina «latencia útil» (hueco). Lo que hay:
- L11: «streaming is used for workflows that require low end-to-end latency. For use cases that can tolerate **more than ten minutes** of latency, incremental or standard batch datasets may also be suitable».
- L12: «how fresh does the data actually need to be, and what are we willing to pay for that freshness?»; «Same tools, shorter intervals».
- L9: frescura declarada: «Target lag is a staleness target, not a refresh interval»; «best-effort, not a guarantee»; «**The minimum target lag is 60 seconds**»; si los refrescos tardan más que el objetivo, el atraso lo excede.
- Spark (L7), de menos a más:
  1. `AvailableNow`: procesa todo lo disponible y **termina**; el *one-time* (deprecado) «may lead to significant cost savings». Es lote programado **con** el estado y los offsets del streaming. Clave para «reprocesar y apagar».
  2. Microlote a intervalo fijo (si un lote se pasa, el siguiente arranca al terminar; sin datos no arranca).
  3. Microlote por defecto: latencias «as low as **100 milliseconds**» con exactamente-una-vez.
  4. **Real-time Mode** (desde 4.1.0): tareas largas, latencia «often a few milliseconds»; en 4.3.0, *stateful* ~100 ms. Requiere output `update`, un core por partición retenido, «Run a single Real-time query per cluster»; exactamente-una-vez de **procesamiento**, «End-to-end delivery depends on the sink… The built-in Kafka sink provides at-least-once».
  5. Continuous Processing: «[Experimental]», ~1 ms, at-least-once, sin agregaciones, sin reintentos automáticos.
  - **Discrepancia interna de la doc:** la portada de Structured Streaming todavía presenta Continuous como «a new low-latency processing mode» (desde 2.3) y no menciona Real-time Mode, que la nota 4.3.0 saca de experimental (SPARK-57281).
- BigQuery continuous queries (L10): exige reserva Enterprise/Enterprise Plus de tipo CONTINUOUS, sin facturación on-demand, y la reserva limitada a 500 slots: ejemplo de que «tiempo real» cambia el modelo de costo.

### Lambda y Kappa

- **Lambda** (L4): datos inmutables y *master dataset* append-only; capa batch que recalcula todo; capa *realtime* que cubre las últimas horas; la consulta fusiona ambas. El argumento fuerte es la **tolerancia a errores humanos**: «fix the bug, deploy the fixed version, and recompute everything from the master dataset».
- **Crítica** (L3): «maintaining code that needs to produce the same result in two complex distributed systems is exactly as painful as it seems like it would be»; «the operational burden of running and debugging two systems is going to be very high». Reconoce como mérito retener la entrada y plantear el reproceso.
- **Kappa** (L3): retener el log (si querés reprocesar 30 días, retención de 30 días); ante cambio de código, lanzar una segunda instancia desde el principio hacia una **tabla nueva**; al alcanzar, apuntar los lectores ahí. Costo: «temporarily having 2x the storage space in the output database». «in cases where simplicity is important, consider this approach». Responde en parte la pregunta de reproceso del alcance (enlazar `reproceso-de-datos`).
- L2 coincide («maintaining a Lambda system is a hassle») y es parte del mismo bando; L1 dice que Lambda logra muchos requisitos pero falla en simplicidad, y que no resuelve la completitud: solo da una estimación rápida hasta que corre el lote (cuyo resultado «is only correct if input data is complete by the time the batch job runs»).
- Lectura mía: Kappa supone que el log retiene lo necesario y que el motor reprocesa rápido; con años de historia suele leerse de almacenamiento de objetos (no verificado).

### Costo operativo y cómo falla

- Streaming: estado que crece, checkpoints, *backpressure*, despliegue de un proceso que nunca termina. Flink (https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/monitoring/back_pressure/ [L]): aviso de *back pressure* = la tarea produce más rápido de lo que consume el de abajo; métricas `busy/idle/backPressuredTimeMsPerSecond` que suman ~1000 ms; HIGH si > 50%.
- **Posición contraria a «el lote es lo simple»** (L5): «the collective SRE experience has been that the periodic pipeline model is **fragile**»: plazos excedidos, recursos agotados, trozos colgados, *thundering herd*, patrones de carga Moiré, y al subir la frecuencia hay un piso de latencia: «Reducing the job execution interval below this effective lower bound simply results in undesirable behavior», p. ej. corridas que se apilan. «Continuous pipelines do not share these problems». Contexto: Google, gran escala, y el capítulo promueve su sistema Workflow. Frente a L11/L12 (lote más simple de recuperar y probar; L12: «A batch job fails at 3 AM. You fix the bug, rerun…»), son dos posiciones; presentar ambas.
- L6: el pipeline necesita SLO de frescura y corrección, checkpoint y manejo de *hotspots*; «you don't need "exactly once" semantics if your work units are idempotent».

### Cuándo NO hace falta tiempo real (síntesis; lectura mía sobre L9, L11, L12, L5)

Preguntas en orden: ¿quién actúa sobre el dato y cada cuánto? ¿qué se pierde si llega 1 h tarde? ¿la fuente misma se actualiza en continuo? ¿la respuesta necesita cerrar un período (facturación diaria)? ¿hay guardia 24×7 para un proceso continuo? Si el tablero se mira a la mañana: lote. Minutos: lote incremental / `AvailableNow` / tabla con *target lag*. Segundos y una máquina decide (fraude, alertas: los casos que nombra la doc de Real-time Mode): continuo.

**Con qué se confunde:** streaming con baja latencia; streaming con Kafka; CDC (cómo llega el dato) con procesar en continuo; tiempo real «duro» de sistemas embebidos.

**Recurso canónico:** L2 (parte 1) para el vocabulario y L3 para la decisión de arquitectura; L1 §1 y §2.3 para las cuatro preguntas.

---

## 5. Ficha: motores-de-procesamiento

### Versiones vigentes al 2026-12-26

| Motor | Versión | Fecha | Fuente viva [L] |
|---|---|---|---|
| Apache Spark | **4.3.0** (mantenimiento: 4.2.1 y 4.1.4 del 2026-10-27; 3.5.10 del 2026-11-22) | 2026-10-30 | https://spark.apache.org/news/index.html y https://spark.apache.org/releases/spark-release-4-3-0.html |
| Apache Flink | **2.4.0** (2.3.1 y 1.20.6 del 2026-12-05) | anuncio 2026-12-22 | https://flink.apache.org/downloads/ y https://flink.apache.org/posts/ |
| Trino | **484** | 2026-10-15 | https://trino.io/docs/current/release.html |
| DuckDB | **2.0.1 LTS** (2.0.0: 2026-10-21; próxima 2.0.2 prevista 2027-01-13) | 2026-11-20 | https://duckdb.org/release_calendar |
| Snowflake | sin versión que se elija; último release de servidor listado **10.44** (2026-12-04 a 12-09) | | https://docs.snowflake.com/en/release-notes/new-features |
| BigQuery | servicio continuo; última nota vista 2026-12-18 | | https://docs.cloud.google.com/bigquery/docs/release-notes |

Spark anuncia en 4.3.0 el inicio de «a quarterly feature-release cadence»: esta tabla envejece en meses.

### Modelo de ejecución

| Motor | Cómo ejecuta | Falla y memoria | Para qué (lectura mía) |
|---|---|---|---|
| Spark | driver + executors; etapas separadas por shuffle materializado en disco local; AQE; streaming en microlotes (y Real-time Mode con shuffle *pipelined*) | reintenta tareas y etapas por linaje; spill | lotes grandes y ETL; también streaming |
| Trino | coordinator + workers (JVM); «parallel across multiple servers»; *pipelined*, joins hash en memoria; consulta **fuentes externas** por conectores | por defecto la consulta falla entera; FTE con `QUERY`/`TASK` y *spooling*; spill «legacy» | SQL interactivo y federado; con FTE, lotes |
| Flink | JobManager + TaskManagers con *slots*; operadores encadenados que intercambian flujos; modos STREAMING y BATCH; scheduler adaptativo en lote | checkpoints (streaming); en BATCH sin checkpoints | flujo con estado y baja latencia |
| DuckDB | **en proceso**, una máquina, motor «columnar-vectorized» (https://duckdb.org/why_duckdb); desde 1.5.3 protocolo Quack cliente-servidor, pulido en 2.0 | *out-of-core* para GROUP BY, JOIN, ORDER BY y ventanas | análisis local, pruebas, ETL de un nodo |
| Snowflake | almacenamiento en objetos + *virtual warehouses* (clústeres efímeros); motor «columnar, vectorized, and push-based»; *file stealing* (artículo 2016) | spill a disco local y luego remoto | warehouse administrado |
| BigQuery (Dremel) | almacenamiento y shuffle desagregados, plan en etapas que cambia en ejecución, 1 a miles de workers (artículo 2020) | shuffle como checkpoint; con cuota de shuffle excedida vuelca a disco | warehouse serverless |

Fuentes de la tabla: Spark E2/E7/L7; Trino J3, E11, E12 y https://trino.io/docs/current/overview/concepts.html; Flink https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/flink-architecture/ [L] y L8; DuckDB https://duckdb.org/2026/10/21/announcing-duckdb-200 [L-p] y https://duckdb.org/docs/2.0/guides/performance/how_to_tune_workloads.html [L-p]; Snowflake artículo SIGMOD 2016; BigQuery E10 y https://docs.cloud.google.com/bigquery/docs/query-insights (dice que si se excede la cuota, «shuffle memory can spill to disk and cause query performance to slow dramatically»).

Límites de DuckDB (doc 2.0): «If multiple blocking operators appear in the same query, DuckDB may still throw an out-of-memory exception»; `string_agg()` y agregados con orden no vuelcan.

### Cuándo no hace falta un motor distribuido (evidencia)

- McSherry, Isard, Murray, *Scalability! But at what COST?*, HotOS 2015, https://www.usenix.org/system/files/conference/hotos15/hotos15-paper-mcsherry.pdf, 1ª, A3 P2 E3 U3 [L-p]: métrica COST = «Configuration that Outperforms a Single Thread»; «many published systems have unbounded COST». **Alcance: procesamiento de grafos**, no generalizar a SQL.
- van Renen et al., *Why TPC Is Not Enough* (flota de Amazon Redshift), PVLDB 17(11) 2024, https://www.vldb.org/pvldb/vol17/p3694-saxena.pdf, 1ª (PI: AWS), A3 P3 E3 U3 [L-p]: tiempo de consulta p50 **0.1 s**, p90 1.8 s, p99 26.1 s, p99.9 203.0 s; memoria p50 0.6 GB, p99.9 250.6 GB; «less than 0.1 % of queries run longer than an 1 h, they take up ≈25 % of all resources». También: cargas con muchas escrituras y muy repetitivas.
- Tigani, *Big Data is Dead* (MotherDuck), https://motherduck.com/blog/big-data-is-dead/, PI fuerte, A2 P2 E2 U2 [L-p]: «90% of queries processed less than 100 MB of data» (BigQuery, clientes de más de USD 1000/año, sin datos publicados: «I can't share any numbers directly»). El texto habla de 2023; el metadato de la página dice 2026-07-07 (discrepancia).
- Van juntas: la mayoría de las consultas son chicas, pero la cola existe y consume los recursos.

**Criterio de decisión propuesto (lectura mía):** 1) ¿entra en una máquina grande con su historia de crecimiento? DuckDB o la base que ya hay; 2) ¿SQL y sin ganas de operar? warehouse administrado; 3) ¿SQL sobre varias fuentes/tablas abiertas? Trino; 4) ¿transformaciones pesadas con código, TB, mismo motor para lote y microlote? Spark; 5) ¿estado y latencia baja sostenida? Flink.

---

## 6. Huecos y cosas sin verificar

1. **«Latencia útil»**: sin fuente primaria que la defina; ninguna fuente neutral con costo comparado streaming/lote **con números**. No encontré postmortem de una vuelta de streaming a lote (una búsqueda).
2. **Libros de texto abiertos** (Kleppmann, *Streaming Systems*, Özsu-Valduriez): no leídos.
3. *The Tail at Scale* (https://www.barroso.org/publications/TheTailAtScale.pdf): bajado y apenas hojeado [M]; trata latencia de servicios, no usarlo como evidencia de sesgo.
4. Drizzle, MillWheel, Flink IEEE Bulletin 2015 (https://asterios.katsifodimos.com/assets/publications/flink-deb.pdf [M]): no leídos. Checkpoints y barreras de Flink: dejarlos a Eventos.
5. Trino ante **sesgo**: no encontré documentación (rebalanceo de escritores, skew en joins). Hueco.
6. Warehouses: remedios de sesgo propios de Snowflake/BigQuery, ejecución actual de Snowflake (lo citado es 2016), si ya hace reintentos parciales, y **Redshift y Databricks** (modelo de ejecución y versión) no cubiertos.
7. Algoritmo sort-merge contra shuffled hash: sin fuente comparativa; la preferencia descrita es lectura mía.
8. Sobredimensionado de particiones y archivos chicos en la salida: apenas rozado.
9. AQE sobre agregaciones/ventanas sesgadas: la negativa es lectura de la doc; no la encontré escrita como tal en fuente oficial.
10. Código de Spark citado de `master`, no de la etiqueta v4.3.0: verificar antes de publicar.
11. Kubernetes y servicio de shuffle: la frase es de la doc «latest»; los servicios de shuffle remotos de terceros (p. ej. Apache Celeborn) no se investigaron.
12. Fecha exacta del post de Marz y afiliación del autor de L12: no verificadas.

## Corrección posterior (2026-12-26)

- §«Costo operativo y cómo falla»: la cita «Continuous pipelines do not share these problems» (L5, SRE Book, cap. 25) habla de monitoreo, no de la fragilidad general del pipeline periódico. No usarla para comparar lote y flujo en conjunto.
