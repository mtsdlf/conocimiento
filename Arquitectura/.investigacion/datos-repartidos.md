# Investigación: datos repartidos (replicación, particionado, consistencia y consenso, orden y relojes)

Consultado el 2026-12-26.

## Cómo leer este informe

- Marcas: **[L]** leí entera la página o la sección citada; **[P]** leí solo pasajes localizados por búsqueda de texto sobre el original descargado (no la sección completa; agregado a la escala pedida para no inflar [L]); **[M]** metadatos o abstract; **[S]** resumen secundario.
- Puntaje **A/P/E/U**: autoridad, profundidad, ejemplos, unicidad (1 a 3). En lo volátil, fecha o versión.
- Cada afirmación lleva una clave `[x]` cuya URL está en la tabla de su componente (o de otro, indicado).
- Las citas son literales del texto extraído (se unieron cortes de línea de los PDF). Antes de publicar una cita larga de PDF, cotejar contra el original.
- **(inferencia)** marca lo que es razonamiento mío y ninguna fuente dice así.

## Desvíos respecto del árbol

1. **Falta un lugar para el modelo de fallas** (partición de red, pausa de proceso, timeout que no distingue caído de lento, leases y fencing). El campo lo trata antes que el consenso: las notas de Cambridge abren con modelos de sistema ([kn] cap. 2). Recomiendo una sección en `consistencia-y-consenso`, o una nota propia `fallas-parciales`; `sistemas-distribuidos.md` hoy solo las trata desde llamadas entre servicios.
2. **`replicacion` descrita como "copias, atraso y promoción" deja fuera multi-líder y sin líder (quórums tipo Dynamo).** Recomiendo que el mecanismo de quórum se explique ahí y que `consistencia-y-consenso` lo enlace. Las garantías de sesión (leer lo propio) también conviene ponerlas junto al atraso.
3. **`consistencia-y-consenso` son dos cosas** (qué ve un lector; cómo acuerdan nodos). Entran en una nota si es corta; si no, partir.
4. **Transacciones distribuidas y commit en dos fases no tienen nota**: `saga` lo descarta en dos líneas y `Bases-de-datos/Transacciones/` cubre un solo nodo. Las notas de Cambridge lo tratan junto a consistencia ([kn] cap. 7). Decidir si va o queda declarado fuera.
5. "Partición" significa tres cosas y hay que desambiguar: partición de datos (sharding), particionado declarativo de una tabla en un solo servidor (PostgreSQL) y partición de red (la P de CAP).

No repetir: `outbox`, `saga`, `clave-de-idempotencia` (entrega al menos una vez), `nivel-de-aislamiento` (serializable, write skew), `concurrencia` (reintentos).

---

## 1. replicacion

### Fuentes

| Clave | Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|---|
| pg | PostgreSQL 19, Log-Shipping Standby Servers (§26.2.6 a §26.2.9): https://www.postgresql.org/docs/current/warm-standby.html | primaria | 3/3/2/2, v19 | [L] esas secciones |
| pgf | PostgreSQL, Failover §26.3: https://www.postgresql.org/docs/current/warm-standby-failover.html | primaria | 3/2/1/2, v19 | [L] |
| pgh | PostgreSQL, Hot Standby §26.4.2: https://www.postgresql.org/docs/current/hot-standby.html | primaria | 3/3/2/3, v19 | [L] la sección |
| pgm | PostgreSQL, pg_stat_replication: https://www.postgresql.org/docs/current/monitoring-stats.html | primaria | 3/2/1/2, v19 | [L] el apartado de lag |
| pgc | PostgreSQL, parámetros de replicación: https://www.postgresql.org/docs/current/runtime-config-replication.html | primaria | 3/2/1/2 | [P] |
| pat | Patroni, Replication modes: https://patroni.readthedocs.io/en/latest/replication_modes.html | primaria | 3/3/2/3, v5.0 | [L] |
| wd | Patroni, Watchdog: https://patroni.readthedocs.io/en/latest/watchdog.html | primaria | 3/3/1/3 | [L] |
| mdb | MariaDB, Semisynchronous Replication: https://mariadb.com/docs/server/ha-and-performance/standard-replication/semisynchronous-replication | primaria (proveedor) | 3/2/1/2, 2025+ | [P] |
| gh | GitHub, October 21 post-incident analysis (2018-10-30): https://github.blog/news-insights/company-news/oct21-post-incident-analysis/ | primaria (postmortem) | 3/3/3/3 | [P] (casi todo el relato) |
| gl | GitLab, postmortem del 31 de enero (2017-02-10): https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/ | primaria (postmortem) | 3/3/3/3 | [P] |
| npf | Alquraan et al., Network-Partitioning Failures in Cloud Systems, OSDI 2018: https://www.usenix.org/system/files/osdi18-alquraan.pdf | primaria | 3/3/3/3 | [P] |
| dyn | DeCandia et al., Dynamo, SOSP 2007: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf | primaria | 3/3/3/3 | [P] |
| ty | Terry et al., Session Guarantees, PDIS 1994: https://www.cs.cornell.edu/courses/cs734/2000FA/cached%20papers/SessionGuaranteesPDIS_1.html | primaria | 3/3/2/3 | [M] abstract e índice |

### Qué es y qué problema resuelve

Mantener copias de los mismos datos en varios nodos. Kleppmann: replicar sirve para tolerar fallas de nodos o enlaces y para bajar latencia ("requests can be served by a nearby site") https://arxiv.org/pdf/1509.05393. No reemplaza al respaldo: un borrado se replica **(inferencia; la nota `transaccion` ya separa durabilidad de respaldo)**.

