---
resumen: >-
  Lote o flujo son dos decisiones en una: si cada corrida calcula todo o solo lo nuevo, y con cuánta
  demora llega el resultado; un proceso continuo se justifica cuando alguien o algo actúa sobre el
  dato en segundos.
estado: vigente
estabilidad: semi
fuentes:
  - "Akidau y otros, The Dataflow Model (PVLDB 8(12), 2015), secciones 1 y 2.3, pasajes; autores de Google: https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf"
  - "Tyler Akidau, Streaming 101 (2015), definiciones y sección sobre Lambda: https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/"
  - "Jay Kreps, Questioning the Lambda Architecture (2014): https://www.oreilly.com/radar/questioning-the-lambda-architecture/"
  - "Nathan Marz, How to beat the CAP theorem (2011), pasajes: https://nathanmarz.com/blog/how-to-beat-the-cap-theorem.html"
  - "Google, SRE Book, cap. 25 Data Processing Pipelines, pasajes: https://sre.google/sre-book/data-processing-pipelines/"
  - "Databricks, Batch vs. streaming, tabla y recomendaciones; parte interesada: https://docs.databricks.com/aws/en/data-engineering/batch-vs-streaming"
  - "Palantir Foundry, Streaming vs batch, pasajes; parte interesada: https://www.palantir.com/docs/foundry/building-pipelines/stream-vs-batch"
  - "Snowflake, Dynamic table target lag, pasajes; parte interesada: https://docs.snowflake.com/en/user-guide/dynamic-tables/target-lag"
  - "Apache Flink, Monitoring Back Pressure: https://nightlies.apache.org/flink/flink-docs-stable/docs/ops/monitoring/back_pressure/"
  - "Ingenieria-de-datos/.investigacion/procesamiento.md (sección 4)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.3)"
aliases: [batch o streaming, batch vs streaming, tiempo real, real time, streaming, microlote, micro-batch, arquitectura Lambda, arquitectura Kappa, procesamiento incremental]
creado: 2026-12-26
revisado: 2026-12-27
---

# Lote o flujo

Lote o flujo son dos decisiones en una: si cada corrida calcula todo o solo lo nuevo, y con cuánta
demora llega el resultado; un proceso continuo se justifica cuando alguien o algo actúa sobre el
dato en segundos.

Un **lote** (*batch*) es un conjunto de datos con principio y fin, que se procesa y termina. Un **flujo** no
termina: siempre puede llegar otro evento. Akidau (2015) recomienda reservar *streaming* para el motor y
llamar a los datos acotados o no acotados, porque «repeated runs of batch engines have been used to process
unbounded data since batch systems were first conceived». Acá *lote* y *flujo* nombran, por brevedad, datos
acotados y no acotados. Una tarea nocturna ya procesa un flujo, cortado en días.

## Dos preguntas que se suelen mezclar

**¿Cada corrida calcula todo o solo lo nuevo?** Es una pregunta de eficiencia. **¿Cuánto puede tardar en
verse un dato?** Es una pregunta de latencia. Se contestan por separado:

| | Se ve en horas | Se ve en minutos | Se ve en segundos |
|---|---|---|---|
| **Recalcula todo** | lote completo nocturno | solo si la tabla es chica | casi nunca es viable |
| **Calcula solo lo nuevo** | lote incremental diario | lote incremental frecuente o microlotes | proceso continuo |

La tabla es lectura de la base. Muchas veces «necesitamos flujo» quiere decir «el lote recalcula tres años
cada noche y ya no entra». Eso se resuelve calculando solo lo nuevo, con una [carga
incremental](../Pipelines/carga-incremental.md), y el resultado puede seguir llegando una vez por noche. Hay
motores de flujo que se pueden disparar una vez por día: procesan lo pendiente, guardan hasta dónde llegaron y
se apagan.

## Qué cambia al calcular solo lo nuevo

El ahorro es directo. Con 10 GB de ventas por día y un año de historia, recalcular lee 3.650 GB cada
noche; el incremental lee 10 GB. A cambio, hay que guardar algo entre corridas, el **estado**, y
combinarlo bien.

Ejemplo: el ticket promedio de un día. A las 10 había dos ventas, de 100 y 300, con promedio 200. A las
11 llega una de 500. Promediar 200 con 500 da 350, que está mal. El valor correcto es
(100 + 300 + 500) / 3 = 300, y para llegar a él sin releer todo hay que haber guardado la suma (400) y
la cantidad (2).

El segundo costo son los **tardíos**, datos que llegan después de que su período se calculó. Si el
miércoles llega una venta del lunes, el lote completo la incluye solo. El incremental la pierde o la suma
al día equivocado, salvo que se haya previsto. El mecanismo se explica en [tiempo de
evento](../Eventos/tiempo-de-evento.md).

El modelo Dataflow parte de ahí: «we will never know if or when we have seen all of our data». Propone
elegir, para cada caso, entre corrección, latencia y costo.

## Qué cambia al bajar la demora

Entre el lote nocturno y el proceso continuo, cada paso suma obligaciones:

1. **Lote programado.** Arranca, termina y libera las máquinas. Si falla, se corrige y se vuelve a correr.
2. **Lote frecuente, cada pocos minutos.** Es el mismo código con un intervalo menor. El límite es lo que tarda la corrida.
3. **Microlotes.** Un proceso que no se apaga junta lo que llegó y lo procesa en tandas de segundos o menos.
4. **Evento por evento.** Las tareas quedan siempre corriendo, con recursos reservados.

