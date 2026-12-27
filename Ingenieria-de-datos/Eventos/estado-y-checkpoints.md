---
resumen: >-
  El estado es lo que un cálculo sobre un flujo recuerda entre un evento y el siguiente; un
  checkpoint guarda una copia coherente de ese estado junto con la posición de lectura, para volver
  a ese punto después de una falla.
estado: vigente
estabilidad: semi
fuentes:
  - "Chandy y Lamport, Distributed Snapshots (1985), regla de los marcadores: https://lamport.azurewebsites.net/pubs/chandy.pdf"
  - "Carbone y otros, Lightweight Asynchronous Snapshots for Distributed Dataflows (2015), abstract e introducción: https://arxiv.org/pdf/1506.08603"
  - "Apache Flink, Stateful Stream Processing, leído por fragmentos: https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/"
  - "Apache Flink, Checkpointing under backpressure: https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpointing_under_backpressure/"
  - "Apache Flink, Checkpoints vs. Savepoints, leído por fragmentos: https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/state/checkpoints_vs_savepoints/"
  - "Apache Flink, Working with State, parte de vencimiento: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/fault-tolerance/state/"
  - "Apache Flink, conector de Kafka, garantía de entrega: https://nightlies.apache.org/flink/flink-docs-stable/docs/connectors/datastream/kafka/"
  - "Apache Kafka 4.3, Design, Message Delivery Semantics: https://kafka.apache.org/43/design/design/"
  - "Tyler Treat, You Cannot Have Exactly-Once Delivery (2015), pasajes: https://bravenewgeek.com/you-cannot-have-exactly-once-delivery/"
  - "Kyle Kingsbury, Jepsen, Bufstream 0.1.0 (2024-11-12), resumen y secciones 5.4 y 6.3; financiado por Buf: https://jepsen.io/analyses/bufstream-0.1.0"
  - "KAFKA-17754: https://issues.apache.org/jira/browse/KAFKA-17754"
  - "KIP-890, Transactions Server-Side Defense, leído por fragmentos: https://cwiki.apache.org/confluence/display/KAFKA/KIP-890%3A+Transactions+Server-Side+Defense"
  - "Apache Kafka 4.0, anuncio (2025-03-18), línea sobre KIP-890: https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/"
  - "Ingenieria-de-datos/.investigacion/eventos.md (sección 6) y fundamentos-y-posicion-contraria.md (sección 4.5)"
aliases: [exactly-once, exactamente una vez, exactly once semantics, EOS, checkpoint, checkpointing, savepoint, estado de un flujo, stateful processing, contrapresión, backpressure]
creado: 2026-12-26
revisado: 2026-12-27
---

# Estado y checkpoints

El estado es lo que un cálculo sobre un flujo recuerda entre un evento y el siguiente; un
checkpoint guarda una copia coherente de ese estado junto con la posición de lectura, para volver
a ese punto después de una falla.

Filtrar eventos no necesita memoria. Sumar por hora, unir dos flujos o descartar repetidos, sí: hay
que guardar parciales por clave. Si la máquina muere, esa memoria se va con ella. Releer todo el
[log](log-de-eventos.md) desde el principio puede llevar días, así que se guarda una copia cada tanto.

## Copiar sin parar el cálculo

El cálculo está repartido en varias tareas, y todas las copias tienen que corresponder al mismo punto
del flujo. Si una guarda su estado con el evento 1.000 incluido y otra sin él, al restaurar ese evento
se pierde o se cuenta doble.

Chandy y Lamport resolvieron en 1985 cómo tomar una foto coherente sin frenar el sistema: un
marcador viaja por los canales y separa lo anterior de lo posterior. Flink, un motor de flujo,
aplica una variante con **barreras**:

1. Un coordinador hace que cada fuente anote su posición y emita la barrera número *n*.
2. La barrera avanza junto con los eventos y no se adelanta a ellos.
3. Una tarea con varias entradas espera la barrera *n* de todas. Eso se llama alinear.
4. La tarea guarda su estado en un almacenamiento durable y deja pasar la barrera.
5. Cuando todas terminaron, el checkpoint *n* está completo.

Para recuperarse, se restaura el estado del último checkpoint completo y se relee desde las posiciones
anotadas. La fuente tiene que poder releerse: un log sirve, un socket no.

## Qué se repite al volver atrás

Un programa cuenta eventos, hace un checkpoint cada 1.000 y manda un aviso por cada evento. Se cae
después del 1.300, vuelve al 1.000, relee 300 y termina en 2.000. La simulación propia dio:

| | Sin falla | Con falla en 1.300 |
|---|---|---|
| Cuenta final | 2.000 | 2.000 |
| Avisos enviados | 2.000 | 2.300 |

El estado quedó bien porque también volvió atrás. Los avisos ya habían salido y no pueden volver.

## «Exactamente una vez», de punta a punta

La frase nombra dos cosas. Sobre la **entrega**, Treat sostiene que «you cannot have exactly-once
message delivery» en un sistema distribuido: quien no recibe respuesta no sabe si repetir. Sobre el
**efecto**, sí se puede lograr que el resultado sea el de haber procesado cada evento una vez, aunque
se haya procesado dos. Los sistemas que la prometen hablan del efecto, dentro de un borde. Hay cuatro
bordes (la división es lectura de la base):

| Tramo | Qué lo garantiza | Dónde deja de valer |
|---|---|---|
| Dentro del motor | el checkpoint: estado y posición vuelven juntos | en cualquier efecto fuera del estado |
| Del productor al log | un número de secuencia por productor descarta reintentos | si la aplicación manda dos veces el mismo hecho |
| De un [tópico](log-de-eventos.md) (un log con nombre) a otro | una transacción escribe juntas la salida y los offsets, las posiciones de lectura | si el lector no pide ver solo lo confirmado |
| Hacia otro sistema | el destino coopera | si el efecto no se puede deshacer ni repetir |

