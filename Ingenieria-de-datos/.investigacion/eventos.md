# Investigación: vertical Eventos

Consultado el 2026-12-26. Marcas: **[L]** la sección citada se leyó entera; **[F]** documento abierto y leído por fragmentos (búsqueda por términos y lectura del entorno), no entero; **[M]** solo abstract o metadatos; **[S]** resumen secundario. Puntaje A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1 a 3); R = recencia donde es volátil. Lo rotulado «lectura propia» o «ejemplo propio» no está en ninguna fuente.

## 0. División del árbol

- **Acks y réplicas sincronizadas no son del grupo de consumidores.** Son la durabilidad del log (lado productor y broker). Recomiendo ponerlos en `log-de-eventos` (o enlazar a `Arquitectura/Sistemas-distribuidos/replicacion`) y dejar en `grupo-de-consumidores` la confirmación de lectura (offsets), que es otro «ack». La confusión entre ambos conviene nombrarla. En este informe quedan en la sección 2, como pide el encargo.
- **«Exactamente una vez» cruza tres notas** (productor/transacciones, consumidor, estado). Lo junté en `estado-y-checkpoints`; la nota debería enlazarse desde las otras dos.
- **Cola contra log** ya no separa productos: Kafka ofrece las dos lecturas (grupos de consumidores y *share groups*) sobre el mismo log. Va a caballo de las secciones 1 y 2.
- `captura-de-cambios` se apoya en `Pipelines/carga-incremental` y en `Arquitectura/.../outbox.md`; `Datos/Ingesta-y-transformacion/ingesta.md` ya explica qué es CDC, que sale del WAL y que un lector abandonado lo hace crecer. No repetir.

---

## 1. log-de-eventos

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Kreps, «The Log» (2013, copia vigente en LinkedIn) https://www.linkedin.com/blog/engineering/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying (la URL vieja engineering.linkedin.com da 404) | primaria (practicante; después fundó un proveedor) | [F] | 3/3/2/3 |
| Kreps, Narkhede, Rao, «Kafka: a Distributed Messaging System for Log Processing» (NetDB 2011), copia https://notes.stephenholiday.com/Kafka.pdf | primaria | [F] | 3/2/2/2 |
| Apache Kafka 4.3, Design https://kafka.apache.org/43/design/design/ (secciones de compactación, semántica, share groups, replicación) | primaria | [L] esas secciones | 3/3/2/2, R: 4.3 |
| Kafka 4.3, Basic operations, «Modifying topics» https://kafka.apache.org/43/operations/basic-kafka-operations/ | primaria | [L] | 3/2/2/3 |
| Kafka 4.4, Topic configs https://kafka.apache.org/44/configuration/topic-configs/ | primaria | [F] | 3/2/1/2, R |

### Qué es y mecanismo
- Kreps: «It is an append-only, totally-ordered sequence of records ordered by time.» Y el principio que lo justifica: «If two identical, deterministic processes begin in the same state and get the same inputs in the same order, they will produce the same output and end in the same state.» (URL Kreps).
- El tema se parte en particiones; cada una es un log. El orden existe **dentro de la partición**. La posición (offset) la maneja el consumidor, no el broker; el paper de 2011 señala que el modelo *pull* «makes it easy to rewind a consumer».
- Contra una cola: el diseño de Kafka explica que en la mayoría de los brokers el broker lleva el estado por mensaje y borra lo consumido («since the broker knows what is consumed it can immediately delete it»), con el costo de guardar «multiple states about every single message» (Design, «Consumer Position»). En el log, leer no borra; borra la política de retención.

### Retención
- `cleanup.policy`: `delete` (por defecto) descarta segmentos viejos por tiempo o tamaño; `compact` retiene el último valor por clave; admite `delete,compact`; «An empty list means infinite retention». `retention.ms` por defecto 604800000 (7 días): «This represents an SLA on how soon consumers must read their data.» `retention.bytes` es **por partición**. (Topic configs.)
- La retención borra **segmentos**, no mensajes: «Retention and cleaning is always done a file at a time»; el segmento activo no se compacta. Consecuencia: un dato puede vivir más que `retention.ms`.

### Compactación
- «Log compaction ensures that Kafka will always retain at least the last known value for each message key within the log of data for a single topic partition.»
- Borrado: mensaje con clave y valor nulo, el *tombstone*; los marcadores también se limpian pasado un plazo.
- Garantías literales: «Ordering of messages is always maintained. Compaction will never re-order messages, just remove some.» / «The offset for a message never changes.» / «all delete markers for deleted records will be seen, provided the consumer reaches the head of the log in a time period less than the topic's delete.retention.ms setting (the default is 24 hours)… it is possible for a consumer to miss delete markers if it lags by more than delete.retention.ms.» (Design, «What guarantees does log compaction provide?»).
- **Se confunde con** deduplicación: un consumidor al día ve todos los valores intermedios; la compactación solo promete «al menos» el último. Tampoco es un índice por clave (lectura propia).

