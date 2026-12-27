---
resumen: >-
  Una base lee y escribe páginas, bloques de tamaño fijo con muchas filas adentro, y guarda las más
  usadas en el buffer pool, una caché en memoria que administra el propio motor.
estado: vigente
estabilidad: estable
fuentes:
  - "PostgreSQL Documentation, Database Page Layout: https://www.postgresql.org/docs/current/storage-page-layout.html (párrafos pertinentes)"
  - "PostgreSQL, README del buffer manager, reemplazo y anillos: https://raw.githubusercontent.com/postgres/postgres/master/src/backend/storage/buffer/README"
  - "PostgreSQL Documentation, Resource Consumption: https://www.postgresql.org/docs/current/runtime-config-resource.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, The Cumulative Statistics System: https://www.postgresql.org/docs/current/monitoring-stats.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, pg_buffercache: https://www.postgresql.org/docs/current/pgbuffercache.html (párrafos pertinentes)"
  - "Crotty, Leis y Pavlo, Are You Sure You Want to Use MMAP in Your Database Management System? (CIDR 2022), abstract y conclusiones: https://www.cidrdb.org/cidr2022/papers/p13-crotty.pdf"
  - "Hellerstein, Stonebraker y Hamilton, Architecture of a Database System (2007), §5.1 y 5.2: https://courses.cs.washington.edu/courses/cse544/20wi/papers/DBArchitecture.pdf"
  - "Medición propia en PostgreSQL 18.4, 2026-12-26"
  - "Bases-de-datos/.investigacion/interior-del-motor.md (sección 1)"
aliases: [página, page, bloque, buffer pool, buffer cache, shared buffers, caché de páginas, clock sweep]
creado: 2026-12-26
revisado: 2026-12-27
---

# Página y buffer pool

Una base lee y escribe páginas, bloques de tamaño fijo con muchas filas adentro, y guarda las más
usadas en el buffer pool, una caché en memoria que administra el propio motor.

Pedir una fila suelta al disco sale casi lo mismo que pedir un bloque, así que conviene traer el bloque
entero (lectura de la base). De ahí sale una unidad que aparece en todo el
[interior del motor](interior-del-motor.md): los índices, el registro y la limpieza trabajan sobre
páginas. En PostgreSQL, «every table and index is stored as an array of pages of a fixed size (usually
8 kB…)».

## Cómo se acomodan las filas en una página

Una página de PostgreSQL tiene cuatro zonas:

1. **Cabecera**, de 24 bytes. Su primer campo dice cuál fue la última entrada del
   [registro de escrituras](registro-de-escrituras.md) que tocó la página.
2. **Punteros**, de 4 bytes, uno por fila. Crecen desde el principio.
3. **Espacio libre**, en el medio.
4. **Filas**, que se agregan desde el final hacia el centro.

El puntero agrega un paso a la lectura, pero permite mover las filas. Un índice guarda «página 1121,
puntero 10», no la posición exacta. El motor puede correr las filas dentro de la página para juntar
espacio libre, y el índice sigue valiendo.

## Leer un pedido y sumar todos los pedidos

Una tabla de prueba con un millón de pedidos ocupó 23.597 páginas de 8 kB, con unas 42 filas en cada
una. Son 184 MB (medición propia en PostgreSQL 18.4). Dos consultas la usan de forma muy distinta:

| Consulta | Páginas leídas | Qué se aprovecha |
|---|---|---|
| `SELECT * … WHERE id = 48213` | 4: tres del índice y una de la tabla | una fila de las 42 de su página |
| `SELECT sum(importe) …` | 23.597: todas | una columna de seis |

