---
resumen: >-
  Fundamentos reúne lo que cruza toda la ingeniería de datos: qué problema trajo cada generación de
  sistemas, dónde el campo no se pone de acuerdo, qué ideas muy repetidas no se sostienen y qué no
  midió nadie.
estado: vigente
estabilidad: semi
fuentes:
  - "Stonebraker y Pavlo, What Goes Around Comes Around... And Around... (SIGMOD Record 53(2), 2024), secciones de MapReduce y lagos por partes, y conclusiones: https://db.cs.cmu.edu/papers/2024/whatgoesaround-sigmodrec2024.pdf"
  - "Ghemawat, Gobioff y Leung, The Google File System, abstract: https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf"
  - "Dean y Ghemawat, MapReduce (OSDI 2004), por pasajes: https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf"
  - "DeWitt y Stonebraker, MapReduce: A major step backwards (2008), primeras páginas: https://homes.cs.washington.edu/~billhowe/mapreduce_a_major_step_backwards.html"
  - "Stonebraker y otros, C-Store (VLDB 2005), abstract: https://people.csail.mit.edu/tdanford/6830papers/stonebraker-cstore.pdf"
  - "Melnik y otros, Dremel (VLDB 2010), abstract: https://research.google.com/pubs/archive/36632.pdf"
  - "Kreps, Narkhede y Rao, Kafka (NetDB 2011), abstract y pasajes: https://notes.stephenholiday.com/Kafka.pdf"
  - "Zaharia y otros, Resilient Distributed Datasets (NSDI 2012), abstract y pasajes: https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf"
  - "Akidau y otros, The Dataflow Model (VLDB 2015), abstract e introducción: https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf"
  - "Dageville y otros, The Snowflake Elastic Data Warehouse (SIGMOD 2016), abstract; parte interesada: https://pages.cs.wisc.edu/~yxy/cs764-f20/papers/snowflake.pdf"
  - "Armbrust y otros, Delta Lake (VLDB 2020), secciones 1 a 3; parte interesada: https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf"
  - "Armbrust y otros, Lakehouse (CIDR 2021), introducción y fragmentos; parte interesada: https://www.cidrdb.org/cidr2021/papers/cidr2021_paper17.pdf"
  - "McSherry, Isard y Murray, Scalability! But at what COST? (HotOS 2015), secciones 1, 4 y 5: https://www.usenix.org/system/files/conference/hotos15/hotos15-paper-mcsherry.pdf"
  - "van Renen y otros, Why TPC Is Not Enough (PVLDB 17(11), 2024), secciones 1 a 3.1; autores de AWS: https://vldb.org/pvldb/vol17/p3694-saxena.pdf"
  - "Databricks, Batch vs. streaming y Medallion architecture (documentación del proveedor): https://docs.databricks.com/aws/en/data-engineering/batch-vs-streaming y https://docs.databricks.com/aws/en/lakehouse/medallion"
  - "Kreps, Questioning the Lambda Architecture (2014): https://www.oreilly.com/radar/questioning-the-lambda-architecture/"
  - "Google, SRE Book, cap. 25, por pasajes: https://sre.google/sre-book/data-processing-pipelines/"
  - "Bode y otros, Towards Avoiding the Data Mess (arXiv 2302.01713v4), abstract, desafíos y límites: https://arxiv.org/pdf/2302.01713"
  - "Apache Kafka 4.3, Design, Message Delivery Semantics: https://kafka.apache.org/43/design/design/"
  - "Walia (Snowflake), Open Tables, Closed Doors (2026-08-13), fragmentos; parte interesada: https://www.cdomagazine.tech/data-management/open-tables-closed-doors-why-iceberg-alone-doesnt-solve-lakehouse-interoperability"
  - "Sanderson, Why you can't seem to adopt data contracts (2026-07-21), pasajes; parte interesada: https://www.gable.ai/blog/why-you-cant-seem-to-adopt-data-contracts-no-matter-how-hard-you-try"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md"
aliases: [historia de la ingeniería de datos, mitos de ingeniería de datos, debates de ingeniería de datos, fundamentals of data engineering]
creado: 2026-12-26
revisado: 2026-12-27
---

# Fundamentos de ingeniería de datos

