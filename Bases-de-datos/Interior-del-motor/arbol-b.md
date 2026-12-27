---
resumen: >-
  Un árbol B es un índice ordenado hecho de páginas en niveles: cada página de arriba dice en qué página
  de abajo seguir, y así una búsqueda entre millones de claves lee tres o cuatro.
estado: vigente
estabilidad: estable
fuentes:
  - "PostgreSQL Documentation, B-Tree Indexes: https://www.postgresql.org/docs/current/btree.html (párrafos pertinentes)"
  - "PostgreSQL, README de nbtree (inicio): https://raw.githubusercontent.com/postgres/postgres/master/src/backend/access/nbtree/README"
  - "Markus Winand, Use The Index, Luke!, Anatomy of an SQL Index, con las páginas de nodos hoja, de árbol y de índices lentos: https://use-the-index-luke.com/sql/anatomy"
  - "PostgreSQL Documentation, Index-Only Scans and Covering Indexes: https://www.postgresql.org/docs/current/indexes-index-only-scans.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, Routine Reindexing: https://www.postgresql.org/docs/current/routine-reindex.html (párrafos pertinentes)"
  - "Percona, UUIDs are Popular, but Bad for Performance: https://www.percona.com/blog/uuids-are-popular-but-bad-for-performance-lets-discuss/ (proveedor; párrafos pertinentes)"
  - "Medición propia en PostgreSQL 18.4, 2026-12-26"
  - "Bases-de-datos/.investigacion/interior-del-motor.md (sección 3)"
aliases: [B-tree, árbol B+, B+tree, btree, page split, división de página, índice clustered, índice agrupado]
creado: 2026-12-26
revisado: 2026-12-27
---

# Árbol B

Un árbol B es un índice ordenado hecho de páginas en niveles: cada página de arriba dice en qué página
de abajo seguir, y así una búsqueda entre millones de claves lee tres o cuatro.

Cuándo crear un [índice](../SQL/indice.md) y cómo ver si se usa está en la vertical de SQL. Acá se explica
cómo está hecho, porque de su forma salen dos cosas que sorprenden: que insertar claves al azar cueste
mucho más que insertarlas en orden, y que un índice crezca aunque la tabla no.

## Una lista ordenada y un árbol para entrar en ella

Una lista ordenada en un archivo tiene un problema: insertar en el medio obliga a correr todo lo que
sigue. El árbol B lo evita con dos estructuras, que Winand describe como «a doubly linked list and a
search tree»:

- **Las hojas** son [páginas](pagina-y-buffer-pool.md) con las claves en orden, cada una con la dirección
  de su fila. Cada hoja apunta a la anterior y a la siguiente, así que pueden estar en cualquier lugar del
  archivo.
- **Los niveles de arriba** son páginas con separadores: «hasta esta clave, andá a esta página». La de más
  arriba es la **raíz**.

Para buscar, el motor lee la raíz, elige una rama, repite hasta la hoja y encuentra la dirección. Si se
pide un rango, baja una sola vez y sigue por la lista de hojas. Por eso el mismo índice sirve para
igualdades, rangos y `ORDER BY`.

## Cuatro páginas para encontrar una fila entre un millón

Las páginas son grandes y las claves chicas, así que cada página abre cientos de caminos. Con 300 por
página, tres niveles llegan a 300³ = 27 millones de claves y cuatro, a 8100 millones (cálculo propio; el
número real depende del tamaño de la clave).

La medición coincide. Sobre un millón de pedidos con clave entera, el índice ocupó 2745 páginas, 21 MB.
`EXPLAIN (ANALYZE, BUFFERS)` de una búsqueda por `id` mostró 4 páginas leídas: tres del árbol y una de la
tabla. Un rango de 1000 pedidos seguidos leyó 29. En cambio, traer los 20 pedidos de un cliente con otro
índice, repartidos por la tabla, leyó 23: tres del árbol y una página por fila.

Ese último caso explica por qué, con muchas filas dispersas, el motor prefiere recorrer la tabla entera:
lo caro son los saltos a la tabla, no el árbol.

## Qué pasa cuando una hoja se llena

1. Llega una clave a una hoja sin lugar.
2. El motor crea una hoja nueva y reparte las entradas entre las dos. Es una **división de página**.
3. Agrega en el nivel de arriba el separador que apunta a la nueva.
4. Si ese nivel tampoco tiene lugar, también se divide. En palabras de PostgreSQL, las divisiones
   «cascade upwards».