### Mecanismo

- **Líder y réplicas por log.** El standby aplica el WAL del primario, por archivos o por streaming [pg]. Por defecto es asincrónico: "there is a small delay between committing a transaction in the primary and the changes becoming visible in the standby", típicamente "under one second" si el standby da abasto [pg].
- **Sincrónico.** "each commit of a write transaction will wait until confirmation is received that the commit has been written to the write-ahead log on disk of both the primary and standby server". Costo: "The minimum wait time is the round-trip time between primary and standby." [pg]. Además los locks se retienen mientras se espera: "incautious use of synchronous replication will reduce performance" [pg].
- **Grados (PostgreSQL `synchronous_commit`)**: `local`/`off` no esperan a la réplica [pgc]; `remote_write` espera que la réplica lo escriba al sistema operativo, no a disco; `on` espera disco; `remote_apply` espera que esté aplicado y visible, lo que "In simple cases ... allows for load balancing with causal consistency" [pg]. Se elige por transacción: el ejemplo de la documentación es 10% de cambios críticos sincrónicos y 90% (mensajes de chat) asincrónicos [pg].
- **Quórum de réplicas sincrónicas**: `synchronous_standby_names = 'ANY 2 (s1, s2, s3)'` [pg].
- **Sincrónico no significa "nunca avanza solo".** En semisincrónico de MariaDB, si la réplica no confirma a tiempo "a timeout occurs and the primary switches to asynchronous replication"; además confirma al escribir en su relay log, no necesariamente sincronizado a disco [mdb]. Contraste con PostgreSQL, donde los commits "may never be completed if any one of the synchronous standbys should crash" (cuando no hay suplente) [pg]. **Discrepancia de diseño que conviene mostrar: al faltar la réplica, uno degrada la garantía y el otro frena.** Patroni ofrece ambas: `synchronous_mode` deja al primario escribir sin réplica disponible; `synchronous_mode_strict` bloquea [pat].
- **Sin líder (Dynamo).** N réplicas, W confirmaciones de escritura, R respuestas de lectura; "Setting R and W such that R + W > N yields a quorum-like system". La latencia la fija la réplica más lenta de las R o W [dyn]. Ante fallas usa "sloppy quorum" (los primeros N nodos **sanos**, no necesariamente los propios) y "hinted handoff" [dyn]; con sloppy quorum la intersección R+W>N deja de estar asegurada **(inferencia a partir de la definición)**. Reparación: anti-entropía y read repair [kn, sec. 3].

### Ejemplo concreto

Tres nodos PostgreSQL. Con `ANY 1 (r1, r2)` el commit espera a una de dos réplicas: se puede perder una sin frenar escrituras **(inferencia desde [pg])**. Patroni recomienda "at least three Postgres data nodes to ensure write availability if one host fails" [pat].

Leer lo propio sin volver sincrónico: tras el commit, tomar `pg_current_wal_insert_lsn()` en el primario y en la réplica esperar hasta que ese LSN esté aplicado antes de leer (§26.2.9) [pg]. La sintaxis exacta de la espera es de PostgreSQL 19 y no la copié; verificarla en la página antes de mostrar código.

### Qué se gana y qué se paga

- Asincrónico: latencia baja; se pierde lo no enviado. Patroni: "the cluster is allowed to lose some committed transactions to ensure availability"; lo no replicado queda en una "forked timeline", "effectively unrecoverable" [pat]. La pérdida máxima es `maximum_lag_on_failover` más "the amount that is written in the last ttl seconds (loop_wait/2 seconds in the average case)" [pat].
- Sincrónico: durabilidad en dos nodos; latencia y menor throughput. "If followers become inaccessible from the leader, the leader effectively becomes read-only." [pat]
- Sincrónico tampoco es cero pérdida: si caen juntos primario y réplica sincrónica se puede promover un tercero sin todo [pat]; si el backend se cancela mientras espera (timeout del cliente), el cambio queda visible sin estar replicado [pat]; si el primario reinicia con commits en espera, quedan confirmados sin certeza de que las réplicas los tengan [pg].
- Réplica de lectura: las consultas largas chocan con la aplicación del WAL. El standby "must either delay application of the WAL records ... or else cancel the conflicting query"; `hot_standby_feedback` evita cancelaciones a cambio de bloat en el primario [pgh]. Una misma réplica no sirve bien para alta disponibilidad y para reportes largos: para HA, demoras cortas; para consultas largas, altas [pgh].

### Cómo falla y cómo se diagnostica

- **Atraso.** En `pg_stat_replication`: `write_lag`, `flush_lag`, `replay_lag`; para una réplica asincrónica "the replay_lag column approximates the delay before recent transactions became visible to queries". Trampas: no predicen cuánto falta para alcanzar, y en un sistema ocioso pasan a NULL [pgm].
  Consulta orientativa **(armada por mí con columnas documentadas, no ejecutada)**: `SELECT application_name, state, sync_state, replay_lag, pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) FROM pg_stat_replication;`
