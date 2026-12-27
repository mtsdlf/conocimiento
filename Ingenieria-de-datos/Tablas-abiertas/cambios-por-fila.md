---
resumen: >-
  Los cambios por fila son la forma de borrar o corregir filas en archivos que no se modifican: se
  reescribe el archivo entero al escribir, o se anota qué filas ya no valen y se combina al leer.
estado: vigente
estabilidad: semi
fuentes:
  - "Apache Iceberg, Table Spec, Row-level Deletes, Scan Planning, Delete Formats y apéndice E: https://iceberg.apache.org/spec/"
  - "Apache Iceberg, Configuration, vencimiento de ramas y etiquetas: https://iceberg.apache.org/docs/latest/configuration/"
  - "Apache Hudi, Table Types: https://hudi.apache.org/docs/table_types/"
  - "Delta Lake, Deletion vectors: https://docs.delta.io/delta-deletion-vectors/"
  - "Jain y otros (CIDR 2023), secciones 1 a 3.2; con coautores de Databricks: https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf"
  - "Lista de desarrollo de Apache Iceberg, hilo sobre upserts (enero de 2026): https://go.mail-archive.com/dev@iceberg.apache.org/msg12381.html"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 5)"
aliases: [copy-on-write, merge-on-read, CoW, MoR, deletion vector, vector de borrado, equality delete, position delete, upsert, row-level deletes]
creado: 2026-12-26
revisado: 2026-12-27
---

# Cambios por fila

Los cambios por fila son la forma de borrar o corregir filas en archivos que no se modifican: se
reescribe el archivo entero al escribir, o se anota qué filas ya no valen y se combina al leer.

El problema viene del almacenamiento. Un objeto se reemplaza entero, y un
[archivo columnar](formato-columnar.md) reparte cada fila en tantos pedazos como columnas tiene. Por eso,
cambiar el estado de un pedido exige más que tocar un byte.

## Copiar al escribir o fusionar al leer

**Copiar al escribir** (*copy-on-write*). El motor busca los archivos que contienen filas afectadas,
escribe copias con el cambio aplicado y publica un snapshot, una versión de la tabla, que reemplaza unos
por otros. Quien lee no nota nada: son archivos comunes.

**Fusionar al leer** (*merge-on-read*). El motor deja los archivos como están y escribe aparte la
diferencia: qué filas se borraron y cuáles son nuevas. Una actualización es un borrado más una fila
nueva. Quien lee tiene que descartar las filas anuladas mientras lee.

Por ejemplo, para corregir 1.000 filas repartidas en 100 archivos de 512 MB (cuenta propia):

| | Copiar al escribir | Fusionar al leer |
|---|---|---|
| Se escribe | 100 archivos, 50 GB | 1.000 filas nuevas y hasta 100 anotaciones |
| Se lee después | 100 archivos | 100 archivos, sus anotaciones y las filas nuevas |
| Si se repite cada hora | 1,2 TB por día | 24 tandas de filas nuevas, y anotaciones que se apilan o se funden según el formato |

Si las 1.000 filas estuvieran en un solo archivo, copiar costaría 512 MB. Lo que manda es en cuántos
archivos caen los cambios. Por eso agrupar bien los datos, que se trata en
[mantenimiento de tablas](mantenimiento-de-tablas.md), también abarata las correcciones.

La elección se parece a la de un motor de base de datos entre modificar en el lugar y escribir en orden
para acomodar después, como hace un [árbol LSM](../../Bases-de-datos/Interior-del-motor/arbol-lsm.md)
(lectura de la base).

## Anotar por posición o por valor

Hay dos maneras de decir «esta fila ya no vale», y se comportan muy distinto:

- **Por posición.** «En el archivo F, las filas 17 y 903». Leer es barato, porque se saltean posiciones.
  Escribir exige haber encontrado antes dónde está cada fila. La forma compacta es el vector de borrado
  (*deletion vector*): un mapa de bits por archivo de datos.
- **Por igualdad.** «Toda fila con `id = 3`, en los archivos anteriores de esta partición». Escribir es
  inmediato, porque no hay que buscar nada. Leer es caro: hay que comparar cada fila candidata con la
  lista de borrados.

La segunda es tentadora para copiar cambios de una base en vivo, donde llega el identificador y no la
posición.

También importa el orden de los cambios. En Apache Iceberg, un formato de tabla, cada commit (la
publicación de una versión nueva) recibe un número de secuencia. Un borrado por igualdad se aplica solo a
archivos de datos con número **estrictamente menor** y de la misma partición, o de todas si se escribió
sin particionado. Así, borrar `id = 3` e insertar el nuevo `id = 3` en el mismo commit no anula la fila
nueva. Un borrado por posición se aplica a números menores **o iguales**, porque nombra el archivo y
puede anular filas del mismo commit.

