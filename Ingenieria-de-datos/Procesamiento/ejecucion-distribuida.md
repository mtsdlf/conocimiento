---
resumen: >-
  La ejecución distribuida parte un cálculo en etapas, y cada etapa en tareas que corren a la vez en
  varias máquinas; entre una etapa y la siguiente, el shuffle mueve las filas para que las de una
  misma clave queden juntas.
estado: vigente
estabilidad: estable
fuentes:
  - "Dean y Ghemawat, MapReduce (OSDI 2004), secciones 3, 3.6, 4 y 5.4-5.5, pasajes: https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf"
  - "Zaharia y otros, Resilient Distributed Datasets (NSDI 2012), secciones 4 y 5, pasajes: https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf"
  - "Apache Spark, RDD Programming Guide, sección Shuffle operations: https://spark.apache.org/docs/latest/rdd-programming-guide.html"
  - "Apache Spark, Cluster Mode Overview: https://spark.apache.org/docs/latest/cluster-overview.html"
  - "Apache Spark, Web UI, pasajes: https://spark.apache.org/docs/latest/web-ui.html"
  - "Apache Spark, Tuning, pasajes: https://spark.apache.org/docs/latest/tuning.html"
  - "Apache Spark, SQL Performance Tuning, secciones de ejecución adaptativa, shuffle y joins: https://spark.apache.org/docs/latest/sql-performance-tuning.html"
  - "Shen, Zhou y Singh, Magnet (PVLDB 13(12), 2020), introducción: https://www.vldb.org/pvldb/vol13/p3382-shen.pdf"
  - "Vuppalapati y otros, Building an Elastic Query Engine on Disaggregated Storage (NSDI 2020), abstract e introducción; con autores de Snowflake: https://www.usenix.org/system/files/nsdi20-paper-vuppalapati.pdf"
  - "Trino, Fault-tolerant execution, hasta Retry policy: https://trino.io/docs/current/admin/fault-tolerant-execution.html"
  - "Trino, Spill to disk: https://trino.io/docs/current/admin/spill.html"
  - "Ingenieria-de-datos/.investigacion/procesamiento.md (sección 1)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.4)"
aliases: [shuffle, etapa, stage, tarea, task, spill, volcado a disco, ejecución especulativa, adaptive query execution, MapReduce]
creado: 2026-12-26
revisado: 2026-12-27
---

# Ejecución distribuida

La ejecución distribuida parte un cálculo en etapas, y cada etapa en tareas que corren a la vez en
varias máquinas; entre una etapa y la siguiente, el shuffle mueve las filas para que las de una
misma clave queden juntas.

Sirve cuando un trabajo no entra en una máquina o tardaría demasiado en ella. Como en un clúster de
contenedores, un coordinador planifica y muchos trabajadores ejecutan (lectura de la base).

## Tareas, particiones y etapas

Los datos se leen en pedazos llamados **particiones**. Una **tarea** procesa una partición en un núcleo. Esa
partición dura lo que dura el cálculo; no es la de una tabla ni la de un tópico. Una **etapa** es un grupo de
tareas que hacen lo mismo sobre particiones distintas y no se necesitan entre sí.

Las etapas se cortan según de cuántas particiones depende cada resultado. El paper de Zaharia y otros
(2012) distingue dos casos:

- **Dependencia angosta**: cada partición de entrada la usa a lo sumo una partición de salida. Pasa al filtrar filas o calcular una columna, y esas operaciones se encadenan en la misma tarea.
- **Dependencia ancha**: varias particiones de salida dependen de una misma partición de entrada. Pasa al agrupar por clave, y obliga a redistribuir.

Cada etapa junta todas las operaciones angostas que puede, y sus fronteras «are the shuffle
operations required for wide dependencies».

## Una suma por país, paso a paso

```sql
SELECT pais, sum(importe) FROM ventas GROUP BY pais;
```

