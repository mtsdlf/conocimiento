# Fundamentos y posición contraria: Ingeniería de datos

Investigado el 2026-12-26. Marcas: **[L]** texto completo o la sección citada entera; **[M]** abstract, metadatos o primeras páginas; **[S]** resumen de buscador o de la herramienta de lectura, sin cotejar con el texto. Puntaje A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1 a 3). «Parte interesada» = vende algo que la afirmación favorece.

No repetir: la cronología Inmon/Kimball/Redshift, los marcos de Reis-Housley y DAMA y el argumento de Tigani para comercios chicos ya están en `Datos/Fundamentos/fundamentos-de-datos.md` y `Datos/datos.md`. Stonebraker-Pavlo sobre NoSQL ya está en `Bases-de-datos/Fundamentos/`.

---

## 1. Historia corta del campo

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Ghemawat, Gobioff, Leung, *The Google File System*: https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf | primaria | 3/3/2/3 | [M] |
| Dean, Ghemawat, *MapReduce* (OSDI 2004): https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf | primaria | 3/3/3/3 | [M] + pasaje de rezagados |
| Stonebraker y otros, *C-Store* (VLDB 2005): https://people.csail.mit.edu/tdanford/6830papers/stonebraker-cstore.pdf | primaria | 3/3/2/3 | [M] |
| Melnik y otros, *Dremel* (VLDB 2010): https://research.google.com/pubs/archive/36632.pdf | primaria | 3/3/2/3 | [M] |
| Kreps, Narkhede y otros, *Kafka* (NetDB 2011): https://notes.stephenholiday.com/Kafka.pdf | primaria (copia de tercero) | 3/2/2/3 | [M] |
| Zaharia y otros, *RDD* (NSDI 2012): https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf | primaria | 3/3/2/3 | [M] |
| Akidau y otros, *The Dataflow Model* (VLDB 2015): https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf | primaria | 3/3/3/3 | [M] (abstract e intro) |
| Dageville y otros, *Snowflake* (SIGMOD 2016): https://pages.cs.wisc.edu/~yxy/cs764-f20/papers/snowflake.pdf | primaria, parte interesada | 3/3/2/2 | [M] |
| Armbrust y otros, *Delta Lake* (VLDB 2020): https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf | primaria, parte interesada | 3/3/2/3 | [M] |
| Armbrust y otros, *Lakehouse* (CIDR 2021): https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf | primaria, parte interesada (Databricks) | 3/3/2/3 | [L] intro; resto por fragmentos |
| Stonebraker, Pavlo, *What Goes Around Comes Around… And Around…* (SIGMOD Record 53(2), 2024), copia: https://khoury.northeastern.edu/home/pandey/courses/cs7270/fall25/papers/intro/whatgoesaroundaround-stonebraker.pdf | primaria, opinión experta | 3/2/1/3 | [L] secciones de MapReduce y resumen 2.9; fragmentos de lakes |

El venue y año de GFS, Kafka, Spark y Snowflake son los usuales; las copias abiertas no siempre los imprimen (no verificado uno por uno).

### Línea de tiempo con su problema