- **Slots que llenan el disco.** "replication slots can cause the server to retain so many WAL segments that they fill up the space allocated for pg_wal"; se acota con `max_slot_wal_keep_size` (por defecto -1, ilimitado), al precio de que la réplica quede irrecuperable por streaming [pg][pgc].
- **Sin slot, la réplica se queda atrás y muere.** GitLab: "the secondary's replication process started to lag behind. The replication failed as WAL segments needed by the secondary were already removed from the primary"; al resincronizarla a mano alguien borró el directorio de datos **en el primario** ("around 300 GB of data had already been removed"), y los respaldos fallaron; caída de unas 18 horas [gl].
- **Promoción.** PostgreSQL no detecta la caída ni promueve: "does not provide the system software required to identify a failure on the primary" [pgf]. Manual: `pg_ctl promote` o `pg_promote()`; el primario viejo se reincorpora con `pg_rewind` [pgf]. Probar la conmutación de forma regular "serves as a test of the failover mechanism" [pgf].
- **Cerebro dividido.** Si el primario viejo vuelve hay que avisarle que ya no lo es: STONITH, "to avoid situations where both systems think they are the primary, which will lead to confusion and ultimately data loss" [pgf]. Patroni usa un lock con TTL en un almacén de consenso (DCS) y, como el proceso puede estar colgado o la VM pausada, un watchdog que reinicia la máquina; aun así reconoce una ventana si el proceso se suspende en el momento justo [wd].
- **Evidencia empírica.** 136 fallas por particiones de red en 25 sistemas: 80% de impacto catastrófico, pérdida de datos la más común (27%); 88% se disparan aislando **un solo nodo**; la elección de líder es el mecanismo más vulnerable (40%) y el defecto más común es "the simultaneous presence of two leaders"; 29% fueron particiones **parciales** [npf].
- **Postmortem GitHub.** Un corte de 43 segundos produjo 24 h 11 min de degradación. Orchestrator (sobre Raft) promovió primarios MySQL en la otra costa; los viejos tenían escrituras no replicadas y los nuevos ya recibían tráfico (casi 40 minutos), así que no se pudo volver. En un clúster de los más activos: 954 escrituras a reconciliar. "Orchestrator's actions behaved as configured, despite our application tier being unable to support this topology change." Corrección: no promover entre regiones [gh]. Es el mejor ejemplo para enseñar que **el consenso en quien decide no vuelve sincrónicos los datos (inferencia)**.

### Cómo se decide

Preguntas **(síntesis mía)**: cuántas transacciones confirmadas se pueden perder (RPO); cuánto puede estar sin escribir (RTO); cuánto RTT hay a la réplica; qué lecturas toleran atraso; quién promueve y cómo se aísla al viejo. Apoyos: sincrónico por transacción según criticidad [pg]; failover automático dentro de una región y no entre regiones fue la lección de [gh].

### Con qué se confunde

Réplica con respaldo; "sincrónico" con "visible en la réplica" (solo `remote_apply`) [pg]; semisincrónico con sincrónico [mdb]; alta disponibilidad con escalado de lecturas [pgh]; replicar con particionar.

### Recurso canónico

PostgreSQL §26.2.5 a §26.2.9 y §26.3 [pg][pgf]; fijarse en la caveat de slots, en §26.2.8.4 (qué pasa si cae la sincrónica) y STONITH. Para cómo falla: el postmortem de GitHub [gh].

---

## 2. particionado

### Fuentes

| Clave | Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|---|
| kar | Karger et al., Consistent Hashing and Random Trees, STOC 1997: https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf | primaria | 3/3/1/3 | [P] |
| bt | Chang et al., Bigtable, OSDI 2006: https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf | primaria | 3/3/2/2 | [P] |
| dyn | Dynamo (ver §1) | primaria | 3/3/3/3 | [P] |
| ddb | Elhemali et al., Amazon DynamoDB, USENIX ATC 2022: https://www.usenix.org/system/files/atc22-elhemali.pdf | primaria (proveedor) | 3/3/3/3 | [P] |
| dk | DynamoDB, partition key design: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html y https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-uniform-load.html | primaria (proveedor) | 3/2/3/2 | [L] |
| dks | DynamoDB, write sharding: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-sharding.html | primaria (proveedor) | 3/2/3/3 | [L] |
| dci | DynamoDB, Contributor Insights: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/contributorinsights_HowItWorks.html | primaria (proveedor) | 3/2/1/2 | [P] |
| pgp | PostgreSQL, Table Partitioning: https://www.postgresql.org/docs/current/ddl-partitioning.html | primaria | 3/3/3/2 | [P] |
| cit | Citus 13, Choosing Distribution Column: https://docs.citusdata.com/en/stable/sharding/data_modeling.html | primaria | 3/2/3/2 | [P] |
| citr | Citus, Cluster management: https://docs.citusdata.com/en/stable/admin_guide/cluster_management.html | primaria | 3/2/2/2 | [P] |
| mk | MongoDB, Choose a Shard Key: https://www.mongodb.com/docs/manual/core/sharding-choose-a-shard-key/ | primaria (proveedor) | 3/2/3/2 | [P] |
| vit | Vitess, Sharding: https://vitess.io/docs/reference/features/sharding/ | primaria | 3/2/2/2 | [P] |
| kaf | Apache Kafka 4.1, Basic operations: https://kafka.apache.org/41/operations/basic-kafka-operations/ | primaria | 3/2/1/3 | [P] |
| dis | Discord, How Discord Stores Trillions of Messages (Bo Ingram, 2023-03-06): https://discord.com/blog/how-discord-stores-trillions-of-messages | primaria (practicante) | 2/3/3/3 | [P] |
| fsq | Foursquare, So that was a bummer (2010-10-05), copia de Internet Archive: https://web.archive.org/web/2011/http://blog.foursquare.com/2010/10/05/so-that-was-a-bummer/ | primaria (postmortem) | 2/2/3/3 | [P] |

### Qué es y qué problema resuelve

Repartir los datos por clave entre nodos cuando tamaño o carga de escritura no entran en uno. Replicar copia; particionar divide; los sistemas combinan ambos (en DynamoDB cada partición tiene su grupo de réplicas con Multi-Paxos) [ddb].

