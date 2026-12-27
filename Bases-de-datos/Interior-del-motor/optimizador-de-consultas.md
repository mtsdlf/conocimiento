---
resumen: >-
  El optimizador traduce una consulta SQL al plan que estima más barato: calcula cuántas filas saldrán de
  cada paso con estadísticas de una muestra, y casi todos sus errores graves vienen de esa estimación.
estado: vigente
estabilidad: estable
fuentes:
  - "Leis y otros, How Good Are Query Optimizers, Really? (PVLDB 9(3), 2015), §3, §4 y conclusiones: https://www.vldb.org/pvldb/vol9/p204-leis.pdf"
  - "Selinger y otros, Access Path Selection in a Relational Database Management System (SIGMOD 1979), abstract: https://people.csail.mit.edu/tdanford/6830papers/selinger-access-path-selection.pdf"
  - "PostgreSQL Documentation, Planner/Optimizer: https://www.postgresql.org/docs/current/planner-optimizer.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, Query Planning (geqo_threshold y enable_nestloop): https://www.postgresql.org/docs/current/runtime-config-query.html"
  - "PostgreSQL Documentation, Statistics Used by the Planner: https://www.postgresql.org/docs/current/planner-stats.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, ANALYZE (muestra aleatoria): https://www.postgresql.org/docs/current/sql-analyze.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, Multivariate Statistics Examples: https://www.postgresql.org/docs/current/multivariate-statistics-examples.html"
  - "PostgreSQL Documentation, CREATE STATISTICS: https://www.postgresql.org/docs/current/sql-createstatistics.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, auto_explain: https://www.postgresql.org/docs/current/auto-explain.html (párrafos pertinentes)"
  - "Clerk, postmortem del 2026-02-19: https://clerk.com/blog/2026-02-19-system-outage-postmortem (párrafos pertinentes)"
  - "Medición propia en PostgreSQL 18.4, 2026-12-26"
  - "Bases-de-datos/.investigacion/interior-del-motor.md (sección 6)"
aliases: [optimizador, planificador, query optimizer, query planner, estimación de cardinalidad, cardinalidad, plan flip, nested loop, hash join, merge join, estadísticas del planificador]
creado: 2026-12-26
revisado: 2026-12-27
---

# Optimizador de consultas

El optimizador traduce una consulta SQL al plan que estima más barato: calcula cuántas filas saldrán de
cada paso con estadísticas de una muestra, y casi todos sus errores graves vienen de esa estimación.

