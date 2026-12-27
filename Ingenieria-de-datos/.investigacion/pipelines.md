# Investigación: vertical Pipelines (consultado 2026-12-26)

Marcas: **[L]** leí la sección citada; las citas salen del texto de la página bajado con curl. En páginas largas leí los pasajes alrededor de la cita, no la página entera. **[M]** metadatos o abstract. **[S]** resumen secundario o buscador. Puntaje A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1 a 3); «rec.» = recencia en lo volátil. P = primaria, S = secundaria.

No repetir (ya está en `Datos/`): lote/flujo/CDC en general, ETL/ELT, qué es un DAG y un orquestador, idempotencia en una frase («reemplaza las ventas de ayer»), tests de datos, dimensiones de calidad, linaje. Esas notas dejan la idempotencia y el «incremental pierde filas» como *lectura de la base*, sin fuente: acá hay fuentes para sostenerlos.

Sobre el árbol (detalle al final): la división sirve, pero `carga-incremental` y `reproceso-de-datos` comparten mecanismo (escritura idempotente) y conviene que una sola lo explique.

---

## 1. carga-incremental

### Fuentes
| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Celonis, «The problem with delta loads from transactional systems» https://careers.celonis.com/blog/engineering-problem-with-delta-loads | P (ingeniería, proveedor) | 2/2/3/3 | [L] |
| O. Dudycz, «How Postgres sequences issues can impact your messaging guarantees» (2022) https://event-driven.io/en/ordering_in_postgres_outbox/ | S (practicante) | 2/3/3/3 | [L] |
| Confluent JDBC Source Connector https://docs.confluent.io/kafka-connectors/jdbc/current/source-connector/overview.html | P (proveedor) | 3/2/2/3 | [L] |
| PostgreSQL, funciones de fecha https://www.postgresql.org/docs/current/functions-datetime.html | P | 3/2/1/2 | [L] |
| PostgreSQL MERGE https://www.postgresql.org/docs/current/sql-merge.html | P | 3/3/2/2 | [L] |
| Delta Lake, merge https://docs.delta.io/latest/delta-update.html | P | 3/2/2/2 | [L] |
| dbt, incremental models in depth https://docs.getdbt.com/best-practices/materializations/4-incremental-models | P (proveedor) | 3/2/3/3 rec. | [L] |
| dbt, incremental strategy https://docs.getdbt.com/docs/build/incremental-strategy y microbatch https://docs.getdbt.com/docs/build/incremental-microbatch | P (proveedor) | 3/2/3/2 rec. | [L] |
| Airbyte, incremental append https://docs.airbyte.com/platform/using-airbyte/core-concepts/sync-modes/incremental-append | P (proveedor) | 2/2/3/2 rec. | [L] |
| Debezium, features https://debezium.io/documentation/reference/stable/features.html | P | 3/1/1/1 | [L] |
| dbt, hard_deletes https://docs.getdbt.com/reference/resource-configs/hard-deletes | P (proveedor) | 3/2/2/2 | [L] |
| Andreakis y Papapanagiotou, DBLog (Netflix, 2020) https://arxiv.org/pdf/2010.12597 | P (paper) | 3/3/2/3 | [L] intro y algoritmo |
| Debezium, signalling / incremental snapshots https://debezium.io/documentation/reference/stable/configuration/signalling.html | P | 3/2/2/2 rec. | [L] |
| Akidau et al., The Dataflow Model, VLDB 2015 https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf | P (paper) | 3/3/2/3 | [L] pasajes |
| PostgreSQL, config de replicación https://www.postgresql.org/docs/current/runtime-config-replication.html | P | 3/2/1/1 | [L] |

### Mecanismo y afirmaciones

**Marca de avance (cursor, high watermark).** Se guarda el máximo visto de una columna y la próxima corrida pide lo posterior. Airbyte muestra la consulta: `SELECT * FROM table WHERE cursor_field >= 'last_sync_max_cursor_field_value'`, y advierte «if modifications to the underlying records are made without properly updating the cursor field, then the updated records won't be picked up». Usa `>=` y entrega al menos una vez: «sources should prefer resending data if the cursor field is ambiguous»; también «if multiple modifications are made during the same day to the same records […] intermediate modifications to the data are not going to be detected». Además: «records in the warehouse destination will never be deleted or mutated» (modo append: la deduplicación es aparte). (Airbyte)

**Empates.** Confluent, modo timestamp solo: «Timestamps aren't necessarily unique. As a result, this mode can't guarantee that all updated data will be delivered.» Recomienda timestamp + columna creciente: «This is the most robust and accurate mode». (JDBC)

