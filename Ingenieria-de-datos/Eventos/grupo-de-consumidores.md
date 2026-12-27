---
resumen: >-
  Un grupo de consumidores es un conjunto de procesos que se reparten las particiones de un tópico
  para leerlo en paralelo, y que anotan hasta qué posición llegaron para que otro pueda seguir si uno
  se cae.
estado: vigente
estabilidad: semi
fuentes:
  - "Apache Kafka 4.3, Design, secciones de posición del consumidor, semántica de entrega y share groups: https://kafka.apache.org/43/design/design/"
  - "KIP-848, The Next Generation of the Consumer Rebalance Protocol, leído por fragmentos: https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol"
  - "KIP-932, Queues for Kafka, leído por fragmentos: https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka"
  - "Apache Kafka 4.4, Consumer configs, leído por fragmentos: https://kafka.apache.org/44/configuration/consumer-configs/"
  - "Uber, Building Reliable Reprocessing and Dead Letter Queues (2018), leído por fragmentos en copia de archivo: https://web.archive.org/web/20250114092008/https://www.uber.com/blog/reliable-reprocessing/"
  - "Cloudflare, Intelligent, automatic restarts for unhealthy Kafka consumers, leído por fragmentos: https://blog.cloudflare.com/intelligent-automatic-restarts-for-unhealthy-kafka-consumers/"
  - "Ingenieria-de-datos/.investigacion/eventos.md (sección 2)"
aliases: [consumer group, atraso, lag, consumer lag, rebalanceo, rebalance, commit de offsets, DLQ, dead letter queue, cola de mensajes muertos, share group, poison pill]
creado: 2026-12-26
revisado: 2026-12-27
---

# Grupo de consumidores

Un grupo de consumidores es un conjunto de procesos que se reparten las particiones de un tópico
para leerlo en paralelo, y que anotan hasta qué posición llegaron para que otro pueda seguir si uno
se cae.

Resuelve dos problemas del lado que lee un [log de eventos](log-de-eventos.md): un solo proceso no
alcanza, y cualquiera de ellos puede morir. Dos grupos distintos no se estorban. Facturación y
analítica leen el mismo tópico completo, cada uno con sus posiciones.

## Una partición, un lector

Dentro de un grupo, cada partición la lee un solo miembro, que así conserva su orden. Con 12
particiones y 4 procesos, cada uno lleva 3. Con 12 procesos, una cada uno. El proceso 13 queda
ocioso: las particiones son el techo del paralelismo.

Cuando un miembro entra, sale o deja de responder, un coordinador reparte de nuevo. Eso es un
**rebalanceo**. En la forma más vieja, todos frenan mientras se decide. El protocolo nuevo de Kafka
se propuso evitarlo: «a consumer should not be impacted at all by a rebalance if its assignment is
not changed» (KIP-848).

Un miembro se da por muerto de dos maneras: deja de mandar latidos, o tarda demasiado en pedir el
lote siguiente. La segunda sorprende, porque el proceso está vivo. Si procesar un lote tarda más que
el tope, el grupo lo expulsa, otro toma sus particiones y repite el trabajo, y puede pasarle lo
mismo. Se sale con lotes más chicos o con un tope mayor (lectura de la base).

## Confirmar después de procesar

**Confirmar** es guardar el offset hasta donde se llegó. El momento decide qué pasa si el proceso
muere en el medio. Un consumidor leyó los eventos 100 a 109 y cae al procesar el 105:

| Cuándo confirma | Posición guardada | Al reiniciar |
|---|---|---|
| Antes de procesar | 110 | sigue en 110; se pierden los eventos 105 a 109 (**como mucho una vez**) |
| Después de procesar | 100 | vuelve a 100; repite 100 a 104 (**al menos una vez**) |

Lo habitual es confirmar después y hacer que repetir no moleste. Hay dos formas:

- **Escritura idempotente**: guardar por clave, de modo que escribir dos veces deje lo mismo. Para
  efectos que no son una escritura por clave se usa una
  [clave de idempotencia](../../Arquitectura/Sistemas-distribuidos/clave-de-idempotencia.md).
- **Offset junto al resultado**: si el destino es una base, el dato y la posición van en la misma
  transacción. O quedan los dos, o ninguno. El diseño de Kafka lo recomienda: «letting the consumer
  store its offset in the same place as its output».

Hasta dónde llega una promesa más fuerte se explica en [estado y checkpoints](estado-y-checkpoints.md).