SQL dice qué se quiere y no cómo conseguirlo. La misma consulta admite muchos planes: qué tabla leer
primero, con qué índice, con qué algoritmo unirlas. La diferencia entre uno bueno y uno malo puede ser de
milisegundos a minutos. System R ya elegía en 1979 el orden de los [joins](../SQL/join.md) y la forma de
entrar a cada tabla minimizando un costo, y la idea sigue siendo esa. Cómo se lee un plan está en
[índice](../SQL/indice.md#leer-un-plan).

## Tres piezas: proponer, estimar y ponerle precio

1. **Enumerar** planes posibles. Con pocas tablas se prueban casi todos; pasadas unas diez ya no es
   práctico. PostgreSQL pasa a una búsqueda aproximada desde una cantidad configurable (`geqo_threshold`).
2. **Estimar la cardinalidad**: cuántas filas salen de cada paso.
3. **Poner costo**: páginas a leer y filas a procesar, en una unidad arbitraria. Gana el menor.

La segunda pieza es la frágil. Leis y otros la midieron en 2015 con datos reales de películas. En
PostgreSQL, el 16 % de las estimaciones con un join erraba por diez veces o más; con dos, el 32 %; con
tres, el 52 %. Casi siempre estimaban de menos, y en todos los sistemas vieron «misestimates by a factor
of 1000 or more». El modelo de costo, en cambio, pesó poco. La versión era la 9.4, y eligieron esos
datos porque están llenos de correlaciones, como los de casi cualquier sistema real.

## De dónde salen las estimaciones

`ANALYZE` toma una muestra aleatoria de la tabla y guarda un resumen por columna: los valores más comunes con
su frecuencia, un histograma del resto y la fracción de nulos. Está a la vista en `pg_stats`. Con eso, para
`ciudad = 1` el optimizador sabe que coincide, por ejemplo, el 1 % de las filas.

Con dos condiciones multiplica, porque supone que son independientes. Ahí aparece el error más común. En una
tabla de 10.000 ventas donde el código postal depende de la ciudad:

| | Cuenta | Filas |
|---|---|---|
| Lo que estima | 10.000 × 1 % × 1 % | 1 |
| Lo que hay | todas las de esa ciudad tienen ese código | 100 |

PostgreSQL permite avisarle que las columnas dependen una de otra:

```sql
CREATE STATISTICS ventas_ciudad_cp (dependencies) ON ciudad, cp FROM ventas;
ANALYZE ventas;
```

Después de esas dos líneas, la prueba propia pasó de `rows=1` a `rows=100`. El arreglo tiene límites: las
dependencias sirven para igualdades, no para rangos, y las estadísticas extendidas «are not currently used
by the planner for selectivity estimations made for table joins».

## Los tres algoritmos entre los que elige

| Algoritmo | Qué hace | Cuándo conviene |
|---|---|---|
| **Nested loop** | por cada fila de un lado, busca en el otro | pocas filas de un lado e índice en el otro |
| **Hash join** | carga un lado en una tabla hash y recorre el otro | muchas filas sin orden, si el lado cargado entra en memoria |
| **Merge join** | avanza por los dos lados ya ordenados | los dos vienen ordenados, por índice o por un paso previo |

El nested loop depende por completo de la estimación: con una fila es imbatible, con cien mil repite la
búsqueda cien mil veces. Leis y otros encontraron que la mayoría de las consultas que no terminaban
tenían un nested loop sin índice, elegido porque se esperaban poquísimas filas. Con varias máquinas se
suma el costo de la red, como explica
[join distribuido](../../Ingenieria-de-datos/Procesamiento/join-distribuido.md).

## La misma consulta con la estimación mala y con la buena

El ejemplo anterior, con un millón de ventas unidas a un millón de contactos:

| | Sin estadísticas extendidas | Con ellas |
|---|---|---|
| Filas estimadas de `ventas` | 96 | 10.433 |
| Filas reales | 10.000 | 10.000 |
| Plan | nested loop con índice | hash join |
| Páginas pedidas | 45.406 | 22.648 |
| Tiempo, varias corridas | 239 a 502 ms | 623 a 1695 ms |

La estimación correcta cambió el plan y bajó las páginas a la mitad, y aun así tardó más. El modelo le cobra
caro cada salto a una página suelta, como si viniera del disco, y en esta máquina casi todas estaban en
[memoria](pagina-y-buffer-pool.md) (lectura de la base). El `cost` ordena planes según un modelo de la
máquina; no es tiempo. Por eso se mide antes y después.

## Un plan que cambia solo

El plan puede cambiar sin que nadie toque la consulta: alcanza con que se actualicen las estadísticas.
Clerk, un servicio de autenticación, contó el caso de febrero de 2026. Una columna tenía 99,9996 % de
nulos. Un `ANALYZE` automático tomó una muestra donde solo había nulos y concluyó que lo eran el 100 %.
El plan nuevo esperaba cero filas y encontró más de 17.000. Más del 95 % del tráfico recibió el error
429 durante unos 90 minutos.

El servicio volvió al correr `ANALYZE` a mano. Después ampliaron la muestra y reescribieron la consulta
para no depender de ella. Un plan que cambia solo equivale, en infraestructura, a un cambio de
configuración que nadie desplegó (lectura de la base): conviene registrar los planes en producción. En
PostgreSQL lo hace `auto_explain`, que guarda en el log el plan de cada consulta que pasa cierto tiempo.

## Encontrar el paso donde se equivoca

El método es lectura de la base, armado con las fuentes de arriba:

1. Corré `EXPLAIN (ANALYZE, BUFFERS)` y compará `rows` estimado con real, empezando por las hojas del plan.
   Si un paso dice `loops=10000`, sus filas son por vuelta.
2. Quedate con el primer paso donde difieren por diez veces o más. Lo de arriba hereda ese error.
3. Según qué haya ahí:
   - Tabla recién cargada o muy cambiada: `ANALYZE`.
   - Valor raro en una columna muy despareja: ampliá la muestra con `ALTER TABLE … SET STATISTICS`.
   - Varias condiciones sobre columnas relacionadas: `CREATE STATISTICS`.
   - Un join: no hay arreglo declarativo. Reescribí la consulta, guardá el paso intermedio en una tabla
     temporal y analizala, o agregá un índice que haga tolerable el error.
4. Fijá el plan a mano solo como último recurso: deja de adaptarse cuando los datos cambian.

El experimento de Leis mejoró al sacar solo los nested loops sin índice. No es motivo para poner
`enable_nestloop = off` en producción: ese ajuste desalienta también los que usan índice, justo los que
hacen rápida a la aplicación.

## Palabras que se pisan

- **Columnas correlacionadas**: una depende de la otra. La columna `correlation` de `pg_stats` mide otra
  cosa, si el orden de los valores coincide con el orden en disco. Y una
  [subconsulta correlacionada](../SQL/subconsultas-y-cte.md) es una que usa valores de la consulta de afuera.
- **Optimizador y ejecutor**: el primero elige el plan; el segundo lo corre, como cuenta
  [ejecución vectorizada](ejecucion-vectorizada.md).

El paper de Leis y otros se lee bien: conviene mirar la figura 3, donde el error crece con cada join. La
página de ejemplos de estadísticas multivariadas de PostgreSQL se puede repetir en cinco minutos.