5. Si se divide la raíz, aparece una raíz nueva encima y el árbol gana un nivel.

El árbol crece por arriba, y por eso todas las hojas quedan a la misma distancia de la raíz. Para que otros
sigan leyendo durante una división, PostgreSQL agrega a cada página un puntero a su vecina derecha: quien
llega tarde nota la división y sigue por ahí.

## Claves al azar contra claves en orden

Con claves crecientes, todas las inserciones caen en la última hoja, que ya está en memoria. Con claves al
azar, como un UUID aleatorio, caen en cualquiera. Percona lo describe para tablas grandes: «all b-tree
leaf pages are susceptible to receive the new row, there are no hot pages».

La medición propia comparó dos índices con un millón de UUID cada uno, y después 1000 inserciones más
justo tras un checkpoint, el momento en que las páginas modificadas bajan al disco:

| | En orden | Al azar |
|---|---|---|
| Tamaño del índice | 3853 páginas | 4907 páginas |
| [WAL](registro-de-escrituras.md) de las 1000 inserciones | 158.832 bytes | 5.634.232 bytes |

El índice al azar ocupa 27 % más porque las divisiones dejan hojas a medio llenar. Y escribe 35 veces más
registro porque toca muchas páginas distintas, y cada una entra completa la primera vez después del
checkpoint. Es el caso más desfavorable: más lejos del checkpoint, la diferencia baja.

El efecto es peor donde la tabla misma es el árbol. En InnoDB las filas viven en las hojas del índice
primario (**índice agrupado** o *clustered*), así que una clave aleatoria desordena la tabla entera. En
PostgreSQL la tabla va aparte y sufre solo el índice (lectura de la base). Cuando hace falta un
identificador que no revele la cantidad ni choque entre servidores, conviene uno que empiece por la hora y
sea creciente (lectura de la base).

## Cada índice encarece las escrituras y no se achica solo

Cada índice es una copia ordenada, «pure redundancy» según Winand, que hay que mantener en cada escritura.
Hay dos costos menos visibles:

- **Un cambio puede tocar todos los índices.** En PostgreSQL, cambiar una columna indexada escribe una
  entrada nueva «for each and every index on the table», porque la fila nueva vive en otro lugar. Las
  viejas se limpian después, como cuenta [versiones de fila](versiones-de-fila.md).
- **El índice no se achica solo.** Una página se reutiliza cuando queda vacía del todo. Si se borra casi
  todo un rango y quedan pocas claves en cada página, el espacio no vuelve.

Para diagnosticar, compará el tamaño del índice con el de uno recién creado sobre los mismos datos. Si
es varias veces mayor, `REINDEX INDEX CONCURRENTLY` lo rehace. Sin `CONCURRENTLY`, bloquea el índice y
las escrituras en la tabla. Si vuelve a crecer enseguida, la causa es el patrón de escritura o una
limpieza frenada, y rehacerlo solo da tiempo (lectura de la base).

Un índice que incluye todas las columnas pedidas permite responder sin ir a la tabla. En PostgreSQL eso
depende además de la limpieza: el índice no sabe si una fila es visible, y lo consulta en un mapa que
actualiza `VACUUM`. Con el mapa atrasado, visita la tabla igual.

## Cuándo alcanza con un árbol B

Es la opción por defecto para igualdad, rango y orden. Se discute cuando casi todo es escritura y el índice
no entra en memoria: ahí el [árbol LSM](arbol-lsm.md) cambia escrituras dispersas por escrituras en orden y
deja trabajo para después. Para analizar columnas enteras tampoco rinde, porque la consulta va a leer casi
todo de cualquier forma; ahí sirven las
[estadísticas por bloque](../../Ingenieria-de-datos/Tablas-abiertas/formato-columnar.md).

Hay dos confusiones comunes. Un árbol B no es un árbol binario: cada página abre cientos de caminos, no
dos. Y un índice no es una clave primaria: la clave es una regla, y el índice, la estructura con que el
motor la hace cumplir rápido (lectura de la base).

> [!NOTE]
> Sin fuente todavía: que la variante con todos los datos en las hojas enlazadas se llame «árbol B+» y que
> los motores le digan «B-tree» a secas. Es el uso corriente, pero la referencia habitual (Graefe, *Modern
> B-Tree Techniques*) no se leyó.

El mejor recurso es el capítulo «Anatomy of an SQL Index» de Winand, con sus dibujos de hojas y ramas.
Conviene fijarse en la página de índices lentos, que separa el costo de bajar, el de recorrer las
hojas y el de ir a la tabla.
