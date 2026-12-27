---
resumen: >-
  Eventos es la parte de una plataforma de datos que trabaja con datos que no terminan: los guarda en
  un log a medida que ocurren, los reparte entre lectores independientes y calcula sobre ellos sin
  esperar a tener el conjunto completo.
estado: vigente
estabilidad: estable
fuentes:
  - "Jay Kreps, The Log (2013), leído por fragmentos: https://www.linkedin.com/blog/engineering/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying"
  - "Akidau y otros, The Dataflow Model (PVLDB 8(12), 2015), introducción y disparadores: https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf"
  - "Apache Kafka 4.3, Design, secciones de semántica de entrega, compactación y replicación: https://kafka.apache.org/43/design/design/"
  - "Apache Flink, Stateful Stream Processing, parte de barreras: https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/stateful-stream-processing/"
  - "Ingenieria-de-datos/.investigacion/eventos.md"
aliases: [streaming, procesamiento de flujos, stream processing, event streaming, datos en flujo]
creado: 2026-12-26
revisado: 2026-12-27
---

# Eventos

Eventos es la parte de una plataforma de datos que trabaja con datos que no terminan: los guarda en
un log a medida que ocurren, los reparte entre lectores independientes y calcula sobre ellos sin
esperar a tener el conjunto completo.

Un **evento** es un registro de algo que pasó o de cómo quedó algo: se creó un pedido, cambió una
fila, un sensor midió 21 grados. Un **flujo** es una secuencia de eventos sin final conocido. Un
**lote**, en cambio, tiene principio y fin, y se puede esperar a que esté completo antes de
calcular. Con un flujo esa espera no es posible. El trabajo que fundó el modelo actual lo dice así:
«we will never know if or when we have seen all of our data» (Akidau y otros, 2015).

Esta vertical explica los mecanismos. Si un caso los justifica se decide antes, en
[lote o flujo](../Procesamiento/lote-o-flujo.md). Cómo se comunican los servicios de una aplicación
por medio de eventos es un estilo de arquitectura, [event-driven](../../Arquitectura/Estilos/event-driven.md).

## El recorrido de un pedido desde la base hasta un total

Un comercio quiere el total vendido cada cinco minutos, y las ventas viven en la base de la
aplicación. Para un tablero alcanzaría un [lote frecuente](../Procesamiento/lote-o-flujo.md); el
ejemplo, de esta base, sirve para ver las seis piezas:

```mermaid
flowchart LR
  B[(Base de la aplicación)] -->|su registro de escrituras se lee con| C[Captura de cambios]
  C -->|publica eventos en| L[Log de eventos]
  E[Esquema] -->|valida los cambios de forma en| L
  L -->|reparte particiones entre| G[Grupo de consumidores]
  G -->|alimenta| V[Ventanas por tiempo de evento]
  V -->|guarda sus sumas en| S[Estado y checkpoints]
  S -->|entrega totales a| D[(Destino)]
```

1. La captura de cambios convierte cada venta confirmada en un evento, sin tocar la aplicación.
2. El log guarda el evento en orden, en varias máquinas, y lo conserva aunque ya se haya leído.
3. El esquema asegura que quien lee entienda eventos escritos por versiones distintas del productor.
4. Un grupo de procesos se reparte la lectura. Cada uno anota hasta dónde llegó.
5. La venta se suma a los cinco minutos en que ocurrió, no a los minutos en que llegó.
6. Las sumas parciales se guardan cada tanto, para seguir desde ahí después de una caída.

## Las seis piezas

- [Log de eventos](log-de-eventos.md) — el archivo al que solo se agrega: particiones, orden, durabilidad, retención y compactación.
- [Grupo de consumidores](grupo-de-consumidores.md) — cómo se reparten la lectura varios procesos, cuándo confirmar, qué dice el atraso y qué hacer con un mensaje que siempre falla.
- [Esquema de eventos](esquema-de-eventos.md) — cómo cambia la forma de un evento mientras conviven versiones, y en qué orden se actualiza cada lado.
- [Captura de cambios](captura-de-cambios.md) — de una base al log: la foto inicial, el lector que retiene disco y los borrados.
- [Tiempo de evento](tiempo-de-evento.md) — agrupar por cuándo ocurrió, decidir cuándo cerrar y qué hacer con los tardíos.
- [Estado y checkpoints](estado-y-checkpoints.md) — lo que el cálculo recuerda, cómo se recupera y hasta dónde vale «exactamente una vez».

Las versiones, los valores por defecto y el estado de cada producto están en la ficha de
[plataformas de eventos](plataformas-de-eventos.md).

## Tres ideas que se repiten en las seis notas

**Releer es la forma de recuperarse.** El log no borra lo leído. Un consumidor que se cayó vuelve a
su última posición, y un cálculo con estado restaura su copia y relee desde ahí. Por eso la
retención del log es también el plazo que hay para arreglar una falla (lectura de la base).

**Releer produce repeticiones.** Entre procesar un evento y anotar que se procesó siempre queda un
hueco. Kafka, un log de código abierto, por defecto «guarantees at-least-once delivery»: ningún
evento se pierde en esa falla, pero alguno puede llegar dos veces. El destino tiene que tolerarlo.
Hasta dónde se puede prometer que cada evento cuente una sola vez está en
[estado y checkpoints](estado-y-checkpoints.md).

**El orden se compra por clave.** Un log repartido en particiones ordena cada partición y no el
conjunto. Quien necesita los eventos de un pedido en orden los manda todos a la misma partición. Por
qué la hora de cada máquina no reemplaza ese orden se explica en
[orden y relojes](../../Arquitectura/Sistemas-distribuidos/orden-y-relojes.md).

## Por dónde mirar cuando el resultado está mal

El síntoma suele aparecer lejos de la causa (la tabla es lectura de la base):

| Síntoma | Primera sospecha | Nota |
|---|---|---|
| El dato llega cada vez más tarde | el consumidor no alcanza el ritmo de escritura, o una partición está trabada | [grupo de consumidores](grupo-de-consumidores.md) |
| No sale ningún resultado y no hay errores | una partición sin datos frena el avance del tiempo | [tiempo de evento](tiempo-de-evento.md) |
| Faltan eventos en el total | tardíos descartados, o la retención borró antes de que se leyera | [tiempo de evento](tiempo-de-evento.md) y [log de eventos](log-de-eventos.md) |
| Hay filas o avisos duplicados | se releyó después de una falla y el destino no es idempotente | [estado y checkpoints](estado-y-checkpoints.md) |
| El disco de la base de origen crece | un lector de cambios quedó abandonado | [captura de cambios](captura-de-cambios.md) |
| Un consumidor falla tras un despliegue ajeno | cambió la forma del evento | [esquema de eventos](esquema-de-eventos.md) |
| Quedan filas que en el origen ya se borraron | se perdieron las marcas de borrado | [log de eventos](log-de-eventos.md) |

## Un orden para estudiarla

Conviene empezar por el log, porque las otras cinco notas lo suponen. Después, el grupo de
consumidores y el esquema alcanzan para mover eventos entre sistemas. La captura de cambios se
apoya en el [registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md)
de una base. Tiempo de evento y estado hacen falta recién cuando se calcula sobre el flujo.

Para leer en la fuente, primero Kreps, «The Log», parte uno; después las dos primeras secciones de
Akidau y otros (2015), fijándose en las cuatro preguntas con que parten el problema.