**Transacciones largas: la fila que se pierde.** El mecanismo es que el valor se asigna antes del commit y la visibilidad sigue el orden de commit.
- PostgreSQL: las funciones `now()`/`CURRENT_TIMESTAMP` «return the start time of the current transaction, their values do not change during the transaction».
- Celonis lo reproduce (SAP sobre Oracle/HANA, read committed): un lote en una transacción y una inserción suelta que commitea antes; al volver a extraer con `timestamp > MAX(timestamp)`, «The rows with ID 2 to 721 will not be extracted». Conclusión: «There is no guarantee that between 2 rows, the row committed last has the higher timestamp» y «This finding applies not only to row timestamps, but also to auto-increment numbers».
- Confluent, con ID autoincremental e inserciones paralelas: «Note that using incrementing mode to load data from such tables always results in some data loss.»
- Dudycz: las secuencias de PostgreSQL «are evaluated before the transaction commit», así que huecos y desorden son normales.

**Remedios, de más barato a más fuerte.**
1. Esperar (retrasar la marca): Confluent `timestamp.delay.interval.ms`, «The additional wait allows transactions with earlier timestamps to complete».
2. Solape (lookback): releer una ventana y fusionar por clave. Es una apuesta: ver dbt abajo.
3. Límite por snapshot (solo PostgreSQL): columna `xid8` y filtrar `transaction_id < pg_snapshot_xmin(pg_current_snapshot())`, **ordenando y marcando por `(transaction_id, position)`**, no por posición. Dudycz muestra que filtrar solo por posición pierde el mensaje aun con el filtro de xmin. Costo: «Our queries may be a bit delayed if our transactions last long». Ojo: el orden es de inicio de transacción.
4. Leer el log (CDC): Debezium, frente a polling, «Requires no changes to your data model, such as a "Last Updated" column» y «Can capture deletes». Outbox y CDC ya tienen nota en Arquitectura y Eventos: enlazar.

Ejemplo sugerido para la nota: T1 empieza 10:00:00 e inserta `updated_at=10:00:00`, commitea 10:00:40; T2 inserta 10:00:10 y commitea enseguida; la corrida de 10:00:30 ve solo T2 y guarda marca 10:00:10; T1 no vuelve nunca. (Construido a partir de Celonis y PostgreSQL.)

**Tardíos.** dbt: «It's important to note it will still occur though, however slowly. If we have a lookback window of 3 days, and a record comes in 4 days late from the loader, we're still going to miss it.» y «the longer the window the less efficient the model, but the slower the drift». Remedio: «run a full refresh on the weekend […] either weekly or monthly, to consistently reset the drift», «a good practice to do regularly if the size of the data will allow». El paper de Dataflow generaliza: «we will never know if or when we have seen all of our data», y los watermarks «are sometimes too fast» o «too slow». (Watermarks van en Eventos/tiempo-de-evento.) En dbt microbatch, `lookback` («Process X batches prior to the latest bookmark to capture late-arriving records», default 1) y cada lote «is independent and idempotent».
Con qué se confunde: Kimball «late arriving fact» es otra cosa: un hecho que llega cuando la dimensión vigente ya no le corresponde («the most current dimensional context for new fact rows does not match») https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/late-arriving-fact/ [L].

**Borrados.** Un cursor no ve filas que ya no existen (Airbyte append «never» borra). Opciones: borrado lógico en origen, CDC, o comparar foto completa de claves. En dbt snapshots `hard_deletes` es `ignore` por defecto: «Deleted rows will not be tracked and their dbt_valid_to column remains NULL»; alternativas `invalidate` y `new_record`. Detalle de CDC: en PostgreSQL, «If a table does not have a primary key, the connector does not emit UPDATE or DELETE events» https://debezium.io/documentation/reference/stable/connectors/postgresql.html [L].

**Fusión por clave (merge).**
- dbt: `merge` actualiza e inserta; «if you use merge without specifying a unique_key, it behaves like the append strategy». `delete+insert` sirve «when a unique_key isn't truly unique or when merge is unsupported». Las columnas de la clave no deben tener nulos o «generate duplicate rows» (https://docs.getdbt.com/docs/build/incremental-models [L]).
- Delta: «A merge operation can fail if multiple rows of the source dataset match»: hay que dejar una sola fila por clave antes (la más nueva). Delta/fuente no determinista: en ≤2.1, `current_timestamp` en la fuente del merge puede dar resultados incorrectos (dos pasadas).
- PostgreSQL: «You should ensure that the join produces at most one candidate change row for each target row»; si no, «cardinality violation».
- Iceberg igual: «Only one record in the source data can update any given row».
- Un merge no borra lo que desapareció salvo `WHEN NOT MATCHED BY SOURCE` (PostgreSQL, Spark ≥3.5, Delta), que exige que la fuente sea completa para el alcance.

