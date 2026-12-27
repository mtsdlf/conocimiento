---
resumen: >-
  Los términos de ingeniería de datos en una línea cada uno, con su nombre en inglés y la nota que los
  explica, más las palabras que cambian de significado según quién las use.
estado: vigente
estabilidad: semi
fuentes:
  - "Las notas que enlaza cada término, con sus propias fuentes; las definiciones de una línea son de esta base"
  - "Ingenieria-de-datos/.investigacion/, Bases-de-datos/.investigacion/interior-del-motor.md y Arquitectura/.investigacion/datos-repartidos.md"
aliases: [glosario de datos, términos de ingeniería de datos, vocabulario de ingeniería de datos, data engineering glossary]
creado: 2026-12-26
revisado: 2026-12-27
---

# Glosario de ingeniería de datos

Los términos de ingeniería de datos en una línea cada uno, con su nombre en inglés y la nota que los
explica, más las palabras que cambian de significado según quién las use.

Los términos de SQL (join, clave, vista, NULL) están en el
[glosario de bases de datos](../../Bases-de-datos/Fundamentos/glosario-de-bases-de-datos.md).

## Palabras con más de un significado

| Palabra | Un sentido | Otro |
|---|---|---|
| Partición | Una parte de los datos: de una [tabla](../Tablas-abiertas/mantenimiento-de-tablas.md), de un [tópico](../Eventos/log-de-eventos.md), de una [base repartida](../../Arquitectura/Sistemas-distribuidos/particionado.md) o de un [cálculo](../Procesamiento/ejecucion-distribuida.md), donde dura lo que dura el trabajo | Un corte de red que deja nodos sin verse: la P de [CAP](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) |
| Checkpoint | En una base, el momento en que las páginas cambiadas quedan en disco: [registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md) | En un flujo, una foto del estado y de la posición de lectura: [estado y checkpoints](../Eventos/estado-y-checkpoints.md) |
| Compactación | Juntar archivos: chicos, en una [tabla](../Tablas-abiertas/mantenimiento-de-tablas.md), u ordenados, en un [árbol LSM](../../Bases-de-datos/Interior-del-motor/arbol-lsm.md) | En un [log](../Eventos/log-de-eventos.md), conservar al menos el último valor de cada clave |
| Watermark | En un flujo, hasta qué hora se cree tener todo: [tiempo de evento](../Eventos/tiempo-de-evento.md) | En una carga, la marca de avance o *high watermark*: [carga incremental](../Pipelines/carga-incremental.md) |
| Snapshot | Una versión de una tabla: [formato de tabla](../Tablas-abiertas/formato-de-tabla.md) | Lo que ve una transacción: [versiones de fila](../../Bases-de-datos/Interior-del-motor/versiones-de-fila.md). También, la foto inicial con que arranca una [captura de cambios](../Eventos/captura-de-cambios.md) |
| Catálogo | El servicio que dice cuál es la versión vigente: [catálogo de tablas](../Tablas-abiertas/catalogo-de-tablas.md) | El buscador de datos para personas: [metadatos y linaje](../../Datos/Gobierno-y-calidad/metadatos-y-linaje.md) |
| Tarea | La parte de un cálculo que corre sobre una partición: [ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) | Un paso de un pipeline en el orquestador: [tarea o asset](../Pipelines/tarea-o-asset.md) |
| Sesgo | Reparto desparejo del trabajo: [sesgo de datos](../Procesamiento/sesgo-de-datos.md) | Error sistemático al medir o elegir una muestra: [sesgos](../../Datos/Estadistica/sesgos.md) |
| Commit | Publicar una versión de una tabla: [commit concurrente](../Tablas-abiertas/commit-concurrente.md) | Confirmar hasta qué offset se leyó: [grupo de consumidores](../Eventos/grupo-de-consumidores.md) |

