---
resumen: >-
  Un formato columnar es un tipo de archivo que parte las filas en bloques y, dentro de cada bloque,
  guarda junta cada columna con sus estadísticas, para que el motor lea solo las columnas y los
  bloques que la consulta necesita.
estado: vigente
estabilidad: estable
fuentes:
  - "Apache Parquet, README de parquet-format: https://github.com/apache/parquet-format/blob/master/README.md"
  - "Apache Parquet, Encodings (diccionario, RLE y comienzo de delta): https://github.com/apache/parquet-format/blob/master/Encodings.md"
  - "Apache Parquet, PageIndex: https://github.com/apache/parquet-format/blob/master/PageIndex.md"
  - "Apache Parquet, parquet.thrift (estructuras Statistics y Bloom filter): https://github.com/apache/parquet-format/blob/master/src/main/thrift/parquet.thrift"
  - "Zeng y otros, An Empirical Evaluation of Columnar Storage Formats (PVLDB 17(2)), introducción y secciones 3.4 y 6: https://www.vldb.org/pvldb/vol17/p148-zeng.pdf"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 2)"
aliases: [columnar, archivo columnar, parquet, row group, predicate pushdown, zone map, columnar file format]
creado: 2026-12-26
revisado: 2026-12-27
---

# Formato columnar

Un formato columnar es un tipo de archivo que parte las filas en bloques y, dentro de cada bloque,
guarda junta cada columna con sus estadísticas, para que el motor lea solo las columnas y los
bloques que la consulta necesita.

