---
resumen: >-
  La bibliografía de ingeniería de datos ordenada por lo que se necesita resolver: qué parte leer de
  cada fuente, en qué fijarse, si es gratis y cuánto de ella se leyó para escribir este tema.
estado: vigente
estabilidad: semi
fuentes:
  - "Cada fuente está enlazada en el cuerpo, con lo que se leyó de ella"
  - "Ingenieria-de-datos/.investigacion/ (seis informes del 2026-12-26)"
  - "Bases-de-datos/.investigacion/interior-del-motor.md y Arquitectura/.investigacion/datos-repartidos.md (2026-12-26)"
aliases: [bibliografía de ingeniería de datos, qué leer de ingeniería de datos, libros de ingeniería de datos, papers de datos, data engineering reading list]
creado: 2026-12-26
revisado: 2026-12-27
---

# Fuentes de ingeniería de datos

La bibliografía de ingeniería de datos ordenada por lo que se necesita resolver: qué parte leer de
cada fuente, en qué fijarse, si es gratis y cuánto de ella se leyó para escribir este tema.

Los libros de pago no se leyeron, y las notas no se apoyan en ellos. Lo que sostiene el tema son
papers, documentación oficial, especificaciones y relatos de fallas, casi todos abiertos. En las
tablas, «por pasajes» quiere decir que se buscó y se leyó lo citado con su contexto, y no la fuente
entera.

## Si vas a leer una sola cosa por tema