### Sumar particiones
Literal (Modifying topics): «If data is partitioned by hash(key) % number_of_partitions, the default partitioner's mapping logic changes when the partition count increases. This means that messages with the same key may be routed to different partitions after the expansion, potentially affecting message ordering guarantees for existing keys. Kafka will not attempt to automatically redistribute existing data.» Además: «Existing consumers configured with auto.offset.reset=latest might miss messages produced to the new partitions during the window between partition creation and consumer discovery.» Y nunca tocar a mano los temas internos (`__consumer_offsets`, etc.).

**Ejemplo propio:** `pedido-77` cae en la partición 3 de 12; se sube a 24 y su siguiente evento va a otra. Un consumidor con atraso en la 3 puede procesar «creado» después de «cancelado». Salidas (lectura propia): sobredimensionar particiones al crear; o tema nuevo, drenar el viejo y cambiar; con estado por clave (stream processing) hay además que repartir el estado.

### Qué se gana, qué se paga, cómo se decide (lectura propia)
Gana: relectura, varios lectores independientes, desacople temporal. Paga: orden solo por partición, paralelismo de un grupo limitado por particiones, capacidad de disco, clave mal elegida = partición caliente (enlazar `sesgo-de-datos`). Cola clásica si cada trabajo lo hace uno, importa confirmar/reintentar por mensaje y nadie relee; log si hay varios lectores, relectura u orden por clave.

**Recurso canónico:** Kreps, «The Log», Part One (qué es un log y el principio de replicación de máquinas de estado). Segundo: Design de Kafka, «Log Compaction», fijándose en la lista de garantías.

---

## 2. grupo-de-consumidores

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Kafka Design (Consumer Position, Delivery Semantics, Share Groups, Replication) https://kafka.apache.org/43/design/design/ | primaria | [L] | 3/3/2/2 |
| KIP-848 https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol | primaria | [F] | 3/3/1/3 |
| KIP-932 https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka | primaria | [F] | 3/3/2/3 |
| Kafka 4.4 upgrade notes https://kafka.apache.org/44/getting-started/upgrade/ | primaria | [F] | 3/2/1/2, R: oct-2026 |
| KIP-1191 (DLQ de share groups) https://cwiki.apache.org/confluence/display/KAFKA/KIP-1191%3A+Dead-letter+queues+for+share+groups | primaria | [M] | 3/2/1/2 |
| KIP-966 (ELR) https://cwiki.apache.org/confluence/display/KAFKA/KIP-966%3A+Eligible+Leader+Replicas | primaria | [F] | 3/2/1/3 |
| Consumer / producer configs 4.4 https://kafka.apache.org/44/configuration/consumer-configs/ · https://kafka.apache.org/44/configuration/producer-configs/ | primaria | [F] | 3/2/1/2 |
| Uber, «Building Reliable Reprocessing and Dead Letter Queues» (2018), leído en copia de archivo https://web.archive.org/web/20250114092008/https://www.uber.com/blog/reliable-reprocessing/ | primaria (practicante) | [F] | 3/2/3/3 |
| Cloudflare, «Intelligent, automatic restarts for unhealthy Kafka consumers» https://blog.cloudflare.com/intelligent-automatic-restarts-for-unhealthy-kafka-consumers/ | primaria (practicante) | [F] | 3/2/3/3 |

### Acks y réplicas sincronizadas (ver §0)
- «A message is considered committed only when all replicas in the in-sync replicas (ISR) for that partition have applied it to their log.» Sale del ISR quien no alcanza el final del líder dentro de `replica.lag.time.max.ms`.
- La trampa, literal: «Note that "acknowledgement by all replicas" does not guarantee that the full set of assigned replicas have received the message. By default, when acks=all, acknowledgement happens as soon as all the current in-sync replicas have received the message.» Con ISR reducido a uno, `acks=all` acepta escrituras que se pierden si cae esa réplica. Se corrige con `min.insync.replicas` (solo actúa con `acks=all`; por debajo, `NotEnoughReplicas`) y `unclean.leader.election.enable=false` (valor por defecto). Intercambio: más durabilidad, menos disponibilidad. (Design, «Availability and Durability Guarantees»; topic configs.)
- Kafka no hace fsync por escritura como base de la garantía: «we do not want to require the use of fsync on every write for our consistency guarantees». La durabilidad viene de la replicación.
- ELR (KIP-966): réplicas fuera del ISR pero elegibles sin pérdida; activado por defecto en clusters nuevos desde 4.1 (upgrade notes).
- Ejemplo propio: 3 réplicas, `min.insync.replicas=2`, `acks=all`: tolera una caída escribiendo; con dos caídas rechaza escrituras en vez de perder.

### Reparto y rebalanceo
- En un grupo clásico, cada partición la lee un solo miembro; miembros de más quedan ociosos (consecuencia del contraste con share groups: «The number of consumers in a share group can exceed the number of partitions in a topic»).
- Protocolo nuevo (KIP-848), objetivo literal: «The protocol should be truly incremental and cooperative and should not rely on a global synchronization barrier anymore. Ideally, a consumer should not be impacted at all by a rebalance if its assignment is not changed.» La asignación pasa al coordinador.
- **Ojo:** en los clientes 4.4 `group.protocol` sigue siendo `classic` por defecto (`consumer` hay que pedirlo). El asignador clásico por defecto es `[RangeAssignor, CooperativeStickyAssignor]`, usando Range. (Consumer configs.)
- Antecedentes: KIP-429 (incremental) y KIP-345 (*static membership*, `group.instance.id`), citados en KIP-848.
- `session.timeout.ms` 45 s (latidos); `max.poll.interval.ms` es el tope entre `poll()`: un procesamiento lento expulsa al consumidor y rebalancea. `max.poll.records` 500.