### Mecanismo

- **Rango.** Bigtable ordena por clave de fila y corta en "tablets", "the unit of distribution and load balancing"; las lecturas de rangos cortos tocan pocas máquinas y la aplicación puede elegir claves para ganar localidad [bt]. Los tablets se parten y fusionan [bt].
- **Hash.** Reparte parejo y pierde el orden. Citus asigna la fila según el hash de la columna de distribución; por eso advierte no distribuir por timestamp: el hash esparce tiempos cercanos y las consultas por rango pagan red [cit].
- **Por qué no `hash mod N`: consistent hashing.** "a consistent hash function is one which changes minimally as the range of the function changes" [kar]. El problema original era de cachés web y puntos calientes [kar]. Dynamo: el anillo básico da distribución desigual, así que cada nodo toma muchos puntos ("virtual nodes"); al caer o entrar un nodo la carga se reparte entre todos [dyn].
- **Ejemplo de mod N en la práctica:** en Kafka, "adding partitions doesn't change the partitioning of existing data so this may disturb consumers"; con `hash(key) % number_of_partitions` el reparto de claves cambia [kaf]. Enlazar desde `log-de-eventos`.
- **Compuesta.** Parte de la clave elige partición y parte ordena dentro. Discord particiona mensajes por canal más un "bucket" de ventana de tiempo fija [dis].

### Ejemplo concreto

Tabla con clave de partición = fecha: todas las escrituras de hoy caen en una partición. DynamoDB califica de "Bad" como clave: código de estado, fecha redondeada, y un ID de dispositivo cuando uno es mucho más popular; "Good": ID de usuario con muchos usuarios [dk]. Arreglo: sufijo (`2014-07-09.1` a `.200`); para leer el día hay que consultar los 200 y fusionar. Con sufijo **calculado** desde el OrderId se puede volver a leer un ítem puntual [dks].

### Qué se gana y qué se paga

- Se gana escala horizontal de almacenamiento y escritura.
- Se paga: consultas sin la clave tocan todos los nodos **(inferencia)**; joins baratos solo si las tablas comparten clave y quedan co-ubicadas ("Your fact table can have only one distribution key") [cit]; unicidad limitada: en PostgreSQL particionado una restricción única "must include all of the partition key columns" porque cada índice solo garantiza dentro de su partición [pgp].
- Ganancia del lado de consultas: poda de particiones, el planificador excluye las que no pueden tener filas; depende de los límites de la clave, no de índices [pgp].

### Clave caliente y rebalanceo: cómo falla

- **Tres propiedades de la clave** (MongoDB): cardinalidad, frecuencia y monotonía. Con `continent` hay como máximo 7 chunks útiles; con clave creciente las inserciones van al chunk de `MaxKey`; alta cardinalidad sola no garantiza reparto [mk].
- **Partir no cura todo.** DynamoDB: un ítem único muy pedido o un rango accedido secuencialmente "will not benefit from split", y el sistema detecta el patrón y evita partir [ddb]. Su capacidad por partición: 3.000 unidades de lectura y 1.000 de escritura por segundo (dato volátil) [dk].
- **Dilución de throughput.** Con capacidad asignada por partición, partir por tamaño dividía también el throughput, y la parte caliente quedaba con menos que antes; lo resolvieron con bursting, adaptive capacity y control de admisión global [ddb].
- **Caliente en producción.** Discord (Cassandra): un canal grande calienta una partición; como leen y escriben con quórum, "all queries to the nodes that serve the hot partition suffer latency increases". Mitigación: fusionar pedidos iguales concurrentes ("request coalescing") y enrutar por canal; siguieron viendo particiones calientes, con menos frecuencia [dis].
- **Rebalanceo que tumba el sitio.** Foursquare 2010: un shard recibía escrituras desproporcionadas; al sumar otro para mover datos "the addition of this shard caused the entire site to go down"; mover datos no liberó lo esperado por fragmentación; unas 11 horas de caída [fsq]. Lección **(inferencia)**: rebalancear consume la capacidad que ya falta; hay que hacerlo antes.
- **Rebalanceo hoy.** Citus permite lecturas y escrituras durante el movimiento desde 11.0, pero exige primary key o replica identity o falla [citr]. Vitess copia y verifica sirviendo tráfico y corta con "a few seconds of read-only downtime" [vit]. MongoDB avisa impacto de rendimiento y permite cambiar la shard key (`reshardCollection`, desde 5.0) [mk]. Muchos shards lógicos sobre pocos nodos: Citus sugiere 32 a 128 en multi-tenant [citr].

### Diagnóstico

Medir por partición, no el promedio: peticiones, throttles, tamaño y p99 por partición; en DynamoDB, Contributor Insights muestra las claves más accedidas y más limitadas [dci]. En Citus, ubicar el shard de un tenant vía `pg_dist_placement` https://docs.citusdata.com/en/stable/admin_guide/diagnostic_queries.html [P]. **(Inferencia)**: una partición saturada con las demás ociosas indica clave; todas saturadas, capacidad. Enlaza con `sesgo-de-datos` de Ingeniería de datos (mismo fenómeno en cómputo).

### Cómo se decide

Primero, si hace falta: un solo servidor con particionado declarativo resuelve volumen de una tabla (poda, borrar particiones viejas) sin ser distribuido [pgp]. Después: listar consultas dominantes; elegir clave con alta cardinalidad y reparto parejo, que aparezca en filtros y joins [cit][mk]; rango si hay barridos ordenados, hash si hay escritura monótona. En SaaS multi-tenant la clave habitual es el tenant [cit] (enlazar `multi-tenancy`, sin repetir pool/silo).

