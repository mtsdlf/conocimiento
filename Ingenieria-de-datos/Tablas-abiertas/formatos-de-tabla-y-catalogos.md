---
resumen: >-
  Versiones, soporte por motor, valores por defecto e interoperabilidad de los formatos de tabla y los
  catálogos abiertos, copiados de sus páginas oficiales el 2026-12-26.
estado: vigente
estabilidad: volatil
fuentes:
  - "Apache Iceberg, spec, releases, status, matriz de motores y configuración: https://iceberg.apache.org/spec/, https://iceberg.apache.org/releases/, https://iceberg.apache.org/status/, https://iceberg.apache.org/multi-engine-support/, https://iceberg.apache.org/docs/latest/configuration/ y https://iceberg.apache.org/docs/latest/spark-procedures/"
  - "Delta Lake, releases, almacenamiento, deletion vectors, VACUUM y UniForm: https://github.com/delta-io/delta/releases, https://docs.delta.io/delta-storage/, https://docs.delta.io/delta-deletion-vectors/, https://docs.delta.io/delta-utility/ y https://docs.delta.io/delta-uniform/"
  - "Apache Hudi, descargas, notas de la 1.2 y control de concurrencia (inicio y locks): https://hudi.apache.org/releases/download/, https://hudi.apache.org/releases/release-1.2/ y https://hudi.apache.org/docs/concurrency_control/"
  - "Apache Parquet, blog, y releases de parquet-java (solo metadatos): https://parquet.apache.org/blog/ y https://github.com/apache/parquet-java/releases"
  - "Releases de Polaris, Unity Catalog, Nessie y Gravitino (solo metadatos): https://github.com/apache/polaris/releases, https://github.com/unitycatalog/unitycatalog/releases, https://github.com/projectnessie/nessie/releases y https://github.com/apache/gravitino/releases"
  - "Documentación de cada motor, enlazada en la tabla de soporte"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (secciones 4 a 9)"
aliases: [iceberg, delta lake, hudi, ducklake, polaris, unity catalog, nessie, gravitino, uniform, soporte de iceberg por motor]
creado: 2026-12-26
revisado: 2026-12-27
---

# Formatos de tabla y catálogos

Versiones, soporte por motor, valores por defecto e interoperabilidad de los formatos de tabla y los
catálogos abiertos, copiados de sus páginas oficiales el 2026-12-26.

Implementan el [formato de tabla](formato-de-tabla.md) y el [catálogo de tablas](catalogo-de-tablas.md).
Todo cambia seguido: antes de decidir, abrí la fuente viva de cada fila. Que la especificación permita algo
no significa que tu motor lo haga.

## Cómo llama cada formato a lo mismo

| Concepto | Iceberg | Delta Lake | Hudi |
|---|---|---|---|
| Dónde está la lista de archivos | metadatos, lista de manifiestos y manifiestos | `_delta_log/`, con acciones `add` y `remove`, y resúmenes (*checkpoints*) | línea de tiempo (*timeline*) y grupos de archivos |
| Quién ordena los commits | el catálogo, al cambiar la referencia | el número del próximo archivo del registro, o el catálogo en tablas *catalog-managed* | un proveedor de bloqueos; hay uno basado en escrituras condicionales |
| Borrado sin reescribir | vectores de borrado (v3); archivos de borrado (v2) | vectores de borrado | archivos de cambios por grupo, en tablas *merge-on-read* |
| Compactar | `rewriteDataFiles` | `OPTIMIZE` | sin leer |
| Limpiar | vencer snapshots y `deleteOrphanFiles`, por separado | `VACUUM` | sin leer |