### Confirmar antes o después de procesar
Literal (Delivery Semantics): guardar posición y después procesar = *at-most-once*; procesar y después guardar = *at-least-once* («the first few messages it receives will already have been processed»). Kafka «guarantees at-least-once delivery by default», y at-most-once se logra «by disabling retries on the producer and committing offsets in the consumer prior to processing a batch».
- `enable.auto.commit` es `true` y `auto.commit.interval.ms` 5000 por defecto. **Lectura propia:** si el procesamiento se delega a otros hilos, el autocommit puede confirmar lo no procesado; la promesa de «al menos una vez» supone terminar el lote antes del siguiente `poll`.
- Salida para sistemas externos: guardar el offset junto con el resultado («letting the consumer store its offset in the same place as its output») o escritura idempotente por clave. Deduplicación: ver `clave-de-idempotencia.md`, no repetir.
- `auto.offset.reset` decide qué pasa sin offset válido (incluido «that data has been deleted» por retención): con `latest` se salta datos en silencio.

### Atraso
- `kafka-consumer-groups.sh --describe` muestra `CURRENT-OFFSET`, `LOG-END-OFFSET`, `LAG` por partición (basic operations). Resetear offsets exige consumidores inactivos.
- Diagnóstico (lectura propia): lag en todas las particiones = falta capacidad o el destino está lento; en una sola = clave caliente o mensaje trabado; lag estable y offset quieto = consumidor colgado. Alertar también en tiempo (antigüedad del último confirmado) contra la retención: si el atraso temporal se acerca a `retention.ms` hay pérdida.
- Cloudflare: la sonda de vida que solo prueba la conexión no detecta consumidores trabados; chequean que el offset confirmado avance cuando hay mensajes. Su primera versión causó fallos en cascada porque guardaba offsets de particiones que ya no tenía tras un rebalanceo. Excelente caso para la nota.

### Mensajes que fallan siempre
- Uber: sin respuesta de éxito no se confirma el offset y los lotes «would be blocked, as they are re-consumed again and again». Solución: temas de reintento encadenados con demora creciente y un DLQ al final («the end-of-the-line Kafka topic»), con herramientas para listar, purgar y re-inyectar; el re-inyectado entra por el primer tema de reintento, sin frenar el tráfico vivo.
- Precio, literal: «it must be acceptable for an application to handle events outside of the exact order in which they occur». **No sirve** si el orden por clave importa (CDC, máquinas de estado): ahí hay que frenar la partición o desviar todos los eventos siguientes de esa clave (lectura propia).

### Colas compartidas (share groups)
- «production-ready in Apache Kafka 4.2» (upgrade notes; vista previa en 4.1).
- Varios consumidores sobre la misma partición, confirmación por registro, contador de entregas. Cada registro se toma con un *lock* de 30 s por defecto (`share.record.lock.duration.ms`); se puede confirmar, liberar, rechazar, renovar o dejar vencer (Design, «Share Groups»). Límite de entregas 5 por defecto (mín. 2, máx. 10) (KIP-932).
- Se paga con orden: «The records returned in a batch for particular share-partition are guaranteed to be in order of increasing offset. There are no guarantees about the ordering of offsets between different batches.» (KIP-932). Además «delivery counts are only maintained approximately».
- DLQ nativo **desde 4.4** (KIP-1191): van los rechazados o que superan el máximo; requiere `share.version=2` y `errors.deadletterqueue.topic.name`; por defecto solo copia metadatos, el contenido requiere `errors.deadletterqueue.copy.record.enable=true`. El texto de KIP-932 que presenta el DLQ como «future extension» quedó viejo.

**Cómo se decide** (lectura propia): grupo clásico si importa el orden por clave o hay estado local; share group para tareas independientes, de duración dispar, con más trabajadores que particiones.

**Recurso canónico:** Design de Kafka, «Message Delivery Semantics» (el orden de confirmar) y «Availability and Durability Guarantees». Para fallos, el post de Uber; fijarse en qué se sacrifica.

---

## 3. esquema-de-eventos

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Confluent, Schema Evolution and Compatibility https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html | primaria del producto (**parte interesada**) | [F]; orden de actualización [L] | 3/3/3/2 |
| Avro 1.12.0, «Schema Resolution» https://avro.apache.org/docs/1.12.0/specification/ | especificación | [L] esa sección | 3/3/1/3 |
| Protocol Buffers, proto3 guide https://protobuf.dev/programming-guides/proto3/ | primaria | [F] | 3/2/2/2 |
| Confluent Developer (Adam Bellemare), Fact vs Delta https://developer.confluent.io/courses/event-design/fact-vs-delta-events/ | practicante, **parte interesada** | [F] | 2/2/3/2 |