Fundamentos reúne lo que cruza toda la ingeniería de datos: qué problema trajo cada generación de
sistemas, dónde el campo no se pone de acuerdo, qué ideas muy repetidas no se sostienen y qué no
midió nadie.

## Cada generación arregló el problema de la anterior

La historia que sigue arranca en los sistemas distribuidos de los años 2000. La de los almacenes de
datos, con Inmon y Kimball, está en
[Fundamentos de datos](../../Datos/Fundamentos/fundamentos-de-datos.md#del-almacén-de-datos-al-analytics-engineer).

| Cuándo | El problema | La respuesta | Dónde sigue viva |
|---|---|---|---|
| 2003-2004 | Los datos no entran en una máquina y las máquinas baratas se rompen | Archivos repartidos con copias (GFS) y cálculo que reintenta por partes (MapReduce) | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) |
| 2005-2010 | Analizar lee pocas columnas de muchas filas | Guardar por columna: C-Store y Dremel | [Formato columnar](../Tablas-abiertas/formato-columnar.md) |
| 2011 | Los eventos llegan sin parar y los leen muchos | Un log repartido (Kafka) | [Log de eventos](../Eventos/log-de-eventos.md) |
| 2012 | Los cálculos en varias pasadas repiten trabajo | Reusar en memoria los resultados intermedios (Spark) | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) |
| 2015 | Los datos llegan tarde y desordenados | Calcular por la hora en que pasó cada hecho y elegir entre corrección, latencia y costo (Dataflow) | [Tiempo de evento](../Eventos/tiempo-de-evento.md) |
| 2016 | Un warehouse de tamaño fijo no aprovecha la nube | Separar cómputo de almacenamiento (Snowflake) | [Costo de una plataforma](../Arquitectura-de-datos/costo-de-una-plataforma.md) |
| 2020-2021 | Un almacén de objetos es barato, pero no da transacciones | Un registro de versiones sobre los archivos (Delta Lake) y la arquitectura armada encima, el lakehouse | [Formato de tabla](../Tablas-abiertas/formato-de-tabla.md) |

Las fechas son las de los papers. Las de GFS, Kafka, Spark y Snowflake son las usuales y no se
cotejaron con la publicación. Los autores de las dos últimas filas venden lo que describen.

Un patrón se repite (lectura de la base): primero se abandona la base de datos para ganar escala, y
después se le devuelven las garantías de a una. En 2008, DeWitt y Stonebraker ya llamaban a MapReduce
«A giant step backward in the programming paradigm for large-scale data intensive applications». En
2024, Stonebraker y Pavlo escribieron que esos sistemas «died years ago». Sobre los lagos de datos son
más matizados: dejar que cualquiera escriba archivos sin gobierno es «a recipe for integrity,
discovery, and versioning problems», y el lakehouse aporta el control que faltaba. Pronostican que el
almacenamiento de objetos con formatos abiertos «will be the OLAP DBMS archetype for the next ten
years». Los dos vienen de las bases relacionales, y Stonebraker fundó empresas que las venden.

## Dónde el campo no se pone de acuerdo

Cada discusión tiene su nota, con la evidencia completa.

> [!IMPORTANT]
> **Warehouse integrado o lakehouse abierto.** Armbrust y otros (2021), que venden el lakehouse,
> sostienen que el warehouse «will wither in the coming years». Stonebraker y Pavlo aceptan los
> formatos abiertos para analizar. En contra pesan dos cosas: los formatos no rinden igual y la
> dependencia se muda al catálogo. No hay comparación independiente y reciente de costo.
> [Warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md).

> [!IMPORTANT]
> **Lote o flujo.** Dataflow pide dejar de esperar datos completos, y el equipo de SRE
> (confiabilidad) de Google cuenta que los lotes periódicos son frágiles. La guía de Databricks, que
> vende las dos cosas, recomienda flujo para ingerir y lotes para las capas siguientes. Parte del
> desacuerdo viene de mezclar dos preguntas: si se calcula solo lo nuevo y con cuánta demora.
> [Lote o flujo](../Procesamiento/lote-o-flujo.md).

> [!IMPORTANT]
> **Centralizar o federar.** Data mesh propone que cada área responda por sus datos. Los estudios son
> pocos y cualitativos: en uno de 15 entrevistas el principal reto fue el gobierno federado, y los
> autores avisan que los entrevistados pueden mostrar sus proyectos «as more successful than they
> actually are». [Dominios y federación](../Arquitectura-de-datos/dominios-y-federacion.md).