## Cómo cambió en las versiones de una especificación

La historia de Iceberg muestra hacia dónde se movió el diseño:

| Versión | Borrado por posición | Borrado por igualdad |
|---|---|---|
| 1 | no hay cambios por fila | no hay |
| 2 | archivos de borrado con ruta y posición | permitido |
| 3 | vectores de borrado, uno por archivo de datos como máximo; no se agregan archivos de los viejos | permitido |
| 4 | el vector va en la misma entrada que su archivo de datos | prohibido escribir nuevos; los heredados se siguen aplicando |

El límite de un vector por archivo evita que las anotaciones se apilen: cada cambio nuevo reemplaza al
vector anterior por uno que suma los dos. En la versión 2 sí se acumulan. Qué versiones están adoptadas y
qué soporta cada motor está en la [ficha](formatos-de-tabla-y-catalogos.md).

## Escribir barato o leer barato

LHBench, un estudio de 2023 con coautores de Databricks, resume copiar al escribir como «high write
amplification but no read amplification»: escribe mucho de más y no castiga a quien lee. Fusionar al leer
invierte el trato. Escribe poco y rápido, y encarece cada lectura hasta que alguien compacte la tabla, es
decir, la reescriba en archivos grandes con los borrados ya aplicados.

Sin una compactación programada, fusionar al leer solo demora el costo de copiar al escribir (lectura de
la base).

Algunos formatos dejan elegir también al leer. Apache Hudi ofrece una consulta que fusiona y ve lo último, y
otra que lee solo los archivos base y queda atrasada hasta la próxima compactación.

## Cuatro fallas conocidas

**Las lecturas se degradan día a día.** Se acumulan borrados por igualdad que nadie resuelve. En la lista
de Iceberg, un desarrollador lo describe así: «equality deletes potentially require a full table scan to
be materialized. Constant snapshot compaction is required». Mirá cuántos borrados acumula la tabla en el
resumen de cada snapshot, y si la compactación corre al ritmo de las escrituras.

**Un motor no lee la tabla o la rechaza.** El mismo hilo avisa que «not all engines can read equality
deletes». Se comprueba antes, en la matriz de soporte, con la versión exacta de cada motor.

**Una corrección chica tarda muchísimo.** La tabla copia al escribir y el cambio cae en muchos archivos.
Contá archivos reescritos contra filas cambiadas.

**Lo borrado sigue estando.** Un `DELETE` deja de mostrar la fila, pero sus bytes siguen en el archivo
viejo o en un archivo con vector. Para eliminarla de verdad hay que reescribir los archivos, vencer las
versiones que nombran a los anteriores y limpiar. Hay que forzar la reescritura de los archivos afectados,
porque la compactación por defecto puede saltear los que tienen pocos borrados
([ficha](formatos-de-tabla-y-catalogos.md)). La documentación de Delta Lake pide los dos pasos,
reescritura y limpieza. En Iceberg revisá también las ramas y las etiquetas, que son nombres fijados a una
versión: retienen los archivos viejos y pueden no vencer solas.
Si el pedido viene de una persona que ejerce su derecho sobre sus
[datos personales](../../Datos/Gobierno-y-calidad/privacidad-de-datos-personales.md), decir «ya corrí el
DELETE» no alcanza: faltan las otras copias, que recorre [retención y
borrado](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/retencion-y-borrado.md).

## Qué estrategia conviene según los cambios

Es una síntesis de la base; no hay una medición independiente y reciente que compare las dos estrategias.

- **Correcciones raras, muchas lecturas** (cierre mensual, pedido de borrado): copiar al escribir.
- **Se reemplaza un período entero**: ninguna de las dos. Conviene sobrescribir la partición, como en un
  [reproceso](../Pipelines/reproceso-de-datos.md).
- **Cambios continuos y dispersos**, como los de una [captura de cambios](../Eventos/captura-de-cambios.md):
  fusionar al leer, con la compactación presupuestada desde el primer día.
- **Cambios continuos y lectores que toleran atraso**: guardar los cambios en una tabla a la que solo se
  agrega y fusionarlos cada tanto en la tabla final. Es lo que recomiendan en el hilo de Iceberg, a costa
  de latencia.

Antes de elegir, revisá qué modo usa cada motor si nadie lo configura. No todos coinciden, y hay motores
que escriben de una sola manera.

## Borrar una fila no es borrar un archivo

Quitar un archivo entero de la tabla es barato en los dos esquemas: es un cambio de metadatos. Por eso
una tabla particionada por día borra un día completo sin reescribir nada, y un borrado por cliente toca
casi todos los archivos.

La página de tipos de tabla de Hudi compara costos, y la sección Delete Formats de la
especificación de Iceberg define cada anotación con ejemplos.