### Mecanismo
- El problema: en un log retenido conviven mensajes de varias versiones, y productores y consumidores se despliegan por separado.
- Avro define resolución entre esquema del **escritor** y del **lector**: campos por nombre; campo del escritor que el lector no tiene, se ignora; campo del lector con `default` ausente en el escritor, usa el default; sin default, error. Promociones `int`→`long`→`float`/`double`.
- Protobuf identifica por número de campo: «Reusing a field number makes decoding wire-format messages ambiguous»; se marcan `reserved`.
- El registro guarda versiones por *subject*, asigna id y «checks compatibility before accepting the new version». Por defecto **BACKWARD, no transitivo**, para «rewind consumers to the beginning of the topic».
- BACKWARD: «consumer using schema X can process data produced with schema X or X-1». FORWARD: «data produced using schema X can be read by consumers with schema X or X-1». `*_TRANSITIVE` contra todas las versiones.
- **Riesgo que la nota debe destacar** (lectura propia sobre lo anterior): con BACKWARD no transitivo, releer desde el inicio un tema con tres versiones no está garantizado. Para relectura o compactación, BACKWARD_TRANSITIVE. Para Protobuf Confluent lo recomienda como buena práctica.

### Orden de actualización
- BACKWARD: «upgrade all consumers before you start producing new events».
- FORWARD: «first upgrade all producers… and make sure the data already produced using the older schemas are not available to consumers, then upgrade the consumers».
- FULL: en cualquier orden (inferencia de la tabla; lectura propia). Kafka Streams admite solo FULL, TRANSITIVE y BACKWARD, porque debe leer su estado y changelog viejos.
- Cambio incompatible: actualizar todo a la vez o, «more likely, create a brand-new topic» y migrar.

**Ejemplo propio:** `PedidoCreado{id, total}` suma `moneda` con default `"ARS"`: compatible hacia atrás (lector nuevo lee lo viejo) y hacia adelante (lector viejo lo ignora). Renombrar `total` a `importe` rompe (salvo alias en Avro, no verificado aquí). Cambiar `total` de pesos a centavos **pasa el chequeo** y rompe el negocio: la compatibilidad es de forma, no de significado (enlazar `contrato-de-datos`).

### Hecho o estado
- Bellemare: «A fact event details the entire scope of what happened at a specific point in time»; «A delta event details the changes between one state and another». El *fact* habilita event-carried state transfer (ver `event-driven.md`).
- Costos: los facts «could be an order of magnitude larger than delta events» y «can lose the intent» (no dicen el porqué); los deltas obligan al consumidor a reconstruir estado, «risky and error-prone».
- **Choque de vocabulario:** «fact event» aquí significa estado completo de la entidad, mientras el uso común de «evento» como «hecho que pasó» (p. ej. `event-driven.md`: «algo que pasó») se parece más al delta. La nota debe definir sus términos: «evento de cambio» vs «evento de estado». Para temas compactados se necesita estado completo: compactar deltas pierde información (lectura propia).

**Recurso canónico:** la página de Confluent (tabla de compatibilidades y «Order of upgrading clients»), junto a la sección Schema Resolution de Avro.

---

## 4. captura-de-cambios

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Debezium, conector PostgreSQL https://debezium.io/documentation/reference/stable/connectors/postgresql.html (snapshot, tombstones, WAL) | primaria | [L] esas partes | 3/3/3/2, R |
| PostgreSQL, Logical Decoding https://www.postgresql.org/docs/current/logicaldecoding-explanation.html | primaria | [F] | 3/3/2/2 |
| PostgreSQL, Replication config https://www.postgresql.org/docs/current/runtime-config-replication.html | primaria | [L] los dos parámetros | 3/2/1/2 |
| Andreakis y Papapanagiotou (Netflix), «DBLog» https://arxiv.org/pdf/2010.12597 | paper | [F] abstract e intro | 3/3/2/3 |
| Morling, «Mastering Postgres Replication Slots» https://www.morling.dev/blog/mastering-postgres-replication-slots/ | practicante | [F] | 3/3/3/3 |
| Morling, «The Insatiable Postgres Replication Slot» https://www.morling.dev/blog/insatiable-postgres-replication-slot/ | practicante | [F] | 3/2/3/2 |
| Morling, outbox (2019) https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/ | ya citada en la base | [F] | 3/2/3/2 |
| Debezium Outbox Event Router https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html | primaria | [M] | 3/2/2/1 |

### Foto inicial
- Por qué: «Most PostgreSQL servers are configured to not retain the complete history of the database in the WAL segments», así que al primer arranque hace un *snapshot* consistente.
- Pasos: abre transacción, **lee la posición del log**, recorre tablas emitiendo eventos `READ`, confirma, registra. Luego sigue el stream desde la posición leída. «If the connector fails… after Step 1 begins but before Step 5 completes, upon restart the connector begins a new snapshot.» En tablas grandes es un costo serio.
- Modos `snapshot.mode`: `initial` (defecto), `always`, `initial_only`, `no_data`, entre otros.
- Alternativa incremental: en trozos configurables, disparada por señal, sin detener el stream. Origen: DBLog, que intercala eventos del log con `SELECT` por trozos usando marcas (*watermarks*, **otro sentido** que en §5) sin locks: «allows log events to continue progress without stalling while processing selects».
- PostgreSQL exporta un snapshot al crear el slot por protocolo de replicación (Logical Decoding).

