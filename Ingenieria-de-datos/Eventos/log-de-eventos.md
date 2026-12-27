---
resumen: >-
  Un log de eventos es una secuencia de registros a la que solo se agrega al final, repartida en
  particiones y copiada en varias máquinas; leerla no borra nada, así que varios lectores la
  recorren a su ritmo y pueden volver atrás.
estado: vigente
estabilidad: estable
fuentes:
  - "Jay Kreps, The Log (2013), leído por fragmentos: https://www.linkedin.com/blog/engineering/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying"
  - "Kreps, Narkhede y Rao, Kafka: a Distributed Messaging System for Log Processing (NetDB 2011), leído por fragmentos en copia: https://notes.stephenholiday.com/Kafka.pdf"
  - "Apache Kafka 4.3, Design, secciones de posición del consumidor, compactación y replicación: https://kafka.apache.org/43/design/design/"
  - "Apache Kafka 4.3, Basic operations, Modifying topics: https://kafka.apache.org/43/operations/basic-kafka-operations/"
  - "Apache Kafka 4.4, Topic configs, leído por fragmentos: https://kafka.apache.org/44/configuration/topic-configs/"
  - "Ingenieria-de-datos/.investigacion/eventos.md (secciones 1 y 2)"
aliases: [event log, commit log, log particionado, tópico, topic, partición, offset, acks, réplicas sincronizadas, ISR, compactación de log, log compaction, tombstone]
creado: 2026-12-26
revisado: 2026-12-27
---

# Log de eventos

Un log de eventos es una secuencia de registros a la que solo se agrega al final, repartida en
particiones y copiada en varias máquinas; leerla no borra nada, así que varios lectores la
recorren a su ritmo y pueden volver atrás.

No es el log de texto que escribe una aplicación. Se parece más al
[registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md) de una
base: una lista ordenada de cambios desde la que se reconstruye un estado. Kreps lo define como «an
append-only, totally-ordered sequence of records ordered by time», y da la razón para usarlo: dos
procesos deterministas que arrancan iguales y reciben las mismas entradas en el mismo orden «will
produce the same output and end in the same state». Es la idea con que etcd, la base donde
Kubernetes guarda su estado, mantiene iguales sus copias (lectura de la base).

## Tópico, partición y offset

Un **tópico** es un log con nombre, por ejemplo `pedidos`. Se divide en **particiones**, y cada
partición es un log aparte que puede vivir en otra máquina. El **offset** es la posición de un
registro dentro de su partición: 0, 1, 2 y así.

El productor suele elegir la partición con una clave: `hash(clave) % cantidad de particiones`. Todos
los eventos de `pedido-77` caen en la misma, y quedan en orden entre sí. Entre dos particiones no hay
orden. Es el [particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md) por hash de
cualquier sistema repartido, con el mismo riesgo: una clave que concentra eventos recalienta una
partición, como en el [sesgo de datos](../Procesamiento/sesgo-de-datos.md).

## Qué cambia frente a una cola

En una cola clásica, el broker (el servidor que guarda los mensajes) lleva el estado de cada uno y
borra lo consumido. En el log, cada lector guarda un solo número por partición, su offset. De ahí
salen tres efectos: sumar un lector no afecta a los demás, volver atrás es cambiar ese número, y el
borrado depende de una política y no de la lectura.

Se elige por el uso (lectura de la base). La cola sirve cuando cada trabajo lo hace uno solo,
importa confirmar o reintentar por mensaje y nadie va a releer. El log sirve cuando hay varios
lectores, relectura u orden por clave. La división ya no separa productos: un mismo log puede
ofrecer las dos lecturas, como cuenta [grupo de consumidores](grupo-de-consumidores.md).

## Cuándo una escritura está a salvo

Cada partición tiene una réplica líder, que recibe las escrituras, y otras que la copian, como en la
[replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md) de una base. Las que están al
día forman el conjunto de **réplicas sincronizadas** (*in-sync replicas*, ISR). En Kafka, una
[plataforma de eventos](plataformas-de-eventos.md) de código abierto, un mensaje está confirmado
cuando todas las de ese conjunto lo aplicaron a su log. La garantía viene de las copias: el diseño
de Kafka dice que no quiere exigir un fsync (forzar la bajada a disco) por escritura para
sostenerla.