## El motor de una base por dentro

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Página | Page | El bloque de tamaño fijo que la base lee y escribe entero | [Página y buffer pool](../../Bases-de-datos/Interior-del-motor/pagina-y-buffer-pool.md) |
| Buffer pool | Buffer pool | La memoria donde el motor guarda las páginas que está usando | [Página y buffer pool](../../Bases-de-datos/Interior-del-motor/pagina-y-buffer-pool.md) |
| Registro de escrituras | Write-ahead log, WAL | El archivo donde cada cambio se anota antes de tocar las páginas en disco | [Registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md) |
| Recuperación a un punto | Point-in-time recovery, PITR | Volver una base a una hora dada con una copia base y el WAL posterior | [Registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md) |
| Árbol B | B-tree | Un índice ordenado y balanceado que encuentra una clave leyendo pocas páginas | [Árbol B](../../Bases-de-datos/Interior-del-motor/arbol-b.md) |
| Árbol LSM | Log-structured merge-tree | Una estructura que junta escrituras en memoria, las baja ordenadas y las fusiona después | [Árbol LSM](../../Bases-de-datos/Interior-del-motor/arbol-lsm.md) |
| Amplificación | Amplification | Cuánto más se escribe, se lee o se ocupa en disco que lo que pidió la aplicación | [Árbol LSM](../../Bases-de-datos/Interior-del-motor/arbol-lsm.md) |
| Filtro de Bloom | Bloom filter | Una estructura chica que dice si una clave seguro no está o quizá está | [Árbol LSM](../../Bases-de-datos/Interior-del-motor/arbol-lsm.md) |
| Versiones de fila | MVCC | Guardar varias versiones de cada fila para que quien lee no frene a quien escribe | [Versiones de fila](../../Bases-de-datos/Interior-del-motor/versiones-de-fila.md) |
| Vacuum | Vacuum | La limpieza que recupera el espacio de las versiones de fila que ya nadie puede ver | [Versiones de fila](../../Bases-de-datos/Interior-del-motor/versiones-de-fila.md) |
| Cardinalidad estimada | Cardinality estimate | Cuántas filas cree el optimizador que va a dar cada paso | [Optimizador de consultas](../../Bases-de-datos/Interior-del-motor/optimizador-de-consultas.md) |
| Ejecución vectorizada | Vectorized execution | Procesar un lote de valores de una columna por llamada, en lugar de una fila | [Ejecución vectorizada](../../Bases-de-datos/Interior-del-motor/ejecucion-vectorizada.md) |

## Los datos en varias máquinas

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Réplica | Replica | Una copia de los datos en otro nodo; repite también los borrados | [Replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md) |
| Promoción | Failover, promotion | Convertir una réplica en líder cuando el anterior falla | [Replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md) |
| Cerebro dividido | Split brain | Dos nodos que se creen líderes y aceptan escrituras a la vez | [Consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) |
| Particionado | Sharding, partitioning | Repartir los datos entre nodos según una clave | [Particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md) |
| Clave caliente | Hot key | Una clave que concentra el tráfico o las filas y satura su partición | [Particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md) |
| Hashing consistente | Consistent hashing | Un reparto que mueve pocas claves cuando entra o sale un nodo | [Particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md) |
| Quórum | Quorum | La cantidad mínima de copias que tiene que contestar para dar algo por válido | [Replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md) |
| Linealizabilidad | Linearizability | Que las copias se comporten como una sola y toda lectura vea lo último confirmado | [Consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) |
| Consistencia eventual | Eventual consistency | Las copias coinciden en algún momento si dejan de llegar cambios, sin decir cuándo | [Consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) |
| CAP | CAP theorem | Con un corte de red hay que resignar consistencia o disponibilidad | [Consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) |
| Consenso | Consensus | Cómo varios nodos acuerdan un valor o un orden aunque algunos fallen; Raft es un algoritmo | [Consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) |
| Fencing token | Fencing token | Un número creciente que permite rechazar las escrituras de un líder o un lock vencido | [Consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) |
| Reloj lógico | Logical clock | Un contador que ordena eventos por causa y efecto, sin usar la hora | [Orden y relojes](../../Arquitectura/Sistemas-distribuidos/orden-y-relojes.md) |
| Última escritura gana | Last write wins, LWW | Resolver un conflicto por la marca de tiempo mayor y descartar el otro cambio sin avisar | [Orden y relojes](../../Arquitectura/Sistemas-distribuidos/orden-y-relojes.md) |

