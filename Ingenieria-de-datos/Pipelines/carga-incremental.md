---
resumen: >-
  Una carga incremental trae del origen solo lo que cambió desde la corrida anterior, guiada por una
  marca de avance; es más barata que copiar todo, y sin cuidados pierde filas confirmadas tarde,
  datos tardíos y borrados.
estado: vigente
estabilidad: estable
fuentes:
  - "Celonis, The problem with delta loads from transactional systems (proveedor): https://careers.celonis.com/blog/engineering-problem-with-delta-loads"
  - "Oskar Dudycz, How Postgres sequences issues can impact your messaging guarantees (2022): https://event-driven.io/en/ordering_in_postgres_outbox/"
  - "Confluent, JDBC Source Connector, modos incrementales: https://docs.confluent.io/kafka-connectors/jdbc/current/source-connector/overview.html"
  - "PostgreSQL, Date/Time Functions, sección Current Date/Time: https://www.postgresql.org/docs/current/functions-datetime.html"
  - "PostgreSQL, MERGE: https://www.postgresql.org/docs/current/sql-merge.html"
  - "Airbyte, Incremental Sync - Append: https://docs.airbyte.com/platform/using-airbyte/core-concepts/sync-modes/incremental-append"
  - "dbt, Incremental models in depth, sección Long-term considerations: https://docs.getdbt.com/best-practices/materializations/4-incremental-models"
  - "Andreakis y Papapanagiotou, DBLog (Netflix, 2020), introducción y algoritmo: https://arxiv.org/pdf/2010.12597"
  - "Debezium, Features: https://debezium.io/documentation/reference/stable/features.html"
  - "Kimball Group, Late Arriving Facts: https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/late-arriving-fact/"
  - "Ingenieria-de-datos/.investigacion/pipelines.md (sección 1)"
aliases: [incremental load, delta load, carga delta, extracción incremental, high watermark, cursor, marca de avance]
creado: 2026-12-26
revisado: 2026-12-27
---

# Carga incremental

Una carga incremental trae del origen solo lo que cambió desde la corrida anterior, guiada por una
marca de avance; es más barata que copiar todo, y sin cuidados pierde filas confirmadas tarde,
datos tardíos y borrados.

Una tabla de 200 millones de pedidos en la que cambian 50 mil por día se puede copiar entera cada
noche, pero casi todo lo leído ya estaba. La carga incremental lee solo lo que cambió. A cambio, el destino
depende de todas las corridas anteriores: una fila que se escapa una noche no vuelve sola. Con la copia
completa, el error de hoy se corrige mañana.

## La marca de avance guarda hasta dónde se leyó

El mecanismo más común usa una columna que crece, como `updated_at` o un número autoincremental:

1. La corrida lee la marca guardada, por ejemplo `10:00:10`.
2. Pide al origen las filas con `updated_at >= '10:00:10'`.
3. Las escribe en el destino.
4. Guarda como marca nueva el máximo que recibió.

El orden de los pasos 3 y 4 importa. Si se guarda la marca antes de escribir y el proceso se cae, esas
filas se pierden. Si se escribe primero, se releen, y el destino tiene que tolerar repetidos.

La comparación con `>=` también relee la última fila, y es a propósito. Dos filas pueden compartir la misma
hora y una puede llegar después de la lectura. La documentación del conector JDBC de Confluent advierte que,
con la hora sola, «this mode can't guarantee that all updated data will be delivered», y recomienda combinarla
con una columna única y creciente. La marca pasa a ser el par (hora, id).

Todo depende de que el origen actualice esa columna. Una corrección hecha a mano que no toca
`updated_at` es invisible.

## La fila que se confirma tarde no vuelve nunca

La hora se asigna cuando la transacción escribe, pero la fila se ve cuando la transacción se confirma.
En PostgreSQL, `CURRENT_TIMESTAMP` devuelve «the start time of the current transaction». Una transacción
larga deja filas con hora vieja que aparecen de golpe:

| Fila | `updated_at` | Se confirma |
|---|---|---|
| 1 | 10:00:00 | 10:00:40 |
| 2 | 10:00:10 | 10:00:10 |
| 3 | 10:00:35 | 10:00:36 |

La corrida de 10:00:30 ve solo la fila 2 y guarda la marca `10:00:10`. La de 10:01:00 pide desde
`10:00:10` y trae la 2 y la 3. La fila 1 ya es visible, pero su hora quedó debajo de la marca. Ninguna
corrida posterior la pide.

Celonis, un proveedor de software, lo reprodujo: un lote en una sola transacción y una inserción suelta
que se confirma antes hicieron que «the rows with ID 2 to 721 will not be extracted». Aclara que pasa
también con los números autoincrementales, porque el número se reparte antes de confirmar.

El problema no es exclusivo de PostgreSQL: Celonis lo reprodujo sobre Oracle y HANA. En cambio, la
semántica de la hora y el límite por snapshot (el tercer remedio de la lista que sigue) se investigaron
solo en PostgreSQL; cómo se resuelve en MySQL o SQL Server no se investigó.

