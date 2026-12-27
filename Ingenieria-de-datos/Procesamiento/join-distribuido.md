---
resumen: >-
  Un join distribuido une dos tablas repartidas entre máquinas; para que las filas que coinciden se
  encuentren, copia la tabla chica a todas las máquinas o redistribuye las dos por la clave del join.
estado: vigente
estabilidad: estable
fuentes:
  - "Blanas y otros, A Comparison of Join Algorithms for Log Processing in MapReduce (SIGMOD 2010), secciones 3 y 4 y árbol de decisión, pasajes: https://pages.cs.wisc.edu/~jignesh/publ/hadoopjoin.pdf"
  - "Trino, Cost-based optimizations: https://trino.io/docs/current/optimizer/cost-based-optimizations.html"
  - "Trino, Dynamic filtering, primera parte: https://trino.io/docs/current/admin/dynamic-filtering.html"
  - "Apache Spark, SQL Performance Tuning, secciones de joins: https://spark.apache.org/docs/latest/sql-performance-tuning.html"
  - "Apache Spark, Join Hints: https://spark.apache.org/docs/latest/sql-ref-syntax-qry-select-hints.html"
  - "Apache Spark, código de joins.scala, etiqueta v4.3.0, pasajes: https://github.com/apache/spark/blob/v4.3.0/sql/catalyst/src/main/scala/org/apache/spark/sql/catalyst/optimizer/joins.scala"
  - "Apache Flink, Adaptive Batch Execution, sección Adaptive Broadcast Join: https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/adaptive_batch/"
  - "Zaharia y otros, Resilient Distributed Datasets (NSDI 2012), secciones 4 y 5, pasajes: https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf"
  - "Ingenieria-de-datos/.investigacion/procesamiento.md (sección 3)"
aliases: [distributed join, broadcast join, join por difusión, shuffle join, join particionado, sort-merge join, unión distribuida]
creado: 2026-12-26
revisado: 2026-12-27
---

# Join distribuido

Un join distribuido une dos tablas repartidas entre máquinas; para que las filas que coinciden se
encuentren, copia la tabla chica a todas las máquinas o redistribuye las dos por la clave del join.

Qué filas devuelve cada tipo de [join](../../Bases-de-datos/SQL/join.md) es igual que en una sola
base. Lo que cambia es el costo: la venta del cliente 42 puede estar en una máquina y la ficha del
cliente 42 en otra, y alguna de las dos tiene que viajar.

## Difundir la chica o redistribuir las dos

**Difundir** (*broadcast*): cada máquina recibe la tabla chica entera y arma con ella una tabla de hash en
memoria, que encuentra una fila por su clave. Después recorre su pedazo de la grande y busca la pareja de cada
fila. La grande no se mueve.

**Redistribuir**: las dos tablas pasan por un [shuffle](ejecucion-distribuida.md), con el mismo hash
sobre la clave del join. El cliente 42 cae en la misma partición de los dos lados, y cada máquina une
solo sus particiones.

```mermaid
flowchart LR
  subgraph D[Difundir]
    C1[(Clientes)] -->|copia entera a| M1[Máquina 1: ventas A]
    C1 -->|copia entera a| M2[Máquina 2: ventas B]
  end
  subgraph S[Redistribuir]
    V[(Ventas)] -->|claves pares a| P1[Tarea 1]
    V -->|claves impares a| P2[Tarea 2]
    C2[(Clientes)] -->|claves pares a| P1
    C2 -->|claves impares a| P2
  end
```

La tabla que se carga en el hash se llama lado de **construcción**; la que se recorre buscando, lado de
**sondeo**. Conviene construir con la chica. La documentación de Trino, un motor de consultas SQL, resume el
equilibrio: los joins redistribuidos «can be much slower than broadcast joins, but they allow much larger
joins overall». Para difundir, el lado de construcción tiene que entrar en la memoria de cada nodo **después
de filtrar**.

Tras redistribuir quedan dos formas de unir dentro de cada partición: armar un hash con un lado, u
ordenar los dos y recorrerlos juntos (*sort-merge*). Ordenar cuesta más trabajo, pero depende menos de
que un lado entre en memoria (lectura de la base, sin una fuente que las compare). Esos algoritmos se
explican en el [optimizador de consultas](../../Bases-de-datos/Interior-del-motor/optimizador-de-consultas.md).

## La cuenta que decide

Difundir mueve el tamaño de la chica por la cantidad de nodos. Redistribuir mueve, a lo sumo, la suma de
las dos. Con 100 nodos y una tabla de ventas de 500 GB:

| Tabla de clientes | Difundir mueve | Redistribuir mueve | Conviene |
|---|---|---|---|
| 50 MB | 50 MB × 100 = 5 GB | unos 500 GB | difundir |
| 2 GB | 2 GB × 100 = 200 GB | unos 502 GB | difundir, si 2 GB más el hash entran en cada nodo |
| 20 GB | 20 GB × 100 = 2.000 GB | unos 520 GB | redistribuir |