### Con qué se confunde

Particionado de tabla vs sharding; partición de red; sharding vs réplicas de lectura (Vitess: réplicas enfrían lecturas; para escrituras hay que partir shards) [vit].

### Recurso canónico

Dynamo §4.2 (anillo y nodos virtuales) [dyn] y la sección de DynamoDB 2022 sobre particiones calientes y split [ddb]: muestra qué falló en producción en 10 años. Práctico: la guía de clave de MongoDB [mk] por sus tres propiedades.

---

## 3. consistencia-y-consenso

### Fuentes

| Clave | Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|---|
| hw | Herlihy y Wing, Linearizability, TOPLAS 1990: https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf | primaria | 3/3/2/3 | [P] |
| jl | Jepsen, Linearizability: https://jepsen.io/consistency/models/linearizable (mapa: https://jepsen.io/consistency) | secundaria | 3/2/1/2 | [L] |
| gil | Gilbert y Lynch, Perspectives on the CAP Theorem (2012): https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf | primaria | 3/3/1/2 | [P] |
| br | Brewer, CAP Twelve Years Later, IEEE Computer 2012 (copia): https://sites.cs.ucsb.edu/~rich/class/cs293-cloud/papers/brewer-cap.pdf | primaria | 3/2/2/3 | [P] |
| kc | Kleppmann, A Critique of the CAP Theorem (2015): https://arxiv.org/pdf/1509.05393 | primaria | 3/3/2/3 | [P] (abstract, §3 en parte, conclusión) |
| kb | Kleppmann, Please stop calling databases CP or AP (2015-05-11): https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html | secundaria (practicante) | 3/2/3/2 | [P] |
| ab | Abadi, Consistency Tradeoffs... (PACELC), IEEE Computer 2012: https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf | primaria | 3/2/2/3 | [P] |
| vog | Vogels, Eventually Consistent (2008-12): https://www.allthingsdistributed.com/2008/12/eventually_consistent.html | secundaria (proveedor) | 3/2/2/2 | [P] |
| raft | Ongaro y Ousterhout, Raft (versión extendida): https://raft.github.io/raft.pdf | primaria | 3/3/3/3 | [P] (§5, §8 en parte) |
| fp | Howard et al., Flexible Paxos (2016): https://arxiv.org/pdf/1608.06696 | primaria | 3/3/1/3 | [M] |
| kn | Kleppmann, Distributed Systems, apuntes de Cambridge 2021/22: https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf | secundaria (texto abierto) | 3/3/3/2 | [P] |
| etg | etcd v3.6, API guarantees: https://etcd.io/docs/v3.6/learning/api_guarantees/ | primaria | 3/2/1/2 | [P] |
| etf | etcd v3.6, FAQ: https://etcd.io/docs/v3.6/faq/ ; tuning: https://etcd.io/docs/v3.6/tuning/ ; métricas: https://etcd.io/docs/v3.6/metrics/ | primaria | 3/2/2/2 | [P] |
| je | Jepsen, etcd 3.4.3: https://jepsen.io/analyses/etcd-3.4.3 | primaria (análisis) | 3/3/3/3 | [P] |
| jr | Jepsen, Redis-Raft 1b3fbf6: https://jepsen.io/analyses/redis-raft-1b3fbf6 | primaria | 3/3/3/2 | [P] |
| cf | Cloudflare, A Byzantine failure in the real world (2020-11-27): https://blog.cloudflare.com/a-byzantine-failure-in-the-real-world/ | primaria (postmortem) | 3/3/3/3 | [P] |
| fen | Kleppmann, How to do distributed locking (2016): https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html | secundaria (practicante) | 3/3/3/3 | [P] |
| br17 | Brewer, Spanner, TrueTime and the CAP Theorem (2017): https://research.google.com/pubs/archive/45855.pdf | primaria (proveedor) | 3/2/2/2 | [P] |

### Qué es y qué problema resuelve

Con copias, hay que decir **qué puede devolver una lectura**. Un modelo de consistencia "declares what a system can do": el conjunto de historias legales https://jepsen.io/consistency. El consenso es cómo varios nodos acuerdan un valor u orden pese a fallas.

### Linealizabilidad y eventual

- Herlihy y Wing: cada operación parece tomar efecto "instantaneously at some point between its invocation and its response"; es propiedad local (por objeto) [hw].
- Jepsen: respeta el orden de tiempo real; es de **un solo objeto** (una clave, a veces una tabla); ante partición no puede ser totalmente disponible [jl].
- No es serializable: serializable habla de transacciones en algún orden sin decir cuál; linealizable, de qué valores devuelve cada operación según el tiempo [kn]. "PostgreSQL's SSI provides serializability but not linearizability" [kb]. Ambas juntas: strict serializability [jl].
- Ejemplo: Alice ve el resultado del partido; Bob, al lado, recarga después y lee de una réplica atrasada sin el resultado: no linealizable [kb].
- **Eventual**: "if no new updates are made to the object, eventually all accesses will return the last updated value"; la demora es la "inconsistency window" [vog]. No promete plazo ni qué se ve mientras. Intermedios: read-your-writes, monotonic reads, session [vog]; las cuatro garantías de sesión son de Terry et al. (ver §1 [ty]).
- Quórum no implica linealizable por sí solo: con R+W>N se ve el valor previo confirmado, pero para que lecturas y escrituras sean linealizables el lector tiene que terminar un read repair sobre un quórum antes de responder (algoritmo ABD); eso vale para escrituras ciegas, y un compare-and-set linealizable necesita total order broadcast, o sea consenso [kn]. Abadi: aun con R+W>N, Dynamo/Cassandra/Riak "cannot achieve full consistency as defined by Gilbert and Lynch" en sus configuraciones por defecto de enrutado [ab]. Cassandra sostiene que con QUORUM en ambos "the write will be visible to the read" https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html. **Discrepancia a presentar: visibilidad por intersección no es linealizabilidad.**

