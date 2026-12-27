---
resumen: >-
  El mantenimiento de tablas es el trabajo periódico que mantiene barata y rápida una tabla abierta:
  ordenar y compactar sus archivos, vencer versiones viejas y borrar restos, sin tocar lo que un lector
  o un escritor todavía necesita.
estado: vigente
estabilidad: semi
fuentes:
  - "Apache Iceberg, Maintenance: https://iceberg.apache.org/docs/latest/maintenance/"
  - "Apache Iceberg, Spark Procedures, pasajes: https://iceberg.apache.org/docs/latest/spark-procedures/"
  - "Delta Lake, Table utility commands, VACUUM: https://docs.delta.io/delta-utility/"
  - "Delta Lake, Concurrency control: https://docs.delta.io/concurrency-control/"
  - "AWS Glue, borrado de archivos huérfanos: https://docs.aws.amazon.com/glue/latest/dg/orphan-file-deletion.html"
  - "Zeng y otros, An Empirical Evaluation of Columnar Storage Formats (PVLDB 17(2)), secciones 3.4 y 6: https://www.vldb.org/pvldb/vol17/p148-zeng.pdf"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 7)"
aliases: [compactación, compaction, small files, archivos chicos, vacuum, expirar snapshots, archivos huérfanos, orphan files, clustering, z-order, diseño físico, particionado de tablas]
creado: 2026-12-26
revisado: 2026-12-27
---

# Mantenimiento de tablas

El mantenimiento de tablas es el trabajo periódico que mantiene barata y rápida una tabla abierta:
ordenar y compactar sus archivos, vencer versiones viejas y borrar restos, sin tocar lo que un lector
o un escritor todavía necesita.

Una base de datos hace casi todo esto sola. En una tabla de archivos alguien tiene que programarlo, salvo
que un servicio administrado lo incluya (lectura de la base).

## De dónde salen los archivos chicos

Una carga que confirma cada minuto y toca 20 particiones escribe al menos 20 archivos por vez. Son 28.800
por día. Si cada uno pesa 2 MB, el día entero suma 56 GB, que en archivos de 512 MB entran en unos 113
(cuenta propia).

La consulta de ese día abre 28.800 archivos en lugar de 113, y en cada uno paga la espera del
[almacenamiento de objetos](almacenamiento-de-objetos.md) y la lectura del pie, el índice que cada archivo
columnar lleva al final. Además hay 1.440 versiones nuevas por día en los metadatos.

Escribir menos seguido baja el problema en el origen. Es lo primero que hay que preguntar: si nadie mira
el dato cada minuto, no hace falta confirmarlo cada minuto. Esa discusión está en
[lote o flujo](../Procesamiento/lote-o-flujo.md).

## Primero el diseño físico: partición, orden y agrupamiento

Compactar sin orden deja archivos grandes que igual hay que leer enteros. El diseño físico decide qué
filas viven juntas, y de eso depende que el motor pueda saltear archivos. Zeng y otros lo dicen de las
estadísticas de mínimo y máximo: sirven solo si los valores están agrupados, como muestra el ejemplo de
[formato columnar](formato-columnar.md).

| Técnica | Qué hace | Cuándo conviene | Cómo se arruina |
|---|---|---|---|
| **Partición** | separa las filas en grupos de archivos por un valor, como el día | casi toda consulta filtra por eso, y se borra o rehace por ese grupo | una columna con muchos valores distintos, como el cliente: miles de grupos con archivos diminutos |
| **Orden** | ordena las filas dentro de los archivos por una o más columnas | hay un filtro dominante dentro de la partición | solo ayuda a la primera columna, y a las siguientes cada vez menos |
| **Agrupamiento por varias columnas** (*clustering*, *z-order*) | acerca filas parecidas en varias columnas a la vez | se filtra por una o por otra, sin una dominante | rinde menos que ordenar por la columna justa y cuesta reescribir |

La tabla es síntesis de la base. La partición de una tabla no es la de un
[log de eventos](../Eventos/log-de-eventos.md), que reparte mensajes para leerlos en paralelo.

Tres reglas para empezar (lectura de la base):

1. Particioná por la fecha del dato, al nivel que deje cada partición con archivos de tamaño completo. Si
   un día pesa 200 MB, partir por hora solo hace archivos chicos.
2. Ordená por la columna que más se filtra después de la fecha.
3. Revisá las consultas reales antes de sumar columnas.

El diseño también separa escritores. Dos operaciones sobre días distintos no chocan si la tabla está
partida por día, como explica [commit concurrente](commit-concurrente.md). Y cambiar la partición más
adelante es posible, con los límites que cuenta [evolución de tabla](evolucion-de-tabla.md).

## Cuatro tareas que se confunden entre sí

1. **Compactar.** Lee muchos archivos chicos, escribe pocos grandes y publica una versión que los
   reemplaza. Puede ordenar, si se le pide. Aplica los borrados pendientes de los
   [cambios por fila](cambios-por-fila.md) en los archivos que reescribe, que no siempre son todos. No
   libera espacio: hasta que venzan las versiones viejas, los datos están dos veces.