Son cuentas de la base, hechas a mano y sin medir. La regla es la de Blanas y otros (2010): difundir si
mandar la chica a cada nodo cuesta menos que transferir las dos. Además de la red cuenta la memoria. En la
segunda fila, difundir conviene por tráfico, pero cada máquina tiene que guardar la tabla entera. Una
tabla comprimida en disco ocupa bastante más cuando se descomprime y se arma el hash (lectura de la base).

Los motores eligen solos, de dos maneras. Spark, un motor distribuido, difunde por debajo de un umbral
de tamaño. Trino compara costos y usa un tamaño como tope de la tabla difundida. Los dos números son
valores de fábrica, no recomendaciones, y están en la [ficha de motores](motores-de-procesamiento.md).

## Qué lado se puede copiar según el tipo de join

Un `LEFT JOIN` conserva todas las filas de la izquierda. Si se copiara la izquierda a 100 nodos, cada
nodo encontraría pareja solo para algunas y ninguno sabría cuáles quedaron sin pareja en todos los
demás. Por eso **no se difunde el lado que se conserva**. Las reglas de Spark, en su código:

| Tipo | ¿Se puede difundir la izquierda? | ¿Y la derecha? |
|---|---|---|
| inner | sí | sí |
| left outer | no | sí |
| right outer | sí | no |
| full outer | no | no |

La explicación del porqué es lectura de la base. Con esas reglas, un `clientes LEFT JOIN ventas`, con
clientes chica, obliga a redistribuir aunque clientes entre en memoria. Si no hacen falta los clientes sin
ventas, un inner join permite difundir.

## Mover menos, o no mover

- **Filtrar y elegir columnas antes de unir.** Lo que cuenta es el tamaño después del filtro.
- **Filtros dinámicos.** El motor lee primero la dimensión (la tabla que describe, como clientes) ya filtrada, junta las claves que quedaron y las usa para saltear datos de la tabla grande al leerla. Unir ventas con «clientes de Uruguay» deja de leer casi todas las ventas si los archivos permiten saltear por esa clave, lo que depende del [formato columnar](../Tablas-abiertas/formato-columnar.md) y del diseño físico.
- **Guardar las dos tablas ya repartidas por la clave.** Si las dos tienen el mismo reparto en disco, las filas que coinciden ya están en particiones correspondientes y el join no necesita shuffle, si el motor lo soporta y está configurado para aprovecharlo. Se paga al escribir y ata las dos tablas a un mismo diseño, así que rinde cuando ese join se repite mucho (lectura de la base).

## Cuando el motor estima mal

La elección depende de una estimación de tamaño, hecha con estadísticas que pueden faltar o estar
viejas. Los dos errores cuestan distinto:

- **Cree chica una tabla grande.** La difunde y se queda sin memoria. La documentación de Flink, otro motor, lo advierte: el trabajo «may fail due to an Out of Memory error». A veces no llega a fallar por memoria y vence el plazo para difundir.
- **Cree grande una tabla chica.** Redistribuye las dos. Termina bien, tarda más y no avisa.

La [ejecución adaptativa](ejecucion-distribuida.md) corrige parte del segundo caso: si tras el shuffle un
lado resultó chico, lo difunde. La documentación de Spark aclara que es menos eficiente que haberlo
planeado así, porque el shuffle ya se hizo.

El diagnóstico empieza por el plan:

1. Pedí el plan con `EXPLAIN` y buscá qué join eligió y cuántos intercambios de datos tiene. En Spark, `BroadcastHashJoin` indica difusión, `SortMergeJoin` redistribución y `Exchange` marca un movimiento de datos.
2. Compará el tamaño estimado de cada lado con el real, después de los filtros.
3. Si difieren mucho, actualizá las estadísticas antes de forzar nada.
4. Contá las filas que salen. Si salen más que las de la tabla de hechos (ventas, en el ejemplo), la dimensión tiene la clave repetida y el join multiplica filas. Ese error también cambia los números.
5. Si una tarea carga con casi todo, es [sesgo de datos](sesgo-de-datos.md), y ahí están los remedios.

Se puede forzar la estrategia con una indicación (*hint*) en la consulta. Resuelve el problema de hoy,
pero queda fija mientras la tabla crece: la que hoy ocupa 50 MB puede ocupar 5 GB en dos años. Si se usa,
conviene anotar el tamaño que la justificó (lectura de la base).

## Medir los dos lados y después elegir

1. Filtrá primero y medí el tamaño de cada lado.
2. Si un lado entra cómodo en la memoria de cada nodo y el tipo de join lo permite, difundilo.
3. Si los dos son grandes, redistribuí y vigilá el sesgo.
4. Si ese mismo join corre muchas veces por día, considerá guardar las tablas repartidas por la clave.

## `UNION` y la variable difundida no son un join distribuido

`UNION`, en SQL, apila las filas de dos consultas; no busca parejas. Un *broadcast join* tampoco es una
variable difundida: la segunda es una herramienta de programación para copiar cualquier valor a todos
los nodos, y el join la puede usar por dentro o no (lectura de la base).

La sección «Join distribution selection» de la documentación de Trino define las dos estrategias en una
pantalla. El árbol de decisión de Blanas y otros (2010) sigue sirviendo como razonamiento, aunque midió
sobre MapReduce.