### CAP, sus críticas y PACELC

- Enunciado formal: C = linealizabilidad; disponibilidad = "every request received by a non-failing node in the system must result in a response" (definición de Gilbert y Lynch citada en [kc]); P = la red puede demorar o perder mensajes "forever" [gil]. Gilbert y Lynch lo encuadran como caso de la tensión entre safety y liveness [gil].
- Brewer 2012: "The '2 of 3' formulation was always misleading"; "CAP prohibits only a tiny part of the design space: perfect availability and consistency in the presence of partitions, which are rare". En la práctica la decisión ocurre en un timeout: cancelar (baja disponibilidad) o seguir (arriesga inconsistencia) [br].
- Kleppmann: definiciones "somewhat contradictory and counter-intuitive"; la disponibilidad de CAP es propiedad del algoritmo, no métrica observada; admite respuestas arbitrariamente lentas; no habla de latencia. Propone analizar la sensibilidad de la latencia a la demora de red ("delay-sensitivity") [kc][kb]. Muchas bases no son ni C ni A en el sentido formal: con un solo líder, el cliente aislado del líder no puede escribir, y si lee réplicas atrasadas no es linealizable: "neither 'CP' nor 'AP'" [kb].
- PACELC: "if there is a partition (P), how does the system trade off availability and consistency (A and C); else (E) ... latency (L) and consistency (C)?" Dynamo, Cassandra y Riak (configuración por defecto, **en 2012**) PA/EL; VoltDB, Megastore, BigTable/HBase PC/EC; MongoDB PA/EC [ab]. La clasificación de productos está vencida: no copiarla como estado actual.
- Spanner: Brewer dice que es técnicamente CP pero "effectively CA" porque su disponibilidad real es tan alta (5 nueves o más) que los usuarios pueden ignorar las caídas; no por TrueTime sino en buena parte por la red [br17]. Interesada (Google).

### Consenso y Raft

- Raft: líder por **término**; cada servidor vota una vez por término y gana quien junta mayoría, así "at most one leader can be elected in a given term" [raft]. El líder agrega al log; una entrada de su término está confirmada cuando está en la mayoría [raft]. Solo se elige a quien tiene todo lo confirmado (Leader Completeness) [raft]. Timeouts de elección aleatorios (ej. 150–300 ms) evitan empates [raft].
- "a typical cluster of five servers can tolerate the failure of any two servers"; no tolera fallas bizantinas [raft].
- "safety must not depend on timing"; la disponibilidad sí: requiere broadcastTime ≪ electionTimeout ≪ MTBF [raft]. Es el marco de sincronía parcial: la seguridad vale siempre, el progreso necesita que la red se porte bien [kn].
- **Lecturas**: un líder depuesto sin saberlo daría datos viejos; las lecturas linealizables exigen precauciones extra [raft]. etcd por defecto linealiza (cuesta pasar por Raft) y permite `serializable`, que "may access stale data with respect to quorum" [etg]. Ojo: ese "serializable" no es el nivel de aislamiento.
- Quórum = (n/2)+1; número impar: 3 toleran 1, 4 toleran 1, 5 toleran 2; "probably should have no more than seven nodes" porque escribir empeora [etf].
- Mayoría no es la única opción: Flexible Paxos muestra que solo deben intersectarse los quórums de fases distintas [fp]. Nota al pie, no más.

### Leases y fencing

Un cliente con lock puede pausarse (GC "stop-the-world" de minutos) y escribir con el lock vencido. Solución: "include a fencing token with every write request", número creciente que el almacenamiento verifica (33 rechazado tras 34) [fen]. Jepsen: en etcd las operaciones clave-valor resultaron strict serializable pero "etcd locks are fundamentally unsafe", incluso en clústeres sanos [je]. **Consenso correcto en el almacén no protege al recurso externo (inferencia).**

### Cómo falla y cómo se diagnostica

- **Cloudflare 2020-11-02**: un switch a medias dejó una falla parcial; un nodo etcd llamaba elecciones una y otra vez y no se sostenía un líder; etcd quedó de solo lectura, el gestor de bases no pudo ver primarios sanos y promovió réplicas; un defecto obligaba a reconstruir todas las réplicas. Degradación de 6 h 33 min por una falla de red de 6 minutos [cf]. Cloudflare la llama bizantina (información contradictoria); **en sentido estricto es una partición parcial (inferencia; ver [npf] en §1)**.
- **Implementar Raft bien es difícil**: en versiones de desarrollo de Redis-Raft, 21 problemas, incluidos split-brain con pérdida de actualizaciones y pérdida total en failover; casi todos corregidos [jr]. "Usa Raft" no es una garantía.
- Diagnóstico en etcd: `has_leader`, `leader_changes_seen_total` (cambios rápidos = red o sobrecarga), `proposals_pending`, `proposals_failed_total`, `wal_fsync_duration_seconds` (disco lento desestabiliza) [etf]. Defaults: heartbeat 100 ms, election timeout 1000 ms; el heartbeat cercano al RTT [etf].

### Cómo se decide

