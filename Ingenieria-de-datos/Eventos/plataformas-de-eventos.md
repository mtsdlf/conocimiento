---
resumen: >-
  Ficha de plataformas de eventos: qué log, qué motor de flujo y qué captura de cambios hay, en qué
  versión estaban el 2026-12-26 y qué valores por defecto conviene revisar antes de producción.
estado: vigente
estabilidad: volatil
fuentes:
  - "Apache Kafka, descargas: https://kafka.apache.org/community/downloads/"
  - "Apache Kafka 4.4.0, anuncio (2026-10-22): https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/"
  - "Apache Kafka 4.4, notas de actualización, leídas por fragmentos: https://kafka.apache.org/44/getting-started/upgrade/"
  - "Apache Kafka 4.4, configuración de tópicos, leída por fragmentos: https://kafka.apache.org/44/configuration/topic-configs/"
  - "Apache Kafka 4.4, configuración de consumidores, leída por fragmentos: https://kafka.apache.org/44/configuration/consumer-configs/"
  - "Apache Kafka 4.4, configuración de productores, leída por fragmentos: https://kafka.apache.org/44/configuration/producer-configs/"
  - "KIP-932, Queues for Kafka, leído por fragmentos: https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka"
  - "KIP-1191, Dead-letter queues for share groups, solo resumen: https://cwiki.apache.org/confluence/display/KAFKA/KIP-1191%3A+Dead-letter+queues+for+share+groups"
  - "KIP-1150, Diskless Topics, solo estado: https://cwiki.apache.org/confluence/display/KAFKA/KIP-1150%3A+Diskless+Topics"
  - "Apache Flink, descargas: https://flink.apache.org/downloads/"
  - "Debezium, versiones: https://debezium.io/releases/"
  - "Apache Pulsar, notas de versión: https://pulsar.apache.org/release-notes/"
  - "Redpanda, versiones: https://github.com/redpanda-data/redpanda/releases"
  - "Redpanda, licencia BSL: https://raw.githubusercontent.com/redpanda-data/redpanda/dev/licenses/bsl.md"
  - "IBM, compra de Confluent (2026-03-17): https://newsroom.ibm.com/2026-03-17-ibm-completes-acquisition-of-confluent,-making-real-time-data-the-engine-of-enterprise-ai-and-agents"
  - "Confluent, Schema Evolution and Compatibility, leído por fragmentos; parte interesada: https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html"
  - "PostgreSQL, Logical Decoding Concepts, sincronización de slots: https://www.postgresql.org/docs/current/logicaldecoding-explanation.html"
  - "AWS, Kinesis Data Streams, cuotas y límites: https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html"
  - "PostgreSQL, parámetros de replicación: https://www.postgresql.org/docs/current/runtime-config-replication.html"
  - "Gunnar Morling, Mastering Postgres Replication Slots, leído por fragmentos: https://www.morling.dev/blog/mastering-postgres-replication-slots/"
  - "Debezium, conector PostgreSQL, partes de snapshot y WAL: https://debezium.io/documentation/reference/stable/connectors/postgresql.html"
  - "KAFKA-17754: https://issues.apache.org/jira/browse/KAFKA-17754"
  - "Ingenieria-de-datos/.investigacion/eventos.md (secciones 1 a 7)"
aliases: [Kafka, Apache Kafka, Flink, Apache Flink, Debezium, Pulsar, Redpanda, Kinesis, Confluent, herramientas de streaming]
creado: 2026-12-26
revisado: 2026-12-27
---

# Plataformas de eventos

Ficha de plataformas de eventos: qué log, qué motor de flujo y qué captura de cambios hay, en qué
versión estaban el 2026-12-26 y qué valores por defecto conviene revisar antes de producción.

La fuente viva de cada dato está enlazada. No es una comparación: de Pulsar, Redpanda y Kinesis se
verificó lo que dice la tabla y nada más. Los servicios de mensajes de Azure están en
[mensajería en Azure](../../Cloud/Mensajeria/mensajeria-en-azure.md).

## Versiones al 2026-12-26