2. **Vencer versiones.** Quita snapshots, que son las versiones anteriores de la tabla, y borra los
   archivos que ya ninguno nombra. Desde ese momento no se puede volver a esas versiones.
3. **Ordenar los metadatos.** Reescribe las listas de archivos para planificar más rápido, y borra
   archivos de metadatos viejos.
4. **Borrar huérfanos.** Busca en el almacenamiento archivos que ninguna versión nombra, como los restos
   de una carga que murió. Recorre la carpeta entera, así que es la tarea más lenta y la más riesgosa.

Vencer borra archivos que la tabla conocía. Limpiar huérfanos borra archivos que no figuran en ninguna
versión, y ahí está el peligro.

En Delta Lake, otro formato de tabla, `VACUUM` cubre la segunda parte del vencimiento, la de borrar
archivos, y también borra los que la tabla no nombra. Comparte el nombre con el de PostgreSQL y no hace lo
mismo.

## La limpieza que borra lo que se está escribiendo

Un archivo recién subido y todavía sin confirmar es idéntico a un huérfano: existe y nadie lo nombra. Lo
único que los distingue es la edad. Un ejemplo propio, con un trabajo de 30 horas y una limpieza que borra
todo huérfano de más de 24:

| Hora | Qué pasa |
|---|---|
| 0 | empieza la carga; sube sus primeros archivos |
| 25 | corre la limpieza; ve archivos de 25 horas que nadie nombra y los borra |
| 30 | la carga confirma; la tabla nombra archivos que ya no existen |
| 31 | la primera consulta falla porque no encuentra un archivo |

La documentación de los dos formatos leídos lo advierte. La de Apache Iceberg: «It is dangerous to remove
orphan files with a retention interval shorter than the time expected for any write to complete because it
might corrupt the table». La de Delta: si la limpieza borra archivos activos, «concurrent readers can fail
or, worse, tables can be corrupted».

De ahí salen las reglas:

- **La retención supera a la escritura más larga**, con margen, y a la consulta más larga. En Delta,
  también al mayor atraso de un consumidor continuo.
- **Nunca se apaga el control de seguridad** que rechaza retenciones cortas para recuperar espacio rápido.
- **Primero en seco.** Las herramientas permiten listar qué borrarían. Si la lista es más larga de lo
  esperado, no se sigue.
- **Una tabla, una carpeta.** AWS avisa que, si la ubicación se superpone con otros datos, el servicio
  puede borrar archivos ajenos.
- **Cuidado con las rutas.** La limpieza compara textos: un archivo vivo que hoy se lista con otra ruta
  parece huérfano. La documentación de Iceberg da el caso de un clúster HDFS que cambió de autoridad, la
  parte de la URL que nombra al servidor: «This will lead to data loss when RemoveOrphanFiles is run».
  Algunas herramientas dan por iguales ciertos prefijos, como `s3a://` y `s3://`, y ante otros distintos se
  frenan; qué hace la de Spark, un motor de procesamiento, está en la
  [ficha](formatos-de-tabla-y-catalogos.md). No le pidas que borre igual sin haber confirmado que esos
  archivos sobran: no se recuperan.

> [!NOTE]
> Sin fuente todavía: un incidente público documentado de pérdida de datos por estas tareas. La evidencia
> son las advertencias oficiales y los reportes de errores.

## En qué orden correrlas y cuántas versiones guardar

El mantenimiento cuesta cómputo para reescribir, el doble de espacio por un tiempo y la posibilidad de
chocar con las cargas.

Un orden razonable (lectura de la base): compactar, vencer versiones, borrar huérfanos en seco y después de
verdad, y al final ordenar metadatos. Los huérfanos se limpian mucho menos seguido que el resto.

Si la tabla solo agrega, compactá particiones cerradas, donde ya no se escribe. Si recibe cambios dispersos
no hay partición cerrada: compactá seguido y en tandas chicas, contando con que alguna choque y se reintente
(lectura de la base).

La retención de versiones es una decisión con dueño. Más días permiten volver atrás ante un error; menos
días cuestan menos y cumplen antes un [pedido de borrado](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/retencion-y-borrado.md).
Tampoco es una copia de seguridad: las versiones
viven en la misma carpeta y con los mismos permisos que la tabla, y de eso trata
[migración y recuperación](../Arquitectura-de-datos/migracion-y-recuperacion.md).

Los valores por defecto de cada formato están en la [ficha](formatos-de-tabla-y-catalogos.md). Tener un
valor por defecto no significa que la tarea corra: en Delta, `VACUUM` no se dispara solo.

## Qué medir para saber si hace falta

| Señal | Qué indica |
|---|---|
| Tamaño medio de archivo muy por debajo del objetivo | falta compactar, o se confirma demasiado seguido |
| Archivos leídos contra archivos de la tabla, en una consulta con filtro | el diseño físico no coincide con los filtros |
| Cantidad de snapshots en alza constante | nadie vence versiones |
| Espacio ocupado mucho mayor que el de la versión vigente | versiones sin vencer o huérfanos |
| Compactaciones que fallan por conflicto | corren sobre particiones que se siguen escribiendo |

Son señales propuestas por la base. La página Maintenance de Iceberg separa las tareas una por una, y la
sección de VACUUM de Delta explica cómo elegir la retención.