1. **Archivos repartidos y cómputo tolerante a fallos (2003-2004).** GFS: «provides fault tolerance while running on inexpensive commodity hardware». MapReduce: «a programming model and an associated implementation for processing and generating large…», que esconde «the messy details of parallelization, fault-tolerance, data distribution». Ya nombra al rezagado: «a "straggler": a machine that takes an unusually long time to complete one…» (sirve para la nota de sesgo de datos; ojo: el paper habla de máquinas lentas, no de claves sesgadas).
2. **La réplica abierta y la crítica.** Stonebraker-Pavlo: Yahoo! hizo Hadoop en 2005 sobre HDFS, «a clone of the Google File System»; en 2009 un estudio mostró que los warehouses paralelos superaban a Hadoop. Su veredicto: «MapReduce Systems: They died years ago and are, at best, a legacy technology at present.» La crítica de época es DeWitt y Stonebraker, «MapReduce: A major step backwards» (2008-01-17): https://homes.cs.washington.edu/~billhowe/mapreduce_a_major_step_backwards.html [M]: «A giant step backward in the programming paradigm for large-scale data intensive applications».
3. **Columnas.** C-Store (2005): almacenar «by column rather than by row» en un motor «read-optimized». Dremel (2010): «combining multi-level execution trees and columnar data layout… aggregation queries over trillion-row tables in seconds».
4. **Memoria y log.** Spark/RDD (2012): los marcos anteriores manejan mal algoritmos iterativos y consultas interactivas; guardar en memoria mejora «by an order of magnitude». Kafka (2011): un sistema de mensajes para «collecting and delivering high volumes of log data with low latency».
5. **Flujo con tiempo de evento (2015).** Dataflow: «We as a field must stop trying to groom unbounded datasets into finite pools of information that eventually become complete», y elegir entre «correctness, latency, and cost».
6. **Warehouse en la nube (2016).** Snowflake: los warehouses tradicionales «have been designed for fixed resources and are thus unable to leverage the cloud's elasticity».
7. **Formatos de tabla (2020).** Delta: los almacenes de objetos son baratos, pero «metadata operations such as listing objects are expensive, and consistency guarantees are limited»; se agrega un log de transacciones.
8. **Lakehouse (2021).** Según quienes lo venden: el warehouse «will wither in the coming years and be replaced» por una arquitectura con «open direct-access data formats», soporte de ML y «state-of-the-art performance». Cuenta tres generaciones: warehouses on-premises con cómputo y almacenamiento acoplados; data lakes con schema-on-read que «punted the problem of data quality and governance downstream» más un warehouse aguas abajo; lakehouse.
9. **Lectura externa (2024).** Stonebraker-Pavlo: «At first glance, a data lake seems like a terrible idea for an organization: allowing any application to write arbitrary files into a centralized repository without any governance is a recipe for integrity, discovery, and versioning problems»; los lakehouses aportan el control que faltaba; y en las conclusiones: «Cloud-based object storage using open-source formats will be the OLAP DBMS archetype for the next ten years.»

---

## 2. Cómo se divide el campo y si las verticales se sostienen

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca | Vigencia |
|---|---|---|---|---|
| Google, guía Professional Data Engineer: https://services.google.com/fh/files/misc/professional_data_engineer_exam_guide_english.pdf | primaria (proveedor) | 3/2/2/2 | [L] secciones 1-4 | sin fecha leída |
| AWS, guía DEA-C01: https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html | primaria (proveedor) | 3/2/2/2 | [L] portada y pesos | actual |
| Microsoft, guía DP-700: https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700 | primaria (proveedor) | 3/2/1/2 | [L] áreas | «Skills measured as of October 19, 2026» |
| Databricks, Data Engineer Associate: https://www.databricks.com/learn/certification/data-engineer-associate | primaria (proveedor) | 2/1/1/1 | [L] pesos | actual |
| Databricks, Professional (9-oct-2026): https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Professional-Exam-Guide-9-Oct-2026.pdf | primaria (proveedor) | 2/2/2/2 | [L] portada y pesos | 2026-10-09 |

### Pesos

- **Google:** diseñar sistemas ~22 %; ingerir y procesar ~25 %; almacenar ~20 %; preparar y usar para análisis ~15 %; mantener y automatizar ~18 %. Diseño incluye portabilidad, migraciones y «federated governance model for distributed data systems» (3.4). «Streaming (e.g., windowing, late arriving data)» vive dentro de «Building the pipelines».
- **AWS:** ingestión y transformación 34 %; gestión de almacenes 26 %; operación y soporte 22 %; seguridad y gobierno 18 %.
- **Microsoft DP-700:** implementar y administrar, ingerir y transformar, monitorear y optimizar: 30–35 % cada una. Streaming es un punto dentro de ingestión.
- **Databricks Associate:** plataforma 6, ingestión y carga 21, transformación y modelado 22, jobs 16, CI/CD 10, diagnóstico y optimización 10, gobierno y seguridad 15.
- **Databricks Professional:** código Python/SQL 23, ingestión 12, manipulación 12, monitoreo 10, costo y rendimiento 15, seguridad 8, gobierno 5, despliegue 10, modelado 5. Nombra la arquitectura medallón en la descripción del candidato.

