---
resumen: >-
  Un formato de tabla es una especificación de metadatos que dice qué archivos forman cada versión de
  una tabla, de modo que publicar un cambio sea reemplazar una referencia y que cada lector vea una
  versión completa.
estado: vigente
estabilidad: estable
fuentes:
  - "Apache Iceberg, Table Spec, versiones, Overview, Manifests, Scan Planning y apéndice E: https://iceberg.apache.org/spec/"
  - "Apache Iceberg, Reliability: https://iceberg.apache.org/docs/latest/reliability/"
  - "Delta Lake, PROTOCOL.md, vista general, deletion vectors, column mapping y comienzo de catalog-managed: https://github.com/delta-io/delta/blob/master/PROTOCOL.md"
  - "Armbrust y otros, Delta Lake (VLDB 2020), sección 3; autores de Databricks: https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf"
  - "Apache Hudi, Timeline, Table Types e Indexes: https://hudi.apache.org/docs/timeline/, https://hudi.apache.org/docs/table_types/ y https://hudi.apache.org/docs/indexes/"
  - "Jain y otros, Analyzing and Comparing Lakehouse Storage Systems (CIDR 2023), secciones 1 a 3.2; con coautores de Databricks: https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf"
  - "DuckLake, manifiesto; autores del producto: https://ducklake.select/manifesto/"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 3)"
aliases: [table format, open table format, snapshot de tabla, time travel, manifiesto, log de transacciones de una tabla]
creado: 2026-12-26
revisado: 2026-12-27
---

# Formato de tabla

Un formato de tabla es una especificación de metadatos que dice qué archivos forman cada versión de
una tabla, de modo que publicar un cambio sea reemplazar una referencia y que cada lector vea una
versión completa.

Cubre lo que el [almacenamiento de objetos](almacenamiento-de-objetos.md) no da: un cambio atómico sobre
muchos archivos. Los datos siguen en archivos comunes, casi siempre en un
[formato columnar](formato-columnar.md).

## Versiones que no se modifican y una referencia que se mueve

Dos términos ordenan el tema:

- Un **snapshot** es una versión de la tabla: la lista completa de archivos que la forman en un momento.
  Una vez creado, no cambia.
- Un **commit** es la operación que publica un snapshot nuevo y lo vuelve el vigente. Entra entero o no
  entra.

Escribir tiene entonces dos tiempos. Primero se suben los archivos de datos, que nadie ve porque ningún
snapshot los nombra. Después se escriben los metadatos nuevos y se cambia la referencia. Si el proceso
muere antes del commit, quedan archivos sueltos que ocupan lugar, y la tabla sigue bien.

Leer es más simple. El lector toma el snapshot vigente al empezar y trabaja con esa lista hasta
terminar. No pide bloqueos y no ve lo que se publica después. Es la misma idea que las
[versiones de fila](../../Bases-de-datos/Interior-del-motor/versiones-de-fila.md) de una base, aplicada
a archivos enteros (lectura de la base).

## Una tabla de tres archivos, commit por commit

| Commit | Qué hace | Archivos del snapshot | Qué escribe |
|---|---|---|---|
| 1 | carga inicial | A, B | A, B y los metadatos que los nombran |
| 2 | agrega ventas | A, B, C | C, un manifiesto que nombra a C, una lista nueva que suma el manifiesto anterior, y el archivo de metadatos |
| 3 | compacta | D | D, que tiene las mismas filas que A, B y C, y sus metadatos |

Es un ejemplo propio, con las piezas de Apache Iceberg que muestra el diagrama de más abajo: un manifiesto
nombra archivos de datos y una lista nombra manifiestos. Salen tres consecuencias:

- El commit 2 no reescribió los datos ni los manifiestos viejos. Sí reescribió la lista y el archivo de
  metadatos, que crecen con la tabla y su historia.
- Una consulta que empezó en el snapshot 2 sigue leyendo A, B y C aunque el 3 ya esté publicado.
- A, B y C siguen ocupando lugar. Se puede consultar el snapshot 2, lo que se llama viajar en el tiempo
  (*time travel*), hasta que el [mantenimiento](mantenimiento-de-tablas.md) lo venza.

## Un árbol de listas o un registro de cambios

Los formatos difieren en cómo guardan «qué archivos hay».

**Como un árbol.** Iceberg parte de un archivo de metadatos con el esquema, las particiones y los
snapshots. En el diseño que muestra el diagrama, cada snapshot apunta a una lista de
manifiestos, y cada manifiesto tiene una fila por archivo de datos, con su partición y sus
estadísticas.

