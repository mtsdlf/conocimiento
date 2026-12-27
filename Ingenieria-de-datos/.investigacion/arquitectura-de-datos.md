# Arquitectura de datos: informe de investigación

Fecha de lectura de todas las URL: 2026-12-26.

**Marcas.** [L] sección citada leída entera. [F] fragmentos localizados por búsqueda dentro del texto descargado (no la sección entera). [M] abstract o metadatos. [S] resumen de buscador u otro intermediario. Las páginas de Uber se leyeron a través de un modelo intermedio que extrajo las frases: se marcan [S-extracto] y conviene cotejar la literalidad antes de citarlas.

**Puntaje** A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1 a 3). «Parte» = parte interesada. «Inferencia» = lectura mía, sin fuente directa.

---

## 0. La división de la vertical

- Los seis componentes se sostienen, con dos observaciones.
- `warehouse-o-lakehouse` se está corriendo de «dos productos» a «quién gobierna el catálogo y quién puede escribir»: los warehouses leen y escriben Iceberg y los lakehouses venden catálogo (ver §2). Inferencia: la nota debería preguntar eso, no «cuál de los dos».
- `migracion-y-recuperacion` junta un cambio planificado y la reacción a una falla. Comparten la técnica (comparar estados, conservar un punto de retorno), pero son dos problemas. Se puede dejar junto si la nota tiene dos mitades explícitas. La recuperación se cruza con `Pipelines/reproceso-de-datos`, `Tablas-abiertas/mantenimiento-de-tablas`, `catalogo-de-tablas` y `Eventos/estado-y-checkpoints`; lo propio de acá es la **coherencia entre ellos**.
- No repetir: definiciones de warehouse, lake y lakehouse (`Datos/Modelado-y-almacenamiento/almacenes-analiticos.md`), precios de motores (`motores-analiticos.md`), Tigani y el negocio chico (`Datos/datos.md`), mecanismo de strangler fig, fórmula de costo unitario (`Cloud/FinOps/costo-unitario.md`), «empezar simple» (`Arquitectura/Decisiones/empezar-simple.md`).

---

## 1. requisitos-de-una-plataforma

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Google, *SRE Workbook*, cap. 13 Data Processing Pipelines: https://sre.google/workbook/data-processing/ | primaria (práctica) | 3/2/3/3 | [L] apartado de SLO |
| van Renen y otros, *Why TPC Is Not Enough*, PVLDB 17(11), 2024: https://www.vldb.org/pvldb/vol17/p3694-saxena.pdf | primaria; autores de AWS (parte) | 3/3/3/3 | [L] intro, 3.1, 4.1, 5.4; resto [F] |
| J. Little, *Little's Law as Viewed on Its 50th Anniversary*, Operations Research 59(3), 2011: https://people.cs.umass.edu/~emery/classes/cmpsci691st/readings/OS/Littles-Law-50-Years-Later.pdf | primaria | 3/3/2/2 | [F] |
| AWS Well-Architected, objetivos de recuperación: https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html | primaria (parte) | 2/1/1/1 | [F] |
| Snowflake, multi-cluster: https://docs.snowflake.com/en/user-guide/warehouses-multicluster ; Redshift concurrency scaling: https://docs.aws.amazon.com/redshift/latest/dg/concurrency-scaling.html | primaria (parte) | 3/2/1/1 | [F] |

### Afirmaciones

**Qué es.** Convertir «queremos datos rápidos» en cuatro familias de números que deciden el diseño: volumen (total y por consulta), frescura, concurrencia y restricciones (corrección, recuperación, residencia, presupuesto). Esta agrupación es del árbol; no hallé una fuente que la proponga así.

**Frescura como SLO de punta a punta.** El Workbook ejemplifica: «99% of all user actions that impact the user score to be reflected in the scoreboard within 30 minutes». Sobre medir por etapa: «customers only care about the SLO for the sum of all stages». https://sre.google/workbook/data-processing/

**Corrección es otro requisito, distinto de frescura.** Ejemplo literal: «no more than 0.1% of your invoices are incorrect per quarter». Y el modo de falla de medir solo por etapa: cada etapa informa que está bien, una agrega un campo, la siguiente lo descarta: «Both jobs think they are correct, but the user doesn't see the data». Misma URL.

**Prioridades por nivel.** El caso Spotify del mismo capítulo define SLO de *timeliness, completeness, skewness* sobre baldes horarios y parte la puntualidad en «three priority tiers: high, normal, and low»; solo los eventos financieros tienen SLO de desvío. Sirve como ejemplo concreto de que no todo dato merece el mismo número. Misma URL.

**Concurrencia: cómo estimarla.** Ley de Little: «the average number of items in a queuing system, denoted L, equals the average arrival rate of items to the system, λ, multiplied by the average waiting time of an item in the system, W» (L = λW; en el texto extraído la λ sale mal codificada). URL de Little. Ejemplo propio (inferencia): 20 consultas/s de tableros que tardan 3 s son 60 consultas en vuelo en promedio; con 30 s son 600. El promedio no da el pico.

**Qué pasa cuando no alcanza: cola.** Snowflake: si no hay recursos para todas las consultas, las encola; con multi-cluster, al encolarse «Snowflake automatically starts additional clusters, up to the maximum number». Redshift: las consultas elegibles van a un clúster de escalado «instead of waiting in a queue». URLs de la tabla.