**Libros.** Reis-Housley dividen por ciclo de vida (ya explicado en Datos). DDIA 2.ª ed. (Kleppmann y Riccomini, O'Reilly, 2026; https://martin.kleppmann.com/2026/03/24/designing-data-intensive-applications-2e.html) divide por mecanismo. Capítulos vistos en resultados de buscador [S]: 1 «Trade-Offs in Data Systems Architecture», 3 «Data Models and Query Languages», 4 «Storage and Retrieval», 11 lote, 12 flujo (títulos no vistos), 13 «A Philosophy of Streaming Systems», 14 «Doing the Right Thing». O'Reilly devolvió 403: el índice completo es hueco.

### Veredicto (lectura propia, no lo dice ninguna fuente)

| Vertical | ¿Se sostiene? |
|---|---|
| Procesamiento | Sí como mecanismo (DDIA separa lote y flujo; MapReduce, Spark). Ningún examen la tiene sola: va con «ingest and process». `lote-o-flujo` cruza con Eventos; conviene que la decisión viva en un solo lado. |
| Tablas-abiertas | Se sostiene por la literatura (Delta, lakehouse, especificación Iceberg), no por la certificación: allí es parte de «almacenar». Es el recorte más dependiente de la época. |
| Pipelines | Sí, es la más respaldada (25-34 % en los exámenes). |
| Eventos | Se sostiene por libros (Kafka, *Streaming Systems*), no por las certificaciones, que funden streaming en ingestión. Está justificada porque los mecanismos son distintos (tiempo de evento, estado, offsets). |
| Arquitectura-de-datos | Sí (Google «designing data processing systems», DDIA cap. 1). Costo, migración y recuperación están respaldados por los exámenes. |

**Lo que los exámenes cubren y el árbol no tiene como vertical:** seguridad y gobierno (8-18 %, delegado a `Datos/Gobierno-y-calidad/`: conviene enlace explícito desde catálogo y arquitectura); modelado (delegado a Datos); monitoreo y diagnóstico (10-35 %; en el árbol queda repartido y solo `confiabilidad-de-datos` lo junta); preparar datos para ML/RAG (Google 4.2; fuera de alcance, declarado); control de acceso y cifrado del almacén (sin componente propio). Las certificaciones son de proveedor: sirven para saber qué se pide, no qué funciona.

---

## 3. Bibliografía de referencia

| Recurso | Qué parte | En qué fijarse | ¿Gratis? | Marca |
|---|---|---|---|---|
| Kleppmann y Riccomini, *DDIA* 2.ª ed. (2026): https://dataintensive.net/ | caps. 1, 4, 11-13 (numeración por [S]) | compromisos, no productos; límites de las garantías | No. Las referencias por capítulo sí: https://github.com/ept/ddia2-references | índice [S] |
| Reis y Housley, *Fundamentals of Data Engineering* (2022) | caps. 1-2 (ciclo), 5-8 | vocabulario y ciclo; es panorama, no mecanismos | No | [S] |
| Akidau, Chernyak, Lax, *Streaming Systems* (2018): https://www.oreilly.com/library/view/streaming-systems/9781491983867/ | cap. 1 (Streaming 101) y 2 | tiempo de evento contra tiempo de proceso, watermarks | Libro no; nació de los posts «Streaming 101/102» | [S] |
| Akidau y otros, *Dataflow Model* (URL en §1) | secc. 1-2 | qué, dónde, cuándo y cómo; el trío corrección-latencia-costo | Sí | [M] |
| Bailis, Hellerstein, Stonebraker, *Red Book* 5.ª ed.: http://www.redbook.io/ | «Large-Scale Dataflow Engines», «Interactive Analytics» | introducciones opinadas; es anterior a los formatos de tabla | Sí | [M] índice |
| Papers de §1: MapReduce, Dremel, Spark, Delta | MapReduce secc. 3; Delta entero | qué problema resolvía cada uno | Sí | [M] |
| Especificación Apache Iceberg: https://iceberg.apache.org/spec/ | «Commit Conflict Resolution and Retry», «Delete Formats», «Deletion Vectors» | cómo se vuelve base un montón de archivos | Sí | [M] índice |
| Jain y otros, *Analyzing and Comparing Lakehouse Storage Systems* (CIDR 2023): https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf | entero (corto) | compromisos copy-on-write/merge-on-read; autores de Databricks | Sí | [L] abstract, intro, conclusión |
| Data Engineering Zoomcamp: https://github.com/DataTalksClub/data-engineering-zoomcamp | 6 módulos: pipelines, orquestación, warehouses y lakehouses, analytics engineering, plataforma para IA, operación | proyecto de punta a punta | Sí («All videos, materials, and homework are free and open-source»); Spark y Kafka/Flink quedaron en el archivo `cohorts/2026/` | [L] README |
| CMU 15-721 (Pavlo): https://15721.courses.cs.cmu.edu/ | 2024: formatos y codificación, BigQuery/Dremel | interior de motores analíticos | Videos en YouTube, según buscador | [S]; el sitio no respondió |

**Recursos canónicos propuestos:** tema entero, DDIA 2.ª ed.; eventos, *Streaming Systems* + Dataflow; tablas abiertas, especificación Iceberg + paper de Delta + LHBench; procesamiento, paper de RDD + COST (contrapeso); práctica gratuita, Zoomcamp.

---

## 4. Posición contraria

### 4.1 «Hace falta procesamiento distribuido»

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| McSherry, Isard, Murray, *Scalability! But at what COST?* (HotOS 2015): https://www.usenix.org/system/files/conference/hotos15/hotos15-paper-mcsherry.pdf | primaria | 3/2/3/3 | [L] secc. 1, 4, 5 |
| Appuswamy y otros, *Scale-up vs Scale-out for Hadoop* (SoCC 2013): https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/a20-appuswamy.pdf | primaria | 3/3/2/3 | [L] abstract e intro |
| van Renen y otros, *Why TPC Is Not Enough* (PVLDB 17(11), 2024): https://vldb.org/pvldb/vol17/p3694-saxena.pdf | primaria, autores de AWS | 3/3/3/3 | [L] secc. 1-3.1; partes de 3-5 |
| Tigani, *Big Data is Dead*: https://motherduck.com/blog/big-data-is-dead/ | practicante, parte interesada | 2/2/2/2 | [L] pasajes citados |

- COST es «the hardware configuration required before the platform outperforms a competent single-threaded implementation». «many published systems have unbounded COST»; hay casos donde un hilo es «more than an order of magnitude faster than published results for systems using hundreds of cores». Ejemplo: 20 iteraciones de PageRank sobre twitter_rv (41,6 M nodos, 1,47 B aristas, 5,76 GB): Spark con 128 núcleos 857 s, GraphX 419 s, un hilo desde SSD 300 s. **Límite:** solo grafos, datasets de GB, sistemas de 2014. Los autores mismos admiten motivos para escalar: «integration with an existing ecosystem, high availability, or security».
- Appuswamy: «the majority of real-world analytic jobs process less than 100 GB of input»; «at least two analytics production clusters (at Microsoft and Yahoo) have median job input sizes under 14 GB», y 90 % de los trabajos de un cluster de Facebook bajo 100 GB. **Discrepancia interna:** la sección 2 dice de Yahoo que la mediana «is less than 12.5 GB» (estimación). Datos de 2011-2013.
- Redshift (flota real): «most tables have less than a million rows and the vast majority (98 %) has less than a billion rows»; «more than 50 % of queries finish in less than 100 ms»; «in 50 % of database clusters 80 % of queries are 1-to-1 repetitions».
- Tigani: «90% of queries processed less than 100 MB of data» (clientes de BigQuery de más de USD 1.000/año); «the vast majority of customers had less than a terabyte». No publica los datos.

**El contraargumento que hay que dar junto:** las colas. Redshift: «while less than 0.1 % of queries run longer than an 1 h, they take up ≈25 % of all resources»; entre mediana y p99.9 hay un factor 2030 en tiempo y 418 en memoria, con máximos «in the hundreds of TB». Snowflake: algunas consultas intercambian 10-100 TB de datos intermedios (URL en 4.4). Conclusión defendible: la mayoría de las **consultas y tablas** son chicas; eso no dice que la mayoría de las **organizaciones** no necesite distribución para sus pocos trabajos grandes. Ninguna fuente mide «empresas que no lo necesitan».

### 4.2 «Los formatos abiertos eliminan el encierro»

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Iceberg, REST Catalog Spec: https://iceberg.apache.org/rest-catalog-spec/ | especificación | 3/2/1/2 | [L] intro |
| Katz (lakeFS), *Unity Catalog and the Quiet Return of Vendor Lock-In* (2026-06-18): https://lakefs.io/blog/unity-catalog-quiet-return-of-vendor-lock-in/ | parte interesada | 2/2/3/2 | [L] fragmentos |
| Walia (Snowflake), CDO Magazine (2026-08-13): https://www.cdomagazine.tech/data-management/open-tables-closed-doors-why-iceberg-alone-doesnt-solve-lakehouse-interoperability | parte interesada | 2/2/2/2 | [L] fragmentos |

- El encierro se corre al catálogo. Walia: «The lock-in has moved up the stack, into the catalog and the operational layer around it»; la pregunta útil no es «Does it speak the API?» sino «What decisions does it make for us, and can we reverse them?».
- Katz: en Databricks las escrituras Iceberg «only fully work when the table is managed by Unity Catalog»; las tablas de catálogos ajenos quedan de solo lectura. «An open table format without open, interchangeable catalogs is only open in name.» Son acusaciones de competidores (lakeFS elogia a Snowflake; Walia trabaja en Snowflake): verificar contra documentación de Databricks antes de afirmarlo como hecho.
- Lado a favor: la especificación REST define «a common API… for interacting with any Iceberg catalog».
- La apertura no iguala rendimiento. LHBench, mismo motor (Spark): en TPC-DS de lectura el rendimiento «varies by 1.7× between systems on average and ranges up to 10× for individual queries»; en carga y merge, más de 5×. Escrituras concurrentes: cada una escribe metadatos al almacén de objetos, «often >50 ms», «which limits overall QPS». Datos de 2022-2023.
- El propio paper de lakehouse: «a metadata layer adds management capabilities, it is not sufficient to achieve good SQL performance»; el log sobre S3 «limits the rate of transactions/second»; Delta, Iceberg y Hudi «only support transactions on one table at a time» (estado de 2021).

**Hueco:** costo de egreso y de reescribir SQL, permisos y orquestación al salir: sin fuente con números.

### 4.3 «Hay que ir a tiempo real»

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Databricks, *Batch vs. streaming*: https://docs.databricks.com/aws/en/data-engineering/batch-vs-streaming | doc oficial, parte interesada | 3/2/2/2 | [L] tabla y recomendaciones |
| Kreps, *Questioning the Lambda Architecture* (2014-07-02): https://www.oreilly.com/radar/questioning-the-lambda-architecture/ | practicante (creador de Kafka) | 3/2/2/3 | [S] |
| Dataflow Model (§1) | primaria | 3/3/3/3 | [M] |

- **No hay estudio empírico** que mida cuántos casos justifican tiempo real. El «90 % no lo necesita» que circula en blogs no tiene fuente: no usarlo.
- A favor de lote: la guía de Databricks recomienda para silver y gold «Use batch processing (with incremental refresh in materialized views)», y de streaming avisa: «Results cannot always be accurate, considering out-of-order and late-arrival data.»
- **En contra** (discrepa con la tesis): la misma guía dice que para bronze «Streaming processing is generally a better choice», y en su tabla que el streaming es eficiente porque procesa solo lo nuevo y que el lote reprocesa. Streaming incremental disparado no es lo mismo que baja latencia continua: la nota `lote-o-flujo` debe separar **modelo de cómputo** (incremental) de **latencia** (segundos).
- Kreps contra Lambda: mantener código «that needs to produce the same result in two complex distributed systems» es doloroso y «I don't think this problem is fixable»; propone retener el log y reprocesar lanzando una segunda versión del trabajo hacia otra salida y cambiar al alcanzarla (sirve a `reproceso-de-datos`).
- Redshift matiza: «Customers are running live, latency sensitive dashboard workloads at high concurrency», con ingesta «every few minutes or sometimes continuously».
- Cómo decidir (síntesis propia): número de frescura pedido, qué decisión cambia con él, costo de 15 min de atraso.

### 4.4 «Separar cómputo y almacenamiento es gratis»

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Vuppalapati y otros, *Building an Elastic Query Engine on Disaggregated Storage* (NSDI 2020): https://www.usenix.org/system/files/nsdi20-paper-vuppalapati.pdf | primaria, con autores de Snowflake | 3/3/3/3 | [L] abstract e intro |

- La separación se justifica (mezcla de cargas, elasticidad), pero los almacenes existentes «fall short of providing the necessary latency and throughput performance» para datos intermedios; hizo falta un almacén efímero propio con caché write-through para reducir «the additional network load caused by compute-storage disaggregation» y la pérdida de localidad. Aciertos de caché: 60-80 % según el tipo de consulta (datos de febrero 2018, ~70 M de consultas).
- El volumen intermedio «has little or no correlation with the amount of persistent data read»: no se dimensiona por el tamaño de la tabla. Solo ~20 % de los clusters pedían escalado elástico.

### 4.5 «Exactamente una vez»

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Treat, *You Cannot Have Exactly-Once Delivery* (2015): https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/ | practicante | 2/2/2/2 | [L] pasajes |
| Apache Kafka 4.1, Design: https://kafka.apache.org/41/design/design/ | doc oficial | 3/3/2/2 | [L] «Message Delivery Semantics» |
| Kingsbury, Jepsen, *Bufstream 0.1.0* (2024-11-12): https://jepsen.io/analyses/bufstream-0.1.0.pdf | primaria; financiada por Buf | 3/3/3/3 | [L] resumen, §6.3 y pasajes sobre transacciones |
| Kafka 4.0, anuncio (2025-03-18): https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/ | oficial | 3/1/1/1 | [L] línea KIP-890 |
| Databricks, garantías de procesamiento: https://docs.databricks.com/aws/en/ldp/best-practices/processing-guarantees | doc oficial | 2/2/2/1 | [L] pasajes |

- **Entrega:** «Within the context of a distributed system, you cannot have exactly-once message delivery»; lo que se hace es «faking it», con mensajes idempotentes o deduplicación.
- **Lo que Kafka promete:** entrega exactamente una vez «when reading, processing and writing data on Kafka topics»; hacia otros destinos «generally requires cooperation with such systems»; por defecto, al menos una vez. Advierte que muchos reclamos ajenos son engañosos: «it is important to read the fine print».
- **Procesamiento:** Databricks define exactamente una vez como efecto («every record affects the result as if it were processed precisely one time»), limitado a tablas administradas; en los bordes hay que escribir idempotente, y los duplicados de la fuente «is your responsibility». Treat y los proveedores no se contradicen: hablan de entrega y de efecto.
- **La implementación falló:** Jepsen halló «write loss, aborted read, and torn transactions caused by the lack of message ordering constraints in the Kafka transaction protocol», que afectaban a Kafka y compatibles y «remain unresolved»; «The Kafka transaction protocol is fundamentally broken and must be revised». Reprodujo lecturas abortadas y transacciones partidas en Kafka mismo (KAFKA-17754). Se esperaba que KIP-890 lo arreglara. Kafka 4.0 anuncia: «The second phase of KIP-890 has been completed. It reduces the chances of "zombie transactions"». **Hueco:** no se halló re-prueba independiente; no afirmar ni que está roto hoy ni que está arreglado.

### 4.6 «Data mesh resuelve el cuello de botella»

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Goedegebuure y otros, *Data Mesh: A Systematic Gray Literature Review* (v3, 2024): https://arxiv.org/pdf/2304.01062 | primaria (revisión) | 3/3/2/3 | [L] abstract, intro, preocupaciones |
| Bode y otros, *Towards Avoiding the Data Mess* (v4, 2024): https://arxiv.org/pdf/2302.01713 | primaria cualitativa; varios autores de IBM | 2/3/3/3 | [L] abstract, desafíos, límites |
| Dehghani, principios: https://martinfowler.com/articles/data-mesh-principles.html | primaria de la propuesta | 3/3/2/3 | [M] |
| Starburst, *Data Mesh: What Happened?* (2025-12-23): https://www.starburst.io/blog/data-mesh-what-happened/ | parte interesada | 2/2/2/1 | [L] pasajes |

- La evidencia es delgada, no negativa. Revisión de 114 artículos de industria: «little academic literature exists on the data mesh topic». Preocupaciones que recoge: cambio organizacional, falta de talento («there is a lack of experienced data engineers»), duplicación de datos y costo, duplicación de esfuerzo, deuda técnica, complejidad.
- 15 entrevistas: el desafío principal es la gobernanza federada; luego el traspaso de responsabilidad, metadatos, comprensión, recursos y resistencia. Los autores admiten que los entrevistados pueden presentar sus implementaciones «as more successful than they actually are» y que sus arquetipos «lack quantitative evidence».
- Gartner (Hype Cycle 2022) lo marcó «obsolete before plateau»; es un **pronóstico**, leído solo por secundarias (Starburst). Que repitió en 2025 es [S] (https://atlan.com/gartner-data-mesh, parte interesada). No escribir «data mesh fracasó».

### 4.7 «Los contratos de datos se adoptan»

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Sanderson, *Why you can't seem to adopt data contracts…* (2026-07-21): https://www.gable.ai/blog/why-you-cant-seem-to-adopt-data-contracts-no-matter-how-hard-you-try | parte interesada (promotor y proveedor) que se autocorrige | 3/2/2/3 | [L] pasajes |
| BARC, *Data Products & Contracts 2026*: https://barc.com/research/data-products-contracts-2026/ | encuesta patrocinada por Actian | 2/2/1/2 | [M]; el 61 % es [S] |

- Sanderson: la cobertura completa en una empresa grande no se logra porque «the binding constraint is not technical»; «A contract enforces what people have already agreed about a piece of data. It cannot produce the agreement.» Cita a GoCardless: unos treinta contratos en seis meses, 50-60 % de la comunicación asíncrona entre servicios (caso no abierto en su fuente).
- **Discrepancia:** BARC (308 encuestados, en línea) reportaría ~61 % con contratos en uso operativo (https://www.actian.com/blog/data-intelligence/barc-x-actian-research-data-products-enter-the-enterprise-roll-out-phase/, [S]). Muestra autoseleccionada, patrocinador interesado, y «usar en algún proyecto» no es adopción amplia. No sostener «no se adoptan» como hecho: sí «la cobertura amplia es difícil y la evidencia es de parte».

### 4.8 «Las capas medallón son la arquitectura»

- Documentación oficial de Databricks: https://docs.databricks.com/aws/en/lakehouse/medallion [L]: es un «data design pattern» y «Following the medallion architecture is a recommended best practice but not a requirement.» (A/P/E/U 3/2/2/2, parte interesada.)
- Críticas halladas solo en blogs [S], sin medición: copiar y reprocesar datos en cada capa; proliferación de tablas gold con definiciones divergentes; silver como cajón de reglas; la latencia empuja a saltear capas. InfoQ «Rethinking medallion» (https://www.infoq.com/articles/rethinking-medallion-architecture/) no se pudo abrir. **Hueco:** ningún estudio con costo medido. Tratarlo como convención de nombres para etapas, no como mecanismo (juicio propio).

---

## 5. Concepciones erróneas (documentadas arriba)

| Frase | Corrección | Fuente |
|---|---|---|
| «Si escala, es eficiente» | Un sistema puede escalar bien por tener mucha sobrecarga: «any system can scale arbitrarily well with a sufficient lack of care in its implementation» | COST |
| «Todos tenemos big data» | La mayoría de tablas y consultas son chicas; las colas concentran recursos | Redshift, Appuswamy |
| «El benchmark TPC representa mi carga» | La carga real escribe mucho, repite consultas y tiene colas largas | Redshift |
| «El broker da exactamente una vez, entonces mi pipeline también» | Vale dentro de los tópicos; afuera hay que cooperar o ser idempotente | Kafka, Databricks; lista de mitos en https://dzone.com/articles/exactly-once-processing [S] |
| «Formato abierto = sin encierro» | El catálogo, la gobernanza y la operación también encierran | §4.2 |
| «Un data lake es tirar archivos» | Sin gobierno da problemas de integridad, descubrimiento y versiones | Stonebraker-Pavlo |
| «Medallón es obligatorio» | La documentación de Databricks dice que no | §4.8 |
| «Gartner dijo que data mesh murió» | Predijo que quedaría obsoleto | §4.6 |
| «Los contratos son un problema de YAML/CI» | El acuerdo es organizacional | Sanderson |
| «Hay que tener Lambda para tener flujo y lote» | Se puede reprocesar desde el log | Kreps |

Para la nota de posiciones en conflicto: warehouse vs lakehouse (Armbrust 2021 vs Stonebraker-Pavlo, que lo aceptan para OLAP; LHBench muestra diferencias entre formatos); lote vs flujo (Kreps y Dataflow vs guía «batch en silver/gold»); centralizar vs federar (Dehghani vs evidencia delgada).

---

## Huecos

1. Índices completos de DDIA 2.ª ed., *Fundamentals of Data Engineering* y *Streaming Systems* (O'Reilly bloquea).
2. No se leyeron enteros los papers históricos (abstract e intro); venues de GFS, Kafka, Spark, Snowflake no cotejados.
3. Sin estudio empírico sobre necesidad de tiempo real, proporción de organizaciones que requieren distribución, costo medido del medallón ni costo real de salida de una plataforma.
4. Sin re-prueba independiente de transacciones Kafka tras KIP-890.
5. Gartner sin fuente primaria. Adopción de contratos sin encuesta independiente.
6. Acusaciones sobre Unity Catalog sin cotejar con documentación de Databricks ni fecha posterior.
7. Certificación SnowPro Data Engineer sin guía oficial; CMU 15-721 y cursos de Berkeley/MIT sin verificar.
8. No se buscó la posición contraria sobre orquestación por assets contra tareas, «ELT siempre», ni «un motor para todo» (pertenecen a otros ángulos o quedan pendientes).
