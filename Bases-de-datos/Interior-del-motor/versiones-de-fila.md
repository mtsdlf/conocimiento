---
resumen: >-
  Con versiones de fila (MVCC), modificar una fila crea una versión nueva y conserva la anterior para
  quien ya estaba leyendo; así leer no bloquea a escribir, a cambio de limpiar lo que ya nadie ve.
estado: vigente
estabilidad: estable
fuentes:
  - "PostgreSQL Documentation, Routine Vacuuming: https://www.postgresql.org/docs/current/routine-vacuuming.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, Database Page Layout (cabecera de fila, xmin y xmax): https://www.postgresql.org/docs/current/storage-page-layout.html"
  - "PostgreSQL Documentation, Heap-Only Tuples: https://www.postgresql.org/docs/current/storage-hot.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, TRUNCATE (notas): https://www.postgresql.org/docs/current/sql-truncate.html"
  - "MySQL 8.0 Reference Manual, InnoDB Multi-Versioning: https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/innodb-multi-versioning.html (párrafos pertinentes)"
  - "Wu y otros, An Empirical Evaluation of In-Memory Multi-Version Concurrency Control (PVLDB 10(7), 2017), párrafos pertinentes: https://www.vldb.org/pvldb/vol10/p781-Wu.pdf"
  - "Pavlo y Zhang, The Part of PostgreSQL We Hate the Most (2023), publicado para OtterTune, que vendía ajuste de bases: https://www.cs.cmu.edu/~pavlo/blog/2023/04/the-part-of-postgresql-we-hate-the-most.html"
  - "Mailchimp, What We Learned from the Recent Mandrill Outage (2019): https://mailchimp.com/what-we-learned-from-the-recent-mandrill-outage/ (párrafos pertinentes)"
  - "AWS, bloqueos de vacuum en RDS (proveedor; párrafos pertinentes): https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Autovacuum_Monitoring.Resolving_Identifiableblockers.html"
  - "Medición propia en PostgreSQL 18.4, 2026-12-26"
  - "Bases-de-datos/.investigacion/interior-del-motor.md (sección 5)"
aliases: [MVCC, multiversion concurrency control, vacuum, autovacuum, bloat, hinchazón de tabla, undo log, HOT, wraparound, versión muerta, dead tuple]
creado: 2026-12-26
revisado: 2026-12-27
---

# Versiones de fila

Con versiones de fila (MVCC), modificar una fila crea una versión nueva y conserva la anterior para
quien ya estaba leyendo; así leer no bloquea a escribir, a cambio de limpiar lo que ya nadie ve.

Qué ve cada transacción según su nivel está en [nivel de aislamiento](../Transacciones/nivel-de-aislamiento.md).
Acá se explica con qué lo logra el motor y qué trabajo le deja a quien lo opera. MVCC son las siglas de
*multiversion concurrency control*.

## Dos sesiones ven dos filas distintas

En PostgreSQL cada versión lleva dos marcas ocultas: `xmin`, el número de la transacción que la creó, y
`xmax`, el de la que la borró o reemplazó. Un `UPDATE` no pisa la fila. Escribe otra y le pone `xmax` a la
anterior. Cada sesión tiene un **snapshot**, la lista de qué transacciones cuentan como terminadas para
ella, y con las marcas decide qué versión le toca.

En una prueba propia, una sesión abrió una transacción con `REPEATABLE READ` y otra cambió el monto de 100
a 80. Las dos consultaron al mismo tiempo:

| Sesión | Lugar (`ctid`) | `xmin` | `xmax` | Monto |
|---|---|---|---|---|
| La vieja | (0,1) | 801 | 802 | 100 |
| La nueva | (0,2) | 802 | 0 | 80 |

Son dos filas en la misma [página](pagina-y-buffer-pool.md). La primera deja de hacer falta cuando termina
la sesión vieja. Hasta entonces «the row version must not be deleted while it is still potentially visible
to other transactions».

## Dónde se guarda la versión vieja

- **En la tabla.** PostgreSQL agrega la versión nueva como otra fila. La tabla junta filas muertas y los
  índices, entradas que apuntan a ellas.
- **Aparte.** InnoDB, el motor de MySQL, modifica la fila en su lugar y guarda en el **undo log** lo
  necesario para reconstruir la anterior. La tabla queda limpia; quien necesita una versión vieja la
  rearma, y ese registro también hay que vaciarlo.

> [!IMPORTANT]
> **Cuál de los dos es mejor.** Pavlo y Zhang sostienen que la versión de PostgreSQL «is the worst among
> the other widely used relational DBMSs». Lo publicaron para una empresa que vendía ajuste de bases. Wu y
> otros, con Pavlo entre los autores, compararon los diseños en un motor en memoria, y de los esquemas
> para guardar versiones dicen que «none of them achieve optimal performance for either workload type»:
> agregar filas rindió mejor en recorridos grandes, y guardar solo la diferencia, con filas anchas y pocos
> campos cambiados. El salto de ese resultado a las bases en disco es del blog, no del paper.

## La limpieza libera lugar, pero no achica el archivo

