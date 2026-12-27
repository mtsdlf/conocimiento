---
resumen: >-
  Versiones, modelo de ejecución, comportamiento ante fallas y valores por defecto de seis motores
  que procesan datos (Spark, Trino, Flink, DuckDB, Snowflake y BigQuery), leídos el 2026-12-26.
estado: vigente
estabilidad: volatil
fuentes:
  - "Apache Spark, noticias y notas de la versión 4.3.0, pasajes: https://spark.apache.org/news/index.html y https://spark.apache.org/releases/spark-release-4-3-0.html"
  - "Apache Spark, SQL Performance Tuning, secciones de ejecución adaptativa, shuffle y joins: https://spark.apache.org/docs/latest/sql-performance-tuning.html"
  - "Apache Spark, Configuration, pasajes: https://spark.apache.org/docs/latest/configuration.html"
  - "Apache Spark, código de OptimizeSkewedJoin, etiqueta v4.3.0, pasajes: https://github.com/apache/spark/blob/v4.3.0/sql/core/src/main/scala/org/apache/spark/sql/execution/adaptive/OptimizeSkewedJoin.scala"
  - "Apache Spark, Structured Streaming, portada y triggers, pasajes: https://spark.apache.org/docs/latest/streaming/index.html y https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html"
  - "Apache Spark, Real-time Mode, inicio: https://spark.apache.org/docs/latest/streaming/real-time-mode.html"
  - "Apache Spark, Job Scheduling, pasajes: https://spark.apache.org/docs/latest/job-scheduling.html"
  - "Apache Flink, descargas y anuncios: https://flink.apache.org/downloads/ y https://flink.apache.org/posts/"
  - "Apache Flink, Architecture: https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/flink-architecture/"
  - "Apache Flink, Execution Mode y Adaptive Batch Execution, pasajes: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/execution_mode/ y https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/adaptive_batch/"
  - "Trino, notas de versión: https://trino.io/docs/current/release.html"
  - "Trino, conceptos (pasajes), optimizaciones por costo, tolerancia a fallos y spill: https://trino.io/docs/current/overview/concepts.html, https://trino.io/docs/current/optimizer/cost-based-optimizations.html, https://trino.io/docs/current/admin/fault-tolerant-execution.html y https://trino.io/docs/current/admin/spill.html"
  - "DuckDB, calendario de versiones: https://duckdb.org/release_calendar"
  - "DuckDB, Memory Management (2024): https://duckdb.org/2024/07/09/memory-management"
  - "DuckDB, anuncio de la 2.0.0, Why DuckDB y guía de cargas, pasajes: https://duckdb.org/2026/10/21/announcing-duckdb-200, https://duckdb.org/why_duckdb y https://duckdb.org/docs/2.0/guides/performance/how_to_tune_workloads.html"
  - "Snowflake, novedades y memoria de consultas: https://docs.snowflake.com/en/release-notes/new-features y https://docs.snowflake.com/en/user-guide/performance-query-warehouse-memory"
  - "Snowflake, Dynamic table target lag, pasajes: https://docs.snowflake.com/en/user-guide/dynamic-tables/target-lag"
  - "Dageville y otros, The Snowflake Elastic Data Warehouse (SIGMOD 2016), pasajes, copia en un curso de CMU: https://www.cs.cmu.edu/~15721-f24/papers/Snowflake.pdf"
  - "BigQuery, notas de versión, query insights y continuous queries, pasajes: https://docs.cloud.google.com/bigquery/docs/release-notes, https://docs.cloud.google.com/bigquery/docs/query-insights y https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction"
  - "Melnik y otros, Dremel: A Decade of Interactive SQL Analysis at Web Scale (PVLDB 13(12), 2020), pasajes; autores de Google: https://www.vldb.org/pvldb/vol13/p3461-melnik.pdf"
  - "Apache Iceberg, Multi-Engine Support, tablas de Spark y Flink: https://iceberg.apache.org/multi-engine-support/"
  - "Ingenieria-de-datos/.investigacion/procesamiento.md (secciones 1 a 5)"
aliases: [motores de cómputo, processing engines, Spark, Flink, Trino, DuckDB]
creado: 2026-12-26
revisado: 2026-12-27
---

# Motores de procesamiento

Versiones, modelo de ejecución, comportamiento ante fallas y valores por defecto de seis motores
que procesan datos (Spark, Trino, Flink, DuckDB, Snowflake y BigQuery), leídos el 2026-12-26.

Implementan lo que explican [ejecución distribuida](ejecucion-distribuida.md), [join
distribuido](join-distribuido.md) y [sesgo de datos](sesgo-de-datos.md). Las licencias y los precios están en
[motores analíticos](../../Datos/Modelado-y-almacenamiento/motores-analiticos.md). La decisión de cuántos
motores tener es de [elección de motores](../Arquitectura-de-datos/eleccion-de-motores.md).