### Slots y disco
- «Replication slots persist across crashes and know nothing about the state of their consumer(s). They will prevent removal of required resources even when there is no connection using them. This consumes storage because neither required WAL nor required rows from the system catalogs can be removed by VACUUM as long as they are required by a replication slot.»
- La posición solo se persiste en checkpoint: tras una caída «the slot might return to an earlier LSN, which will then cause recent changes to be sent again»; el cliente debe tolerar duplicados.
- `max_slot_wal_keep_size`: por defecto -1, «replication slots may retain an unlimited amount of WAL files». Si se limita, el lector «may no longer be able to continue replication»: se cambia disco lleno por CDC roto y nueva foto.
- `idle_replication_slot_timeout` (desde PG 18 según Morling): invalida slots inactivos; 0 (defecto) lo desactiva; actúa en checkpoint.
- **El caso contraintuitivo:** base capturada con poco tráfico en una instancia con otra muy activa. El WAL es compartido y los slots son por base: «WAL… tends to grow until an event is emitted by the database for which Debezium is capturing changes». Remedio: `heartbeat.interval.ms` + `heartbeat.action.query`; Morling usa `SELECT pg_logical_emit_message(false, 'heartbeat', now()::varchar)` (PG 14+).
- Morling reproduce 2166 MB retenidos por un slot inactivo en una base ociosa y sugiere alertar si un slot retiene más de 100 MB (valor suyo, ajustar).
- Diagnóstico: `pg_replication_slots` (`active`, `restart_lsn`, `confirmed_flush_lsn`, `safe_wal_size`); WAL retenido = LSN actual − `restart_lsn`. Si `confirmed_flush_lsn` avanza y `restart_lsn` queda atrás, es recuperación por bloques, comportamiento esperado (Debezium).
- Failover: slots sincronizables a standby desde PG 17 (`failover=true`; Debezium `slot.failover`).

### Borrados y tombstones
- Tras un evento `delete`, Debezium emite además un *tombstone* (misma clave, valor nulo) para que la compactación elimine la clave. Son dos mensajes: el consumidor debe tolerar el nulo.
- Cambio de clave primaria: «a DELETE event and a tombstone event with the old key… followed by an event with the new key».
- `REPLICA IDENTITY DEFAULT`: el `before` trae solo la clave primaria; `FULL` trae la fila anterior (y agranda el WAL, esto último lectura propia). Sin clave primaria y DEFAULT/NOTHING, el delete no tiene `before`.
- Columnas TOAST no modificadas no viajan (salvo FULL): un consumidor que sobrescriba la fila puede pisarlas con el marcador de valor no disponible (consecuencia: lectura propia).
- `TRUNCATE` no tiene clave y no hay orden garantizado respecto de los demás eventos con varias particiones.
- Enlace con §1: atraso mayor que `delete.retention.ms` (24 h) puede perder tombstones y dejar filas fantasma en el destino.

### Relación con outbox
CDC sobre tablas de negocio publica el modelo interno; el outbox publica eventos pensados para fuera: «events are structured in a way suitable for external consumers… event consumers won't break when for instance altering the internal domain model or the PurchaseOrder table» (Morling 2019). `outbox.md` ya explica el patrón; aquí solo la regla (lectura propia): CDC de tablas para replicar dentro del mismo dueño; outbox cuando otros equipos consumen. Debezium trae el SMT *Outbox Event Router*.

**Recurso canónico:** Morling, «Mastering Postgres Replication Slots» (heartbeats, failover, monitoreo). Para la foto incremental, DBLog §1 y la sección de watermarks (no leída por mí).

---

## 5. tiempo-de-evento

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Akidau et al., «The Dataflow Model», PVLDB 8(12), 2015 https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf | paper | [F] intro y disparadores | 3/3/3/3 |
| Akidau, Begoli et al., «Watermarks in Stream Processing Systems», PVLDB 14(12), 2021 https://www.vldb.org/pvldb/vol14/p3135-begoli.pdf | paper | [F] | 3/3/2/3 |
| Akidau, «Streaming 101» https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/ | practicante | [F] | 3/2/3/2 |
| Flink, Time https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/ | primaria | [L] watermarks y lateness | 3/2/2/2 |
| Flink, Generating Watermarks https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/event-time/generating_watermarks/ | primaria | [F] idleness y alignment | 3/2/3/2 |
| Flink, Windows https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/ | primaria | [F] allowed lateness, triggers | 3/3/2/2 |

### Qué problema y mecanismo
- *Event time* es cuándo ocurrió; *processing time*, cuándo se procesa. El desfase «is not only non-zero, but often a highly variable function» (Streaming 101). Con event time, reprocesar da el mismo corte (Flink: se pueden procesar semanas de event time en segundos).
- Dataflow parte la pregunta en cuatro: «What results are being computed. Where in event time they are being computed. When in processing time they are materialized. How earlier results relate to later refinements.» Ventanas fijas, deslizantes y de sesión; disparadores; modos de refinamiento (descartar, acumular, acumular y retractar; los dos últimos nombres del paper no releídos aquí salvo «Discarding»).
- Tesis: «we will never know if or when we have seen all of our data».
- Watermark (Flink): «A Watermark(t) declares that event time has reached time t in that stream, meaning that there should be no more elements from the stream with a timestamp t' <= t». Con varias entradas, el operador toma **el mínimo**.
- Los watermarks pueden ser perfectos («conformant») o heurísticos; los no conformes «weaken the guarantee of completeness, turning it into an educated guess» y a veces conviene (paper 2021).
- Sirven además para saber de la **ausencia** de datos (detección de caídas), limpiar estado y como señal de salud (paper 2021, abstract).