**(Síntesis mía sobre [br][ab][raft])**: elegir por operación, no por base: ¿una lectura vieja rompe un invariante (saldo, unicidad, lock)? linealizable; si no, eventual con garantías de sesión. Consenso para lo chico y crítico (metadatos, líder, configuración), no para todo el volumen salvo que la base lo traiga particionado (DynamoDB: un Paxos por partición [ddb]). No implementar consenso propio.

### Con qué se confunde

C de CAP vs C de ACID ("nothing to do") [kb]; linealizable vs serializable; consenso vs commit en dos fases (2PC exige a todos; consenso, mayoría) [kn]; quórum vs replicación sincrónica.

### Recurso canónico

Raft, §5 y §8, con su figura de propiedades [raft]; para consistencia, el mapa de Jepsen https://jepsen.io/consistency; para CAP, Brewer 2012 y después la crítica de Kleppmann. Kleppmann, apuntes de Cambridge [kn], como hilo único de los cuatro componentes.

---

## 4. orden-y-relojes

### Fuentes

| Clave | Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|---|
| lam | Lamport, Time, Clocks, and the Ordering of Events, CACM 1978: https://lamport.azurewebsites.net/pubs/time-clocks.pdf | primaria | 3/3/3/3 | [P] |
| kn | Apuntes de Cambridge (ver §3), cap. 3 y 4 | secundaria | 3/3/3/2 | [P] |
| sp | Corbett et al., Spanner, OSDI 2012: https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf | primaria | 3/3/2/3 | [P] |
| hlc | Kulkarni et al., Hybrid Logical Clocks (2014): https://cse.buffalo.edu/tech-reports/2014-04.pdf | primaria | 3/3/1/3 | [M] |
| ts | Kingsbury, The trouble with timestamps (2013-10-13): https://aphyr.com/posts/299-the-trouble-with-timestamps | secundaria (practicante) | 3/2/3/3 (antigua) | [P] |
| cas | Cassandra, Dynamo architecture: https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html | primaria | 3/2/2/2 | [P] |
| seq | PostgreSQL, Sequence functions: https://www.postgresql.org/docs/current/functions-sequence.html | primaria | 3/2/2/3 | [P] (la advertencia entera) |
| rfc | RFC 9562, UUIDs (UUIDv7): https://www.rfc-editor.org/rfc/rfc9562.html | primaria (estándar) | 3/2/1/2 | [P] |
| cfl | Cloudflare, How and why the leap second affected Cloudflare DNS (2017-01-01): https://blog.cloudflare.com/how-and-why-the-leap-second-affected-cloudflare-dns/ | primaria (postmortem) | 3/2/3/3 | [P] |
| crdb | CockroachDB, Operational FAQs: https://www.cockroachlabs.com/docs/stable/operational-faqs.html | primaria (proveedor) | 3/2/2/3, volátil | [P] |
| sm | Google Public NTP, Leap Smear: https://developers.google.com/time/smear | primaria (proveedor) | 3/2/2/2 | [M] resumen de la página |
| chr | chrony, chronyc: https://chrony-project.org/doc/latest/chronyc.html | primaria | 3/2/2/2 | [P] |
| pgl | PostgreSQL, Logical replication conflicts: https://www.postgresql.org/docs/current/logical-replication-conflicts.html | primaria | 3/2/1/2, v19 | [P] |
| ddbg | DynamoDB Global Tables: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html | primaria (proveedor) | 3/1/1/1, volátil | [P] |

### Qué es y qué problema resuelve

Decidir qué pasó antes cuando no hay un reloj común. Relojes de cuarzo derivan y se corrigen con NTP, con latencia impredecible [kn]; NTP puede corregir diferencias grandes "by jumping the clock discontinuously" y el tiempo POSIX no es monótono [ts].

### Mecanismo

- **Reloj de pared vs monótono**: para medir duraciones, el monótono [kn].
- **Happens-before** (Lamport): a → b si ocurren en el mismo proceso en ese orden, si a es el envío y b la recepción del mismo mensaje, o por transitividad; lo demás es concurrente. Es "only a partial ordering" [lam].
- **Reloj de Lamport**: incrementar en cada evento; al recibir, `max(t, t') + 1` [kn][lam]. Desempatando por proceso da un orden total [lam]. Garantiza a → b ⇒ L(a) < L(b), no la inversa: para detectar concurrencia hacen falta **relojes vectoriales**, un contador por nodo [kn].
- Límite que señaló el propio Lamport: si alguien pide en A, llama por teléfono y otro pide en B, B puede quedar ordenado antes, porque la llamada está fuera del sistema ("anomalous behavior") [lam].
- **Orden total vs parcial** en difusión: total order broadcast entrega lo mismo en el mismo orden en todos los nodos; es equivalente en la práctica a lo que hace un log con líder y requiere consenso para ser tolerante a fallas [kn]. Un log particionado ordena **dentro de cada partición** **(inferencia; enlazar `log-de-eventos`; no verifiqué aquí la cita de Kafka)**.
- **Híbridos y acotados**: HLC cabe en 64 bits, cercano al reloj NTP y preserva causalidad [hlc]. Spanner expone la incertidumbre: `TT.now()` devuelve un intervalo; "commit wait" demora la visibilidad hasta que el timestamp seguro pasó; ε entre ~1 y 7 ms (4 ms la mayor parte) con GPS y relojes atómicos; "If the uncertainty is large, Spanner slows down" [sp].

### Secuencias e identificadores