La tabla pesa 1 TB, tiene 10.000 millones de filas de unos 100 bytes y 200 países. El clúster tiene
800 núcleos. Las cuentas son un ejemplo de la base, hechas a mano.

1. **Leer.** En pedazos de 128 MB salen unas 8.000 tareas. Con 800 núcleos corren en 10 tandas.
2. **Resumir antes de mandar.** Cada tarea suma sus filas por país y se queda con 200 filas como máximo. MapReduce, el sistema de Google de 2004, llamó *combiner* a este paso, que vale si la función es conmutativa y asociativa.
3. **Repartir.** Cada tarea calcula el hash del país (un número que es siempre el mismo para el mismo valor) y deja cada fila en la partición de salida que le toca. Es el [particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md) de una base, aplicado a datos temporales.
4. **Traer.** Cada tarea de la segunda etapa pide su partición a las 8.000 tareas de la primera.
5. **Terminar.** Suma los parciales de sus países y escribe.

Por la red viajan como máximo 8.000 × 200 = 1,6 millones de filas, en lugar de 10.000 millones. El
resumen parcial es lo que hace barata esta consulta. Con `count(DISTINCT usuario)` ayuda mucho
menos, porque cada tarea tiene que mandar los usuarios distintos que vio.

## Por qué el shuffle es la parte cara

El shuffle usa todo a la vez: «it involves disk I/O, data serialization, and network I/O», dice la
documentación de Spark, un motor distribuido. Además, cada tarea de destino lee de todas las de origen, así
que las conexiones crecen como un producto. En el ejemplo, con 200 particiones de salida, son 1,6 millones de
bloques diminutos. En los clústeres de LinkedIn el promedio era de «only around 10s of KBs», y juntarlos en el
destino redujo cerca de 30 % el tiempo de sus trabajos (Shen y otros, 2020).

El volumen del shuffle tampoco se deduce del tamaño de las tablas. En un warehouse en la nube, los
datos intermedios tienen «little or no correlation with the amount of persistent data read»
(Vuppalapati y otros, 2020, con datos de 2018).

## Guardar el shuffle compra recuperación

Cuando una máquina se cae, lo que hay que rehacer depende de dónde estaba la salida intermedia.

| | Shuffle guardado en disco | Shuffle transmitido en memoria |
|---|---|---|
| Si falla una tarea | se repite esa tarea | depende del motor: se pierde la consulta entera o se vuelve al último [checkpoint](../Eventos/estado-y-checkpoints.md) |
| Si se pierde un nodo | se rehacen las tareas cuya salida estaba ahí | lo mismo que si falla una tarea |
| Latencia | mayor | menor |
| Conviene para | lotes largos | consultas interactivas |

La oposición entre latencia y tolerancia a fallos es de Shen y otros (2020). Las dos filas de falla son
síntesis de la base sobre MapReduce, Trino (consultas SQL) y Flink (flujos): sin tolerancia a fallos,
Trino pierde la consulta; en flujo, Flink vuelve al checkpoint. La última fila es lectura de la base.
Algunos motores dejan elegir.

Si se cae un nodo con tareas de la primera etapa **ya terminadas**, también se repiten, «because their output
is stored on the local disk(s) of the failed machine» (MapReduce). Con varias dependencias anchas encadenadas,
una sola caída puede obligar a recalcular casi todo; por eso conviene guardar un resultado intermedio en los
trabajos largos.

El reintento de una tarea supone que su salida se puede reemplazar. Si la tarea manda correos o
inserta en una base externa, repetirla repite el efecto. El reintento del trabajo entero
tiene el mismo problema, y se resuelve en [reproceso de datos](../Pipelines/reproceso-de-datos.md).

## Cuando no alcanza la memoria

Ordenar, agrupar y unir necesitan memoria de trabajo. Si no alcanza, el motor escribe parte en disco y sigue:
es el **volcado a disco** (*spill*). El trabajo termina, pero más lento. La documentación de Trino habla de
tiempos mayores «by orders of magnitude» y aclara que activarlo no garantiza que toda consulta grande termine.
Lo considera una función heredada y sugiere el reintento por tarea.