## Procesamiento

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Etapa | Stage | Un grupo de tareas que avanza sin intercambiar filas entre máquinas | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) |
| Shuffle | Shuffle | Mover las filas entre máquinas para que las de una misma clave queden juntas | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) |
| Volcado a disco | Spill | Seguir el cálculo en disco, más lento, cuando no alcanza la memoria | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) |
| Ejecución adaptativa | Adaptive execution | Corregir el plan a mitad de camino con los tamaños reales de cada partición | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) |
| Ejecución especulativa | Speculative execution | Lanzar una copia de la tarea rezagada; sirve contra una máquina lenta, no contra el sesgo | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) |
| Salar una clave | Salting | Agregarle un número a una clave caliente para repartirla en varias particiones | [Sesgo de datos](../Procesamiento/sesgo-de-datos.md) |
| Difundir | Broadcast join | Copiar la tabla chica entera a cada máquina para unir sin mover la grande | [Join distribuido](../Procesamiento/join-distribuido.md) |
| Redistribuir | Shuffle join, partitioned join | Mover las dos tablas por la clave del join | [Join distribuido](../Procesamiento/join-distribuido.md) |
| Lote | Batch | Un conjunto de datos con principio y fin, que se procesa y termina | [Lote o flujo](../Procesamiento/lote-o-flujo.md) |
| Flujo | Streaming | Datos que no terminan: siempre puede llegar otro | [Lote o flujo](../Procesamiento/lote-o-flujo.md) |
| Microlote | Micro-batch | Un flujo procesado en lotes chicos y seguidos | [Lote o flujo](../Procesamiento/lote-o-flujo.md) |
| Lambda y Kappa | Lambda, Kappa architecture | Lambda mantiene un camino por lotes y otro en flujo; Kappa, uno solo que reprocesa desde el log | [Lote o flujo](../Procesamiento/lote-o-flujo.md) |

## Tablas abiertas

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Almacenamiento de objetos | Object storage | Archivos enteros guardados por clave y accedidos por HTTP, sin carpetas de verdad | [Almacenamiento de objetos](../Tablas-abiertas/almacenamiento-de-objetos.md) |
| Escritura condicional | Conditional write | Escribir solo si el objeto no existe o no cambió; si no, el almacén la rechaza | [Almacenamiento de objetos](../Tablas-abiertas/almacenamiento-de-objetos.md) |
| Bloque de filas | Row group | El tramo de filas de un archivo columnar que se puede leer o saltear entero | [Formato columnar](../Tablas-abiertas/formato-columnar.md) |
| Estadísticas de archivo | Min/max statistics, zone maps | El mínimo y el máximo de cada columna, que permiten saltear lo que no puede coincidir | [Formato columnar](../Tablas-abiertas/formato-columnar.md) |
| Formato de tabla | Table format | Los metadatos que dicen qué archivos forman cada versión de una tabla | [Formato de tabla](../Tablas-abiertas/formato-de-tabla.md) |
| Manifiesto | Manifest | Una lista de archivos de datos con sus estadísticas | [Formato de tabla](../Tablas-abiertas/formato-de-tabla.md) |
| Viaje en el tiempo | Time travel | Leer una versión anterior de la tabla mientras no se haya vencido | [Formato de tabla](../Tablas-abiertas/formato-de-tabla.md) |
| Control optimista | Optimistic concurrency control | Trabajar sin bloquear y comprobar al confirmar que nadie cambió lo mismo | [Commit concurrente](../Tablas-abiertas/commit-concurrente.md) |
| Copiar al escribir | Copy-on-write | Cambiar una fila reescribiendo el archivo entero | [Cambios por fila](../Tablas-abiertas/cambios-por-fila.md) |
| Fusionar al leer | Merge-on-read | Anotar el cambio aparte y combinarlo en cada lectura | [Cambios por fila](../Tablas-abiertas/cambios-por-fila.md) |
| Vector de borrado | Deletion vector | La marca de qué posiciones de un archivo ya no valen | [Cambios por fila](../Tablas-abiertas/cambios-por-fila.md) |
| Partición oculta | Hidden partitioning | Una partición que el motor deriva de una columna, sin que la consulta la nombre | [Evolución de tabla](../Tablas-abiertas/evolucion-de-tabla.md) |
| Vencer snapshots | Snapshot expiration | Descartar versiones viejas para poder borrar los archivos que solo ellas usaban | [Mantenimiento de tablas](../Tablas-abiertas/mantenimiento-de-tablas.md) |
| Archivo huérfano | Orphan file | Un archivo que ninguna versión nombra: un resto, o una carga que todavía no confirmó | [Mantenimiento de tablas](../Tablas-abiertas/mantenimiento-de-tablas.md) |
| Credenciales temporales | Credential vending | Permisos de corta vida que el catálogo entrega al motor para leer los archivos | [Catálogo de tablas](../Tablas-abiertas/catalogo-de-tablas.md) |