Hay cuatro remedios, del más barato al más fuerte:

- **Solape.** Se relee desde un rato antes de la marca. Con 60 segundos de solape, la corrida de 10:01:00
  trae las tres filas. Garantiza que no se pierdan las transacciones más cortas que el solape; para las
  más largas no garantiza nada.
- **Espera.** Se lee solo hasta «hace 60 segundos». En el ejemplo también llegan las tres, cada una un
  poco después. El supuesto es el mismo.
- **Límite por snapshot.** Se le pregunta a la base cuál es la transacción abierta más vieja y se lee
  solo lo anterior. En PostgreSQL se guarda el identificador de transacción en la fila y se avanza por
  el par (transacción, posición). Dudycz muestra que filtrar por la posición sola todavía pierde
  mensajes. Una transacción larga frena la lectura, pero no le hace perder nada.
- **Leer el registro de la base.** La [captura de cambios](../Eventos/captura-de-cambios.md) toma los
  cambios del log y no necesita una columna de fecha.

El ejemplo se simuló en SQLite con corridas cada 30 segundos: sin remedio, el destino quedó con las
filas 2 y 3; con solape o con espera de 60 segundos, con las tres.

## El dato tardío y la deriva

Un dato es *tardío* cuando ocurrió en un período que ya se procesó: el celular de un repartidor sube el
martes las entregas del sábado. Si la transformación recalcula solo el último día, el sábado queda
incompleto. La salida habitual es una ventana que rehace los últimos días en cada corrida.

La ventana reduce el problema y no lo elimina. La documentación de dbt, una herramienta de transformación
en SQL, dice: «If we have a lookback window of 3 days, and a record comes in 4 days late from the loader,
we're still going to miss it». La diferencia que se acumula se llama *deriva*. Una ventana más larga
cuesta más por corrida y deriva más despacio. Para volver a cero, dbt propone una recarga completa semanal
o mensual si el tamaño lo permite.

Cómo se estima hasta dónde llegaron los datos cuando no terminan se explica en [tiempo de
evento](../Eventos/tiempo-de-evento.md), con los watermarks. La marca de avance recibe a veces el nombre
de *high watermark*, pero no estima nada: solo recuerda lo leído.

## Lo que se borró en el origen queda vivo en el destino

La consulta por marca devuelve filas que existen. Una fila borrada no aparece y el destino la conserva
para siempre. Hay tres formas de enterarse:

- **Borrado lógico.** El origen marca `borrado_en` en lugar de eliminar, y eso cuenta como un cambio.
- **Comparar claves.** Cada tanto se traen todas las claves del origen y se marca en el destino lo que ya
  no está. Solo es válido con la lista completa: con una lista parcial se borra de más.
- **Captura de cambios.** El log registra el borrado.

## Aplicar los cambios una sola fila por clave

Las filas traídas se *fusionan* con el destino por su clave: si existe se actualiza, si no se inserta (`MERGE`
en SQL). Antes hay que dejar una sola fila por clave, la más nueva. PostgreSQL pide que la unión «produces at
most one candidate change row for each target row», y si hay dos, falla. Una clave con nulos tampoco sirve:
según dbt, puede generar duplicados. Por qué esto tolera repeticiones, y cuándo conviene reemplazar un período
en lugar de fusionar, está en [reproceso de datos](reproceso-de-datos.md).

## Cuándo volver a cargar todo

Ninguna fuente leída da un umbral, pero sí motivos para recargar:

- cambió la lógica o se agregó una columna, porque las filas viejas no se completan solas;
- la deriva medida pasó lo tolerable;
- se perdió el log o se restauró el origen desde un respaldo.

Recargar no obliga a frenar. DBLog, de Netflix, lee la tabla por trozos mientras sigue el log y descarta
de cada trozo las claves que cambiaron mientras lo leía.

## Cómo encontrar lo que falta

1. Elegí un período cerrado, por ejemplo el mes pasado.
2. Compará por día la cantidad de filas y la suma de un importe entre origen y destino.
3. Si la diferencia crece con la antigüedad del destino, buscá deriva por tardíos.
4. Si sobran claves en el destino, son borrados que no llegaron.
5. Si faltan filas juntas a la hora de un lote grande, buscá una transacción larga.

Los pasos son lectura de la base.

## Qué modo elegir

Empezá por la copia completa mientras entre en el tiempo disponible: no tiene marca, ni deriva, ni
borrados perdidos. Pasá a la marca con solape cuando la copia tarde demasiado, el origen tenga una
columna de cambio confiable y puedas conciliar. Usá captura de cambios si importan los borrados o cada
estado intermedio: la marca ve el último valor, no los tres cambios del día. Es lectura de la base.

Un dato tardío no es lo mismo que el *late arriving fact* de Kimball, un hecho que llega cuando la
dimensión vigente ya no es la que le corresponde. En ese caso la fila llegó, y el problema es con qué
versión del cliente se une.