### Límite de los watermarks
Dataflow: «They are sometimes too fast, meaning there may be late data that arrives behind the watermark» y «sometimes too slow… can be held back for the entire pipeline by a single slow datum»; por eso «watermarks alone are insufficient» y agrega disparadores. El paper de 2021 (autores en parte comunes) defiende el watermark como la mejor solución conocida para razonar completitud. No se contradicen: uno habla de *cuándo emitir*, otro de *completitud* (lectura propia).

### Tardíos
«By default, late elements are dropped when the watermark is past the end of the window.» `allowedLateness` (defecto 0) mantiene el estado y puede volver a disparar la ventana; el destino debe aceptar correcciones (upsert). Alternativa: `sideOutputLateData`.

### Fuentes inactivas y desalineadas
- Una partición sin datos no avanza su watermark y frena a todos: `withIdleness(Duration.ofMinutes(1))` la excluye. El paper 2021: «A source node without watermark progress can affect the progress of the whole program.»
- El opuesto: una fuente mucho más adelantada hace que el operador aguas abajo acumule estado; `withWatermarkAlignment(...)` frena a la rápida.
- Fallo real y reciente: Flink 2.2.2 y 1.20.6 corrigen «watermark fixes for inputs that become active again after idleness (FLINK-40475)» https://flink.apache.org/posts/ .

**Ejemplo propio:** ventana de 12:00 a 12:05, desorden tolerado 20 s. Cierra cuando el watermark (máximo visto − 20 s) pasa 12:05. Un evento de 12:04:50 que llega tras ver 12:05:30 es tardío. Síntoma «no sale ningún resultado»: mirar el watermark por operador y buscar la partición ociosa. Síntoma «faltan datos»: contar tardíos descartados, revisar relojes de productores (un timestamp futuro adelanta el watermark y convierte al resto en tardíos; lectura propia; enlazar `orden-y-relojes`).

**Se decide** por cuánta demora real tienen los datos (medir el percentil de llegada) contra cuánto puede esperar el consumidor. **Se confunde** con marca de agua de CDC (DBLog) y con *high watermark* de la replicación de Kafka.

**Recurso canónico:** Dataflow §1 y §2 (las cuatro preguntas); en lo práctico Streaming 101 antes, y el paper de 2021 §2 para watermarks.

---

## 6. estado-y-checkpoints

| Fuente | Tipo | Marca | A/P/E/U |
|---|---|---|---|
| Chandy y Lamport, «Distributed Snapshots» (1985) https://lamport.azurewebsites.net/pubs/chandy.pdf | paper | [F]; regla de marcadores [L] | 3/3/2/3 |
| Carbone et al., «Lightweight Asynchronous Snapshots» https://arxiv.org/pdf/1506.08603 | paper | [M] abstract e intro | 3/3/2/3 |
| Carbone et al., «State Management in Apache Flink», PVLDB 10(12) https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf | paper | [M] | 3/3/2/3 |
| Flink, Stateful Stream Processing https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/ | primaria | [F] barreras | 3/3/2/2 |
| Flink, Checkpointing under backpressure https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpointing_under_backpressure/ | primaria | [L] | 3/2/1/3 |
| Flink, Back pressure https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/monitoring/back_pressure/ | primaria | [L] | 3/2/2/2 |
| Flink, Savepoints https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/savepoints/ · vs checkpoints https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpoints_vs_savepoints/ | primaria | [F] | 3/2/2/2 |
| Flink, Working with State (TTL) https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/state/ | primaria | [F] | 3/2/2/2 |
| Flink, Kafka connector https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/ | primaria | [F]; garantía de entrega [L] | 3/2/2/3 |
| Flink blog, end-to-end exactly-once (2018) https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/ | primaria (API vieja) | [F] | 3/2/3/2 |
| KIP-98 https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging · KIP-890 https://cwiki.apache.org/confluence/display/KAFKA/KIP-890%3A+Transactions+Server-Side+Defense | primaria | [F] | 3/3/1/3 |
| Jepsen, Bufstream 0.1.0 https://jepsen.io/analyses/bufstream-0.1.0 (§5.4) · KAFKA-17754 https://issues.apache.org/jira/browse/KAFKA-17754 (consultado por la API REST) | análisis independiente | [L] §5.4; resto [F] | 3/3/3/3 |

