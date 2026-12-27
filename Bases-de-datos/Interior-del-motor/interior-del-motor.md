---
resumen: >-
  El interior del motor es cómo una base de datos guarda, protege y busca los datos por dentro:
  páginas e índices en el almacenamiento, registro de escrituras y versiones de fila en las
  transacciones, y un optimizador y un ejecutor para las consultas.
estado: vigente
estabilidad: estable
fuentes:
  - "Hellerstein, Stonebraker y Hamilton, Architecture of a Database System (2007), §5.1 y 5.2: https://courses.cs.washington.edu/courses/cse544/20wi/papers/DBArchitecture.pdf"
  - "PostgreSQL Documentation, 28.3 Write-Ahead Logging: https://www.postgresql.org/docs/current/wal-intro.html"
  - "PostgreSQL Documentation, Routine Vacuuming (párrafos pertinentes): https://www.postgresql.org/docs/current/routine-vacuuming.html"
  - "PostgreSQL Documentation, Planner/Optimizer (párrafos pertinentes): https://www.postgresql.org/docs/current/planner-optimizer.html"
  - "Bases-de-datos/.investigacion/interior-del-motor.md"
aliases: [internals, database internals, motor de almacenamiento, storage engine, arquitectura de una base de datos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Interior del motor

El interior del motor es cómo una base de datos guarda, protege y busca los datos por dentro:
páginas e índices en el almacenamiento, registro de escrituras y versiones de fila en las
transacciones, y un optimizador y un ejecutor para las consultas.

Para escribir SQL no hace falta saber nada de esto. Hace falta cuando la base se comporta de una forma
que el SQL no explica: un disco que se llena sin datos nuevos, una consulta que ayer tardaba
milisegundos y hoy minutos, una tabla que crece aunque nadie inserte. También sirve para entender una
plataforma de datos, porque [sus piezas](../../Ingenieria-de-datos/ingenieria-de-datos.md) repiten
estos mecanismos con los archivos a la vista.

La vertical llega hasta una sola máquina. Qué cambia con varias está en
[replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md) y
[particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md).

## Qué pasa por dentro cuando se cambia un pedido

El mismo `UPDATE` atraviesa las tres partes del motor. El ejemplo sigue a PostgreSQL:

1. El **optimizador** decide cómo encontrar el pedido: recorrer la tabla o usar un índice.
2. El **ejecutor** corre ese plan. Baja por el **árbol B** y llega a la página de la fila.
3. La página se busca en el **buffer pool**, la caché en memoria. Si no está, se lee del disco.
4. El motor no pisa la fila: escribe una **versión** nueva y deja la vieja para quien todavía la lee.
5. El cambio se anota en el **registro de escrituras**. Con el registro en disco, el `COMMIT` responde.
6. La página modificada baja al disco más tarde, y una limpieza borra la versión vieja cuando ya nadie
   la necesita.

```mermaid
flowchart LR
  O[Optimizador] -->|entrega el plan a| E[Ejecutor]
  E -->|busca filas con| I[Árbol B o LSM]
  E -->|pide páginas a| B[Buffer pool]
  I -->|está hecho de páginas en| B
  E -->|anota cada cambio en| W[Registro de escrituras]
  W -->|debe llegar al disco antes que| B
  V[Limpieza de versiones] -->|libera espacio en| B
  V -->|se frena si alguien lee versiones viejas con| E
```

Casi todo el diseño sale de una asimetría: escribir en orden al final de un archivo cuesta menos que
escribir páginas sueltas. El registro la usa para responder rápido y el árbol LSM, para todo el
almacenamiento. El precio es siempre el mismo: queda trabajo para después, que alguien tiene que hacer
en segundo plano (lectura de la base).

## Almacenamiento: dónde están los datos

- [Página y buffer pool](pagina-y-buffer-pool.md) — por qué la base lee bloques de tamaño fijo y no
  filas, y cómo decide cuáles tener en memoria.
- [Árbol B](arbol-b.md) — el índice ordenado que encuentra una fila entre millones leyendo tres o cuatro
  páginas.
- [Árbol LSM](arbol-lsm.md) — la alternativa que junta escrituras en memoria, las baja en orden y las
  fusiona después.

## Transacciones: qué pasa si se corta la luz o escriben dos a la vez

- [Registro de escrituras](registro-de-escrituras.md) — el WAL: anotar antes de modificar, para
  recuperarse de una caída o volver a un momento elegido.
- [Versiones de fila](versiones-de-fila.md) — MVCC por dentro: cómo leer sin bloquear, y la limpieza que
  exige.

Lo que promete una transacción a quien la usa está en [Transacciones](../Transacciones/transacciones.md).
Estas dos notas explican con qué se cumple.

## Consultas: cómo se llega del SQL a las filas

- [Optimizador de consultas](optimizador-de-consultas.md) — cómo se elige el plan con estadísticas, por
  qué se equivoca y cómo se corrige.
- [Ejecución vectorizada](ejecucion-vectorizada.md) — las tres formas de correr un plan: fila por fila,
  por lotes de columnas o con código compilado.

La división en almacenamiento, transacciones y consultas es la habitual del campo, y la que usan
Hellerstein, Stonebraker y Hamilton.

## Por dónde empezar cuando algo anda mal

| Lo que se ve | Dónde mirar |
|---|---|
| El disco se llena y las tablas no crecieron | [Registro de escrituras](registro-de-escrituras.md): un archivado que falla o una réplica atrasada con slot (la marca de hasta dónde leyó) retienen segmentos |
| La tabla ocupa mucho más que sus datos | [Versiones de fila](versiones-de-fila.md): una transacción vieja frena la limpieza |
| Una consulta cambió de velocidad sin que cambie el SQL | [Optimizador de consultas](optimizador-de-consultas.md): cambió el plan |
| Todo se puso lento al crecer la base | [Página y buffer pool](pagina-y-buffer-pool.md): lo que se usa ya no entra en memoria |
| Las inserciones se frenan cada vez más | [Árbol B](arbol-b.md) si las claves son aleatorias; [árbol LSM](arbol-lsm.md) si la fusión se atrasó |
| Un reporte tarda aunque lea pocas columnas | [Ejecución vectorizada](ejecucion-vectorizada.md) y [OLTP y OLAP](../../Datos/Modelado-y-almacenamiento/oltp-y-olap.md) |

## En qué orden leer

Primero [página y buffer pool](pagina-y-buffer-pool.md), porque las demás hablan de páginas. Siguen
[registro de escrituras](registro-de-escrituras.md), [árbol B](arbol-b.md) y
[versiones de fila](versiones-de-fila.md), que juntas explican una base relacional común. Después
[árbol LSM](arbol-lsm.md), por contraste. [Optimizador](optimizador-de-consultas.md) y
[ejecución vectorizada](ejecucion-vectorizada.md) se pueden leer aparte, con
[índice](../SQL/indice.md) antes para saber leer un plan.

El mapa clásico del tema es *Architecture of a Database System*, de Hellerstein, Stonebraker y Hamilton
(2007). Conviene leer el capítulo de almacenamiento y fijarse en por qué una base no quiere que el
sistema operativo le maneje la memoria.