| Para | Qué leer | Por qué esa |
|---|---|---|
| El campo entero | [*Designing Data-Intensive Applications*](https://dataintensive.net/), 2.ª edición (paga, no leída) | Se organiza por mecanismo y por compromiso, igual que este tema |
| Datos en varias máquinas | [Apuntes de Cambridge](https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf) de Kleppmann, caps. 2 a 7 (gratis) | Un solo hilo para replicación, relojes, consistencia y consenso |
| Procesamiento | [Paper de RDD](https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf), secciones 4 y 5 (gratis) | Explica de dónde salen las etapas y qué se rehace al fallar |
| Tablas abiertas | [Paper de Delta Lake](https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf), secciones 2 y 3 (gratis) | El problema y la solución en pocas páginas |
| Pipelines | [Functional Data Engineering](https://maximebeauchemin.medium.com/functional-data-engineering-a-modern-paradigm-for-batch-data-processing-2327ec32c42a) de Beauchemin | La idea de tarea repetible, con sus consecuencias |
| Eventos | [The Log](https://www.linkedin.com/blog/engineering/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) de Kreps, primera parte (gratis) | Une la base de datos, la réplica y el flujo en una sola idea |
| Operar todo eso | [SRE Workbook, cap. 13](https://sre.google/workbook/data-processing/) (gratis) | Objetivos de servicio para datos, con el caso de Spotify |

La elección es de esta base. El ensayo de Beauchemin se leyó entero, en una copia archivada, porque
el sitio original no dejó abrirlo; del paper de Delta, las secciones 1 a 3; el resto, por pasajes.
El paper de Delta tiene dos afirmaciones vencidas: que listar en S3 es eventualmente consistente y
que no existe la escritura condicional. Cambiaron en 2020 y en 2024, como cuenta
[almacenamiento de objetos](../Tablas-abiertas/almacenamiento-de-objetos.md).

## Cómo pesar una fuente de este campo

Buena parte de lo que se leyó la escribió alguien que vende algo relacionado. Los pesos son de esta
base.

| Tipo | Sirve para | Peso y cuidado |
|---|---|---|
| Especificación o documentación oficial | Qué garantiza una pieza | Alto para esa pieza; no compara, y a veces quedan páginas viejas |
| Paper con revisión | El mecanismo y el porqué | Alto; mirar quién firma, el año y con qué datos se midió |
| Análisis independiente (Jepsen, Vanlightly) | Si la garantía se cumple | Alto; muestra errores y no prueba su ausencia. El de Bufstream lo pagó su fabricante |
| Relato de una falla propia | Cómo se rompe de verdad | Alto para ese caso; no dice cada cuánto pasa |
| Blog de un practicante | Entender y ver un caso | Medio |
| Encuesta o comparativa de un proveedor | Saber qué se discute | Bajo; no usar sus porcentajes como adopción |
| Guía de certificación | Qué piden los empleadores y los proveedores | No dice qué funciona |

## Para entender cómo trabaja una base por dentro

| Fuente | Qué parte y en qué fijarse | Gratis | Leído |
|---|---|---|---|
| [PostgreSQL, Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html) | Entera: los punteros crecen de un lado y las filas del otro | Sí | Por pasajes |
| [PostgreSQL, Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal-intro.html) | Introducción y confiabilidad; las cachés que dicen haber escrito y no escribieron | Sí | Las secciones |
| [Use The Index, Luke!](https://use-the-index-luke.com/sql/anatomy), de Winand | «Anatomy of an SQL Index» | Sí | La entrada del capítulo |
| [Encuesta sobre LSM](https://arxiv.org/pdf/1812.07527), de Luo y Carey | Sección 2: políticas de fusión y tabla de costos | Sí | Secciones 1 a 3, por pasajes |
| [PostgreSQL, Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) | Entera; qué retiene la limpieza | Sí | Por pasajes |
| [How Good Are Query Optimizers, Really?](https://www.vldb.org/pvldb/vol9/p204-leis.pdf) | Introducción, figura 3 y sección 4: cuánto se equivocan las estimaciones | Sí | Secciones 3, 4 y conclusiones, por pasajes |
| [MonetDB/X100](https://www.cidrdb.org/cidr2005/papers/P19.pdf) | Introducción y la figura del tamaño de vector | Sí | Abstract y una sección |

## Para entender datos en varias máquinas

| Fuente | Qué parte y en qué fijarse | Gratis | Leído |
|---|---|---|---|
| [Raft, versión extendida](https://raft.github.io/raft.pdf) | Secciones 5 y 8; por qué la seguridad no depende del tiempo | Sí | Por pasajes |
| [Dynamo](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) | 4.2: anillo y nodos virtuales | Sí | Por pasajes |
| [CAP Twelve Years Later](https://sites.cs.ucsb.edu/~rich/class/cs293-cloud/papers/brewer-cap.pdf) y la [crítica de Kleppmann](https://arxiv.org/pdf/1509.05393) | Juntos: qué dice CAP y qué se le hace decir | Sí | Por pasajes |
| [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) | El dibujo del cliente pausado y el fencing token | Sí | Por pasajes |
| [Mapa de consistencia de Jepsen](https://jepsen.io/consistency) | Para ubicar el nombre de cada garantía | Sí | La página de linealizabilidad |
| [Postmortem de GitHub, 2018](https://github.blog/news-insights/company-news/oct21-post-incident-analysis/) | Un corte de 43 segundos que costó 24 horas | Sí | Casi todo |

## Para repartir un cálculo y saber si hace falta

| Fuente | Qué parte y en qué fijarse | Gratis | Leído |
|---|---|---|---|
| [MapReduce](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) | Secciones 3 y 3.6: tareas, fallas y rezagadas | Sí | Por pasajes |
| [Scalability! But at what COST?](https://www.usenix.org/system/files/conference/hotos15/hotos15-paper-mcsherry.pdf) | Entero, es corto; vale para grafos | Sí | Secciones 1, 4 y 5 |
| [Why TPC Is Not Enough](https://www.vldb.org/pvldb/vol17/p3694-saxena.pdf) | 3.1 y 4: cómo es una carga real. Autores de AWS | Sí | Secciones 1 a 3.1; el resto por pasajes |
| [Spark, SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html) | Ejecución adaptativa y «Optimizing Skew Join» | Sí | Las secciones |
| [Trino, Cost-based optimizations](https://trino.io/docs/current/optimizer/cost-based-optimizations.html) | «Join distribution selection», una pantalla | Sí | Entera |
| [Questioning the Lambda Architecture](https://www.oreilly.com/radar/questioning-the-lambda-architecture/) | Entero; cómo reprocesar con un solo sistema | Sí | Entero |

## Para trabajar con tablas abiertas

| Fuente | Qué parte y en qué fijarse | Gratis | Leído |
|---|---|---|---|
| [Especificación de Iceberg](https://iceberg.apache.org/spec/) | *Overview*, *Optimistic Concurrency*, *Scan Planning* y los formatos de borrado; qué cambia por versión | Sí | Esas partes |
| [README de Parquet](https://raw.githubusercontent.com/apache/parquet-format/master/README.md) y [PageIndex](https://raw.githubusercontent.com/apache/parquet-format/master/PageIndex.md) | Cómo está hecho el archivo y cómo se saltea | Sí | Las secciones citadas |
| [Consistencia de Iceberg, parte 2](https://jack-vanlightly.com/analyses/2024/8/5/apache-icebergs-consistency-model-part-2), de Vanlightly | Las validaciones que hace cada operación | Sí | Por pasajes |
| [Iceberg, Maintenance](https://iceberg.apache.org/docs/latest/maintenance/) | La advertencia sobre archivos huérfanos | Sí | Las secciones citadas |
| [LHBench](https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf) | Los ejes de diseño de cada formato. Versiones de 2022 y coautores de Databricks: no usar sus números para elegir | Sí | Secciones 1 a 3.2 |

## Para construir y operar pipelines

| Fuente | Qué parte y en qué fijarse | Gratis | Leído |
|---|---|---|---|
| [The problem with delta loads](https://careers.celonis.com/blog/engineering-problem-with-delta-loads), de Celonis | Cómo se pierde la fila que confirma tarde, reproducido | Sí | Las secciones citadas |
| [dbt, incremental models in depth](https://docs.getdbt.com/best-practices/materializations/4-incremental-models) | «Long-term considerations»: tardíos y deriva | Sí | La página |
| [Iceberg, branching](https://iceberg.apache.org/docs/latest/branching/) | La rama de auditoría, con comandos | Sí | La página |
| [Open Data Contract Standard](https://bitol-io.github.io/open-data-contract-standard/latest/) | Fundamentals, Schema y SLA | Sí | Índice, SLA y cambios |
| [Fine, let's talk about data contracts](https://benn.substack.com/p/data-contracts), de Stancil | La crítica; leerla junto al estándar | Sí | Las secciones citadas |
| [Cloudflare, 18 de noviembre de 2025](https://blog.cloudflare.com/18-november-2025-outage/) | Una consulta que devolvió columnas repetidas y tumbó parte de una red | Sí | Las secciones citadas |

## Para trabajar con eventos

| Fuente | Qué parte y en qué fijarse | Gratis | Leído |
|---|---|---|---|
| [Diseño de Kafka](https://kafka.apache.org/43/design/design/) | Semántica de entrega, disponibilidad y compactación; la lista de lo que garantiza y lo que no | Sí | Esas secciones |
| [Streaming 101](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/), de Akidau | Entero, antes que el paper: el vocabulario | Sí | Por pasajes |
| [The Dataflow Model](https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf) | Secciones 1 y 2: qué, dónde, cuándo y cómo | Sí | Introducción y pasajes |
| [Flink, Stateful Stream Processing](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/) | Barreras y alineación | Sí | Por pasajes |
| [Schema evolution](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html), de Confluent | La tabla de compatibilidad y el orden de actualización. Proveedor | Sí | Por pasajes |
| [Mastering Postgres Replication Slots](https://www.morling.dev/blog/mastering-postgres-replication-slots/), de Morling | Qué monitorear para no llenar el disco | Sí | Por pasajes |
| [Jepsen, Bufstream 0.1.0](https://jepsen.io/analyses/bufstream-0.1.0) | La parte del protocolo de transacciones de Kafka. Pagado por Buf | Sí | Resumen y sección de transacciones |

## Para elegir y defender una arquitectura

| Fuente | Qué parte y en qué fijarse | Gratis | Leído |
|---|---|---|---|
| [What Goes Around Comes Around... And Around...](https://db.cs.cmu.edu/papers/2024/whatgoesaround-sigmodrec2024.pdf) | Lagos y lakehouses, y las conclusiones. Opinión experta | Sí | Introducción, MapReduce y conclusiones; el resto por pasajes |
| [Lakehouse](https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf) | La introducción, como tesis de quien lo vende | Sí | Introducción |
| [«One Size Fits All»](https://cs.brown.edu/~ugur/fits_all.pdf) | Introducción y cierre: por qué se separaron los motores | Sí | Esas partes |
| [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) | El costo de operar cada pieza nueva | Sí | Por pasajes |
| [Data Mesh Principles](https://martinfowler.com/articles/data-mesh-principles.html), de Dehghani | Entero; cómo se sostienen entre sí los cuatro principios | Sí | Introducción y primeros principios |
| [Towards Avoiding the Data Mess](https://arxiv.org/pdf/2302.01713) | 4.3: los desafíos que cuentan 15 entrevistados | Sí | Abstract, 4.1 y 4.3 |
| [Migración de Hive a Spark SQL en Uber](https://www.uber.com/en-GB/blog/how-uber-migrated-from-hive-to-spark-sql-for-etl-workloads/) | La validación y sus falsos desajustes | Sí | Frases extraídas por una herramienta |

## Para practicar

- **[Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp).** Seis módulos y un proyecto de punta a punta. Gratis. Se leyó el README, no los módulos.
- **[Ruta de ingeniería de datos](ruta-de-ingenieria-de-datos.md).** Los ejercicios de esta base, con papel o con Python y SQLite.
- **[CMU 15-721](https://15721.courses.cs.cmu.edu/).** Curso sobre el interior de los motores analíticos, con videos según un buscador. El sitio no respondió, así que no se verificó.

## Libros que no se leyeron

- **Kleppmann y Riccomini, [*Designing Data-Intensive Applications*](https://dataintensive.net/), 2.ª edición (O'Reilly, 2026).** Pago. Interesan los capítulos de compromisos (1), almacenamiento (4), lotes y flujo (11 a 13), según una numeración vista en un buscador y no confirmada con el índice. Las [referencias por capítulo](https://github.com/ept/ddia2-references) son abiertas y sirven como bibliografía por sí solas.
- **Reis y Housley, *Fundamentals of Data Engineering* (O'Reilly, 2022).** Pago. Da el vocabulario y el ciclo de vida, que esta base resume en [Fundamentos de datos](../../Datos/Fundamentos/fundamentos-de-datos.md#dos-marcos-que-dividen-el-campo). Es panorama, no mecanismos, según resúmenes.
- **Akidau, Chernyak y Lax, [*Streaming Systems*](https://www.oreilly.com/library/view/streaming-systems/9781491983867/) (O'Reilly, 2018).** Pago. Nació de los artículos «Streaming 101» y «102»; el primero cubre el comienzo.
- **[Red Book](http://www.redbook.io/), 5.ª edición, de Bailis, Hellerstein y Stonebraker.** Gratis. Introducciones con opinión a los papers clásicos. Es anterior a los formatos de tabla, y solo se vio el índice.

## Lo que falta leer

> [!NOTE]
> Sin fuente todavía: una comparación independiente y reciente de costo entre warehouse y lakehouse;
> una encuesta de adopción sin patrocinador; una medición de cuántos casos necesitan tiempo real, y
> relatos de fallas de plataformas analíticas. Los que hay son de bases de aplicaciones o de
> infraestructura.