DuckLake es un enfoque aparte: guarda todos los metadatos en una base SQL
([manifiesto](https://ducklake.select/manifesto/), de sus autores).

## Versiones vigentes

| Pieza | Versión | Fuente viva |
|---|---|---|
| Especificación de Iceberg | v1, v2 y v3 adoptadas; v4 en borrador, con un manifiesto raíz por snapshot en lugar de la lista de manifiestos | [spec](https://iceberg.apache.org/spec/) |
| Iceberg (Java) | 1.12.0 (29-sep-2026) | [releases](https://iceberg.apache.org/releases/) |
| PyIceberg, Rust, Go y C++ | 0.12.0, 0.11.0, 0.8.0 y 0.4.0 | [status](https://iceberg.apache.org/status/) |
| Delta Lake | 4.5.0 (12-dic-2026), para Spark 4.1, 4.2 y 4.3 | [releases](https://github.com/delta-io/delta/releases) |
| Hudi | 1.2.1 (versión de tabla 9) | [descargas](https://hudi.apache.org/releases/download/) |
| parquet-format | 2.14.0 (11-sep-2026) | [blog](https://parquet.apache.org/blog/) |
| parquet-java | 1.18.2 (11-nov-2026) | [releases](https://github.com/apache/parquet-java/releases) |
| Polaris (catálogo) | 1.10.0 (25-dic-2026) | [releases](https://github.com/apache/polaris/releases) |
| Unity Catalog, versión abierta | 0.8.0 (10-dic-2026) | [releases](https://github.com/unitycatalog/unitycatalog/releases) |
| Nessie (catálogo) | 0.110.2 (18-dic-2026) | [releases](https://github.com/projectnessie/nessie/releases) |
| Gravitino (catálogo) | 2.0.0 (7-dic-2026) | [releases](https://github.com/apache/gravitino/releases) |

De los cuatro catálogos y de parquet-java se leyeron solo la versión y la fecha.

## Qué dice cada motor sobre Iceberg

| Motor | Lo que declara su página | Fuente |
|---|---|---|
| Spark | conectores mantenidos para 3.5, 4.0 y 4.1; 3.4 llegó a su fin de vida | [matriz](https://iceberg.apache.org/multi-engine-support/) |
| Flink | 1.20, 2.1, 2.2 y 2.3, en Iceberg 1.12.0; soporte de v3 sin verificar | [releases](https://iceberg.apache.org/releases/) |
| Trino (doc de la 484, 15-oct-2026) | v1 y v2; «Support for format version 3 is experimental» | [conector](https://trino.io/docs/current/connector/iceberg.html) |
| Athena | «creates and operates on Iceberg v2 tables» | [doc](https://docs.aws.amazon.com/athena/latest/ug/querying-iceberg.html) |
| Spark en EMR, Glue y S3 Tables | v3, con vectores de borrado | [doc](https://docs.aws.amazon.com/AmazonS3/latest/userguide/working-with-apache-iceberg-v3.html) |
| Snowflake | v1, v2 y v3; en tablas externas, sin borrados por igualdad | [doc](https://docs.snowflake.com/en/user-guide/tables-iceberg) |
| Databricks | v3 en tablas administradas, desde DBR 18 LTS (página del 23-dic-2026) | [doc](https://docs.databricks.com/aws/en/iceberg/iceberg-v3) |
| BigQuery, con catálogo REST | «V2 tables (GA) and V3 tables (Preview)»; sin v1 | [doc](https://docs.cloud.google.com/lakehouse/docs/set-up-lakehouse-iceberg-rest-catalog) |
| DuckDB 2.0 | lee y escribe v3; escribe solo en modo *merge-on-read* y falla si la tabla pide otro | [doc](https://duckdb.org/docs/2.0/core_extensions/iceberg/writing_to_iceberg.html) |

Al 2026-12-26, Spark 4.2 y 4.3 y Flink 2.4 no figuran entre las versiones que soporta Iceberg 1.12.0, aunque
ya están publicadas ([motores de procesamiento](../Procesamiento/motores-de-procesamiento.md)).
Elegí la versión del motor desde la matriz del formato.

Con esta foto, una tabla v3 escrita desde Spark queda fuera de lo que Athena declara y en terreno
experimental para Trino. Si alguno de los dos tiene que leerla, v2 es la opción prudente (lectura de la
base).

Entre las bibliotecas también hay huecos. Según la página de estado, el tipo `VARIANT` está en Java y Go, y
no en PyIceberg, Rust ni C++. PyIceberg guarda tablas v3 solo a través de un catálogo REST.

En Delta, los vectores de borrado se pueden leer desde la 2.3.0; `DELETE` los usa desde la 2.4.0, y `UPDATE`
y `MERGE`, desde la 3.0 y la 3.1. La página los llama «experimental support mode» y a la vez da versiones en
las que vienen activados: puede ser texto viejo. Trino lee tablas Delta con vectores de borrado
([conector](https://trino.io/docs/current/connector/delta-lake.html)).

## Qué puede hacer un motor externo

Leer desde afuera es común; escribir tiene límites, y dependen del catálogo. Dos ejemplos, leídos el
2026-12-26. El criterio para decidir está en
[warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md).

En el catálogo de Databricks, un cliente Iceberg externo puede hacer esto
([doc](https://docs.databricks.com/aws/en/external-access/iceberg)):

| Tipo de tabla | Leer | Escribir |
|---|---|---|
| Iceberg administrada por ese catálogo | sí | sí |
| Iceberg de un catálogo ajeno | sí | no |
| Delta con lectura Iceberg activada | sí | no |

Aun donde escribe, no hace el mantenimiento: «External Iceberg clients can't run table maintenance
operations, such as expiring snapshots and removing orphan files».

En Snowflake, dos páginas del proveedor se contradicen. La de su [catálogo
Horizon](https://docs.snowflake.com/en/user-guide/tables-iceberg-query-using-external-query-engine-snowflake-horizon)
dice que un motor externo puede leer y escribir por la API REST las tablas que administra Snowflake; la
[general](https://docs.snowflake.com/en/user-guide/tables-iceberg) dice que los clientes de terceros no
pueden agregar, borrar ni actualizar filas en ellas. Ninguna explica la diferencia: probá una escritura
con tu motor antes de contar con ella. La primera también aclara: «You can't roll back a table to a
previous snapshot».

## Valores por defecto que sorprenden

De Iceberg, según su [configuración](https://iceberg.apache.org/docs/latest/configuration/) y su página de
[mantenimiento](https://iceberg.apache.org/docs/latest/maintenance/):

| Qué | Valor | Por qué importa |
|---|---|---|
| Versión de una tabla nueva (`format-version`) | 2 | los vectores de borrado piden 3 |
| Modo de borrar, actualizar y fusionar | *copy-on-write* | una corrección dispersa reescribe archivos enteros: ver [cambios por fila](cambios-por-fila.md) |
| Aislamiento de esas operaciones | `serializable` | la otra opción es `snapshot` |
| Reintentos de commit | 4; espera de 100 ms a 60 s; 30 min en total | con muchos escritores se agotan: ver [commit concurrente](commit-concurrente.md) |
| Tamaño objetivo de archivo | 512 MB | el bloque de filas de Parquet es de 128 MB y la página, de 1 MB |
| Edad máxima de un snapshot al vencer | 5 días, con 1 como mínimo | solo se aplica cuando alguien corre el vencimiento |
| Edad mínima de un huérfano | 3 días; el procedimiento de Spark rechaza menos de 24 horas | tiene que superar a la escritura más larga: ver [mantenimiento](mantenimiento-de-tablas.md) |
| Vencimiento de ramas y etiquetas (`max-ref-age-ms`) | nunca | retienen sus archivos aunque se venzan los demás snapshots; importa si hay que [borrar datos de verdad](cambios-por-fila.md) |
| Borrar metadatos viejos tras cada commit | apagado; sigue hasta 100 versiones anteriores | lo que sale de esa lista solo se borra como huérfano |

Dos procedimientos de Spark, según su [página](https://iceberg.apache.org/docs/latest/spark-procedures/):

- **`remove_orphan_files`** trata `s3`, `s3a` y `s3n` como iguales. Si un archivo coincide con uno de la
  tabla salvo por el protocolo o la autoridad de la ruta (el servidor o el bucket), falla sin borrar
  (`prefix_mismatch_mode` = `ERROR`). Con `IGNORE` lo saltea y con `DELETE` lo borra, y no se recupera. Si
  cambia el resto de la ruta no hay aviso: lo toma por huérfano (según el
  [código](https://github.com/apache/iceberg/blob/main/spark/v4.1/spark/src/main/java/org/apache/iceberg/spark/actions/DeleteOrphanFilesSparkAction.java)).
- **`rewrite_data_files`** junta archivos sin ordenar (`binpack`). Los borrados pendientes solo hacen elegir un
  archivo si alcanzan el 30 % de sus filas (`delete-ratio-threshold` = 0,3), y los que quedan sin efecto no se
  quitan (`remove-dangling-deletes` = `false`).

De Delta, según [VACUUM](https://docs.delta.io/delta-utility/): retención de 7 días para los archivos y de 30
para el registro; el modo `LITE` está desde la 3.3. `VACUUM` no corre solo.

## Escribir Delta en S3 desde varios procesos

> [!WARNING]
> **Las dos fuentes oficiales no coinciden.** La página de
> [almacenamiento](https://docs.delta.io/delta-storage/) dice que S3 no ofrece exclusión mutua, que escribir
> desde varios coordinadores de Spark «can lead to data loss» y que hace falta DynamoDB. Las
> [notas de la 4.5.0](https://github.com/delta-io/delta/releases) (12-dic-2026) dicen que ya usa la escritura
> condicional de S3, con Hadoop 3.4.2 o posterior y el `hadoop-aws` que le corresponde (por ejemplo, desde
> Spark 4.2). Si falta cualquiera de esas condiciones, vale la advertencia vieja.

La historia de esa garantía está en [almacenamiento de objetos](almacenamiento-de-objetos.md).

## Leer una tabla con el formato de otro

La interoperabilidad se apoya en que los datos suelen ser los mismos archivos Parquet: alcanza con escribir
otro juego de metadatos (lectura de la base).

- **UniForm**, de Delta, genera metadatos de Iceberg después de cada commit de Delta, de forma asíncrona. Para
  Hudi está en etapa preliminar ([doc](https://docs.delta.io/delta-uniform/)).
- La copia puede quedar atrás del original, porque es asíncrona. Quien lee por el otro formato puede no ver
  el último commit.
- Al 2026-12-26, la versión 4.5.0 no publica el módulo para Hudi, y el de Iceberg soporta solo Spark 4.1.

Sirve para sumar un lector. Para escribir, conviene que la tabla tenga un solo formato y un solo catálogo
(lectura de la base).

> [!NOTE]
> Sin fuente todavía: Paimon, ORC y los formatos de archivo nuevos (Lance, Vortex, Nimble); la compactación y
> la limpieza de Hudi; el soporte de v3 en Redshift, StarRocks y ClickHouse, y el soporte de Delta por motor
> fuera de Spark y Trino.
