---
resumen: >-
  La evolución de tabla es cambiar las columnas o las particiones de una tabla modificando solo sus
  metadatos, sin reescribir los datos viejos; funciona porque cada columna se identifica por un número
  y no por su nombre o su posición.
estado: vigente
estabilidad: estable
fuentes:
  - "Apache Iceberg, Evolution: https://iceberg.apache.org/docs/latest/evolution/"
  - "Apache Iceberg, Partitioning: https://iceberg.apache.org/docs/latest/partitioning/"
  - "Apache Iceberg, Table Spec, Schema Evolution, Column Projection y Partitioning: https://iceberg.apache.org/spec/"
  - "Delta Lake, PROTOCOL.md, Column Mapping (introducción): https://github.com/delta-io/delta/blob/master/PROTOCOL.md"
  - "Delta Lake, Concurrency control: https://docs.delta.io/concurrency-control/"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 6)"
aliases: [schema evolution, evolución de esquema, partition evolution, partición oculta, hidden partitioning, column mapping]
creado: 2026-12-26
revisado: 2026-12-27
---

# Evolución de tabla

La evolución de tabla es cambiar las columnas o las particiones de una tabla modificando solo sus
metadatos, sin reescribir los datos viejos; funciona porque cada columna se identifica por un número
y no por su nombre o su posición.

Una tabla con tres años de historia puede tener miles de archivos, escritos con el esquema de su momento.
Renombrar una columna no debería obligar a reescribirlos. Para eso, el
[formato de tabla](formato-de-tabla.md) guarda cómo leer un archivo viejo con el esquema de hoy.

## El número de columna, no el nombre

En Apache Iceberg, un formato de tabla, cada columna recibe un identificador numérico cuando se crea, y
ese número no se reutiliza. Los archivos de datos guardan los números. El esquema, que vive en los
metadatos, dice qué nombre y qué posición tiene hoy cada uno.

Este ejemplo sigue el de la especificación. Un archivo viejo tiene `1:a`, `2:b` y `3:c`. Después alguien
renombró `c` y `b`, borró `a` y creó otra `a`, que recibió el número 4:

```python
archivo = {1: 10, 2: "x", 3: 7.5}                   # columnas 1:a, 2:b, 3:c
esquema = [(3, "medida"), (2, "nombre"), (4, "a")]  # el esquema de hoy
print({nombre: archivo.get(id) for id, nombre in esquema})
# {'medida': 7.5, 'nombre': 'x', 'a': None}
```

Las columnas renombradas conservan sus datos y la `a` nueva sale vacía, como corresponde. Si el lector
buscara por nombre, obtendría esto (los dos casos ejecutados el 2026-12-26):

```python
{'medida': None, 'nombre': None, 'a': 10}
```

Perdió dos columnas y resucitó un valor borrado. La documentación de Iceberg advierte ese riesgo: los
formatos que siguen las columnas por nombre «can inadvertently un-delete a column if a name is reused».
Buscar por posición tampoco sirve, porque no se puede quitar una columna del medio.

Gracias a los números de columna, estos cambios son solo de metadatos:

- agregar, quitar, renombrar y reordenar columnas;
- ampliar un tipo sin perder valores: de entero de 32 bits a 64, de coma flotante de 32 bits a
  64, o más precisión en un decimal.

Achicar un tipo, o pasar de texto a número, no entra: hay que crear otra columna y migrar los datos
(lectura de la base).

## La partición que el usuario no escribe

Particionar es repartir las filas en archivos según un valor, para saltear los que no hacen falta. La
forma clásica, la de Hive (un motor SQL sobre Hadoop), pone la partición como una columna más. Quien
consulta tiene que saberlo y filtrar dos veces:

```sql
SELECT level, count(1) FROM logs
WHERE event_time BETWEEN '2018-12-01 10:00:00' AND '2018-12-01 12:00:00'
  AND event_date = '2018-12-01';      -- sin esta línea, lee toda la tabla
```

También depende de que quien escribe calcule bien `event_date`. Si usa otro formato u otra zona horaria,
el resultado queda mal sin que nada falle: «silently incorrect results, not query failures».

