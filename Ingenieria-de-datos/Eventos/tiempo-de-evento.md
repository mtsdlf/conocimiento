---
resumen: >-
  El tiempo de evento es el momento en que algo ocurrió, distinto del momento en que se procesa;
  calcular con él obliga a decidir cuándo dar por completo un período y qué hacer con lo que llega
  después.
estado: vigente
estabilidad: estable
fuentes:
  - "Akidau y otros, The Dataflow Model (PVLDB 8(12), 2015), introducción y disparadores: https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf"
  - "Akidau, Begoli y otros, Watermarks in Stream Processing Systems (PVLDB 14(12), 2021), leído por fragmentos: https://www.vldb.org/pvldb/vol14/p3135-begoli.pdf"
  - "Tyler Akidau, Streaming 101, leído por fragmentos: https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/"
  - "Apache Flink, Timely Stream Processing, partes de watermarks y tardíos: https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/"
  - "Apache Flink, Generating Watermarks, partes de fuentes inactivas y alineación: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/event-time/generating_watermarks/"
  - "Apache Flink, Windows, leído por fragmentos: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/"
  - "Ingenieria-de-datos/.investigacion/eventos.md (sección 5)"
aliases: [event time, processing time, tiempo de procesamiento, watermark, watermarks, marca de agua, ventana, windowing, tardíos, late data, allowed lateness]
creado: 2026-12-26
revisado: 2026-12-27
---

# Tiempo de evento

El tiempo de evento es el momento en que algo ocurrió, distinto del momento en que se procesa;
calcular con él obliga a decidir cuándo dar por completo un período y qué hacer con lo que llega
después.

Un teléfono sin señal registra una compra a las 12:04 y la manda a las 12:20. ¿En qué total entra? Si
se agrupa por la hora de llegada (**tiempo de procesamiento**), en el de las 12:20. Y si mañana se
reprocesa el día completo, el resultado cambia, porque todo llega junto. Si se agrupa por la hora en
que ocurrió, entra en 12:04 siempre. A cambio, alguien tiene que decidir cuánto esperar.

El desfase entre las dos horas no se puede restar como una constante: según Akidau, «is not only
non-zero, but often a highly variable function».

## Cuatro decisiones separadas

El modelo Dataflow (Akidau y otros, 2015) parte el problema en cuatro preguntas:

1. **Qué** se calcula: una suma, un conteo.
2. **Dónde** en el tiempo de evento: en qué ventana cae cada dato.
3. **Cuándo** se emite, en tiempo de procesamiento: al cerrar, cada minuto, con cada dato.
4. **Cómo** se relaciona un resultado con el anterior: lo reemplaza o se suma.

Una **ventana** es el período sobre el que se agrega. Las hay fijas (cada cinco minutos), deslizantes
(los últimos cinco, recalculados cada uno) y de sesión (mientras no haya una pausa larga). Separar las
preguntas permite, por ejemplo, conservar ventanas de una hora y mostrar un parcial cada minuto.

## El watermark dice hasta dónde se cree estar completo

Un **watermark** es una marca que viaja con los datos y declara: ya no espero eventos anteriores a
esta hora. Cuando pasa el final de una ventana, la ventana se cierra y emite. Lo más común es
calcularlo como la hora de evento más alta vista, menos una tolerancia al desorden (lectura de la
base).

Con ventanas de cinco minutos y 20 segundos de tolerancia, la de 12:00 a 12:05 evoluciona así. El
recorrido se comprobó con un programa propio:

| Llega el evento de | Watermark después | Qué pasa |
|---|---|---|
| 12:01:10 | 12:00:50 | cuenta en la ventana de 12:00 |
| 12:04:40 | 12:04:20 | cuenta |
| 12:05:05 | 12:04:45 | abre la ventana de 12:05; la anterior sigue abierta |
| 12:04:58 | 12:04:45 | llegó desordenado y cuenta igual |
| 12:05:30 | 12:05:10 | el watermark pasa las 12:05: la ventana cierra con 3 eventos |
| 12:04:50 | 12:05:10 | **tardío**: su ventana ya cerró |

El watermark avanza con los datos y no con el reloj de la pared. Por eso reprocesar una semana de
historia puede llevar minutos y conserva las mismas ventanas.

## Por qué el watermark solo no alcanza

Salvo casos especiales, es una estimación. El trabajo de 2015 señala las dos formas de errar: a veces
va demasiado rápido y deja tardíos; a veces va demasiado lento, porque un solo dato atrasado puede
retener a todo el pipeline. Concluye que «watermarks alone are insufficient» y agrega disparadores,
reglas que emiten resultados antes o después del cierre.