## Versiones al 2026-12-26

| Motor | Versión | Fecha | Fuente viva |
|---|---|---|---|
| Spark | 4.3.0; mantenimiento en 4.2.1, 4.1.4 y 3.5.10 | 2026-10-30 | [noticias](https://spark.apache.org/news/index.html) |
| Flink | 2.4.0; mantenimiento en 2.3.1 y 1.20.6 | anuncio del 2026-12-22 | [descargas](https://flink.apache.org/downloads/) |
| Trino | 484 | 2026-10-15 | [notas](https://trino.io/docs/current/release.html) |
| DuckDB | 2.0.1 LTS; la 2.0.2 está prevista para el 2027-01-13 | 2026-11-20 | [calendario](https://duckdb.org/release_calendar) |
| Snowflake | servicio administrado; último release de servidor listado, 10.44 | 2026-12-04 a 12-09 | [novedades](https://docs.snowflake.com/en/release-notes/new-features) |
| BigQuery | servicio administrado, sin versión | última nota vista: 2026-12-18 | [notas](https://docs.cloud.google.com/bigquery/docs/release-notes) |

Spark anunció con la 4.3.0 «a quarterly feature-release cadence», así que su fila envejece rápido.

> [!WARNING]
> Al 2026-12-26, Spark 4.2 y 4.3 y Flink 2.4 no figuran entre las versiones que soporta Iceberg 1.12.0
> ([matriz](https://iceberg.apache.org/multi-engine-support/)). Si vas a usar un [formato de
> tabla](../Tablas-abiertas/formatos-de-tabla-y-catalogos.md), elegí la versión del motor desde la matriz
> del formato.

## Cómo ejecuta cada uno

| Motor | Modelo de ejecución | Si algo falla | Si falta memoria |
|---|---|---|---|
| Spark | un *driver* planifica y los *executors* corren tareas; etapas separadas por un shuffle que se guarda en disco local | reintenta la tarea y rehace las particiones perdidas | vuelca a disco |
| Trino | un *coordinator* y varios *workers*; los datos pasan entre etapas sin guardarse; consulta fuentes externas por conectores | por defecto falla la consulta entera; con tolerancia a fallos reintenta por consulta o por tarea | por defecto mata la consulta; el volcado a disco figura como «legacy» |
| Flink | un *JobManager* y varios *TaskManagers*; operadores que intercambian flujos; modos de flujo y de lote | en flujo vuelve al último [checkpoint](../Eventos/estado-y-checkpoints.md); en lote no usa checkpoints | sin cubrir en el informe |
| DuckDB | dentro del proceso que lo llama, en una máquina; columnar y vectorizado | falla el proceso que lo contiene (lectura de la base) | vuelca al agrupar, unir, ordenar y en ventanas |
| Snowflake | clústeres de cómputo efímeros sobre almacenamiento de objetos (artículo de 2016) | reintenta la consulta; en 2016 no hacía reintentos parciales; estado actual sin verificar | vuelca al disco local y después al remoto |
| BigQuery | almacenamiento y shuffle separados del cómputo; el plan cambia durante la ejecución (artículo de 2020) | el shuffle guardado sirve de punto de recuperación | si se excede la cuota de shuffle, vuelca a disco y se frena |

En DuckDB hay un límite escrito: con varios operadores que acumulan datos en la misma consulta, «may still
throw an out-of-memory exception».

## Valores por defecto que explican un comportamiento

Son de las versiones de arriba, salvo los de DuckDB, que salen de un artículo de 2024 y no se
comprobaron en la 2.0. Sirven para entender qué hizo el motor, no como recomendación.

| Motor | Parámetro | Valor | Qué controla |
|---|---|---|---|
| Spark | `spark.sql.shuffle.partitions` | 200 | particiones de salida de un shuffle |
| Spark | `spark.sql.files.maxPartitionBytes` | 128 MB | tamaño de cada pedazo al leer archivos |
| Spark | `spark.sql.adaptive.advisoryPartitionSizeInBytes` | 64 MB | objetivo al fusionar particiones chicas |
| Spark | `spark.sql.adaptive.coalescePartitions.parallelismFirst` | `true` | ignora el objetivo anterior y respeta solo el mínimo |
| Spark | `spark.sql.autoBroadcastJoinThreshold` | 10 MB | tamaño hasta el que difunde solo; -1 lo apaga |
| Spark | `spark.sql.broadcastTimeout` | 300 s | espera máxima para difundir |
| Spark | `spark.sql.adaptive.skewJoin.skewedPartitionFactor` | 5 | cuántas veces la mediana, para considerarla sesgada |
| Spark | `spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes` | 256 MB | tamaño mínimo, además del factor |
| Spark | `spark.sql.sources.partitionOverwriteMode` | `STATIC` | `INSERT OVERWRITE` borra todas las particiones que cumplen la especificación; `dynamic`, solo las que reciben datos |
| Spark | `spark.task.maxFailures` | 4 | fallas seguidas de una tarea antes de abandonar |
| Spark | `spark.speculation` | `false` | copias de tareas rezagadas |
| Spark | `spark.memory.fraction` | 0,6 de (heap − 300 MB) | memoria para ejecución y caché |
| Trino | `join-max-broadcast-table-size` | 100 MB | tope de la tabla difundida |
| Trino | `retry-policy` | `NONE` | `QUERY` para muchas consultas chicas, `TASK` para lotes grandes |
| DuckDB | `memory_limit` | 80 % de la RAM | tope de memoria (publicado en 2024) |
| DuckDB | `max_temp_directory_size` | 90 % del disco libre | tope del volcado (publicado en 2024) |

Tres consecuencias de esos valores:

- **Una partición de 200 MB con mediana de 1 MB no cuenta como sesgada en Spark.** Cumple el factor y no llega a 256 MB (deducción de la base).
- **Pedir particiones de 64 MB puede no tener efecto**, por `parallelismFirst`. La documentación sugiere ponerlo en `false` en un clúster ocupado.
- **`TASK` en Trino exige un almacén para los datos intermedios** (*exchange manager*), y se recomienda un clúster aparte. No todos los conectores lo soportan.

## El remedio automático del sesgo en joins

| Tipo de join | ¿Puede dividir la izquierda? | ¿Y la derecha? |
|---|---|---|
| inner | sí | sí |
| left outer, left semi, left anti | sí | no |
| right outer | no | sí |
| full outer | no | no |

Sale del código de Spark 4.3.0, para el *sort-merge join* y el *shuffled hash join*. La documentación
nombra solo el primero. Flink publica para lote restricciones análogas: tampoco divide un full outer,
y en un left outer divide solo la izquierda. La 4.3.0 de Spark agregó, como opción,
`spark.sql.shuffle.spreadNullJoinKeys.enabled`, que reparte las claves nulas de un outer join.

> [!NOTE]
> Sin fuente todavía: qué hace Trino ante el sesgo, y qué remedios propios tienen Snowflake y BigQuery.
> BigQuery sí avisa, con el indicador `partition_skew` por etapa.

## Con qué demora puede trabajar cada uno

| Opción | Demora publicada | Condición |
|---|---|---|
| Spark, `AvailableNow` | la del calendario | procesa lo pendiente y termina; conserva por dónde iba |
| Spark, microlotes | desde 100 ms | «exactamente una vez» dentro del motor; lo demás depende del destino |
| Spark, Real-time Mode | a menudo pocos milisegundos | reserva un núcleo por partición; el destino Kafka incluido entrega al menos una vez |
| Spark, Continuous Processing | cerca de 1 ms | experimental, sin agregaciones ni reintentos automáticos |
| Flink, modo de flujo | sin cifra en el informe | tareas siempre activas, con estado y checkpoints |
| Snowflake, tablas dinámicas | desde 60 segundos | es un objetivo, «not a guarantee» |
| BigQuery, consultas continuas | sin cifra en el informe | exige una reserva Enterprise o Enterprise Plus, sin pago por consulta |

Las cifras son de cada proveedor y no están medidas en las mismas condiciones. La documentación de Spark
es despareja: su portada todavía presenta Continuous Processing como lo nuevo y no menciona Real-time
Mode, que dejó de ser experimental en la 4.3.0. Si hace falta esa demora se decide en [lote o
flujo](lote-o-flujo.md).

## Por dónde empezar a elegir

Es un criterio de esta base, sin comparación medida detrás:

1. Si el trabajo entra en una máquina con margen para crecer, DuckDB o la base que ya está.
2. Si es SQL y el equipo no quiere operar clústeres, un warehouse administrado como Snowflake o BigQuery.
3. Si es SQL sobre varias fuentes o tablas abiertas, Trino.
4. Si hay transformaciones pesadas con código, y lote y microlote en el mismo motor, Spark.
5. Si hace falta estado y baja latencia sostenida, Flink.

En Kubernetes conviene revisar un punto antes de activar el escalado automático de Spark: su documentación
dice que ahí «doesn't yet support the external shuffle service». Quitar una máquina puede perder datos
intermedios, y hay que usar otro mecanismo, como el seguimiento del shuffle o el retiro ordenado.

> [!NOTE]
> Sin fuente todavía: el modelo de ejecución y la versión de Redshift y Databricks, y los servicios de
> shuffle remotos de terceros.