### Estado y snapshot
- Operadores con estado (ventanas, agregados, uniones) lo particionan por clave. Chandy-Lamport: el estado global consistente se toma sin parar el sistema; un *marker* separa en cada canal lo anterior de lo posterior; «The marker has no effect on the underlying computation». Supone canales sin errores y ordenados.
- Flink usa **barreras** que «are injected into the data stream and flow with the records… Barriers never overtake records». Un operador con varias entradas **alinea**: espera la barrera de todas. Carbone 2015 (ABS): en grafos acíclicos solo se guarda el estado de los operadores, no los registros en vuelo.
- Recuperación: restaurar el estado y **reproducir** la fuente desde la posición del checkpoint. Requiere fuente re-leíble.

### Contrapresión y checkpoints no alineados
- «If you see a back pressure warning… it is producing data faster than the downstream operators can consume… back pressure is propagated in the opposite direction.» Si la advertencia está en la fuente, el lento es el destino.
- Métricas que suman ~1000 ms/s: `backPressuredTimeMsPerSecond`, `idleTimeMsPerSecond`, `busyTimeMsPerSecond`. HIGH: más del 50 %. Buscar el primer operador ocupado aguas abajo de los frenados (lectura propia).
- Con contrapresión las barreras viajan lento: se ve en «alignment time and start delay». Opciones: quitar el cuello, reducir datos en vuelo (*buffer debloating*) o no alineados.
- No alineados: las barreras adelantan los buffers y lo adelantado se guarda en el checkpoint; la duración deja de depender del caudal, pero «adds to I/O to the state storage, so you shouldn't use it when the I/O to the state storage is actually the bottleneck». No admite checkpoints concurrentes; los savepoints son siempre alineados. Se acerca más a Chandy-Lamport (doc de conceptos).

### Savepoints y TTL
- «savepoints are different from checkpoints in a way that's analogous to how backups are different from recovery logs»: checkpoint lo crea y borra Flink para fallos; savepoint es del usuario, para actualizar o reescalar.
- El estado se mapea por **id de operador**; sin `uid()` explícito los ids dependen de la estructura del programa y un cambio de código impide restaurar o asocia mal. `--allowNonRestoredState` descarta estado sin destino.
- Sin TTL el estado por clave crece sin fin. TTL: «cleaned up on a best effort basis»; «Only TTLs in reference to processing time are currently supported»; no forma parte del snapshot. Consecuencia (lectura propia): reprocesar rápido la historia no vence el estado como en vivo, y un TTL corto rompe deduplicaciones y uniones en silencio.

### «Exactamente una vez»: alcance preciso
Cuatro niveles distintos (la separación es lectura propia; cada dato con fuente):
1. **Dentro del motor:** cada registro afecta el **estado** una vez tras recuperar. No significa que se procese una sola vez: se reproducen («replaying the records from the point of the checkpoint»). El modo `AT_LEAST_ONCE` existe para latencias muy bajas.
2. **Productor → log:** idempotente por id de productor y secuencia (`enable.idempotence` por defecto true; exige `acks=all`). No cubre que la aplicación mande dos veces (lectura propia).
3. **Kafka → Kafka:** transacciones que escriben salida y offsets atómicamente; el consumidor necesita `isolation.level=read_committed` (**defecto `read_uncommitted`**), que además no pasa del *last stable offset*: una transacción colgada frena lectores.
4. **Hacia afuera:** «Exactly-once delivery for other destination systems generally requires cooperation with such systems» (Design). Flink: el sistema externo debe poder confirmar o abortar coordinado con el checkpoint (two-phase commit: pre-commit al checkpoint, commit al completarse) o ser idempotente. Un email o un cobro por API no se deshacen.

Trampas del `EXACTLY_ONCE` de KafkaSink (conector): la salida se ve recién al confirmarse el checkpoint («delays record visibility effectively until a checkpoint is written»); `transactionalIdPrefix` único por aplicación; el timeout de transacción debe superar «maximum checkpoint duration + maximum restart duration or data loss may happen» (defecto del productor `transaction.timeout.ms` 60000). El blog de 2018: «if the commit does not eventually succeed, data loss occurs».

**Cuando el protocolo falló.** Jepsen halló aborted read, escrituras perdidas y transacciones partidas por un defecto del protocolo de transacciones de Kafka: el servidor no sabía qué transacción quería confirmar el cliente y «simply commits (or aborts) whatever transaction happens to be in progress» (KAFKA-17754); lo observó en Kafka con pausas de procesos. KIP-890 sube el epoch del productor en cada transacción; según las notas de actualización, llegó en 4.0, se activa al finalizar la actualización y su protección completa requiere clientes 4.0. KAFKA-17754 figura «Resolved / Fixed» **sin fixVersions**; el informe de Jepsen (anterior) decía «work is ongoing». No encontré un re-test independiente.

**En desarrollo, no prometer:** KIP-939 (participar en 2PC externo) figura «Accepted»; los productores 4.4 ya listan `transaction.two.phase.commit.enable`, pero no verifiqué que la función esté liberada completa.

**Se confunde:** checkpoint de Flink con commit de offsets (con checkpoints, los offsets de Kafka son informativos; lectura propia) y con savepoint.

**Recurso canónico:** Flink, Stateful Stream Processing (barreras y alineación), luego Design de Kafka «Delivery Semantics» + párrafo EXACTLY_ONCE del conector. Para lo teórico, Chandy-Lamport §3.

---

## 7. Ficha: plataformas-de-eventos (volátil; verificado 2026-12-26)