La **partición oculta** guarda la relación en los metadatos: «esta tabla se parte por `day(event_time)`».
El motor calcula el valor al escribir. Al leer, traduce el filtro por hora a un filtro por día. La
consulta de arriba pierde su última línea y nadie necesita saber cómo está partida la tabla.

Como las consultas no nombran la partición, se la puede cambiar. Una tabla partida por mes hasta 2008 y
por día desde 2009 tiene dos disposiciones a la vez. El motor planifica cada una por su lado, con el
filtro que le toca.

## La historia queda como estaba y los motores tienen que acompañar

Las decisiones viejas se corrigen sin parar la tabla ni reescribir la historia. Se paga en tres lugares:

- **La historia no mejora sola.** Cambiar de mes a día no reordena lo viejo: las consultas sobre 2008
  siguen leyendo meses enteros. Si hace falta, se reescribe en el
  [mantenimiento](mantenimiento-de-tablas.md).
- **Los motores tienen que entenderlo.** En Delta Lake, otro formato, renombrar o quitar una columna sin
  reescribir exige activar una función que sube la versión mínima de lector y escritor. Los clientes
  viejos dejan de abrir la tabla.
- **Un cambio de esquema es un commit**, la publicación de una versión nueva. Compite con las cargas en
  curso. En Delta, cambiar metadatos aborta a los escritores que habían empezado antes, como explica
  [commit concurrente](commit-concurrente.md).

## Que no se reescriba no significa que no rompa

El formato protege los datos, no a quien los usa. Renombrar `importe` a `importe_neto` es instantáneo y
seguro para los archivos, y rompe todas las consultas que decían `importe`. Cambiar el significado de una
columna sin cambiarle el nombre es peor, porque nada falla (lectura de la base).

| Cambio | ¿Reescribe datos? | ¿Rompe consultas? |
|---|---|---|
| Agregar una columna | no | casi nunca; sí a quien usa `SELECT *` en un destino fijo |
| Renombrar o quitar | no | sí, a quien la nombra |
| Reordenar | no | a quien lee por posición |
| Ampliar un tipo | no | a quien guarda el valor en un tipo más chico |
| Cambiar la partición | no | no, si es oculta |

La última columna es lectura de la base. Avisar, sostener las dos columnas un tiempo y retirar la vieja es
trabajo del [contrato de datos](../Pipelines/contrato-de-datos.md). En los mensajes que viajan por un log
el problema es parecido y las reglas son otras: ver
[esquema de eventos](../Eventos/esquema-de-eventos.md).

## Cuando un cambio sale mal

- **Una columna aparece vacía en los datos viejos.** Puede ser correcto, si es nueva. Si no lo es, buscá
  archivos importados de otro sistema, que no traen identificadores. Iceberg permite declarar una
  correspondencia de nombres para ellos.
- **Un motor deja de abrir la tabla.** Alguien activó una función que ese motor no soporta. Compará lo que
  exige la tabla con la [ficha](formatos-de-tabla-y-catalogos.md).
- **La partición nueva no aceleró nada.** Lo histórico conserva la partición vieja. Fijate de qué época
  son los archivos que lee la consulta.
- **Las cargas fallan justo después de un cambio de esquema.** Habían empezado con el anterior. Se
  relanzan.

Las causas son lectura de la base a partir del mecanismo.

## Antes de cambiar una columna

1. Fijate si es solo de metadatos. Si no lo es, tratalo como una migración.
2. Buscá quién usa la columna, con el [linaje](../../Datos/Gobierno-y-calidad/metadatos-y-linaje.md) o con
   el historial de consultas.
3. Si rompe a alguien, agregá la columna nueva, llená las dos y retirá la vieja en una fecha avisada.
4. Hacelo cuando no haya cargas largas corriendo.

Que la partición sea oculta no libera de diseñarla: elegir mal la columna sigue costando lecturas de más.
Solo hace más barato corregirla.

Las páginas Evolution y Partitioning de la documentación de Iceberg son cortas y traen los ejemplos
completos.