El productor elige cuánto espera, con `acks`: nada, solo al líder o a todas. «Todas» tiene una
trampa que la documentación aclara: «does not guarantee that the full set of assigned replicas have
received the message». Cuentan solo las sincronizadas en ese momento. Si dos de tres se atrasaron,
`acks=all` se cumple con una sola copia, y perder esa máquina pierde el dato.

Por eso se fija un mínimo, `min.insync.replicas`. Con tres réplicas, un mínimo de dos y `acks=all`:

| Réplicas al día | Qué pasa con la escritura |
|---|---|
| 3 | se acepta con tres copias |
| 2 | se acepta con dos |
| 1 | se rechaza, y el productor recibe un error |

Se cede disponibilidad a cambio de durabilidad: con dos caídas, el tópico deja de aceptar escrituras
en lugar de arriesgarlas. También hay que impedir que una réplica atrasada pase a líder
(`unclean.leader.election.enable=false`). Este «ack» es del productor; la confirmación de lectura
del consumidor es otra cosa.

## Cuánto se conserva: por tiempo o por clave

Hay dos políticas, que se pueden combinar.

**Retención**: se descarta lo que supera una edad o un tamaño. La documentación de Kafka la llama un
«SLA on how soon consumers must read their data». Se borra de a archivos enteros (segmentos), así
que un registro puede vivir más que el plazo configurado. Si hay una obligación de borrar datos
personales en fecha, el plazo del tópico no alcanza como prueba (lectura de la base); qué hacer en cada copia
está en [retención y borrado](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/retencion-y-borrado.md).

**Compactación**: se conserva al menos el último valor de cada clave. Sirve cuando el tópico
representa el estado actual de algo. Un registro con clave y valor nulo, el **tombstone**, marca que
la clave se borró:

| Offset | Clave | Valor | Después de compactar |
|---|---|---|---|
| 0 | A | creado | |
| 1 | B | creado | |
| 2 | A | pagado | |
| 3 | C | creado | queda |
| 4 | B | nulo | queda por un plazo y después se limpia |
| 5 | A | enviado | queda |

Los offsets no se renumeran ni el orden cambia: quedan 3, 4 y 5. Lo más reciente sigue sin compactar,
y un lector al día ve también los valores intermedios. Por eso la compactación no es deduplicación.

El plazo del tombstone importa. Kafka avisa que «it is possible for a consumer to miss delete
markers if it lags by more than delete.retention.ms». Ese consumidor nunca se entera de que B se
borró y conserva una fila fantasma. Se arregla reconstruyendo el destino desde cero.

## Sumar particiones rompe el orden de las claves

La cantidad de particiones entra en la cuenta del hash, así que cambiarla muda claves de lugar. Con
CRC32 como hash de ejemplo, `pedido-77` cae en la partición 4 de 12 y en la 16 de 24. Al duplicar,
4.939 de 10.000 claves de prueba cambiaron de partición (cálculo propio, con un hash que no es el
del productor de Kafka).

Lo viejo no se muda: Kafka «will not attempt to automatically redistribute existing data». Queda
«creado» en la partición 4 y «cancelado» en la 16. Si el lector de la 4 viene atrasado, se procesa
primero la cancelación. Además, un consumidor configurado para empezar por lo último puede perderse
lo que entre en una partición nueva antes de descubrirla.

Hay dos salidas (lectura de la base): crear el tópico con particiones de sobra, o crear otro,
terminar de leer el viejo y recién ahí cambiar. Si un cálculo guarda estado por clave, también hay
que repartir ese estado.

> [!NOTE]
> Sin fuente todavía: un criterio publicado y medido para elegir la cantidad inicial de particiones.

## Qué revisar cuando faltan datos en el log

1. ¿El productor recibió la confirmación? Con `acks` en cero o en uno, una caída del líder pierde
   eventos sin aviso útil.
2. ¿Cuántas réplicas estaban al día? Alertá cuando una partición baja del total asignado, antes de
   llegar al mínimo.
3. ¿El lector se atrasó más que la retención? Compará la edad de lo último leído con el plazo del
   tópico, como en [grupo de consumidores](grupo-de-consumidores.md).
4. ¿El tópico está compactado? Entonces los valores intermedios se borran por diseño.

Los pasos son lectura de la base. Los valores por defecto están en la ficha de
[plataformas de eventos](plataformas-de-eventos.md), y varios favorecen la disponibilidad.

Para leer en la fuente: Kreps, «The Log», parte uno, por el principio de las máquinas de estado; y
en el diseño de Kafka, «Log Compaction», fijándose en la lista de garantías.