La primera palanca es achicar las particiones. Es lo que recomienda la documentación de Spark cuando una
agregación se queda sin memoria: «increase the level of parallelism». No funciona si el peso es de una sola
clave.

## El plan se corrige en las fronteras

El motor planifica con estimaciones. Al terminar una etapa ya sabe cuántos bytes hay en cada partición, y
puede cambiar lo que falta. A eso se lo llama **ejecución adaptativa**. Con ese dato fusiona particiones
chicas, cambia el tipo de [join](join-distribuido.md) o divide una partición sesgada. En el ejemplo, las
200 particiones de salida reciben unas 8.000 filas cada una en promedio, muy poco para una tarea, y
conviene fusionarlas. La estimación previa la hace el [optimizador de
consultas](../../Bases-de-datos/Interior-del-motor/optimizador-de-consultas.md).

## Leer una etapa lenta

El síntoma se busca en la etapa que más tarda, comparando la mediana de sus tareas con el máximo
(lectura de la base sobre las métricas que publica la interfaz de Spark):

- **El máximo supera por mucho a la mediana en bytes leídos**: es [sesgo de datos](sesgo-de-datos.md).
- **La supera en tiempo pero no en bytes**: una máquina lenta, o filas más caras de procesar.
- **Todas vuelcan a disco**: particiones muy grandes o poca memoria.
- **No avanza nada, ni bytes ni filas ni CPU**: está colgada, como explica la sección siguiente.
- **Mucho tiempo esperando datos**: red o disco saturados del lado que los sirve.
- **Miles de tareas de milisegundos**: demasiadas particiones; la coordinación pesa más que el cálculo.

Para la máquina lenta existe la **ejecución especulativa**: al final de la etapa se lanzan copias de
las tareas rezagadas y gana la que termina primero. Contra el sesgo no sirve, porque la copia procesa los mismos datos.

## Una tarea colgada espera algo de afuera

Una tarea con sesgo o en una máquina lenta sigue avanzando. Si las filas, los bytes y la CPU no se mueven
entre dos mediciones, está esperando: un bloqueo en una base externa o una llamada a un servicio sin tiempo
límite (toda la sección es lectura de la base).

1. Sacá un volcado de hilos (*thread dump*) del proceso que la ejecuta: dice en qué llamada quedó.
2. Si espera a una base, buscá allí qué sesión tiene el [bloqueo](../../Bases-de-datos/Transacciones/concurrencia.md). Si espera a un servicio, mirá si contesta.
3. Liberá la causa y después relanzá la tarea; si no, vuelve a esperar lo mismo. Si ya escribió afuera, el reintento repite el efecto.
4. Poné un tiempo límite a cada llamada externa y al trabajo entero, para que falle y avise.

## Cuántas particiones

Pocas particiones dan tareas grandes que vuelcan a disco; demasiadas dan bloques chicos y sobrecarga de
coordinación. Un punto de partida razonable es dividir los bytes del shuffle por un tamaño objetivo y ajustar
mirando el volcado (lectura de la base). Con 100 GB de shuffle y un objetivo de 128 MB salen unas 800
particiones. Los valores por defecto de cada motor están en [motores de
procesamiento](motores-de-procesamiento.md).

## Dos sentidos de «tarea» y de «etapa»

En un [orquestador](../../Datos/Ingesta-y-transformacion/orquestacion.md), una tarea es un paso del pipeline,
como «cargar ventas». Ese paso puede lanzar miles de tareas de las de acá. Un reintento del motor es invisible
para el orquestador; uno del orquestador vuelve a lanzar el trabajo entero.

Las secciones 4 y 5 de Zaharia y otros (2012) explican por qué una dependencia ancha encarece la falla;
las 3 y 3.6 de MapReduce, el origen del esquema.