- PostgreSQL: `nextval` da valores distintos a sesiones concurrentes, pero no se devuelven al abortar: hay huecos, "sequence objects cannot be used to obtain 'gapless' sequences" [seq]. Además **(inferencia)** el orden de asignación no es el de commit: un lector que avanza por "id > último visto" puede saltarse filas confirmadas tarde. Muy relevante para `carga-incremental`; falta fuente primaria.
- UUIDv7: milisegundos Unix en los 48 bits altos; ordenable por tiempo, con monotonía adicional opcional [rfc]. Ordena aproximadamente, no causalmente **(inferencia)**.

### Última escritura gana

- Cassandra: cada mutación lleva timestamp (del cliente o del coordinador), por **columna**; gana el mayor; "Cassandra's correctness does depend on these clocks" [cas].
- "Note: data loss!": con LWW, de dos escrituras concurrentes una se descarta; la alternativa es conservar ambas (registro multivalor con vectores) [kn].
- Ejemplo de apuntes: un dispositivo cambia la hora de un evento y otro el título; con LWW sobre el registro entero se pierde uno [kn].
- Ejemplo de Dynamo, la alternativa de fusionar: el carrito nunca pierde un "add to cart", "However, deleted items can resurface" [dyn].
- **Sorpresa útil**: en replicación lógica de PostgreSQL, ante `update_origin_differs` "the update is always applied regardless of the origin of the local row": gana el que llega, no el más nuevo; otros conflictos (unicidad) detienen la replicación hasta resolver a mano [pgl].
- DynamoDB Global Tables tiene modo eventual por defecto (MREC) y fuerte (MRSC), no modificable después [ddbg]. La regla de conflicto no quedó en lo leído.

### Cómo falla y cómo se diagnostica

- **Salto de segundo**: Cloudflare 2017, `time.Now()` de Go retrocedió, una duración dio negativa y el proceso entró en panic: "the belief that time cannot go backwards" [cfl]. Google reparte el segundo en 24 h ("leap smear") [sm]; mezclar fuentes con y sin smear da desvíos **(inferencia)**.
- **Desvío**: CockroachDB apaga un nodo que se desvía de la mitad del clúster en 80% del máximo (500 ms por defecto); fuera de esas cotas puede violarse la linealizabilidad por clave [crdb]. Es el ejemplo de sistema que **vigila** su supuesto.
- LWW con reloj adelantado: escrituras posteriores correctas quedan tapadas sin error **(inferencia apoyada en [cas][ts])**. Cassandra da consistencia de sesión sobre timestamps, pero un cliente detrás de un balanceador puede no leer lo propio [ts] (texto de 2013).
- Diagnóstico: `chronyc tracking` (System time, Last offset, RMS offset, Root dispersion, Leap status) [chr]; alertar por desvío entre nodos **(inferencia)**.

### Cómo se decide

**(Síntesis mía)**: orden dentro de una entidad → un solo escritor o partición con contador o versión; detectar conflicto → versión y compare-and-set, o vectores; orden global → log con consenso, a costa de latencia; el reloj de pared, para mostrar y medir aproximado, y para ordenar solo si el sistema acota el error y actúa (Spanner). LWW solo si perder una de dos escrituras es aceptable o las claves no se reescriben.

### Con qué se confunde

Timestamp con orden causal; ID creciente con orden de commit; orden total con causalidad (Lamport da total, no detecta concurrencia); tiempo de evento vs de procesamiento (es de `tiempo-de-evento`, no repetir).

### Recurso canónico

Apuntes de Cambridge, cap. 3 y 4 [kn] (ejemplos y algoritmos); Lamport 1978, primeras páginas y "Anomalous Behavior" [lam]; Spanner §3 para incertidumbre acotada [sp].

---

## Discrepancias, en resumen

1. CAP: Gilbert y Lynch (teorema válido en su modelo) vs Kleppmann (definiciones confusas, poco útil para diseñar) vs Brewer 2012 ("2 of 3" engaña; decisión por operación) vs Brewer 2017 ("effectively CA").
2. Réplica sincrónica ausente: PostgreSQL frena; semisincrónico de MariaDB pasa a asincrónico; Patroni deja elegir.
3. Quórum: Cassandra afirma visibilidad con W+R>RF; Abadi y la teoría distinguen eso de consistencia plena.
4. Jepsen corrige la documentación de etcd de entonces: su definición de linealizabilidad basada en reloj global aproximado era incompatible con Herlihy y Wing [je] (la actual habla de strict serializability [etg]).
5. Cloudflare llama bizantina a una falla que también puede leerse como partición parcial (lectura mía).

## Huecos

- **DDIA (Kleppmann)** no se leyó: no es abierto. Es probablemente el recurso canónico del campo para los cuatro; si se cita, marcar no leído.
- MySQL: dev.mysql.com respondió 403; el semisincrónico va solo por MariaDB.
- Sin medición primaria del costo de latencia de replicación sincrónica (solo la cota del RTT).
- No se leyeron: el paper de FLP (imposibilidad; [kn] lo resume: sin sincronía no hay algoritmo determinista de consenso que garantice terminar), Paxos original, Fidge/Mattern (vectores; va por apuntes), van Steen y Tanenbaum.
- CRDT: solo mencionado por Cassandra; sin fuente propia. Probablemente fuera de alcance.
- Sin fuente primaria para "el orden de la secuencia no es el de commit" ni para el orden por partición de Kafka.
- Sin postmortem de desvío de reloj que haya corrompido datos vía LWW (solo el de leap second, que es caída).
- Sin postmortem reciente de rebalanceo (Foursquare es de 2010, sobre MongoDB de entonces).
- Sintaxis de espera de LSN de PostgreSQL 19 (§26.2.9) no copiada.
- Ningún ejemplo ni consulta se ejecutó.