| Pieza | Versión y fecha | Fuente viva | Nota |
|---|---|---|---|
| Apache Kafka | 4.4.0, 2026-10-22; 4.3.2, 2026-10-23 | https://kafka.apache.org/community/downloads/ | 4.4: DLQ en share groups (https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/). 4.3.2 corrige «two potential data loss issues» en tiered storage (KAFKA-20732, KAFKA-20979) |
| Apache Flink | 2.4.0, 2026-12-22 (tiene 4 días; 2.3.1 y 1.20.6 como correctivas) | https://flink.apache.org/downloads/ ; https://flink.apache.org/2026/12/22/apache-flink-2.4.0-release-announcement/ | |
| Debezium | 3.8.0.Final, 2026-12-17 | https://debezium.io/releases/ | |
| Apache Pulsar | 5.0.2 y 4.2.6, 2026-12-22 | https://pulsar.apache.org/release-notes/ | no estudiado |
| Redpanda | v26.2.2, publicada 2026-08-22 (la marcada «latest» en GitHub) | https://github.com/redpanda-data/redpanda/releases | **no es open source**: BSL 1.1, no permite ofrecerlo como servicio de streaming; pasa a Apache 2.0 a los cuatro años (https://raw.githubusercontent.com/redpanda-data/redpanda/dev/licenses/bsl.md) |
| PostgreSQL | 19 anunciado 2026-11-19 en la portada | https://www.postgresql.org/ | relevante para CDC |
| Confluent | IBM completó la compra el 2026-03-17 | https://newsroom.ibm.com/2026-03-17-ibm-completes-acquisition-of-confluent,-making-real-time-data-the-engine-of-enterprise-ai-and-agents | versión de Confluent Platform no verificada |
| Kinesis Data Streams | servicio | https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html | por shard, hasta «1 MB/sec or 1,000 records/sec» de escritura |

Hitos: share groups productivos en 4.2 (2026-02-17); nuevo protocolo de grupos disponible pero no por defecto en cliente; `group.coordinator.rebalance.protocols` obsoleto y todo activado en 5.0 (upgrade 4.4). KIP-1150 (*diskless topics*, log sobre almacenamiento de objetos) figura «Accepted», no liberado hasta donde verifiqué: https://cwiki.apache.org/confluence/display/KAFKA/KIP-1150%3A+Diskless+Topics . Azure Event Hubs ya está en `Cloud/Mensajeria`.

---

## Discrepancias y avisos para quien escribe

1. Kafka documenta exactly-once entre temas; Jepsen/KAFKA-17754 mostró que el protocolo lo violaba. Estado del arreglo: ver §6.
2. KIP-932 presenta DLQ como futuro; 4.4 ya lo trae.
3. KIP-848 preveía activarlo por defecto «in a future major release»; en 4.4 el cliente sigue en `classic`.
4. «Watermarks alone are insufficient» (2015) frente a su defensa en 2021: matiz, no contradicción.
5. «Fact event» (Confluent) no coincide con «evento = algo que pasó» de `event-driven.md`.
6. Seguridad por defecto engañosa: `acks=all` con ISR=1; BACKWARD no transitivo; `read_uncommitted`; autocommit; `max_slot_wal_keep_size=-1`.

## Huecos

- **Postmortems formales:** no hallé ninguno verificable de slot que llenó el disco (solo relatos personales y la reproducción de Morling), de rotura por esquema ni de tormenta de rebalanceo. Cloudflare es lo más cercano.
- DDIA (Kleppmann), «Streaming Systems» (libro) y «Kafka: The Definitive Guide»: no abiertos; no los cito como leídos.
- Carbone 2015 y 2017: solo abstract/intro. Dataflow: no releí los modos de acumulación ni la sección de diseño. DBLog: no leí su algoritmo de watermarks.
- Sin fuente: cómo dimensionar número de particiones; números de costo o rendimiento comparados; impacto de `REPLICA IDENTITY FULL` en el WAL; alias de Avro para renombrar; comportamiento de reintentos y DLQ en motores de flujo y Kafka Connect.
- CDC en MySQL (binlog) y otras bases: fuera de lo leído.
- Estado desagregado de Flink 2.x (ForSt), backends y tamaño de estado: no investigado.
- Pulsar, NATS, RabbitMQ Streams, Pub/Sub: sin comparación.

## Corrección posterior (2026-12-26)

- DBLog: el algoritmo 1 (la foto por trozos con marcas) se leyó después de escribir este informe, para `captura-de-cambios.md`. Donde arriba dice que no se leyó, quedó superado; el resto del paper sigue en abstract e introducción.

## Correcciones posteriores al informe (2026-12-26)

- `min.insync.replicas` rechaza escrituras solo con `acks=all`, pero con cualquier `acks` los consumidores no ven mensajes nuevos mientras las réplicas al día sean menos que ese mínimo ([diseño de Kafka 4.3](https://kafka.apache.org/43/design/design/)).
- Morling propone como punto de partida alertar por slots con más de 30 minutos de inactividad, más de 10-20 GB retenidos o disco al 60-70 % ([guía](https://www.morling.dev/blog/mastering-postgres-replication-slots/)); los 100 MB son un ejemplo de otro artículo suyo.