La confirmación automática cada cierto tiempo es cómoda, pero supone que el lote se terminó antes de
pedir el siguiente. Si el consumidor pasa el trabajo a otros hilos, puede confirmar lo que todavía no
se procesó, y una caída lo pierde (lectura de la base). En ese caso conviene confirmar a mano.

## El atraso, medido en eventos y en tiempo

El **atraso** (*lag*) es la distancia entre el final del log y la posición confirmada. Un consumidor
estuvo parado una hora mientras entraban 1.000 eventos por segundo: acumuló 3.600.000. Si procesa
1.500 por segundo, solo 500 descuentan atraso, porque los otros 1.000 son los que siguen entrando.
Tarda 7.200 segundos, dos horas, en ponerse al día. Con capacidad para 1.050 tardaría veinte horas.
El margen sobre el ritmo normal decide cuánto dura la recuperación (cuentas propias).

La forma del atraso orienta el diagnóstico (lectura de la base):

- **Crece en todas las particiones**: falta capacidad, o el destino está lento.
- **Crece en una sola**: hay una clave con demasiados eventos, o un mensaje que siempre falla.
- **El offset no se mueve y hay eventos nuevos**: el consumidor está trabado, aunque el proceso viva.

Alertá en tiempo además de en cantidad: la edad del próximo evento por leer. Si se acerca a la
retención del tópico, el log va a borrar eventos sin leer. Qué pasa después depende de la
configuración, y una de las opciones salta a lo último sin error.

Cloudflare contó un caso de consumidor trabado. Su sonda de vida solo probaba la conexión con el
broker (el servidor del log) y daba verde. La cambiaron para exigir que el offset confirmado avance
cuando hay mensajes. La primera versión causó fallas en cascada, porque cada proceso recordaba
offsets de particiones que un rebalanceo ya le había dado a otro. Para quien opera Kubernetes, es la
diferencia entre comprobar que un puerto responde y comprobar que el trabajo avanza.

## El mensaje que siempre falla

Un evento mal formado traba su partición: no se confirma, se vuelve a leer y falla otra vez. En
palabras de Uber, los lotes «would be blocked, as they are re-consumed again and again».

Su salida son tópicos de reintento con demora creciente y, al final, una **cola de mensajes muertos**
(*dead letter queue*, DLQ). El consumidor publica ahí el evento que falló, confirma y sigue. Hacen
falta herramientas para listar, purgar y volver a inyectar lo que cayó, y una alerta sobre su tamaño.

El precio es el orden: «it must be acceptable for an application to handle events outside of the
exact order in which they occur». Si el evento 1 de un pedido espera en reintento y el 2 pasa, se
aplicaron al revés. Cuando el orden por clave importa, como en la
[captura de cambios](captura-de-cambios.md), quedan dos caminos (lectura de la base): frenar la
partición y avisar, o desviar también todo lo que siga de esa clave.

Antes de desviar, distinguí la causa. Si el destino está caído, van a fallar todos, y mandarlos a la
cola de mensajes muertos vacía el tópico en el lugar equivocado. Ahí corresponde esperar.

## Repartir mensajes en lugar de particiones

Hay una segunda forma de lectura sobre el mismo log, los *share groups* de Kafka. Varios consumidores
leen una partición a la vez y confirman registro por registro. Cada registro se toma con un bloqueo
que vence, y hay un límite de entregas. Es el comportamiento de una cola.

Se paga con orden: «There are no guarantees about the ordering of offsets between different batches»
(KIP-932).

| Si el trabajo… | Conviene |
|---|---|
| necesita orden por clave o guarda estado local | grupo clásico |
| son tareas independientes, de duración muy distinta | lectura compartida |
| necesita más procesos que particiones | lectura compartida |

La tabla es lectura de la base. Versiones y valores por defecto están en la ficha de
[plataformas de eventos](plataformas-de-eventos.md).

## Dos confirmaciones que comparten nombre

El *ack* del productor dice que el evento quedó guardado en las réplicas, y es parte de la
durabilidad del log. La confirmación del consumidor dice que alguien ya lo procesó. Un sistema puede
tener bien la primera y perder datos por la segunda.

Para leer en la fuente: en el diseño de Kafka, «Message Delivery Semantics», fijándose en el orden
entre procesar y guardar la posición; y el texto de Uber, fijándose en qué sacrifica.