En PostgreSQL la limpieza se llama `VACUUM`, y un proceso (*autovacuum*) la lanza cuando una tabla junta
bastantes filas muertas. Marca su lugar como reutilizable. Salvo por páginas vacías al final, no devuelve
espacio al sistema operativo.

Medido sobre una tabla de un millón de saldos:

| Paso | Tamaño |
|---|---|
| Recién cargada | 96 MB |
| `UPDATE` de todas las filas | 193 MB |
| `VACUUM` | 193 MB |
| Otro `UPDATE` de todas | 193 MB: reutilizó el lugar |

Sin limpiar entre los dos `UPDATE`, llegó a 289 MB. Que la tabla ocupe más que sus datos es normal; la
documentación habla de «steady-state usage of disk space». El problema es que siga creciendo. Para
achicarla hay que reescribirla con `VACUUM FULL`, que la bloquea entera mientras trabaja.

## Un cambio chico puede salir barato

Si la versión nueva entra en la misma página y ninguna columna indexada cambió, PostgreSQL no agrega
entradas a los índices (los BRIN, que resumen rangos de páginas, no cuentan para esa condición). La optimización se llama HOT (*heap-only tuple*). En la prueba anterior los HOT
fueron cero, porque las páginas estaban llenas. Dejar lugar libre en cada página (`fillfactor`) los
favorece en tablas que se actualizan mucho, y un índice sobre una columna que cambia todo el tiempo los
impide.

`n_tup_hot_upd` contra `n_tup_upd`, en `pg_stat_all_tables`, dice cuántos lo aprovechan. Entre los
clientes de OtterTune era «roughly 46%» en promedio, según Pavlo y Zhang.

## Una transacción olvidada frena la limpieza de todos

La limpieza solo puede borrar lo que ningún snapshot vivo necesita. Una sola transacción vieja alcanza para
retener las versiones de todas las tablas, aunque nunca las haya mirado. En la prueba, con una sesión
abierta desde antes del `UPDATE`, `VACUUM` informó:

```
tuples: 0 removed, 2000000 remain, 1000000 are dead but not yet removable
```

Si una tabla crece o `n_dead_tup` no baja aunque `last_autovacuum` sea reciente, buscá quién retiene:

1. **Transacciones largas**, incluidas las que quedaron abiertas sin hacer nada: `age(backend_xid)` y
   `age(backend_xmin)` en `pg_stat_activity`. Mirá las dos, porque una puede venir vacía.
2. **Slots de replicación** abandonados: `age(xmin)` y `age(catalog_xmin)` en `pg_replication_slots`. Son
   los mismos que [retienen WAL](registro-de-escrituras.md).
3. **Transacciones preparadas** que nadie cerró: `pg_prepared_xacts`.
4. **Una réplica con consultas largas** y `hot_standby_feedback` encendido.

En InnoDB pasa algo parecido: una transacción larga, aunque solo lea, impide vaciar el undo, que «may grow
too big, filling up the undo tablespace». Por eso un reporte de una hora conviene correrlo en otra copia y
no en la base de la aplicación.

## Cuando se acaban los números de transacción

En PostgreSQL los números de transacción tienen 32 bits, unos 4000 millones de valores, y dan la vuelta.
Para cada transacción la mitad cuenta como pasado, así que el margen real es de unos 2000 millones. La
limpieza marca como «congeladas» las filas viejas para que el número deje de importar. Si no llega a tiempo,
la base rechaza escrituras antes de perder datos: con menos de tres millones por delante, responde
«database is not accepting commands that assign new transaction IDs».

Mandrill, un servicio de correo, llegó ahí en febrero de 2019 y estuvo degradado más de 40 horas. La
estimación más larga para terminar la limpieza fue de 40 días. Tres meses antes habían visto que iban
por la mitad del límite, y el monitoreo quedó en el backlog.

Conviene alertar sobre `age(datfrozenxid)` en `pg_database` mucho antes. Si ya pasó, la documentación indica
resolver las transacciones preparadas, cerrar las viejas, borrar slots viejos y correr `VACUUM` común; ni
`FULL` ni `FREEZE`.

## Limpiar más seguido, no apagar la limpieza

No apagues la limpieza automática porque «molesta»: hacé que corra más seguido en las tablas que más
cambian, así cada pasada es corta (lectura de la base). Para vaciar una tabla entera usá `TRUNCATE`, que
no deja filas muertas. Bloquea la tabla, y quien lea con un snapshot anterior la ve vacía.

Hay dos distinciones útiles:

- `VACUUM` recupera espacio; `ANALYZE` actualiza las estadísticas del
  [optimizador](optimizador-de-consultas.md).
- Las versiones de fila duran lo que dura una lectura. Las de una
  [tabla abierta](../../Ingenieria-de-datos/Tablas-abiertas/formato-de-tabla.md) se conservan para consultar
  el pasado. Y la historia de negocio, como la dirección anterior de un cliente, es de
  [modelado dimensional](../../Datos/Modelado-y-almacenamiento/modelado-dimensional.md).

La página «Routine Vacuuming» de PostgreSQL vale la lectura completa. Conviene fijarse en la parte de
*wraparound*, con las consultas para medir cuánto falta.