Por qué conviene guardar por columnas para analizar está en [OLTP y
OLAP](../../Datos/Modelado-y-almacenamiento/oltp-y-olap.md#por-qué-el-almacén-analítico-guarda-por-columnas).
Acá importa cómo está hecho el archivo y por qué a veces no ahorra nada. Los nombres son los de Apache
Parquet, un formato abierto cuya especificación es la que se leyó.

## Bloques de filas, columnas y páginas

Un archivo tiene tres niveles, y cada uno sirve para algo distinto:

1. **Bloque de filas** (*row group*): un tramo de filas, por ejemplo cien mil. Es la unidad para
   repartir trabajo en paralelo.
2. **Trozo de columna** (*column chunk*): los valores de una columna dentro de un bloque, seguidos. Es
   la unidad que se pide al almacenamiento.
3. **Página**: un pedazo del trozo de columna. Es la unidad que se codifica y se comprime.

El índice de todo va al final, en el pie del archivo (*footer*). Se escribe último porque recién ahí se
sabe dónde quedó cada cosa: «File Metadata is written after the data to allow for single pass
writing».

La lectura va al revés:

1. El motor pide los últimos bytes y lee el pie.
2. Mira las estadísticas de cada bloque y descarta los que no pueden tener lo buscado.
3. Pide por rango de bytes solo los trozos de las columnas que usa.
4. Descomprime y decodifica las páginas.

El paso 3 funciona porque el [almacenamiento de objetos](almacenamiento-de-objetos.md) permite bajar un
rango de un objeto.

## Por qué ocupa poco: codificar antes de comprimir

Los valores de una columna se parecen entre sí. El formato lo aprovecha en dos pasos.

Primero **codifica**. Con un diccionario, una columna `pais` guarda una vez `AR`, `BR` y `UY`, y
después números chicos que los señalan. Si un valor se repite seguido, guarda el valor y cuántas veces
aparece. Para enteros que crecen de a poco, guarda diferencias. Si el diccionario crece demasiado,
Parquet vuelve a guardar los valores tal cual.

Después **comprime** cada página con un algoritmo general. Zeng y otros midieron estos formatos y
atribuyen buena parte del rendimiento al diccionario, porque los datos reales tienen pocos valores
distintos. También recomiendan limitar la compresión general cuando se lee con CPU, porque descomprimir
puede costar más que lo que ahorra en lectura.

## Las estadísticas solo sirven si los datos están agrupados

Cada bloque puede guardar el mínimo, el máximo y la cantidad de nulos de cada columna. Usarlos para no
leer se llama llevar el filtro hasta el archivo (*predicate pushdown*) o poda.

La poda depende de cómo quedaron ordenadas las filas al escribir. Este ejemplo arma un millón de filas
de cien días, en diez bloques, y cuenta cuántos hay que leer para el día 42:

```python
import random
random.seed(7)
FILAS, BLOQUE = 1_000_000, 100_000
ordenadas = [i * 100 // FILAS for i in range(FILAS)]   # día 0 a 99
mezcladas = random.sample(ordenadas, FILAS)

def bloques_a_leer(dias, buscado):
    n = 0
    for i in range(0, FILAS, BLOQUE):
        bloque = dias[i:i + BLOQUE]
        n += min(bloque) <= buscado <= max(bloque)
    return n

print(bloques_a_leer(ordenadas, 42), bloques_a_leer(mezcladas, 42))  # 1 10
```

Con las filas ordenadas se lee un bloque de diez. Con las mismas filas mezcladas se leen los diez,
aunque el día 42 sea el 1 % de los datos: cada bloque tiene algún día bajo y alguno alto, y su rango
cubre todo (ejecutado el 2026-12-26). Zeng y otros lo confirman: estas estadísticas «are only
effective when the values are clustered (e.g., mostly sorted)».

Por eso el orden de escritura es una decisión de diseño, que se trata en
[mantenimiento de tablas](mantenimiento-de-tablas.md). Hay dos ayudas más finas:

- El **índice de páginas** repite la idea dentro del bloque y permite saltar páginas sueltas.
- El **filtro de Bloom** es opcional y contesta «este valor seguro no está». Sirve para buscar un
  identificador, donde el mínimo y el máximo no dicen nada (lectura de la base).

## Bloques grandes o chicos

Un bloque grande da lecturas largas y seguidas, pero obliga a tener más memoria al escribir, porque se
arma entero antes de bajarlo. Una página chica permite leer con más puntería, a cambio de más
cabeceras.

No hay un tamaño correcto único. El README de Parquet recomienda bloques de 512 MB a 1 GB, pensando en
otro tipo de almacenamiento; un formato de tabla actual usa bastante menos por defecto, y el valor está
en la [ficha](formatos-de-tabla-y-catalogos.md). Conviene cambiarlo solo después de medir.

El formato tampoco sirve para todo. Zeng y otros encontraron que las tablas de miles de columnas para
aprendizaje automático y la lectura con GPU quedan mal atendidas. Y traer una sola fila completa obliga
a juntar un pedazo de cada columna: para eso está una base por filas (lectura de la base).

## Por qué una consulta lee de más

| Síntoma | Causa probable | Qué mirar |
|---|---|---|
| Lee casi todos los bloques con un filtro selectivo | las filas están mezcladas | mínimos y máximos por bloque de la columna filtrada: si se solapan, falta ordenar |
| Las estadísticas son buenas y lee todo igual | el filtro no llega al archivo, por una función o una conversión sobre la columna | el plan de la consulta: si el filtro aparece después de la lectura |
| Muchos pedidos cortos y poca transferencia | archivos chicos: se gasta en abrir y leer pies | cantidad de archivos y tamaño medio |
| Error al abrir un archivo | quedó truncado, sin pie | si lo escribió un proceso que se cayó |
| Otro motor no puede leerlo | se escribió con una codificación nueva | la versión del lector |

La tabla es lectura de la base, salvo la fila del pie: el README avisa que «If the file metadata is
corrupt, the file is lost».

## Archivo, tabla y memoria

Un archivo columnar no es una tabla: no sabe qué otros archivos la completan ni qué filas se borraron
después. Eso lo dice el [formato de tabla](formato-de-tabla.md).

El bloque de filas tampoco es la partición de la tabla. La partición decide en qué archivo cae una fila;
el bloque es una división interna de ese archivo.

Y no es lo mismo que un formato columnar en memoria, como Arrow: uno está pensado para ocupar poco
guardado y el otro para calcular rápido. Cómo se calcula por columnas está en
[ejecución vectorizada](../../Bases-de-datos/Interior-del-motor/ejecucion-vectorizada.md).

El README de Parquet y su página PageIndex muestran la estructura; las secciones 3 y 6 de Zeng y otros
sirven para juzgar qué decisiones envejecieron.