**Cuándo recargar todo.** Fuentes dan disparadores, no una regla:
- Cambió la lógica incremental: dbt, «whenever the logic of your incremental changes, execute a full-refresh run of both your incremental model and any downstream models»; columnas nuevas: «None of the on_schema_change behaviors backfill values in old records» (incremental-models).
- Deriva acumulada por tardíos (cita anterior).
- Cambio de esquema en origen: Airbyte, «It is recommended to trigger a Full refresh - Overwrite».
- Pérdida del log: DBLog, el estado completo hace falta «if the database is restored from a backup or for repairs if there is data loss». En PostgreSQL un slot puede quedar invalidado (`max_slot_wal_keep_size`, default -1 = ilimitado; `idle_replication_slot_timeout`).
- Recarga sin frenar el flujo: DBLog «interleave[s] transaction log events with rows that we directly select»: selecciona por trozos entre una marca baja y una alta escritas en el log y descarta del trozo las claves que cambiaron en la ventana («all selected chunk rows are removed, which collide with log events within that window»). Debezium lo implementa como *incremental snapshot*, reanudable y por trozos. Puede duplicar («might emit some event records that duplicate records»).
- Antes de incrementalizar: dbt propone vista, después tabla, y solo incremental cuando construirla tarda demasiado (https://docs.getdbt.com/best-practices/materializations/1-guide-overview [L]).

**Diagnóstico** (síntesis mía): conciliar conteo y suma por día entre origen y destino sobre períodos cerrados; la diferencia que crece es deriva; claves en destino que no están en origen son borrados no propagados; huecos concentrados en horas de lotes grandes apuntan a commit tardío (revisar `pg_stat_activity.xact_start`).

### Canónico
Celonis + Dudycz para la fila perdida; dbt «incremental models in depth», sección *Long-term considerations*, para tardíos y deriva; DBLog §algoritmo para recargar sin parar.

---

## 2. reproceso-de-datos

### Fuentes
| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| M. Beauchemin, «Functional Data Engineering» (creador de Airflow) https://maximebeauchemin.medium.com/functional-data-engineering-a-modern-paradigm-for-batch-data-processing-2327ec32c42a (leído en copia: https://web.archive.org/web/2024/ + esa URL; Medium da 403) | P (ensayo del autor) | 3/3/3/3 | [L] |
| Airflow best practices https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html | P | 3/2/2/2 rec. | [L] |
| Airflow Dag Runs https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dag-run.html y Backfill https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html | P | 3/2/2/2 rec. | [L] |
| Spark, `partitionOverwriteMode` https://spark.apache.org/docs/latest/configuration.html | P | 3/2/1/2 | [L] |
| Iceberg Spark writes https://iceberg.apache.org/docs/latest/spark-writes/ | P | 3/2/3/3 rec. | [L] |
| Iceberg branching (audit branch) https://iceberg.apache.org/docs/latest/branching/ | P | 3/2/3/3 rec. | [L] |
| Delta, batch writes https://docs.delta.io/latest/delta-batch.html | P | 3/2/3/2 rec. | [L] |
| lakeFS, Write-Audit-Publish https://lakefs.io/blog/data-engineering-patterns-write-audit-publish/ | S (parte interesada) | 2/2/1/2 | [L] |
| ONS, política de revisiones y corrección de errores https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions | P (organismo estadístico) | 3/2/2/3 | [L] |
| PySpark `first`/`last` (docstring) https://raw.githubusercontent.com/apache/spark/master/python/pyspark/sql/functions/builtin.py | P | 3/1/1/2 | [L] |

### Afirmaciones

**Idempotencia y tarea pura.** Beauchemin: «A pure task should be deterministic and idempotent […] This requires forcing an overwrite approach»; sin eso, decidir qué reejecutar «requires the full context and understanding of all potential side-effects of previous executions».

**Reemplazo de partición.** Beauchemin: «A pure task should always fully overwrite a partition as its output», y la unidad de trabajo se alinea a una partición. Sin particiones físicas: `DELETE` antes de `INSERT` por la clave de partición (más caro).
- Spark: `spark.sql.sources.partitionOverwriteMode` por defecto **STATIC**: borra todas las particiones que casan con la especificación; `dynamic` solo pisa las que reciben datos. Trampa en ambos sentidos: estático sin filtro borra la tabla; dinámico no vacía un día cuyo recálculo da cero filas (lo segundo es consecuencia mía de la definición).
- Iceberg: «Overwrites are atomic operations», pero **«MERGE INTO is recommended instead of INSERT OVERWRITE»** porque el efecto del overwrite dinámico «may change if the table's partitioning changes».
- Delta: `replaceWhere` «atomically overwrites the rows that match a predicate» y «validates that it all matches the predicate»; el dynamic partition overwrite figura como *legacy since Delta Lake 4.3.0*.
- Escritura repetida de un append (Delta): `txnAppId`+`txnVersion`; la versión repetida se ignora. Advertencia: supone que los datos del reintento son iguales; si cambian, «that second write attempt will be ignored».

**Fecha lógica.** El proceso recibe el período como parámetro y no lee el reloj. Airflow: «Read and write in a specific partition. Never read the latest available data in a task» y `now()` «should never be used inside a task, especially to do the critical computation»; reemplazar `INSERT` por `UPSERT`. Logical date = `data_interval_start`. **Cambio de Airflow 3 que hay que avisar:** con un cron suelto como `@daily` el calendario por defecto es `CronTriggerTimetable`, donde «data_interval_start and data_interval_end are the same — the trigger time»; para ventana de día completo hay que usar `CronDataIntervalTimetable` o `create_cron_data_intervals=True`. Quien copie «usá data_interval_start como partición» con el default obtiene el día que empieza, no el que terminó.

**Backfill en la herramienta.** Airflow ofrece tres comportamientos (faltantes; faltantes y fallidas; todas), `max_active_runs` como «primary lever» para no ahogar la producción, `--run-backwards` y dry run. `catchup` está en False por defecto y si el DAG mira «Now» conviene dejarlo así. dbt microbatch: `--event-time-start/--event-time-end`, `dbt retry` rehace solo lotes fallidos, recomienda `full_refresh: false`.

**Determinismo.** Beauchemin: «immutable data along with versioned logic are key to reproducibility»; las dimensiones usadas deben ser las de entonces (fotos diarias de dimensión) y las reglas con fecha de vigencia dentro del código («apply conditional logic […] with a certain effective date»); si no, un backfill de 2017 aplica la regla de 2018. Fuentes de no determinismo: `first`/`last` en Spark «depends on the order of the rows which may be non-deterministic after a shuffle»; `current_timestamp` en merge (Delta); orden de filas indeterminado en MERGE de PostgreSQL. Excepción consciente: unir contra la última dimensión disponible para publicar antes, sabiendo que reprocesar «may lead to slightly different results».
**Dependencias del pasado** (una partición que usa la anterior) obligan a reprocesar en serie: «it's a good practice to avoid».

**Escribir, validar, publicar (WAP).** Escribir donde nadie lee, auditar, publicar (lakeFS; la atribuyen a una charla de Netflix de 2017; el nombre del orador varía entre fuentes, no lo afirmaría). Iceberg lo documenta: `write.wap.enabled`, rama de auditoría, `spark.wap.branch`, validar y `CALL …system.fast_forward('prod.db.table','main','audit-branch')`; la rama se limpia con `expireSnapshots`. lakeFS lo compara con blue-green. Límites (síntesis): el fast-forward es por tabla; publicar varias juntas pide catálogo con commit multitabla o una vista que conmute; y la rama vence/retiene almacenamiento.

**Comunicar números que cambian.** ONS separa **revisión** («updates to previously published statistics […] that improve quality by incorporating improved methods, additional data sources»; «revisions are not published to correct a mistake») de **corrección de error** (tras identificar un error). «We aim to limit the impact and number of revisions by finding an appropriate balance […] in particular between timeliness and accuracy»; las revisiones se anuncian con nota en la publicación. Beauchemin: partir por tiempo de recepción permite responder «total sales in February as of today» vs «as of March 1st». Es la mejor fuente para una plantilla: qué cambió, qué período, cuánto, por qué, desde cuándo.

**Procedimiento para «tres meses sin duplicar ni romper a lectores»** (síntesis de lo anterior): fijar versión de lógica y entradas; dry run; escribir en rama/tabla paralela; limitar concurrencia; comparar totales viejos vs nuevos por día; publicar atómicamente; anotar la revisión; reprocesar aguas abajo en orden de linaje.

### Discrepancias
- **Partición por tiempo de evento o de recepción.** Beauchemin: «time partitioning should always be done on event processing time» (bloques inmutables; costo: pierde poda por tiempo de evento, «clearly an expensive tradeoff»). dbt microbatch parte por `event_time` y rehace lotes pasados con lookback. Dar ambas.
- **UPSERT vs overwrite.** Airflow recomienda UPSERT; Beauchemin, reemplazar partición; Iceberg, MERGE. El upsert no quita filas que la nueva lógica ya no produce (inferencia mía).

### Canónico
Beauchemin entero (secciones *Pure tasks*, *Table partitions as immutable objects*, *Late arriving facts*); Iceberg *Audit Branch* como ejemplo ejecutable.

---

## 3. tarea-o-asset

### Fuentes
| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Airflow, Asset definitions https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/assets.html y asset scheduling https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html (doc 3.4.1) | P | 3/3/3/2 rec. | [L] pasajes |
| Airflow, event-driven scheduling https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/event-scheduling.html | P | 3/2/2/2 rec. | [L] pasajes |
| Airflow, Tasks https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html | P | 3/2/2/1 | [L] pasajes |
| Dagster, Assets https://docs.dagster.io/guides/build/assets | P (proveedor) | 3/1/1/2 | [L] |
| Dagster, Declarative Automation https://docs.dagster.io/guides/automate/declarative-automation | P (proveedor) | 3/2/3/2 rec. | [L] |
| D. Hume, «Software-Defined Assets» (2025) https://dagster.io/blog/software-defined-assets | S (proveedor) | 2/2/2/2 | [L] |
| Dagster vs Airflow https://dagster.io/vs/dagster-vs-airflow | S (marketing) | 1/1/1/1 | [L] encabezados |

### Afirmaciones
- **Asset.** Dagster: «An asset is an object in persistent storage, such as a table, file, or persisted machine learning model. An asset definition is a description, in code, of an asset that should exist and how to produce and update that asset.» «asset definitions know about their dependencies, while ops do not». El grafo se infiere de las dependencias.
- **Asset en Airflow es otra cosa más delgada:** «a logical grouping of data» identificado por URI; «Airflow makes no assumptions about the content or location of the data represented by the URI, and treats the URI like a string». Sirve para disparar y dibujar dependencias.
- **Disparo por dato.** `schedule=[Asset(...)]`; «Airflow marks an asset as updated only if the task completes successfully» (éxito de la tarea, no dato correcto). Con varios assets corre cuando «all assets the Dag consumes have been updated at least once since the last time the Dag ran»: si uno se actualiza cinco veces y otro una, hay una corrida (inferencia). Para eventos externos: `AssetWatcher` sobre colas. Desde 3.2 hay assets particionados (`partition_key`); los eventos particionados «do not trigger non-partition-aware Dags».
- **Declarativo en Dagster.** `eager()` propaga cada cambio; `on_cron` «will execute an asset once per cron schedule tick, after all upstream dependencies have updated»; si no llegan en ese tick, «will not be requested» (un silencio: monitorear frescura, no fallas). Para particionados por tiempo `on_cron` pide solo la última partición (no hace backfill).
- **Reconciliación** (proveedor): comparar lo que es con lo que debería ser y materializar lo desactualizado; un asset más viejo que sus insumos «is likely stale».
- **Reintentos.** Airflow: estado `up_for_retry`; «By default, Airflow retries failed tasks with a fixed count and delay regardless of the error type»; hay políticas por excepción y `AirflowFailException` para no reintentar (clave inválida). Clear reejecuta como intento nuevo con reintentos reseteados. Un reintento solo es seguro si la tarea es idempotente (ver §2) y «you should never produce incomplete results from your tasks» (best practices).
- **Cómo decidir** (síntesis, sin fuente neutral): assets cuando lo que se pregunta es «¿esta tabla está al día y qué la alimenta?»; tareas cuando hay efectos que no son datos persistidos (mandar correos, llamar APIs, provisionar). No es binario: ambas herramientas mezclan.
- **Se confunde con:** linaje (registro a posteriori vs declaración que ejecuta); modelos dbt (assets solo SQL); streaming (disparo por dato no es procesamiento continuo).
- **Discrepancia:** Dagster: «Airflow 3 added assets to a task-first model. In Dagster, the asset is the model.» Astronomer (proveedor de Airflow) sostiene que la brecha se angostó mucho; solo lo vi en el resumen del buscador [S]: https://www.astronomer.io/airflow/astro-vs-dagster/. Ambos venden.

### Canónico
Airflow *What is an «Asset»?* + Dagster *Assets vs ops* lado a lado: la diferencia entre «URI que dispara» y «definición que produce».

---

## 4. contrato-de-datos

### Fuentes
| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| ODCS (Bitol) https://bitol-io.github.io/open-data-contract-standard/latest/ , SLA https://bitol-io.github.io/open-data-contract-standard/latest/service-level-agreement/ , CHANGELOG https://raw.githubusercontent.com/bitol-io/open-data-contract-standard/main/CHANGELOG.md | P (especificación) | 3/3/3/3 rec. | [L] índice, SLA, cambios |
| Data Contract Specification (aviso de obsolescencia) https://datacontract-specification.com/ | P | 3/1/1/2 rec. | [L] aviso |
| Data Contract CLI https://raw.githubusercontent.com/datacontract/datacontract-cli/main/README.md | P | 3/2/3/2 rec. | [L] |
| dbt model contracts https://docs.getdbt.com/docs/mesh/govern/model-contracts y versions https://docs.getdbt.com/docs/mesh/govern/model-versions | P (proveedor) | 3/3/3/2 rec. | [L] |
| Confluent, compatibilidad de esquemas https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html | P (proveedor) | 3/3/3/1 | [L] pasaje |
| A. Jones (GoCardless), «7 Lessons…», alojado por Monte Carlo https://montecarlo.ai/blog-data-contracts | P (usuario) en sitio de proveedor | 2/2/3/3 | [L] |
| C. Sanderson, «The Rise of Data Contracts» https://dataproducts.substack.com/p/the-rise-of-data-contracts | S (practicante) | 2/2/2/2 | [L] |
| C. Sanderson, «The Consumer-Defined Data Contract» (2023) https://dataproducts.substack.com/p/the-consumer-defined-data-contract | S | 2/2/2/3 | [L] pasajes |
| B. Stancil, «Fine, let's talk about data contracts» https://benn.substack.com/p/data-contracts | S (crítica) | 2/2/2/3 | [L] |
| D. Jayatillake, «We don't need data contracts» (2024) https://davidsj.substack.com/p/we-dont-need-data-contracts | S (crítica) | 2/2/1/2 | [L] (incluye respuesta de A. Jones) |
| BARC, Data Products and Data Contracts in 2026 (distribuye Actian) https://www.actian.com/wp-content/uploads/2026/03/actian-barc-research-2026-data-products-data-contracts-foundation-ai-success.pdf | S (encuesta patrocinada) | 2/2/1/3 rec. | [L] secciones |
| Thoughtworks Radar, ODCS https://www.thoughtworks.com/radar/languages-and-frameworks/open-data-contract-standard | S (consultora) | 2/1/1/2 rec. | [L] |

### Afirmaciones
**Qué es.** Acuerdo versionado y verificable sobre esquema, semántica, calidad y niveles de servicio. ODCS es YAML, Apache 2.0, proyecto Bitol (Linux Foundation); versión actual **v3.2.0**; secciones: Fundamentals, Schema, References, Data Quality, Support, Pricing, Team, Roles, SLA, Servers, etc. SLA con propiedades como `latency`, `frequency`, `retention`, `timeOfAvailability`, `generalAvailability`, `endOfSupport`. v3.1.0 es de 2025-12-08. La Data Contract Specification quedó obsoleta a favor de ODCS («we deprecate the Data Contract Specification»). Radar: ODCS en *Adopt* «as a sensible default for teams building data products»; dice que Bitol «graduated in July 2026».

**Compatibilidad.** dbt considera rotura: quitar una columna, cambiar `data_type`, quitar o modificar restricciones (≥1.6), borrar/renombrar/deshabilitar un modelo con contrato (≥1.9). Agregar columna o arreglar un cálculo no pide versión nueva (ojo: un arreglo de cálculo cambia números; ver §2). Para cambios rompientes: versiones + `deprecation_date` y ventana de migración; «There is a real trade-off […] the cost to frequently migrate downstream code, and the cost (and clutter) of materializing multiple versions». En mensajes: Schema Registry por defecto es `BACKWARD`, no `BACKWARD_TRANSITIVE` (detalle en Eventos/esquema-de-eventos).

**Verificación.** dbt hace un *preflight* de nombres y tipos y manda las restricciones en el DDL; pero «Definable and not enforced — […] a model can still build even if building the model violates the constraint», común en warehouses en la nube. Detecta roturas al comparar con el estado anterior. CLI: `datacontract test` (contra datos reales), `datacontract breaking v1 v2`, `changelog`, usable en CI. Ejemplo para la nota: en el PR del productor correr `datacontract breaking` entre la rama principal y la propuesta, y `test` contra un entorno de prueba. Límite (inferencia): el CI ve el esquema declarado, no el cambio de significado; Stancil pone el caso de Salesforce donde cambia dónde se registra un precio y no hay cómo saberlo desde la estructura.

**Quién lo escribe (discrepancia central).**
- Sanderson (2022): «Producers own a single contract for each entity […] Consumers make requests to modify these contracts»; los consumidores diseñan la semántica.
- Sanderson (2023): «Producer-defined data contracts do not work» (matiza: exigen una madurez que no suele haber), porque el productor no sabe cómo se usan los datos; propone el contrato definido por el consumidor como aviso de dependencia.
- GoCardless: autoservicio; «It starts with the data team using Jsonnet to define their schemas, categorize the data, and choose their service needs», el merge despliega BigQuery y PubSub; a la vez dice que movió la carga a los dueños de servicio.
- dbt: «the structure of the API response is the contract», los tests de calidad **no** son parte del contrato. ODCS sí incluye calidad y SLA. Definiciones distintas de la misma palabra.

**Evidencia de adopción.**
- GoCardless, a los 6 meses: «Roughly 30 different data contracts have been deployed which are now powering about 60% of asynchronous inter-service communication events»; la mayor adopción fue en flujos **nuevos** y servicio a servicio, «progress with analytics and data science consumers has been slower»; cambiar contrato es «intentionally heavy».
- BARC (encuesta online nov. 2025, n=308): «61% of respondents use data contracts operationally (at least in specific areas)»; 26% planea hacerlos cumplir. Autorreporte, patrocinado; no define qué cuenta como contrato. No usar como prueba de eficacia.
- No encontré ningún estudio controlado de que reduzcan incidentes.

**Críticas.**
- Stancil: la negociación «seems wrong on all fronts: It's impractical to achieve, impossible to maintain, and […] an undesirable outcome to chase»; alternativa: escribir a un esquema de *staging*, probar y recién publicar (WAP), «by data teams, for data teams». Sospecha que los contratos reales son tests puestos después.
- Jayatillake: si hay gente de datos dentro del equipo de producto, «data contracts are like having a contract with yourself»; estándares en la infraestructura (rechazar eventos sin metadatos). Jones responde en comentarios que el contrato es el camino para llegar ahí sin reorganizar, y que igual hace falta interfaz.

**Cómo falla / cómo se decide** (síntesis): contrato que nadie ejecuta se pudre; sin dueño no hay a quién avisar; empezar donde Sanderson aconseja: «the most recent data-centric Sev1 or Sev2». **Se confunde con:** test de datos (verifica después; el contrato además obliga a avisar antes), esquema de eventos, SLA comercial.

### Canónico
ODCS (Fundamentals + Schema + SLA) para la forma; la página de dbt contracts para qué es rotura; Stancil vs GoCardless para decidir.

---

## 5. confiabilidad-de-datos

### Fuentes
| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Google SRE Workbook, Data Processing Pipelines https://sre.google/workbook/data-processing/ | P/libro abierto | 3/3/3/3 | [L] pasajes SLO, pruebas, causas, caso Spotify |
| SRE Book, Data Integrity https://sre.google/sre-book/data-integrity/ | P/libro abierto | 3/3/2/3 | [L] pasajes |
| SRE Book, Data Processing Pipelines (periódicos) https://sre.google/sre-book/data-processing-pipelines/ | P | 3/2/2/2 | [L] pasajes |
| dbt source freshness https://docs.getdbt.com/reference/resource-properties/freshness | P (proveedor) | 3/2/3/2 | [L] |
| dbt CI https://docs.getdbt.com/docs/deploy/continuous-integration y defer https://docs.getdbt.com/reference/node-selection/defer | P (proveedor) | 3/2/2/2 rec. | [L] |
| Snowflake clonado https://docs.snowflake.com/en/user-guide/object-clone | P (proveedor) | 3/2/2/1 | [L] pasajes |
| PHE, 2020 https://www.gov.uk/government/news/phe-statement-on-delayed-reporting-of-covid-19-cases | P (postmortem breve) | 3/1/3/3 | [L] |
| Cloudflare, 2024-11-14, logs perdidos https://blog.cloudflare.com/cloudflare-incident-on-november-14-2024-resulting-in-lost-logs/ | P | 3/3/3/3 | [L] |
| Cloudflare, 2025-11-18 https://blog.cloudflare.com/18-november-2025-outage/ | P | 3/3/3/3 | [L] |
| Unity, Q1 2022 Prepared Remarks https://s205.q4cdn.com/200788659/files/doc_events/2022/05/Q1-2022-Prepared-Remarks.pdf | P (declaración a inversores) | 3/1/2/3 | [L] sección |

### Afirmaciones
**SLO de datos.** Workbook, formatos de frescura: «X% of data processed in Y», «The oldest data is no older than Y», «The pipeline job has completed successfully within Y»; ejemplo: 99% de las acciones reflejadas en 30 minutos. **Corrección**: difícil sin salida conocida; usar «golden data» (cuentas de prueba); o retrospectivo: «no more than 0.1% of your invoices are incorrect per quarter», u horas en que se sirvieron datos malos. **De punta a punta**: «customers only care about the SLO for the sum of all stages», y medir corrección por etapa deja pasar corrupción (una etapa agrega un campo que otra descarta; ambas dicen estar bien). **Caso Spotify** (mismo capítulo): tres SLO sobre baldes horarios: *timeliness*, *completeness* («the percentage of events that are delivered after they are successfully published») y *skewness* (eventos en el balde equivocado); tres niveles de prioridad; si cae frescura se espera, si caen completitud o sesgo hay que involucrar al cliente y reprocesar.

**Frescura y volumen.** dbt: `warn_after`/`error_after` sobre `loaded_at_field`, o metadatos del warehouse si no está; sin ninguno de los dos umbrales no verifica. Trampa (inferencia): frescura medida sobre hora de carga no ve un origen que manda datos viejos. Volumen: la completitud de Spotify (publicados vs entregados) es el modelo; detectar anomalías de conteo es la versión pobre. PHE muestra que controlar volumen por archivo habría importado.

**Integridad (SRE).** «data integrity is whatever users think it is»; hace falta «a system of out-of-band checks and balances» y «only validate invariants that cause devastation to users» (demasiado estricto y «engineers abandon data validation altogether»). Respaldos: «No one really wants to make backups; what people really want are restores»; una copia archivada no es una restaurable.

**Lotes periódicos.** SRE: el modelo periódico «is fragile»: ajustado al instalarse, el crecimiento orgánico lo rompe; hay un piso de latencia al acortar el intervalo en clústeres compartidos. Causas más comunes (workbook): «data delay and data corruption»; los errores de aplicación o configuración son «the most common causes of outages».

**Postmortems reales (lección de datos).**
1. **PHE 2020:** 15.841 casos (25-sep a 2-oct) no entraron a los reportes; «some files containing positive test results exceeded the maximum file size»; mitigación: partir archivos. Carga truncada sin alarma, pese a «a number of automated and manual checks». El comunicado no menciona Excel; no atribuirlo con esta fuente.
2. **Cloudflare 2025-11-18:** un cambio de permisos hizo que una consulta a ClickHouse sin filtro de base devolviera columnas duplicadas; el archivo de *features* «doubled in size», superó un límite y tumbó el proxy. Generado cada cinco minutos, con datos buenos o malos según el nodo. Remediación: tratar la configuración generada internamente «in the same way we would for user-generated input». Lección: la salida de un pipeline es una entrada no confiable; validar tamaño y unicidad antes de publicar.
3. **Cloudflare 2024-11-14:** un bug generó configuración en blanco; un *fail-open* mandó logs de todos; ~40× más buffers colapsaron el buffer; «about 55% of the logs we normally send to customers were not sent and were lost» en ~3,5 h. Protecciones existían sin configurar; el *fail open* nunca se probó a escala; añaden «overload tests».
4. **Unity 2022:** «we lost the value of a portion of our data training due, in part, to us ingesting bad data from a large customer»; impacto estimado «approximately $110 million in 2022» **para los dos problemas juntos** (también una falla de Audience Pinpointer). No decir que el dato malo costó 110 M. No es un postmortem técnico.

**Respuesta a incidentes** (síntesis): frenar la publicación (no solo el job), marcar el período afectado, avisar a consumidores (workbook pide «proactive communication»), reparar origen, reprocesar en orden de linaje, conciliar, publicar la corrección (§2).

**Entornos de prueba.** Workbook: staging con datos «as close to actual production data as possible» (copia completa o subconjunto representativo); canario medido con las métricas de los SLO; **mutación en dos fases**: escribir mutaciones aparte, verificarlas y aplicar solo las validadas. dbt CI: construye solo lo modificado y lo de aguas abajo en un esquema temporal por PR, que borra al cerrar (puede no hacerlo con `generate_schema_name`); *defer* lee de producción lo no construido (cuidado: mezcla datos de dos momentos; inferencia). Clones sin copia (Snowflake): los privilegios no se heredan igual (leer la página antes de afirmar detalles de costo). Ramas Iceberg (§2). Privacidad de copiar producción: enlazar Gobierno.

**Qué se paga / cómo se decide** (síntesis): cada SLO necesita medición, dueño y alguien que atienda; empezar por frescura de las pocas tablas que se miran, sumar completitud contra origen donde haya plata, corrección solo sobre invariantes críticas. **Se confunde con:** calidad (regla sobre filas), observabilidad de datos (categoría de producto), SLA (promesa con consecuencia).

### Canónico
SRE Workbook cap. *Data Processing Pipelines* (SLO de frescura y corrección, caso Spotify); Cloudflare 2025-11-18 como lectura de caso.

---

## Ajustes sugeridos al árbol
- **Idempotencia y publicación** (overwrite, merge, WAP) es el mecanismo compartido entre `carga-incremental` y `reproceso-de-datos`. Sugiero: carga-incremental = *qué traer* (cursor, tardíos, borrados, fusión); reproceso = *cómo escribir sin duplicar* (también del día a día), y que la primera enlace.
- El campo separa **pruebas y entornos (CI de datos, staging, WAP)** de SLO e incidentes; en `confiabilidad-de-datos` caben, pero la nota quedará grande. WAP podría vivir en reproceso y enlazarse.
- **Cambios de esquema** se reparten entre contrato, `Eventos/esquema-de-eventos` y `Tablas-abiertas/evolucion-de-tabla`: fijar que contrato trata el acuerdo y la rotura, no las reglas de serialización.

## Huecos
1. Sin fuente primaria neutral sobre **cuándo tarea y cuándo asset**; solo proveedores. No se buscó paper (p. ej. sistemas de build) que lo formalice.
2. Sin evidencia independiente de que los **contratos** reduzcan incidentes; la única cifra de adopción es encuesta patrocinada. No pude abrir el blog original de GoCardless (403).
3. **Cuándo recargar todo**: no hay criterio cuantitativo (costo vs deriva); solo disparadores.
4. Transacciones largas en **MySQL/SQL Server** (equivalente a xmin, p. ej. `rowversion`/`MIN_ACTIVE_ROWVERSION`): no investigado. No encontré texto oficial de PostgreSQL que advierta sobre el polling incremental.
5. **Comunicar números que cambian** en empresas (no estadística pública): sin fuente.
6. **SLO de volumen** con método: no encontrado; solo completitud de Spotify.
7. No hay postmortem público reciente de un equipo de **analítica** (tableros/métricas erróneas) con reproceso; los hallados son de infraestructura o declaraciones breves.
8. No leídos: Reis y Housley, *Fundamentals of Data Engineering*; Kleppmann, *DDIA* (cap. de lotes); slides originales de Netflix sobre WAP.