```mermaid
flowchart TD
  R[Referencia a la versión vigente] -->|apunta a| M[Archivo de metadatos]
  M -->|snapshot 1| L1[Lista de manifiestos 1]
  M -->|snapshot 2| L2[Lista de manifiestos 2]
  L1 -->|incluye| X[Manifiesto X]
  L2 -->|reusa| X
  L2 -->|suma| Y[Manifiesto Y]
  X -->|nombra| A[A]
  X -->|nombra| B[B]
  Y -->|nombra| C[C]
```

El árbol permite descartar archivos antes de leerlos (podar). Las listas dicen qué particiones cubre cada
manifiesto, así que los que no sirven ni se abren. La especificación se propone planificar con una
cantidad constante de llamadas remotas, sin que crezca con la cantidad de archivos.

**Como un registro.** Delta Lake guarda en `_delta_log/` un archivo numerado por commit, con acciones:
agregar este archivo, quitar aquel, cambiar el esquema. El estado sale de aplicar las acciones en orden:
los archivos agregados y no quitados. Para no releer todo, cada tanto se escribe un resumen, que Delta
llama *checkpoint*. No tiene relación con los [checkpoints](../Eventos/estado-y-checkpoints.md) de un
procesamiento de flujo.

**Como una línea de tiempo por clave.** Hudi registra acciones que pasan de pedidas a en curso y a
completadas, y asocia cada clave de registro a un grupo de archivos. Está orientado a actualizar por
clave.

Las diferencias importan menos que lo que comparten: archivos que no cambian, versiones completas y un
único punto donde se decide el orden (lectura de la base). Dónde vive ese punto sí cambia la operación:
en Iceberg es una referencia que guarda el [catálogo](catalogo-de-tablas.md); en Delta es el número del
próximo archivo del registro, salvo en las tablas que delegan el commit a un catálogo.

## Cambios atómicos a cambio de metadatos que crecen

Se ganan cambios atómicos, lectores aislados, versiones anteriores consultables y planificación sin listar
carpetas. Se pagan metadatos que crecen con cada commit. Una tabla que confirma cada pocos segundos junta
miles de snapshots por día, y planificar la consulta empieza a pesar tanto como leer (lectura de la base).
El manifiesto de DuckLake, otro formato, critica directamente ese crecimiento: cada cambio reescribe un
archivo raíz con toda la historia de snapshots. Propone guardar los metadatos en una base SQL. Iceberg
también cambia esa estructura entre versiones; qué versión está adoptada se ve en la
[ficha](formatos-de-tabla-y-catalogos.md).

> [!NOTE]
> Sin fuente todavía: una comparación independiente y reciente entre formatos. LHBench, un banco de
> pruebas de formatos de tabla, es de 2023 y tiene coautores de Databricks; midió diferencias que atribuye
> al tamaño de los archivos y al lector, no al diseño del formato.

## Señales de que el problema está en los metadatos

- **Planificar tarda más que ejecutar.** Contá snapshots, manifiestos y archivos. Si hay muchos commits
  chicos, falta compactar y vencer snapshots (lectura de la base).
- **Un motor rechaza la tabla.** Alguien activó una función que ese motor no soporta. En Delta la tabla
  declara qué necesita su lector y su escritor, y un cliente viejo queda afuera.
- **Un lector largo falla porque falta un archivo.** Se venció el snapshot que estaba leyendo. La
  retención tiene que superar a la consulta más larga.
- **Aparecen filas que se habían borrado.** Alguien lee los archivos de la carpeta directamente y se
  saltea los metadatos (lectura de la base).

## Qué preguntar antes de elegir un formato

El orden de preguntas es una síntesis de la base:

1. ¿Qué motores tienen que escribir y cuáles leer? Descartá los formatos que alguno no soporta en la
   versión que vas a usar. La [ficha](formatos-de-tabla-y-catalogos.md) tiene la matriz.
2. ¿Quién va a operar el catálogo y el mantenimiento?
3. ¿Predominan los agregados o las actualizaciones por clave? Ver [cambios por fila](cambios-por-fila.md).
4. Con lo que quede, medí con tus datos.

La versión de la especificación se elige igual: la más baja que tenga lo que hace falta deja más motores
adentro (lectura de la base).

## Lo que un formato de tabla no es

Se lo confunde con tres piezas vecinas: el formato de archivo, que ordena valores adentro de un archivo;
el catálogo, que dice cuál es la versión vigente, y el motor, que ejecuta consultas.

El registro de Delta tampoco es el [registro de
escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md) de una base ni un [log de
eventos](../Eventos/log-de-eventos.md). El primero guarda cambios para recuperarse de una caída y el
segundo guarda mensajes para muchos consumidores; el de Delta guarda qué archivos entraron y salieron
(lectura de la base).

La especificación de Iceberg explica el árbol en Overview, Optimistic Concurrency y Scan Planning. La
sección 3 del paper de Delta muestra un registro paso a paso.