La documentación de Kafka marca el último borde: «Exactly-once delivery for other destination systems
generally requires cooperation with such systems». Esa cooperación toma dos formas:

- **Destino idempotente**: escribir por clave, de modo que repetir deje lo mismo. Es lo más simple.
- **Confirmación en dos fases**: el destino recibe los datos sin mostrarlos y los confirma cuando se
  completa el checkpoint. La salida se ve recién entonces, así que un checkpoint por minuto suma hasta
  un minuto de demora.

Un correo o un cobro por API no entran en la segunda. Para ellos queda la
[clave de idempotencia](../../Arquitectura/Sistemas-distribuidos/clave-de-idempotencia.md), si el otro
lado la acepta.

La garantía completa vale lo que su tramo más débil. Preguntá por los tres puntos: ¿la fuente se puede
releer?, ¿el estado vuelve junto con la posición?, ¿el destino tolera la repetición?

Dos configuraciones la anulan en silencio. En Kafka, un lector ve por defecto también lo no
confirmado. Y si la transacción vence antes de que el trabajo se recupere, la documentación de Flink
avisa que «data loss may happen»: ese plazo tiene que superar la duración máxima del checkpoint más la
del reinicio.

> [!IMPORTANT]
> **El protocolo que la sostiene también falló.** En noviembre de 2024, Jepsen halló en el protocolo
> de transacciones de Kafka «write loss, aborted read, and torn transactions», y lo llamó
> «fundamentally broken». Un pedido de confirmar podía aplicarse a otra transacción del mismo
> productor. Jepsen reprodujo en Kafka lecturas de datos abortados y transacciones partidas. El
> análisis lo pagó Buf, que vende un sistema compatible y también resultó afectado.
>
> Kafka numera cada productor con una **época**, y el log rechaza la que quedó vieja, como un
> [número de fencing](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md). Kafka
> 4.0 (marzo de 2025) anunció completa la segunda fase de KIP-890, que sube la época en cada
> transacción si la actualización está finalizada y los productores son 4.0 o posteriores. El
> anuncio dice que «reduces the chances of "zombie transactions"»: por lo que describe KIP-890, son
> las que un mensaje atrasado deja abiertas o mezcla con la siguiente. El defecto KAFKA-17754 figura
> resuelto, sin indicar en qué versión. **No se halló una prueba independiente posterior al
> arreglo**, así que no hay evidencia acá para afirmar que está roto hoy ni que quedó bien. Si un
> duplicado cuesta plata, conviene un destino idempotente además de la transacción (lectura de la
> base).

## Cuando el checkpoint no termina

La **contrapresión** aparece cuando un paso produce más rápido de lo que el siguiente consume: los
buffers se llenan y el freno se propaga hacia la fuente. Las barreras viajan en la misma fila que los
datos, así que también se demoran. Los checkpoints tardan más, vencen, y una falla obliga a releer
desde un punto cada vez más viejo.

Para encontrar la causa, mirá qué pasos marca el motor como frenados y recorré el trabajo desde la
fuente. El cuello es el primer paso ocupado después de los frenados (lectura de la base). Si lo
único frenado es la fuente, el cuello es el paso que la sigue. Las opciones, en este orden:

1. Quitar el cuello: más paralelismo, un destino más rápido o corregir una
   [clave sesgada](../Procesamiento/sesgo-de-datos.md).
2. Reducir los datos en vuelo, para que la barrera tenga menos fila adelante.
3. Usar checkpoints no alineados: la barrera se adelanta a los buffers y estos se guardan con la
   copia. Escriben más, así que empeoran las cosas si el límite es el almacenamiento.

## Estado que crece y código que cambia

Sin vencimiento, el estado por clave crece para siempre: un registro por cada usuario que pasó alguna
vez. Un plazo de vida (TTL) lo limita, con una trampa. En Flink corre en tiempo de procesamiento y no
en [tiempo de evento](tiempo-de-evento.md). Al reprocesar un mes en una hora, casi nada vence, y el
resultado puede diferir del que salió en vivo. Un plazo corto rompe en silencio la deduplicación:
el repetido que llega después del plazo pasa como nuevo (lectura de la base).

Para cambiar el programa se usa un **savepoint**, una copia que pide y conserva una persona. La
documentación de Flink lo compara con un backup, y al checkpoint, con un registro de recuperación. Al
restaurar, cada parte del estado se busca por el identificador de su operador. Si no se fijó uno a
mano, un cambio de código puede impedirlo. Conviene ponerlos desde la primera versión y ensayar la
restauración antes de necesitarla.

## Cada cuánto hacer un checkpoint

Más seguido significa releer menos y ver antes la salida transaccional, a cambio de más escritura. Se
parte del tiempo de recuperación aceptable (lectura de la base): con un checkpoint cada 10 minutos y
capacidad para leer al triple del ritmo normal, ponerse al día tras la peor falla lleva unos 5
minutos, más el reinicio. Son 10 minutos de atraso que se descuentan a dos por minuto. Si el estado es
chico y el destino es idempotente, un intervalo de minutos suele alcanzar.

El checkpoint de una base de datos es otra cosa: baja páginas de memoria a disco para acortar su
[recuperación](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md). Comparte la idea de
no releer todo. Tampoco equivale a confirmar un offset en un
[grupo de consumidores](grupo-de-consumidores.md), que guarda la posición sin el estado.

Para leer en la fuente: «Stateful Stream Processing» de Flink, fijándose en barreras y alineación;
después «Message Delivery Semantics» de Kafka, fijándose en a qué destinos se limita la promesa.