## Pipelines

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Pipeline | Data pipeline | Los pasos que traen datos, los transforman y los publican en una tabla | [Pipelines](../Pipelines/pipelines.md) |
| Orquestador | Orchestrator | El programa que decide cuándo corre cada paso, en qué orden y qué hacer si falla | [Orquestación](../../Datos/Ingesta-y-transformacion/orquestacion.md) |
| Marca de avance | Cursor, high watermark | El valor hasta donde leyó la última carga | [Carga incremental](../Pipelines/carga-incremental.md) |
| Solape | Lookback | Releer un tramo ya leído para recoger lo que se confirmó o llegó tarde | [Carga incremental](../Pipelines/carga-incremental.md) |
| Tardíos | Late data | Datos que llegan después de que se procesó el período al que pertenecen | [Carga incremental](../Pipelines/carga-incremental.md) |
| Borrado lógico | Soft delete | Marcar la fila como borrada en el origen en lugar de quitarla | [Carga incremental](../Pipelines/carga-incremental.md) |
| Fusionar | Upsert, `MERGE` | Actualizar la fila si su clave ya existe e insertarla si no | [Carga incremental](../Pipelines/carga-incremental.md) |
| Idempotente | Idempotent | Que ejecutarlo dos veces deja lo mismo que ejecutarlo una | [Reproceso de datos](../Pipelines/reproceso-de-datos.md) |
| Reproceso | Backfill | Volver a calcular un período ya cargado y reemplazar el resultado | [Reproceso de datos](../Pipelines/reproceso-de-datos.md) |
| Fecha lógica | Logical date | El período que una corrida procesa, distinto de la hora en que corre | [Reproceso de datos](../Pipelines/reproceso-de-datos.md) |
| Escribir, auditar y publicar | Write-audit-publish, WAP | Dejar el resultado donde nadie lee, comprobarlo y recién ahí publicarlo | [Reproceso de datos](../Pipelines/reproceso-de-datos.md) |
| Asset | Asset | Un dato que tiene que existir, declarado junto con la forma de producirlo | [Tarea o asset](../Pipelines/tarea-o-asset.md) |
| Contrato de datos | Data contract | Un acuerdo escrito y verificable entre quien produce un dato y quien lo usa | [Contrato de datos](../Pipelines/contrato-de-datos.md) |
| Frescura | Freshness | Cuánto tarda un hecho en verse; el dato más nuevo da una medida aproximada | [Confiabilidad de datos](../Pipelines/confiabilidad-de-datos.md) |
| Completitud | Completeness | Qué parte de lo que pasó en el origen llegó al destino | [Confiabilidad de datos](../Pipelines/confiabilidad-de-datos.md) |