> [!IMPORTANT]
> Un trabajo de 2021, con autores en parte comunes, defiende el watermark como la mejor solución
> conocida para razonar sobre la completitud, y admite que uno imperfecto la convierte en «an educated
> guess». La lectura de la base es que no chocan: el primero habla de cuándo emitir y el segundo de
> cómo saber si falta algo.

La decisión de fondo es cuánta demora se acepta a cambio de cuánta completitud. Se resuelve midiendo
(lectura de la base): la diferencia entre la hora de llegada y la del evento, en percentiles, sobre
unos días reales. Si el 99 % llega en menos de 20 segundos y el resto tarda horas, no sirve esperar
horas. Se cierra a los 20 segundos y se corrige después.

## Qué hacer con los tardíos

En Flink, un motor de flujo, «by default, late elements are dropped when the watermark is past the
end of the window». Se descartan sin error. Hay tres formas de no perderlos en silencio:

- **Guardar la ventana un tiempo más**: el tardío reabre el cálculo y sale un resultado corregido. El
  destino tiene que reemplazar el valor anterior, por ejemplo escribiendo por clave de ventana. Se
  paga con más [estado](estado-y-checkpoints.md).
- **Desviarlos a otra salida**: se cuentan, se guardan y alguien decide.
- **Corregir por lote**: un [reproceso](../Pipelines/reproceso-de-datos.md) nocturno rehace el día con
  todo lo que llegó (lectura de la base).

Contá los descartados desde el primer día. Es la única señal de que falta algo (lectura de la base).

## La partición callada que frena a todas

Cuando un paso recibe varias entradas, su watermark es el **mínimo** de todas. Es lo prudente: hasta
que la más atrasada avance, puede faltar algo. El efecto es que una partición sin datos detiene el
resultado completo. En un tópico con 12 particiones, 11 activas y una sin eventos desde anoche, no
cierra ninguna ventana. No hay ningún error a la vista.

La salida es declarar inactiva una entrada tras un rato sin datos, para que no cuente en el mínimo. Si
vuelve con eventos viejos, serán tardíos.

El caso opuesto es una fuente que va muy adelantada. El paso siguiente tiene que guardar lo que trae
hasta que las otras la alcancen, y su estado crece. Se corrige frenando a la rápida.

## Diagnóstico por síntoma

La tabla es lectura de la base:

| Síntoma | Qué mirar | Causa habitual |
|---|---|---|
| No sale nada, sin errores | el watermark de cada paso y de cada partición | una partición callada |
| Salen totales bajos | la cuenta de tardíos descartados | tolerancia corta, o un watermark adelantado |
| De golpe, casi todo es tardío | la hora máxima de evento que se vio | un productor con el reloj en el futuro |
| El estado crece sin parar | la distancia entre las fuentes | una va muy adelantada |

El tercer caso se puede prevenir. Un solo evento fechado mañana adelanta el watermark de su
partición, y lo que siga llegando por ella con hora de hoy queda tarde. Si es la única entrada,
queda tarde todo. Conviene rechazar o desviar eventos con hora futura antes de calcular el
watermark. Por qué los relojes de dos máquinas no coinciden está en
[orden y relojes](../../Arquitectura/Sistemas-distribuidos/orden-y-relojes.md).

## Cuándo alcanza con la hora de llegada

El tiempo de procesamiento es más simple y no espera a nadie. Sirve si la pregunta es sobre el propio
sistema, como cuántos mensajes por segundo entran, o si un error de minutos no cambia ninguna decisión
(lectura de la base). Si el resultado se compara con otro sistema o se va a reprocesar, hace falta el
tiempo de evento. Y si nadie necesita el número antes de mañana, el problema casi desaparece: lo trata
[lote o flujo](../Procesamiento/lote-o-flujo.md).

## Otras marcas de agua que no son esta

Las marcas de la foto por trozos en [captura de cambios](captura-de-cambios.md) delimitan un tramo del
registro de la base. El *high watermark* de un log replicado indica hasta dónde está confirmada una
partición. En una [carga incremental](../Pipelines/carga-incremental.md), la marca es el último valor ya
leído. Ninguna dice hasta qué hora de evento se cree tener todo.

Para leer en la fuente: «Streaming 101» primero, por los gráficos; después las secciones 1 y 2 de
Dataflow, fijándose en las cuatro preguntas.