**Cómo es una carga real** (telemetría de Redshift, mayormente un mes, clústeres aprovisionados; https://www.vldb.org/pvldb/vol17/p3694-saxena.pdf):
- Tableros en vivo: «The p95 response time is often < 3 seconds as some user is waiting on the dashboard to render», con ingesta «every few minutes or sometimes continuously».
- Repetición: «in 50 % of database clusters 80 % of queries are 1-to-1 repetitions of previously seen queries».
- Cola larga: la mayoría de las consultas dura menos de 100 ms, pero «less than 0.1 % of queries run longer than an 1 h, they take up ≈25 % of all resources».
- Variación: 75 % de los clústeres son más estables que los dos ejemplos variables del paper; hay patrón laborable contra fin de semana.
- Conclusión: TPC-H/DS no representa esto. Un requisito no se valida con un benchmark público.
- Sesgo: es la flota de un proveedor, publicada por él; el dataset Redset está en https://github.com/amazon-science/redset (no abierto por mí).

**Recuperación como requisito con número.** RTO: «the maximum acceptable delay between the interruption of service and restoration of service». RPO: «the maximum acceptable amount of time since the last data recovery point». URL de AWS.

**Gana/paga.** Gana: descartar opciones con un número (p. ej. frescura de horas descarta flujo continuo). Paga: medir antes de diseñar, y números inventados que sobredimensionan. **Cómo falla:** SLO por etapa en verde y usuario sin dato; «tiempo real» sin número; dimensionar por volumen total cuando lo que cuesta es lo escaneado por consulta (inferencia). **Diagnóstico:** medir en el consumidor la edad del dato más viejo faltante; distribución (no promedio) de duración y de cola. **Se confunde:** frescura con latencia de consulta; SLO con SLA; volumen guardado con volumen procesado.

**Recurso canónico:** SRE Workbook cap. 13, apartados de SLO y caso Spotify; fijarse en el SLO de punta a punta. Complemento: Redset §3.1 y §4 para saber qué medir de una carga.

---

## 2. warehouse-o-lakehouse

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Jain, Kraft, Power y otros, *Analyzing and Comparing Lakehouse Storage Systems*, CIDR 2023: https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf | primaria; dos autores ligados a Databricks (Das, Zaharia) | 3/3/3/3 | [L] intro; resultados [F] |
| Pedreira y otros, *Composable Data Management System Manifesto*, PVLDB 16(10), 2023: https://www.vldb.org/pvldb/vol16/p2679-pedreira.pdf | primaria (posición) | 3/2/1/2 | [F] |
| Stonebraker y Pavlo, *What Goes Around Comes Around... And Around*, SIGMOD Record 53(2), 2024: https://db.cs.cmu.edu/papers/2024/whatgoesaround-sigmodrec2024.pdf (leído en la copia https://khoury.northeastern.edu/home/pandey/courses/cs7270/fall25/papers/intro/whatgoesaroundaround-stonebraker.pdf) | primaria (opinión experta) | 3/3/2/3 | [L] intro y conclusión; resto [F] |
| Databricks, Iceberg reads (UniForm): https://docs.databricks.com/aws/en/delta/uniform | primaria (parte) | 3/2/2/3 | [L] limitaciones; resto [F] |
| Snowflake, Iceberg tables: https://docs.snowflake.com/en/user-guide/tables-iceberg | primaria (parte) | 3/3/1/3 | [F] |
| Especificación Iceberg: https://iceberg.apache.org/spec/ ; REST Catalog (OpenAPI): https://raw.githubusercontent.com/apache/iceberg/main/open-api/rest-catalog-open-api.yaml | primaria | 3/3/1/2 | [F] |
| AWS, egreso gratis al irse: https://aws.amazon.com/blogs/aws/free-data-transfer-out-to-internet-when-moving-out-of-aws/ | primaria (parte) | 3/1/1/2 | [L] |
| AWS Price List, transferencia us-east-1: https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSDataTransfer/current/us-east-1/index.json (publicada 2026-12-16) | primaria | 3/1/1/2 | [F] filtro por salida a internet |
| Comisión Europea, Data Act explained: https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained | primaria | 3/1/1/2 | [F] |
| Dremio, State of the Data Lakehouse 2024 (encuesta de 2023): https://www.dremio.com/wp-content/uploads/2023/11/whitepaper-2024-state-of-the-data-lakehouse_report.pdf | secundaria, proveedor (parte) | 1/1/1/2 | [F] con metodología |
| Dremio 2025, comunicado: https://manilatimes.net/2025/01/09/tmt-newswire/globenewswire/new-state-of-the-data-lakehouse-in-the-ai-era-report-shows-data-lakehouses-accelerating-ai-readiness-for-85-of-firms/2036213 ; cobertura: https://www.dremio.com/newsroom/why-data-lakehouses-are-poised-for-major-growth-in-2025/ | secundaria (parte) | 1/1/1/1 | [F] |

### Afirmaciones

**La disyuntiva.** Integrado: un motor controla formato, metadatos y optimización. Abierto: archivos y formato de tabla públicos, varios motores. El paper del lakehouse (ya citado en las notas) es la tesis de parte.

**Contrapeso independiente en tono.** Stonebraker y Pavlo: «Cloud-based object storage using open-source formats will be the OLAP DBMS archetype for the next ten years». Atribuyen el empuje al costo: el almacenamiento de objetos es «much cheaper per gigabyte than proprietary data warehouses», y describen que los proveedores viejos veían al DBMS como «gatekeepers» de los datos. Advierten que en lagos sobre archivos el motor a menudo «completely lack statistics on newly ingested data files», lo que exige planificación adaptativa. URL de SIGMOD Record.

**Mismo «abierto», distinto rendimiento.** LHBench (TPC-DS, Delta/Hudi/Iceberg, versiones de 2022: volátil): «performance varies by 1.7× between systems on average and ranges up to 10× for individual queries». La diferencia se explica casi toda por tiempo de lectura de datos, y en consultas selectivas por cómo se accede a los metadatos (7–12× en una tabla de 200 mil archivos, según el fragmento). El paper compara formatos sobre un motor, no warehouse contra lakehouse. https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf

**Composabilidad como programa, no como estado.** El manifiesto sostiene que la fragmentación y la falta de reutilización son el problema y propone una pila de componentes reusables. https://www.vldb.org/pvldb/vol16/p2679-pedreira.pdf

**Interoperabilidad real: leer no es escribir.**
- UniForm: «Iceberg client support is read-only. Writes are not supported.» La metadata Iceberg se genera «asynchronously» (atraso posible); con commits frecuentes, un segundo proceso de generación concurrente no se dispara; «Deletion vectors aren't supported for Iceberg v2 reads»; activar la función sube el protocolo de escritura y «Only clients that support this table feature can write to the table»; no se puede quitar después `columnMapping`. https://docs.databricks.com/aws/en/delta/uniform
- Snowflake, catálogo externo: «An Iceberg table that uses an external catalog provides limited Snowflake platform support.» Sin clustering para esas tablas; no soporta *equality deletes* (salvo DELETE en tablas con catálogo propio). Con catálogo Snowflake, «Third-party clients can't append to, delete from, or upsert data to Iceberg tables that use Snowflake as the catalog». https://docs.snowflake.com/en/user-guide/tables-iceberg
- **Tensión dentro de la misma página:** otra sección describe escrituras de motores externos vía Horizon Iceberg REST Catalog (con límites: sin CTAS externo, sin *equality deletes*, «You can't roll back a table to a previous snapshot»). Probablemente la primera frase se refiere al acceso directo sin pasar por ese catálogo (inferencia; verificar al escribir). Volátil.
- El REST Catalog de Iceberg define un commit multitabla: «Commit updates to multiple tables in an atomic operation» (`/v1/{prefix}/transactions/commit`). Que el spec lo defina no implica que cada catálogo y motor lo use. URL del OpenAPI.
- La especificación: «Version 4 is under active development and has not been formally adopted». Antes de v4 «all path fields must contain fully-qualified paths»: copiar una tabla a otro bucket no es copiar archivos (ver §6). https://iceberg.apache.org/spec/

**Costo de salida.**
- Lista AWS us-east-1 a internet (publicación 2026-12-16): 0,090 USD/GB los primeros 10 TB/mes (pasado el tramo gratuito), 0,085 los 40 TB siguientes, 0,070 los 100 TB siguientes, 0,050 desde 150 TB. Cálculo propio: 50 TB (51.200 GB) ≈ 4.400 USD, sin descuentos.
- AWS exime el egreso al irse: «we're waiving data transfer out to the internet (DTO) charges when you want to move outside of AWS», con pedido a soporte; una actualización fechada «10/8/26» fija 180 días para completar fuera de la UE. Es para irse, no para operar con un motor en otra nube. URL del blog.
- Data Act (UE): aplica desde el 12-09-2025 y «will also entirely remove switching charges, including charges for data egress (i.e. charges for data transit), from 12 January 2027». Hasta entonces se admite cobrar costos. URL de la Comisión. (Faltan 17 días a la fecha de este informe.)
- Egreso cotidiano entre regiones o nubes sigue existiendo: Snowflake avisa cargos al consultar tablas cuyo volumen externo está en otra región. URL de Snowflake.
- Inferencia clave: el costo de salida dominante no suele ser el egreso, sino reescribir SQL, pipelines, permisos y catálogo (ver la migración de Uber, §6). No hallé fuente independiente que lo cuantifique.

**Evidencia de adopción y sus sesgos.**
- Dremio, encuesta de 2023: 500 profesionales de empresas de 1.000 o más empleados, por Propeller Insights, «sponsored by Dremio». «65% of respondents estimating more than half of their analytics are running on a data lakehouse»; «31% of survey respondents are using Apache Iceberg now, and over a third are on Delta Lake (39%)»; y «84% of respondents said they or their organization have fully or partially implemented data mesh». Esa última cifra es un buen indicio de que la muestra o las definiciones no sirven para medir adopción (inferencia).
- Encuesta siguiente (Q4 2024, 563 decisores): la cobertura dice «55% of organizations running the majority of their analytics on these platforms», proyectado a 67 %; 41 % de usuarios de lakehouse migraron desde warehouses en la nube. El 55 % de un año contra el 65 % del anterior muestra que no son series comparables. La cobertura atribuye la encuesta a McKnight Consulting Group y el comunicado a Propeller Insights (con comentario de McKnight).
- Telemetría que va en contra del relato: en Redshift, «parquet ... appear to be seldom used compared to the more established and human-readable formats, such as CSV and JSON» para COPY y tablas externas. No mide lakehouses fuera de Redshift. URL de Redset.

**Gana/paga.** Abierto gana: varios motores sobre una copia, datos propios, almacenamiento barato. Paga: elegir y operar catálogo y mantenimiento, el mínimo común denominador de funciones entre motores, permisos por fuera del motor. Integrado gana: menos piezas, optimización y gobierno juntos; paga: formato y precio de un proveedor.

**Cómo falla y diagnóstico.** «Abierto» que solo un motor escribe; metadata de compatibilidad atrasada (revisar estado de conversión); cliente que no soporta una función de la tabla (revisar versión y features antes de activarlas). **Cómo se decide** (inferencia): contar motores que *hoy* necesitan escribir o leer la misma tabla; si es uno, la apertura es una opción a futuro cuyo precio se paga ahora. Probar la matriz motor × operación × catálogo con datos propios. El dato que cambiaría la respuesta: un segundo motor obligatorio (ML, otra nube, un cliente externo). **Se confunde:** formato de archivo abierto con formato de tabla abierto y con catálogo abierto; código abierto con portabilidad.

**Recurso canónico:** LHBench §1–3 para los ejes de diseño; la sección de limitaciones de UniForm y de Snowflake Iceberg como ejemplos de la letra chica. Para la posición: Stonebraker y Pavlo, sección de Data Lakes/Lakehouses.

---

## 3. eleccion-de-motores

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Stonebraker y Çetintemel, *«One Size Fits All»*, ICDE 2005: https://cs.brown.edu/~ugur/fits_all.pdf | primaria | 3/2/3/3 | [L] abstract, intro, conclusión |
| Stonebraker y Pavlo 2024 (ver §2) | primaria | 3/3/2/3 | [L]/[F] |
| Dittrich y Jindal, *Towards a One Size Fits All Database Architecture*, CIDR 2011: https://www.cidrdb.org/cidr2011/Papers/CIDR11_Paper25.pdf | primaria (visión) | 3/2/1/3 | [M]+intro [F] |
| Fowler, *PolyglotPersistence*, 2011: https://martinfowler.com/bliki/PolyglotPersistence.html | primaria (práctica) | 3/1/2/2 | [L] |
| McKinley, *Choose Boring Technology*: https://mcfunley.com/choose-boring-technology | primaria (práctica) | 2/2/2/3 | [F] |
| GitLab, *Two sizes fit most: PostgreSQL and ClickHouse*, 2022: https://about.gitlab.com/blog/two-sizes-fit-most-postgresql-and-clickhouse/ | secundaria con experiencia; GitLab | 2/2/2/2 | [L] |

### Afirmaciones

**La tesis de 2005.** El mercado «will fracture into a collection of independent database engines, some of which may be unified by a common front-end parser». Argumento con flujo y warehouse: en el benchmark Linear Road las soluciones tradicionales quedan «nearly an order of magnitude slower» que un motor especializado. Contra los varios motores, los propios autores enumeran por qué los proveedores mantenían uno: costo de mantenimiento que crece «at least linearly with the number of code lines», compatibilidad, venta. Ese argumento vale igual para quien opera una plataforma (inferencia). Los autores tenían una empresa de streaming (StreamBase). https://cs.brown.edu/~ugur/fits_all.pdf

**Réplica académica.** OctopusDB propone «a unified, one size fits all data processing architecture» con un log primario y vistas de almacenamiento; el diagnóstico: un «zoo of systems» que «makes life of a company harder and more costly». Es una visión, no un sistema adoptado. URL de CIDR 2011.

**Veinte años después.** Stonebraker y Pavlo: los sistemas que se apartaron de SQL y el modelo relacional «have not dominated the DBMS landscape and often only serve niche markets»; sobre vectores, «Such indexes are a feature, not the foundation of a new system architecture», y «The change to columnar storage revolutionized OLAP DBMS architectures». No contradice 2005: separan modelo de datos (converge) de implementación (columnar sí se separó). https://db.cs.cmu.edu/papers/2024/whatgoesaround-sigmodrec2024.pdf

**La versión práctica.** GitLab: la predicción de que el OLAP se separaría «has largely come to pass», y para analítica las ventajas «are substantial enough that having a separate database engine is warranted»; para el resto, PostgreSQL resiste. Nota: llamar «dos tamaños» no prueba que dos basten en otra empresa.

**El costo de sumar otro.** Fowler: «This will come at a cost in complexity. Each data storage mechanism introduces a new interface to be learned». McKinley: «every company gets about three innovation tokens» (él mismo dice que el modelo es aproximado); «the long-term costs of keeping a system working reliably vastly exceed any inconveniences you encounter while building it»; el peso operativo se llama «operations» y «cognitive overhead»: monitorear, probar, arrancar. URLs de la tabla.

**Sumar un motor en datos suma además** (inferencia): una copia más, un pipeline que la mantenga, otra definición de permisos, otro lugar donde los números pueden no coincidir, otra cosa que restaurar coherente (§6).

**Mecanismo de la nota (propuesta, inferencia):** patrón de acceso → motor: transacciones por clave; escaneo y agregación; búsqueda de texto o similitud; lectura puntual de baja latencia; log de eventos. Empezar con uno y sumar solo ante un requisito medido de §1 que el actual no cumple tras ajustar (particiones, índices, vistas materializadas). La frecuente repetición de consultas medida en Redset sugiere probar caché y vistas antes que otro motor.

**Cómo falla.** Motor sumado para una sola consulta; copia que diverge sin reconciliación; nadie de guardia que lo conozca. En sentido contrario: analítica sobre la base transaccional que degrada la aplicación. **Diagnóstico:** contar pipelines que solo existen para alimentar motores; horas de guardia por motor. **Se confunde:** un motor por patrón con uno por equipo; «usar Postgres para todo» con no tener nunca un segundo motor; HTAP con «una sola copia».

**Recurso canónico:** el paper de 2005 (§1–2 y cierre) junto a la conclusión de 2024, y McKinley para el costo operativo.

---

## 4. dominios-y-federacion

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Dehghani, *How to Move Beyond a Monolithic Data Lake...*, 2019: https://martinfowler.com/articles/data-monolith-to-mesh.html | primaria | 3/3/2/3 | [F] |
| Dehghani, *Data Mesh Principles and Logical Architecture*, 2020: https://martinfowler.com/articles/data-mesh-principles.html | primaria | 3/3/2/3 | [L] intro y principios iniciales; resto [F] |
| Bode, Kühl, Kreuzberger, Hirschl, *Towards Avoiding the Data Mess*, arXiv 2302.01713v4: https://arxiv.org/pdf/2302.01713 (autores en IBM y KIT) | primaria empírica | 2/3/2/3 | [L] 4.1 y 4.3; resto [F] |
| Goedegebuure y otros, *Data Mesh: A Systematic Gray Literature Review*, arXiv 2304.01062v3: https://arxiv.org/pdf/2304.01062 | secundaria | 2/2/1/2 | [M] abstract e intro |
| Kernstock y otros, ECIS 2024, caso único: https://www.alexandria.unisg.ch/server/api/core/bitstreams/87edaae9-7dcd-4c9b-9574-188853d9f848/content | primaria empírica | 2/2/2/2 | [M] |
| Estudio de diez empresas suizas, Informing Science: https://www.informingscience.org/Publications/5509 | primaria empírica | 2/2/1/3 | [M] |
| Thoughtworks, *The state of data mesh in 2026*: https://www.thoughtworks.com/insights/blog/data-strategy/the-state-of-data-mesh-in-2026-from-hype-to-hard-won-maturity | secundaria; consultora que lo vende y empleó a Dehghani (parte) | 2/2/1/2 | [L] cuerpo |

### Afirmaciones

**Qué es.** Cuatro principios: «domain-oriented decentralized data ownership and architecture, data as a product, self-serve data infrastructure as a platform, and federated computational governance». Dehghani los propone como «collectively necessary and sufficient». Alcance declarado: datos **analíticos**; el plano operacional lo deja a microservicios. https://martinfowler.com/articles/data-mesh-principles.html

**Problema que ataca.** El artículo de 2019 describe tres modos de falla de la plataforma monolítica (entre ellos, descomposición acoplada en etapas de pipeline y equipos especializados aislados) y pide propiedad por dominio. El eje de corte sigue «the seams of organizational units». Objetivo de 2020: valor «at scale» ante cambio constante y proliferación de fuentes y consumidores.

**Producto de datos.** Cualidades del artículo de 2019: descubrible, direccionable, «Trustworthy and truthful», autodescriptivo, interoperable, seguro. En 2020 es el *architectural quantum*: «the node on the mesh that encapsulates three structural components»: código (pipelines, APIs, políticas), datos con metadatos, e infraestructura para construirlo y ejecutarlo. No es una tabla.

**Qué muestran los estudios.**
- Bode y otros, 15 entrevistas (nov. 2022 – ene. 2023). Retos: C1 gobierno federado («the main challenge»), con advertencia de un entrevistado sobre gerentes que «may end up with one foot in jail» por incumplimiento; C2 traspaso de responsabilidad: los dueños lo ven como trabajo extra, «they didn't see any value in it», sin compensación; C3 metadatos insuficientes para que otro dominio interprete; C4 comprensión: «the warehouse from yesterday is now called a mesh»; C5 recursos: «You need a lot of data engineers»; C6 resistencia. https://arxiv.org/pdf/2302.01713
- Suiza, diez grandes empresas establecidas: todas adoptan principios, en distinto grado; «data governance continues to be increasingly centralized» y la propiedad de los datos «mostly remains unchanged» (la redacción del abstract es confusa: «increasingly centralized»; citar tal cual). Sin «silver bullet». URL de Informing Science.
- ECIS 2024: caso único en una manufacturera alemana, 25 entrevistas (22 internas y 3 a expertos externos); lo presenta como transformación con supervisión central.
- Revisión de 114 artículos grises: hay mucho material de practicantes y poca elaboración académica. Es evidencia de interés, no de eficacia.
- **No hay evidencia cuantitativa de resultados** (tiempo de entrega, costo, calidad) en lo hallado.

**Críticas y modos de falla (Thoughtworks, favorable y parte):** «data domains» de fachada: TI reetiqueta equipos como «SAP domain» sin dueño de negocio; un producto de datos por caso de uso; empezar construyendo la plataforma perfecta; integraciones subestimadas; consenso sobre políticas como cuello de botella. Frase útil: «Data mesh is an organizational transformation, not merely a technical one». Y desafía modelos centralizados «that prioritize cost-efficiency over throughput»: el costo es parte del canje. «A data mesh implementation is a multi-year journey». URL de Thoughtworks.

**Cuándo no** (inferencia apoyada en lo anterior; ninguna fuente revisada por pares lo formula): un solo equipo de datos que no es cuello de botella; pocos dominios; dominios sin ingenieros ni incentivo; sin plataforma autoservicio; sin autoridad que fije reglas comunes. Intermedio razonable: productos de datos con dueño y contrato sin reorganizar (coincide con «start small» de Thoughtworks).

**Gana/paga.** Gana: quien conoce el dato responde por él; menos cola central. Paga: duplicación, más perfiles escasos, gobierno más difícil. **Diagnóstico:** medir espera de pedidos al equipo central (si no hay espera, no hay problema que resolver); contar productos con consumidor real y dueño que atiende. **Se confunde:** data mesh con data fabric (tecnología de integración por metadatos; no investigada acá), con «un bucket por equipo» o con microservicios de datos; producto de datos con dataset publicado.

**Recurso canónico:** Dehghani 2020 entero (fijarse en que los cuatro principios se sostienen entre sí) y Bode §4.3 como contraste. El libro *Data Mesh* (O'Reilly, 2022) no se leyó.

---

## 5. costo-de-una-plataforma

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Snowflake, cómputo: https://docs.snowflake.com/en/user-guide/cost-understanding-compute | primaria (parte) | 3/2/2/2 | [F] |
| Snowflake, QUERY_ATTRIBUTION_HISTORY: https://docs.snowflake.com/en/sql-reference/account-usage/query_attribution_history | primaria | 3/2/2/3 | [F] |
| BigQuery, control de costos: https://docs.cloud.google.com/bigquery/docs/best-practices-costs | primaria (parte) | 3/2/3/2 | [F] |
| Athena, precios: https://aws.amazon.com/athena/pricing/ | primaria (parte) | 3/1/2/1 | [F] |
| Uber, *Cost-Efficient Open Source Big Data Platform*, 2021-08-11 (Shao e Islam): https://www.uber.com/us/en/blog/cost-efficient-big-data-platform/ | primaria (caso) | 2/3/3/3 | [S-extracto] |
| Uber, *Efficiently Managing the Supply and Demand*, 2021-08-13: https://www.uber.com/us/en/blog/supply-demand-big-data-platform/ | primaria (caso) | 2/3/3/3 | [S-extracto] |
| Wang y Casado (a16z), *The Cost of Cloud, a Trillion Dollar Paradox*, 2021-05-27: https://a16z.com/the-cost-of-cloud-a-trillion-dollar-paradox/ | secundaria; inversores (parte) | 2/2/2/2 | [F] |
| D. Heinemeier Hansson (37signals), *We have left the cloud*: https://world.hey.com/dhh/we-have-left-the-cloud-251760fb | primaria (testimonio), no es de datos | 2/1/2/2 | [L] |
| Fowler, *UtilityVsStrategicDichotomy*: https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html | primaria (práctica) | 3/1/1/2 | [F] |

### Afirmaciones

**Qué es.** Costo por unidad de valor (por tablero servido, por millón de eventos, por TB transformado, por producto de datos). La fórmula ya está en Cloud/FinOps; acá importa cómo se atribuye en una plataforma compartida.

**El modelo de cobro define la palanca.**
- Por tiempo encendido: Snowflake factura por segundo «with a 60-second (1-minute) minimum»; suspender y reanudar dentro del primer minuto genera varios cargos. Palancas: auto-suspensión, tamaño, consolidar cargas.
- Por bytes leídos: Athena cobra bytes escaneados «rounded up to the nearest megabyte, with a 10 MB minimum» (muchas consultas diminutas pagan el mínimo). BigQuery: se cobran las columnas leídas; en tablas sin clustering «a LIMIT clause won't reduce compute costs»; existe «maximum bytes billed», que hace fallar la consulta sin cargo si la estimación lo supera; hacer *dry run* antes; cuotas diarias por proyecto.
- Consecuencia (inferencia): particionar, ordenar y podar ahorra en los dos modelos; el caché de resultados ahorra donde la carga es repetitiva (Redset).

**La atribución deja un resto.** `QUERY_ATTRIBUTION_HISTORY` «doesn't include warehouse idle time»; las consultas de ~100 ms o menos «are currently too short for per query cost attribution and are not included»; quedan fuera también transferencia y otros; atraso de hasta ocho horas. Diagnóstico concreto: suma atribuida contra crédito facturado = ocioso y no atribuible, que necesita regla de reparto. URL de la vista.

**Caso Uber** (su propia infraestructura Hadoop, 2021; extracto): tres pilares, «platform efficiency, supply, and demand». Eficiencia: reordenar filas en Parquet «reduces the table sizes by more than 50%». Demanda: exige «a strong ownership attribution mechanism for all workloads»; «Dead Datasets are those datasets that nobody has read or written to in the last 180 days»; pipelines huérfanos cuyas salidas no lee nadie; recordatorio cada 90 días y borrado automático. Informan «save over 25% of our Big Data Spend» y la meta de reducirlo a la mitad en 2–3 años (meta, no resultado). Cobro diferenciado por nivel: propuesto, no implementado.

**Comprar o construir.** Fowler separa proyectos utilitarios de estratégicos: en los utilitarios conviene el paquete; lo estratégico justifica construir, y puede volverse utilitario con el tiempo. Thoughtworks 2026: el debate «is settling on a pragmatic hybrid» y hay que revisarlo seguido. 

**Costo total.** Incluye personas y operación, no solo la factura. a16z (inversor) recoge una estimación de terceros: repatriar 100 M USD de gasto anual puede quedar en menos de la mitad en costo total; y aclara que «The point of this post isn't to argue for repatriation». Cuenta que Dropbox ahorró «nearly $75M over two years». 37signals: «we'll save at least $1.5 million per year» sin cambiar el tamaño del equipo de operaciones, con cargas estables y gasto de 3,2 M; él mismo concede que con carga muy variable alquilar tiene sentido. Son anécdotas de escala y perfil específicos, con interés propio.

**Gana/paga.** Atribuir y podar cuesta trabajo y etiquetas; el chargeback puede frenar uso valioso. **Cómo falla:** optimizar la consulta cuando el costo es el ocioso; borrar «datos sin uso» que se leen una vez al año (la ventana de 180 días de Uber no cubre cierres anuales: inferencia); crecer el gasto sin saber qué unidad creció; consulta sin filtro de partición. **Diagnóstico:** top de consultas y tablas por costo, ocioso por clúster, tablas sin lecturas, gasto de almacenamiento de versiones retenidas. **Se confunde:** precio de lista con costo total; costo unitario con gasto total; showback con chargeback (ya documentado).

**Recurso canónico:** serie de Uber 2021 (la de oferta y demanda, por el dueño y los datos muertos) más la documentación de atribución del motor que se use.

---

## 6. migracion-y-recuperacion

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Uber, *How Uber Migrated from Hive to Spark SQL for ETL Workloads*, 2025-06-12 (Kakwani, Acharya, Khandelwal): https://www.uber.com/en-GB/blog/how-uber-migrated-from-hive-to-spark-sql-for-etl-workloads/ | primaria (caso) | 3/3/3/3 | [S-extracto] |
| Stripe, *Online migrations at scale*: https://stripe.com/blog/online-migrations | primaria (caso OLTP) | 3/2/3/2 | [F] |
| Google, Data Validation Tool: https://raw.githubusercontent.com/GoogleCloudPlatform/professional-services-data-validator/develop/README.md ; BigQuery migration overview: https://docs.cloud.google.com/bigquery/docs/migration/migration-overview | primaria (parte) | 3/2/2/2 | [F] |
| Iceberg, table migration: https://iceberg.apache.org/docs/latest/table-migration/ | primaria | 3/2/2/3 | [L] |
| Iceberg, maintenance y procedimientos: https://iceberg.apache.org/docs/latest/maintenance/ ; https://iceberg.apache.org/docs/latest/spark-procedures/ | primaria | 3/3/2/3 | [F] |
| Databricks, history/RESTORE: https://docs.databricks.com/aws/en/delta/history ; Delta VACUUM: https://docs.delta.io/latest/delta-utility.html | primaria | 3/2/3/3 | [F], apartado de streaming [L] |
| Snowflake Time Travel: https://docs.snowflake.com/en/user-guide/data-time-travel ; Fail-safe: https://docs.snowflake.com/en/user-guide/data-failsafe | primaria (parte) | 3/2/1/2 | [F] |
| Iceberg Kafka Connect, diseño (conector original de Tabular): https://raw.githubusercontent.com/tabular-io/iceberg-kafka-connect/main/docs/design.md | primaria | 3/3/2/3 | [F] amplio |
| Iceberg, código del sink Flink `SinkUtil.java`: https://raw.githubusercontent.com/apache/iceberg/main/flink/v2.3/flink/src/main/java/org/apache/iceberg/flink/sink/SinkUtil.java | primaria (código) | 3/3/3/3 | [L] función citada |
| Flink savepoints: https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/savepoints/ | primaria | 3/2/2/1 | [F] |
| Kafka, operaciones: https://kafka.apache.org/41/operations/basic-kafka-operations/ | primaria | 3/2/2/1 | [F] |
| LakeVilla (multi-table transactions), arXiv 2504.20768: https://arxiv.org/pdf/2504.20768 | primaria (propuesta, preprint) | 2/3/2/2 | [F] |
| Nessie, transacciones: https://projectnessie.org/guides/transactions/ | primaria (parte) | 2/1/1/2 | [F] |
| GitLab, postmortem 2017-01-31: https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/ | primaria (postmortem; OLTP) | 3/3/3/3 | [F] |
| Google Cloud, incidente UniSuper: https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident | primaria (parte) | 3/2/2/2 | [L] |

### Migración

**Mecanismo.** Correr viejo y nuevo en paralelo, comparar, cambiar lectores, cambiar escritores, retirar. Es strangler fig con una dificultad propia: hay estado e historia.

**Caso Uber** (extracto): más de «18K workflows that run about 200K Hive queries»; «Hive workflows would run on Spark SQL in shadow mode and be validated against the production runs». Comparan primero conteo de filas y cortan si difiere; después «row-level checksums». Falsos desajustes: funciones no deterministas («ROW_NUMBER, RAND, COLLECT_LIST», excluidas a mano), entradas que se actualizan o dependencias circulares entre las dos corridas, precisión de SUM/AVG en punto flotante, JSON serializado distinto. Resultado informado: «overall 50% reduction in runtime and resource usage». El artículo no habla de rollback.

**Lección para la nota** (inferencia): fijar la misma instantánea de entrada para ambas corridas; comparar en capas (esquema, conteos, agregados por partición, hash por fila); acordar antes la tolerancia numérica y las columnas excluidas; correr en sombra sin escribir donde leen consumidores.

**Herramienta de ejemplo.** DVT valida «Column validation (count, sum, avg, min, max, stddev, group by)», fila a fila, esquema y consultas propias. URL del README.

**Escritura doble (contraste OLTP).** Stripe: cuatro fases empezando por «Dual writing to the existing and new tables to keep them in sync», y compara lecturas en producción con la biblioteca Scientist, que alerta si dos caminos difieren. https://stripe.com/blog/online-migrations. En analítica suele bastar con doble procesamiento de la misma fuente, sin doble escritura en la aplicación (inferencia).

**Migrar formato de tabla.** Iceberg ofrece copia completa («fully isolated», más lenta, «doubles the space») o *in-place* (reusa archivos; no aislada: «if any processes vacuum data files from the source table, the new table will also be affected»). `Snapshot Table` deja el origen intacto; `Migrate Table` exige detener escritores y conserva el origen renombrado para volver. Puede quedar fuera lo que escribieron concurrentes: se incorpora con `add_files`. https://iceberg.apache.org/docs/latest/table-migration/

**Reversibilidad** (inferencia): definir el punto de no retorno. Antes del cambio de escritores, volver es redirigir lectores. Después, lo escrito solo en lo nuevo hay que replicarlo hacia atrás o reprocesarlo desde la fuente. Las funciones que suben protocolo de tabla (§2, UniForm y columnMapping) no se deshacen.

### Recuperación

**Versiones de tabla: útiles y con vencimiento.**
- Iceberg: la tabla «can be rolled back to any valid snapshot»; expirar instantáneas las quita del *time travel*. Borrar huérfanos con retención menor que la escritura más larga «might corrupt the table»; por defecto 3 días. URL de maintenance.
- Delta/Databricks: historial (`logRetentionDuration`) 30 días por defecto, archivos borrados 7 días; tras VACUUM «you can't restore a table to an older version that references those files». «Don't use table history as a long-term backup solution». URL de history.
- Snowflake: Time Travel por defecto «1 day (24 hours)», hasta 90 en Enterprise; Fail-safe son 7 días no configurables, «best-effort», solo por soporte, de horas a días. URLs de la tabla.
- Trampa: suponer 30 días porque el log dice 30 cuando los archivos duran 7.

**RESTORE rompe consumidores en flujo.** «Restore is a data-changing operation and might result in duplicate data for downstream workloads» (las entradas llevan `dataChange = true`). https://docs.databricks.com/aws/en/delta/history

**Coherencia entre tablas, catálogo y posiciones.** Es lo menos cubierto.
- Cada tabla versiona sola. LakeVilla: las transacciones multitabla tocan la metadata de cada tabla por separado y los lectores pueden ver una «inconsistent combination of table versions»; no hay recuperación ni transacciones multitabla nativas en los formatos, según su planteo (preprint).
- Nessie ofrece una historia única sobre muchas tablas y ramas que se fusionan para exponer cambios juntos.
- Conector Kafka→Iceberg: guarda en el resumen de cada instantánea los offsets del *control topic* (no los del tópico fuente); los offsets fuente viven en un grupo de consumidores propio, confirmados en una transacción de Kafka: «The offsets in the sink-managed group are the source of truth». Ante commit parcial, cada tabla salta los eventos que ya tiene. URL del diseño.
- Sink Flink de Iceberg: para no recommitear, busca `MAX_COMMITTED_CHECKPOINT_ID` caminando los ancestros desde la instantánea actual de la rama. El estado y las posiciones de la fuente, en cambio, vuelven del checkpoint/savepoint del job.
- **Consecuencia (inferencia, no verificada con prueba ni issue):** un `rollback_to_snapshot` mueve la tabla y no mueve grupo de consumidores ni estado del job. Si el job sigue, lo revertido no se vuelve a leer (hueco). Recuperar coherente exige: detener escritores → elegir el corte → revertir cada tabla → restaurar el job desde un savepoint anterior o igual al corte, o reposicionar offsets → verificar que la retención del tópico alcance → reanudar. Conviene un ejercicio en la ruta que lo demuestre.
- Reposicionar en Kafka: `kafka-consumer-groups.sh --reset-offsets` admite `--to-datetime` y `--to-offset`, con los consumidores inactivos («make sure that the consumer instances are inactive»). URL de Kafka.
- Flink: los savepoints son autocontenidos y reubicables en el caso general (hay excepciones con *entropy injection* y con algunos modos de reclamo); los checkpoints en general no. Asignar `uid` a operadores con estado.

**Catálogo.** Registrar el mismo `metadata.json` en dos catálogos «can lead to missing updates, loss of data, and table corruption» (relevante en DR y migraciones). Para copiar una tabla a otra ubicación existe `rewrite_table_path`, porque las rutas son absolutas antes de v4, y luego `register_table`. URL de procedimientos.

**Postmortems.** GitLab 2017: se borraron ~300 GB y «the process of both finding and using backups failed completely»; el `pg_dump` fallaba en silencio por versión 9.2 contra 9.6, y el aviso por correo se rechazaba. UniSuper 2024: una nube privada fue borrada por un parámetro en blanco; ayudaron copias en otro servicio de la misma región y **software de terceros** de respaldo. Ninguno es de una plataforma analítica; las lecciones (restauración ensayada, copia fuera del radio de la falla y del mismo mecanismo de borrado) se trasladan por inferencia.

**Gana/paga.** Retención larga y ensayos cuestan almacenamiento y horas; paralelo duplica cómputo mientras dura. **Cómo falla:** migración eterna en paralelo; comparar contra una fuente que se movió; rollback de tabla sin offsets; VACUUM que ya borró la versión buena; tópico que ya no retiene. **Diagnóstico:** antes de actuar, listar por tabla versión vigente, última buena y retención restante; offsets del grupo y retención del tópico. **Se confunde:** time travel con backup; replicación con backup (replica también el daño); reprocesar con restaurar.

**Recurso canónico:** Uber Hive→Spark para migrar (la sección de validación y sus falsos positivos). Para recuperar no hay un recurso único: combinar Iceberg maintenance, Databricks history y el diseño del conector Kafka.

---

## 7. Huecos

1. Ninguna fuente que organice los requisitos en volumen/frescura/concurrencia/restricciones; la agrupación es propia. DDIA (requisitos no funcionales) y el lente de analítica de Well-Architected no se leyeron.
2. Sin comparación independiente y reciente de costo o rendimiento warehouse contra lakehouse. LHBench es de 2022 y compara formatos.
3. Sin encuesta de adopción no patrocinada. La encuesta comunitaria de Iceberg (https://datalakehousehub.com/blog/2026-02-state-of-the-apache-iceberg-ecosystem/) es autoseleccionada entre usuarios de Iceberg; no la uso.
4. Sin cifra de BigQuery bajo demanda ni del precio por TB de Athena en la región; sin precios de egreso de Azure y Google.
5. Sin estudio que cuantifique el costo de salida no monetario (reescritura, reentrenamiento).
6. Data mesh: sin resultados cuantitativos ni caso de abandono documentado. Libro de Dehghani no leído. La etiqueta de Gartner «obsolete before plateau» no se confirmó: no usarla.
7. Elección de motores: sin estudio que mida el costo operativo de sumar un motor; sin fuente fuerte reciente sobre HTAP.
8. Migración: un solo caso analítico leído, y por extracto; Airbnb (Iceberg/Spark 3) dio 403. Rollback no documentado en ese caso.
9. Recuperación coherente tablas+catálogo+offsets: no hay guía ni postmortem que la trate como unidad. La secuencia de §6 es inferencia y debe probarse antes de publicarse como procedimiento.
10. Postmortems de plataformas analíticas: no se encontraron.