## Eventos

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Evento | Event | El registro de algo que pasó, o de cómo quedó algo, con su hora | [Eventos](../Eventos/eventos.md) |
| Log de eventos | Event log | Una secuencia a la que solo se agrega al final y que leer no borra | [Log de eventos](../Eventos/log-de-eventos.md) |
| Tópico | Topic | Un log con nombre, repartido en particiones | [Log de eventos](../Eventos/log-de-eventos.md) |
| Offset | Offset | La posición de un evento dentro de su partición | [Log de eventos](../Eventos/log-de-eventos.md) |
| Retención | Retention | Cuánto conserva el log antes de borrar, se haya leído o no | [Log de eventos](../Eventos/log-de-eventos.md) |
| Tombstone | Tombstone | La marca de borrado de una clave, en un log o en un [árbol LSM](../../Bases-de-datos/Interior-del-motor/arbol-lsm.md) | [Log de eventos](../Eventos/log-de-eventos.md) |
| Réplicas sincronizadas | In-sync replicas, ISR | Las copias de una partición que están al día con el líder | [Log de eventos](../Eventos/log-de-eventos.md) |
| Grupo de consumidores | Consumer group | Procesos que se reparten las particiones de un tópico | [Grupo de consumidores](../Eventos/grupo-de-consumidores.md) |
| Rebalanceo | Rebalance | Volver a repartir las particiones cuando un consumidor entra o sale | [Grupo de consumidores](../Eventos/grupo-de-consumidores.md) |
| Atraso | Lag | Lo que hay en el log y el consumidor todavía no confirmó | [Grupo de consumidores](../Eventos/grupo-de-consumidores.md) |
| Cola de mensajes muertos | Dead letter queue, DLQ | Donde se apartan los mensajes que fallan siempre, para que no frenen al resto | [Grupo de consumidores](../Eventos/grupo-de-consumidores.md) |
| Registro de esquemas | Schema registry | El servicio que guarda las versiones de un esquema y rechaza las incompatibles | [Esquema de eventos](../Eventos/esquema-de-eventos.md) |
| Compatibilidad hacia atrás | Backward compatibility | Que el lector nuevo entienda lo escrito con el esquema anterior | [Esquema de eventos](../Eventos/esquema-de-eventos.md) |
| Captura de cambios | Change data capture, CDC | Leer del registro de una base cada alta, cambio y borrado | [Captura de cambios](../Eventos/captura-de-cambios.md) |
| Slot de replicación | Replication slot | La marca con que PostgreSQL retiene el WAL que un lector todavía no leyó | [Captura de cambios](../Eventos/captura-de-cambios.md) |
| Tiempo de evento | Event time | Cuándo pasó el hecho, distinto de cuándo se lo procesa | [Tiempo de evento](../Eventos/tiempo-de-evento.md) |
| Ventana | Window | El tramo de tiempo sobre el que se agrupa un flujo | [Tiempo de evento](../Eventos/tiempo-de-evento.md) |
| Estado | State | Lo que un cálculo en flujo recuerda entre un evento y el siguiente | [Estado y checkpoints](../Eventos/estado-y-checkpoints.md) |
| Savepoint | Savepoint | Una foto del estado que pide una persona, para actualizar o mover el trabajo | [Estado y checkpoints](../Eventos/estado-y-checkpoints.md) |
| Contrapresión | Backpressure | El freno que un paso lento les transmite a los anteriores | [Estado y checkpoints](../Eventos/estado-y-checkpoints.md) |
| «Exactamente una vez» | Exactly once | Que cada evento cuente una sola vez en el resultado, aunque se lo procese más de una | [Estado y checkpoints](../Eventos/estado-y-checkpoints.md) |

## Arquitectura de datos

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Warehouse | Data warehouse | Un almacén para analizar en el que un motor controla el formato, los metadatos y el acceso | [Warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md) |
| Lago de datos | Data lake | Archivos de cualquier tipo en un almacenamiento barato, sin garantías de tabla | [Almacenes analíticos](../../Datos/Modelado-y-almacenamiento/almacenes-analiticos.md) |
| Lakehouse | Lakehouse | Tablas abiertas sobre almacenamiento de objetos que varios motores leen y escriben | [Warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md) |
| Encierro | Vendor lock-in | Lo que cuesta dejar a un proveedor, que es más que sacar los datos | [Warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md) |
| Egreso | Egress | Los datos que salen de una nube o de una región, y lo que se cobra por eso | [Warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md) |
| Concurrencia | Concurrency | Cuántas consultas están en curso a la vez | [Requisitos de una plataforma](../Arquitectura-de-datos/requisitos-de-una-plataforma.md) |
| RPO y RTO | Recovery point, recovery time objective | Cuánto dato se acepta perder y cuánto se acepta tardar en volver | [Requisitos de una plataforma](../Arquitectura-de-datos/requisitos-de-una-plataforma.md) |
| Producto de datos | Data product | Un dato publicado con dueño, contrato y consumidores | [Dominios y federación](../Arquitectura-de-datos/dominios-y-federacion.md) |
| Data mesh | Data mesh | La propuesta de que cada área responda por sus datos, con reglas y plataforma comunes | [Dominios y federación](../Arquitectura-de-datos/dominios-y-federacion.md) |
| Costo unitario | Unit cost | Lo que cuesta cada cosa que alguien usa, como un tablero servido | [Costo de una plataforma](../Arquitectura-de-datos/costo-de-una-plataforma.md) |
| Corrida en sombra | Shadow run | Correr la plataforma nueva al lado de la vieja para comparar, sin que nadie la lea | [Migración y recuperación](../Arquitectura-de-datos/migracion-y-recuperacion.md) |
| Medallón | Medallion architecture | Llamar bronce, plata y oro a las etapas por las que pasa un dato | [Arquitectura de datos](../Arquitectura-de-datos/arquitectura-de-datos.md) |