`EXPLAIN (ANALYZE, BUFFERS)` muestra esos números en la línea `Buffers`. La primera consulta es barata
porque lo que trae de más es poco. La segunda lee también direcciones y estados que no usa. Por esa
razón los sistemas de análisis
[guardan por columnas](../../Datos/Modelado-y-almacenamiento/oltp-y-olap.md#por-qué-el-almacén-analítico-guarda-por-columnas).

## Cómo decide la caché a quién sacar

El **buffer pool** es un arreglo de páginas en memoria. Cuando una consulta pide una página, el motor la
busca ahí primero. Si no está, elige un lugar, la pide al disco y la deja ahí para el próximo. Una página
modificada que todavía no bajó al disco se llama **sucia**.

Para elegir el lugar, PostgreSQL usa un reloj («clock-sweep»):

1. Cada página en memoria tiene un contador que sube al usarla, hasta un tope chico.
2. Una manecilla recorre las páginas en círculo y le resta uno a cada contador que encuentra.
3. La primera página que encuentra en cero, si nadie la está usando, deja su lugar.

Así se queda lo que se usa seguido, sin mantener una lista ordenada por último uso.

Un recorrido completo rompería ese equilibrio. Lee miles de páginas una sola vez y echaría a las que
usan todos. PostgreSQL le da entonces un anillo chico de lugares que el recorrido reutiliza, en vez de
«blowing out the entire buffer cache». En una simulación propia y simplificada, con 100 lugares, 80
páginas calientes y un recorrido de 10.000, sin anillo no quedó ninguna de las 80 y con anillo quedaron
todas.

## Por qué el motor no le deja la caché al sistema operativo

El sistema operativo ya guarda archivos en memoria, y `mmap` permite leerlos como si fueran un arreglo.
Una base necesita más control que ese. Si el sistema operativo baja una página cuando quiere, puede
bajarla antes que su entrada en el registro, y entonces una caída deja datos que nadie sabe rehacer ni
descartar. Hellerstein y otros lo dicen así: la caché del sistema «can confound the intention of the
DBMS logic by silently postponing or reordering writes».

Crotty, Leis y Pavlo estudiaron el atajo y concluyen que «mmap is not a suitable replacement for a
traditional buffer pool». Lo desaconsejan si hay que actualizar con transacciones, controlar qué queda en
memoria, manejar errores de lectura o aprovechar discos rápidos.

Quien viene de Kubernetes puede pensar la diferencia así: el buffer pool es memoria que el proceso
reserva y administra; la caché del sistema operativo, memoria que el nodo presta y puede reclamar
(lectura de la base).

## Cuánta memoria darle

La respuesta depende del motor. PostgreSQL usa las dos cachés a la vez, la propia y la del sistema. Su
documentación sugiere, para un servidor dedicado, empezar con el 25 % de la memoria, y considera
improbable que más del 40 % rinda mejor. Ese consejo no se traslada a motores que se saltean la caché del
sistema.

La memoria para ordenar y para armar tablas hash va aparte (`work_mem` en PostgreSQL) y es por
operación. Con muchas consultas a la vez, el total «could be many times the value of work_mem». En un
contenedor con límite, esa suma es la que puede terminar en una muerte por memoria (lectura de la base).

## Cuando lo que se usa deja de entrar

La pérdida de velocidad suele ser brusca. Mientras las páginas activas entran en memoria, casi todo se
resuelve ahí. Cuando no entran, cada consulta echa páginas que otra va a pedir enseguida, y el disco
pasa a marcar el ritmo (lectura de la base). Para comprobarlo:

1. Mirá `Buffers` en el plan de la consulta: `hit` es lo que estaba en el buffer pool y `read`, lo que
   hubo que pedir.
2. Compará `blks_hit` y `blks_read` en `pg_stat_database` a lo largo del tiempo.
3. No tomes `read` por lectura de disco: `blks_hit` cuenta solo la caché de PostgreSQL, «not the operating
   system's file system cache». Confirmá con las métricas de disco del nodo.
4. Con `pg_buffercache`, mirá qué tablas ocupan la memoria.

Antes de agregar memoria conviene revisar si una consulta lee de más. Un
[índice](../SQL/indice.md) que falta convierte 4 páginas en 23.597. También una tabla
[hinchada por versiones viejas](versiones-de-fila.md) ocupa caché con filas que ya no sirven.

## Tres páginas y dos cachés que se confunden

- La **página de la base** no es la del sistema operativo ni el sector del disco. PostgreSQL escribe
  8192 bytes y un sector suele tener 512. Un corte de luz puede dejar media página escrita, y de eso se
  ocupa el [registro de escrituras](registro-de-escrituras.md).
- El **buffer pool** guarda páginas; una caché de aplicación guarda resultados ya calculados, que hay que
  invalidar (lectura de la base).
- La página de un [formato columnar](../../Ingenieria-de-datos/Tablas-abiertas/formato-columnar.md) es
  otra cosa: un pedazo comprimido de una sola columna.

Para ir más hondo, la página *Database Page Layout* de PostgreSQL y la sección «Buffer Ring Replacement
Strategy» del README. En la primera conviene fijarse en que punteros y filas crecen uno hacia el otro.