> [!IMPORTANT]
> **Contratos de datos.** Sus promotores los ven como la forma de frenar cambios que rompen. Uno de
> ellos, Sanderson, admite en 2026 que en una empresa grande la cobertura completa no se logra: «A
> contract enforces what people have already agreed about a piece of data. It cannot produce the
> agreement». [Contrato de datos](../Pipelines/contrato-de-datos.md).

La quinta discusión, un motor para todo o uno por patrón de acceso, lleva veinte años y está en
[elección de motores](../Arquitectura-de-datos/eleccion-de-motores.md).

## Lo que se repite y no se sostiene

| La frase | Lo que dice la evidencia |
|---|---|
| «Tenemos big data» | En la flota medida (Redshift, un warehouse en la nube), casi todas las tablas y consultas son chicas: el 98 % de las tablas tiene menos de mil millones de filas. Pero menos del 0,1 % de las consultas dura más de una hora y usa cerca del 25 % de los recursos (van Renen y otros, 2024, con autores de AWS) |
| «Si escala, es eficiente» | Un sistema puede escalar bien porque arrastra mucha sobrecarga. En problemas de grafos, un solo hilo le ganó a sistemas publicados con cientos de núcleos (McSherry y otros, 2015, con sistemas de 2014) |
| «El benchmark público representa mi carga» | La carga de esa misma flota escribe más, repite consultas y tiene colas más largas que TPC, la familia de benchmarks públicos (van Renen y otros) |
| «El log da "exactamente una vez", así que mi pipeline también» | La garantía de Kafka vale leyendo y escribiendo en sus tópicos. Hacia afuera «generally requires cooperation with such systems». [Estado y checkpoints](../Eventos/estado-y-checkpoints.md) |
| «Formato abierto es no quedar atado» | Los archivos se pueden leer, pero el catálogo y la operación también atan: «The lock-in has moved up the stack» (Walia, de Snowflake, que compite) |
| «Para tener lotes y flujo hacen falta dos sistemas» | Se puede guardar el log y reprocesar con una segunda copia del mismo programa (Kreps, 2014). [Lote o flujo](../Procesamiento/lote-o-flujo.md) |
| «Hay que tener bronce, plata y oro» | Es una convención para nombrar etapas. La documentación de Databricks, que la promueve, dice «not a requirement». [Arquitectura de datos](../Arquitectura-de-datos/arquitectura-de-datos.md) |
| «Los contratos se resuelven con YAML en la CI» | El archivo verifica un acuerdo que las personas tienen que alcanzar antes (Sanderson, que vende una herramienta) |

Dos afirmaciones que circulan no tienen respaldo en lo que se leyó. Una es que el 90 % de los casos
no necesita tiempo real: no se encontró su origen. La otra es que Gartner dio por muerto a data
mesh: fue un pronóstico, y solo se lo encontró citado por terceros.

## Lo que nadie midió

Estas preguntas pesan en casi cualquier diseño, y no se encontró un estudio que las conteste:

- cuántas organizaciones necesitan procesamiento distribuido o tiempo real;
- cuánto cuesta salir de una plataforma, más allá de sacar los datos;
- cuánto cuesta copiar los datos en cada capa de un diseño por etapas;
- si los contratos de datos o la federación bajan los errores o los tiempos de entrega.

Hasta que alguien lo mida, la respuesta sale de la carga propia:
[requisitos de una plataforma](../Arquitectura-de-datos/requisitos-de-una-plataforma.md). Cuando un
proveedor muestre una cifra, conviene preguntar qué midió, en qué año y a quién.

## Para seguir

- [Ruta de ingeniería de datos](ruta-de-ingenieria-de-datos.md) — siete pasos con ejercicios, de la página en disco a la arquitectura. Para aprender desde cero.
- [Glosario](glosario-de-ingenieria-de-datos.md) — cada término en una línea, y las palabras con más de un significado. Para leer una nota suelta.
- [Fuentes](fuentes-de-ingenieria-de-datos.md) — qué leer según la necesidad, qué es gratis y qué no se leyó. Para ir más hondo.