| Producto | Qué pieza cubre | Versión y fecha | Para tener en cuenta |
|---|---|---|---|
| [Apache Kafka](https://kafka.apache.org/community/downloads/) | [log](log-de-eventos.md) y [grupos](grupo-de-consumidores.md) | 4.4.0 (2026-10-22) y 4.3.2 (2026-10-23) | 4.3.2 corrige «two potential data loss issues» en el almacenamiento por niveles (KAFKA-20732 y KAFKA-20979) |
| [Apache Flink](https://flink.apache.org/downloads/) | [tiempo](tiempo-de-evento.md) y [estado](estado-y-checkpoints.md) | 2.4.0 (2026-12-22); correctivas 2.3.1 y 1.20.6 | 2.4.0 tenía cuatro días al verificar |
| [Debezium](https://debezium.io/releases/) | [captura de cambios](captura-de-cambios.md) | 3.8.0.Final (2026-12-17) | |
| [Apache Pulsar](https://pulsar.apache.org/release-notes/) | log y colas | 5.0.2 y 4.2.6 (2026-12-22) | no estudiado |
| [Redpanda](https://github.com/redpanda-data/redpanda/releases) | log compatible con Kafka | v26.2.2 (2026-08-22) | licencia BSL 1.1, que no es de código abierto: no permite ofrecerlo como servicio de flujo, y pasa a Apache 2.0 a los cuatro años |
| [Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/service-sizes-and-limits.html) | log administrado | servicio | escritura por shard (su partición): hasta «1 MB/sec or 1,000 records/sec» |
| Confluent | plataforma comercial sobre Kafka y registro de [esquemas](esquema-de-eventos.md) | no verificada | su [registro](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) usa por defecto `BACKWARD`, que compara solo con la versión anterior; para releer todo, `BACKWARD_TRANSITIVE`. IBM completó la compra el 2026-03-17 |

## Valores por defecto de Kafka que conviene revisar

Son de la documentación 4.4, salvo indicación. La última columna es lectura de la base.

| Parámetro | Por defecto | Qué puede pasar |
|---|---|---|
| `retention.ms` | 604800000 (7 días) | un consumidor parado más de una semana pierde datos |
| `retention.bytes` | -1 (sin límite); se aplica **por partición** | si se fija, el tamaño máximo del tópico es ese valor por la cantidad de particiones |
| `delete.retention.ms` | 24 horas | un lector más atrasado puede no ver borrados |
| `unclean.leader.election.enable` | `false` | dejarlo así: en `true` se aceptan pérdidas |
| `enable.idempotence` | `true`, exige `acks=all` | bajar `acks` apaga la idempotencia; si `enable.idempotence=true` se fijó a mano, la configuración falla |
| `transaction.timeout.ms` (productor) | 60000 | corto para checkpoints largos: ver [estado y checkpoints](estado-y-checkpoints.md) |
| `isolation.level` | `read_uncommitted` | el lector ve transacciones abortadas |
| `enable.auto.commit` | `true`, cada 5000 ms | puede confirmar lo que otros hilos no terminaron |
| `group.protocol` | `classic` | el rebalanceo nuevo hay que pedirlo con `consumer` |
| `session.timeout.ms` | 45 segundos | lo que tarda en notarse un proceso muerto |
| `max.poll.records` | 500 | un lote lento puede superar `max.poll.interval.ms` |

`min.insync.replicas` rechaza escrituras solo con `acks=all`. Además, con cualquier `acks`, los
consumidores no ven los mensajes nuevos mientras las réplicas al día sean menos que ese mínimo.
Fijalo a mano: con tres réplicas, dos.

## Lectura compartida en Kafka (share groups)

- Lista para producción desde la 4.2 (2026-02-17); en 4.1 era vista previa.
- El bloqueo de cada registro dura 30 segundos por defecto (`share.record.lock.duration.ms`).
- El límite de entregas es 5 por defecto, entre 2 y 10 (KIP-932).
- La cola de mensajes muertos propia llegó en la 4.4 (KIP-1191). Requiere `share.version=2` y, en el
  grupo, `errors.deadletterqueue.topic.name`, con el prefijo `dlq.` por defecto. La creación
  automática del tópico viene apagada: hay que crearlo y ponerle
  `errors.deadletterqueue.group.enable=true`. Por defecto copia solo metadatos; el contenido hay que
  pedirlo con `errors.deadletterqueue.copy.record.enable=true`. El texto de KIP-932 que la presenta
  como extensión futura quedó viejo.

## Transacciones de Kafka

La protección de KIP-890 llegó en la 4.0. Se activa al finalizar la actualización del cluster, y
completa requiere clientes 4.0. El defecto que la motivó y lo que falta probar están en
[estado y checkpoints](estado-y-checkpoints.md).

## PostgreSQL como origen de cambios

| Parámetro o función | Por defecto | Desde |
|---|---|---|
| `max_slot_wal_keep_size` | -1: un slot puede retener registro sin límite | |
| `idle_replication_slot_timeout` | 0: no invalida slots inactivos | 18, según Morling |
| Slots sincronizados a la réplica de respaldo | hay que pedirlo: `failover=true` al crear el slot y `sync_replication_slots` en la réplica, con un slot físico entre las dos y `hot_standby_feedback` encendido | 17 |

En Debezium, el latido se configura con `heartbeat.interval.ms` y `heartbeat.action.query`, y el modo
de foto, con `snapshot.mode` (por defecto `initial`).

## Anunciado y todavía no confirmado

- **Tópicos sin disco local** (KIP-1150), con el log sobre
  [almacenamiento de objetos](../Tablas-abiertas/almacenamiento-de-objetos.md): figura aceptado, no
  liberado hasta donde se verificó.
- **Transacciones que participan de una confirmación en dos fases externa** (KIP-939): figura
  aceptado. Los productores 4.4 ya listan `transaction.two.phase.commit.enable`, pero no se verificó
  que la función esté completa.

## Cómo volver a verificar esta ficha

1. Abrí las páginas de descargas de la primera tabla y actualizá versión y fecha.
2. Buscá en las notas de actualización de Kafka los cambios de valores por defecto, en especial
   `group.protocol`.
3. Revisá si KAFKA-17754 indica versión de arreglo y si Jepsen publicó un análisis posterior.

> [!NOTE]
> Sin fuente todavía: costo y rendimiento comparados entre plataformas, y RabbitMQ Streams, NATS y
> Pub/Sub, que no se investigaron.