Desde el tercer paso hay un servicio encendido. Se despliega sin perder el [estado y los
checkpoints](../Eventos/estado-y-checkpoints.md), se vigila su [atraso](../Eventos/grupo-de-consumidores.md) y
alguien atiende si se frena de madrugada. Es la diferencia entre operar un `CronJob` y un servicio con guardia
(lectura de la base).

El lote frecuente tiene su propio piso. Si una corrida tarda 8 minutos y se programa cada 5, sin correr
dos a la vez, en una hora tocan 12 corridas y terminan 7. El libro de SRE de Google avisa que bajar
el intervalo más allá de ese límite «simply results in undesirable behavior», como corridas que se apilan.

## Preguntas que contestan «me piden tiempo real»

1. **¿Quién actúa con el dato, y cada cuánto?** Una persona que mira un tablero a la mañana no usa los segundos. Un sistema que bloquea un pago, sí.
2. **¿Qué se pierde si llega 15 minutos tarde? ¿Y una hora?** Pedí un ejemplo con plata, riesgo o clientes. Si nadie lo tiene, empezá por el lote.
3. **¿La fuente se actualiza a ese ritmo?** Un archivo diario no mejora con un proceso continuo.
4. **¿El resultado necesita cerrar un período?** Una liquidación diaria espera el fin del día igual.
5. **¿Quién lo atiende de noche?** Sin guardia, la latencia prometida dura hasta la primera falla.

Con las respuestas, la demora tolerable orienta la elección (lectura de la base):

| Demora tolerable | Punto de partida |
|---|---|
| un día | lote nocturno; incremental si el completo ya no entra |
| una hora | lote incremental programado |
| minutos | lote incremental frecuente, microlotes o una tabla con frescura declarada |
| segundos, y decide una máquina | proceso continuo |

La guía de Palantir Foundry, que vende una plataforma de datos, pone el corte cerca de ahí: para los casos que toleran «more than ten minutes» de
latencia también pueden servir lotes comunes o incrementales. El pedido se escribe como un
[objetivo de frescura](../Pipelines/confiabilidad-de-datos.md) medible: «el 99 % de las ventas se ve en
menos de 15 minutos» se puede diseñar y vigilar; «tiempo real», no.

> [!NOTE]
> Sin fuente todavía: cifras independientes que comparen el costo de operar lo mismo por lotes y en
> flujo, y un estudio que mida cuántos casos necesitan tiempo real. Los porcentajes que circulan no traen
> un origen verificable. El costo se estima con una prueba sobre la carga propia.

## Donde los que operan no se ponen de acuerdo

> [!IMPORTANT]
> **Cuál de los dos es más simple.** Una posición: el lote es simple y el flujo, complejo.
> La documentación de Databricks, parte interesada, dice que en el lote «processing logic is simple» y
> avisa que en flujo los resultados no siempre pueden ser exactos, por los datos tardíos y
> desordenados. Recomienda lotes con refresco incremental para las capas de transformación y agregación.
>
> El libro de SRE de Google sostiene lo contrario desde la operación: «the collective SRE experience has
> been that the periodic pipeline model is fragile», con plazos excedidos, recursos agotados y picos de
> carga. Habla de la escala de Google, y el capítulo presenta un sistema propio.
>
> **Dónde coinciden más de lo que parece.** La misma guía de Databricks prefiere el flujo para la capa de
> ingreso, donde solo se agregan filas nuevas y no hace falta estado. Es un argumento a favor de lo
> incremental; no exige segundos (lectura de la base).

## Lote y flujo a la vez, o uno solo que reprocesa

La **arquitectura Lambda** (Marz, 2011) usa los dos: un lote recalcula toda la historia y una capa rápida
cubre las últimas horas. Su mejor argumento es corregir errores humanos: se arregla el código y se
recalcula desde los datos originales. El costo es escribir dos veces la misma lógica. Kreps (2014) lo
objetó: mantener código que dé el mismo resultado en dos sistemas distribuidos «is exactly as painful as
it seems like it would be».

Su alternativa, conocida como **Kappa**, usa un solo código. Los eventos quedan retenidos en el
[log](../Eventos/log-de-eventos.md). Ante un cambio, una segunda copia del proceso lee desde el principio y
escribe en una tabla nueva; cuando alcanza a la primera, los lectores pasan a ella. Necesita el doble de
espacio mientras dura. Solo se puede rehacer lo que el log retuvo. Cómo se hace sin duplicar está en
[reproceso de datos](../Pipelines/reproceso-de-datos.md).

## Cómo se nota que la elección quedó mal

- **Un lote que se quedó corto**: las corridas se superponen, el margen antes del horario de entrega se achica cada mes o los usuarios piden refrescos manuales.
- **Un flujo de más**: el proceso corre todo el día y la tabla se consulta una vez a la mañana. Se ve comparando la frecuencia de escritura con la de lectura.
- **Un flujo que no da abasto**: el atraso crece sin bajar. La [contrapresión](../Eventos/estado-y-checkpoints.md) (*back pressure*) indica que una tarea produce más rápido de lo que consume la siguiente. A veces la causa es una clave pesada, es decir, [sesgo de datos](sesgo-de-datos.md).

## Flujo no es baja latencia, captura de cambios ni log

- **Baja latencia.** Un proceso de flujo puede correr una vez por día.
- **[Captura de cambios](../Eventos/captura-de-cambios.md).** Dice cómo llega el dato; los cambios se pueden aplicar en un lote por hora. Las formas de traerlo están en [ingesta](../../Datos/Ingesta-y-transformacion/ingesta.md).
- **Log de eventos.** El log guarda y reparte; alguien tiene que procesar.

La primera parte de *Streaming 101* fija el vocabulario; el artículo de Kreps discute la arquitectura.
