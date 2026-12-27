---
resumen: >-
  Hay sesgo de datos cuando el trabajo se reparte de forma tan despareja que unas pocas tareas cargan
  con mucho más que las demás; como la etapa espera a la última, todo el cálculo tarda lo que tarda
  la peor.
estado: vigente
estabilidad: estable
fuentes:
  - "DeWitt, Naughton, Schneider y Seshadri, Practical Skew Handling in Parallel Joins (VLDB 1992), resumen, sección 2 y trabajos relacionados: https://www.vldb.org/conf/1992/P027.PDF"
  - "Kwon y otros, SkewTune (SIGMOD 2012), abstract e introducción: https://homes.cs.washington.edu/~magda/papers/kwon-sigmod12.pdf"
  - "Apache Spark, SQL Performance Tuning, sección Optimizing Skew Join: https://spark.apache.org/docs/latest/sql-performance-tuning.html"
  - "Apache Spark, código de OptimizeSkewedJoin, etiqueta v4.3.0, pasajes: https://github.com/apache/spark/blob/v4.3.0/sql/core/src/main/scala/org/apache/spark/sql/execution/adaptive/OptimizeSkewedJoin.scala"
  - "Apache Spark, NULL Semantics, pasajes: https://spark.apache.org/docs/latest/sql-ref-null-semantics.html"
  - "Apache Flink, Performance Tuning de Table API, secciones de mini-batch, local-global y split distinct: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/table/tuning/"
  - "Apache Flink, Adaptive Batch Execution, pasajes: https://nightlies.apache.org/flink/flink-docs-stable/docs/deployment/adaptive_batch/"
  - "AWS, EMR Best Practices, Data Skew: https://aws.github.io/aws-emr-best-practices/docs/bestpractices/Applications/Spark/data_skew/"
  - "Office for National Statistics (Reino Unido), Salted Joins, pasajes: https://best-practice-and-impact.github.io/ons-spark/spark-concepts/salted-joins.html"
  - "Google, SRE Book, cap. 25 Data Processing Pipelines, pasajes: https://sre.google/sre-book/data-processing-pipelines/"
  - "van Renen y otros, Why TPC Is Not Enough (PVLDB 17(11), 2024), secciones 1 a 3.1 y partes de 3 a 5; autores de AWS: https://vldb.org/pvldb/vol17/p3694-saxena.pdf"
  - "Ingenieria-de-datos/.investigacion/procesamiento.md (sección 2)"
aliases: [data skew, skew, sesgo de partición, clave caliente, hot key, salting, salado de claves]
creado: 2026-12-26
revisado: 2026-12-27
---

# Sesgo de datos

Hay sesgo de datos cuando el trabajo se reparte de forma tan despareja que unas pocas tareas cargan
con mucho más que las demás; como la etapa espera a la última, todo el cálculo tarda lo que tarda
la peor.

Es la explicación más común de un trabajo con 199 de 200 tareas listas y una que no termina
(lectura de la base). El libro de SRE de Google lo cuenta con un reparto por cliente: si el cliente no se puede
partir, el tiempo total queda «capped to the runtime of the largest customer».

## Una clave no se puede partir

Para agrupar o unir, el [shuffle](ejecucion-distribuida.md) calcula el hash de la clave (un número que es
siempre el mismo para el mismo valor) y manda todas sus filas a la misma partición. Una tarea procesa esa
partición, en un solo núcleo. El hash reparte bien las claves, pero no las filas: si una clave tiene millones,
van todas juntas.

Un ejemplo con números. Se agrupan 100 millones de ventas por cliente en 200 particiones. Hay
100.000 clientes con 900 ventas cada uno y uno, `c0`, con 10 millones.

| Reparto | Mediana por partición | Partición más cargada | Relación |
|---|---|---|---|
| 200 particiones | 450.000 filas | 10.452.700 | 23 veces |
| 2.000 particiones | 45.000 filas | 10.040.500 | 223 veces |
| 200 particiones, `c0` partida en 50 | 456.750 filas | 1.064.400 | 2,3 veces |

Es una simulación propia del reparto, con un hash CRC32; cuenta filas y no mide tiempos. Multiplicar
las particiones por diez casi no alivió a la peor: separó a los clientes que compartían partición con
`c0`, pero `c0` quedó entera. Partir la clave sí la alivió.

## Confirmarlo antes de tocar nada

1. **Mirá la etapa lenta y compará el máximo con la mediana** en bytes o filas leídas por tarea. Si el máximo es muchas veces mayor, hay sesgo. Si los bytes son parejos y solo cambia el tiempo, sospechá de una máquina lenta. Si no avanza nada, la tarea está colgada: espera un bloqueo o una llamada externa, y se busca como explica [ejecución distribuida](ejecucion-distribuida.md).
2. **Contá filas por clave**, sin descartar los nulos:

   ```sql
   SELECT cliente, count(*) AS filas
   FROM ventas GROUP BY cliente
   ORDER BY filas DESC LIMIT 20;
   ```

3. **Buscá valores de relleno** entre los primeros: `NULL`, `0`, `-1`, `'desconocido'`. Son registros sin cliente, amontonados bajo una misma clave.
4. **Si las entradas son parejas y la salida explota**, el sesgo está en el producto del join: una clave repetida de los dos lados multiplica filas. DeWitt y otros (1992) lo distinguen del sesgo de redistribución. Se arregla corrigiendo la condición o los duplicados.

## Los remedios, del más barato al más invasivo

**Sacar las filas que no aportan.** En SQL, `NULL = NULL` no es verdadero, así que en un inner join las
filas con clave nula nunca cruzan: se filtran antes. En un left join hay que conservarlas, y se pueden
procesar aparte y agregar al final.

**Resumir antes de repartir.** Una suma o un conteo se calcula primero en cada tarea de origen, y del
cliente `c0` viaja una fila por tarea en lugar de millones. La documentación de Flink, un motor de flujos,
lo propone para el sesgo con el nombre de agregación local y global, y exige juntar eventos en tandas
chicas: se procesan más por segundo, pero cada resultado tarda más. Con `count(DISTINCT …)` no alcanza;
ahí se reparte además por el hash del valor distinto.

**Evitar el shuffle.** Si el sesgo aparece en un join y la otra tabla es chica, conviene copiarla a
todas las máquinas. La grande no se redistribuye y no se forma la partición pesada. Cuándo se puede,
en [join distribuido](join-distribuido.md).

**Dejar que el motor divida la partición.** La [ejecución adaptativa](ejecucion-distribuida.md) ve el
tamaño real de cada partición tras el shuffle. Si una es sesgada, la corta en trozos y replica la parte
correspondiente del otro lado del join. Tiene tres límites:

- Hay umbrales. En Spark, un motor distribuido, la partición tiene que superar un múltiplo de la mediana y también un tamaño absoluto, así que un sesgo de pocos megabytes no lo dispara. Los valores están en la [ficha de motores](motores-de-procesamiento.md).
- Depende del tipo de join. Solo se puede replicar un lado si eso no inventa filas sin pareja. En un full outer join no se puede con ninguno.
- En Spark está definida para joins. Que no cubra agregaciones ni ventanas es lectura de la base: la documentación no lo dice con esas palabras.

**Salar la clave** (*salting*). Se le agrega a la clave un número, la sal, para que deje de ser una
sola. En una agregación se hace en dos pasos; acá `venta_id` es un entero:

```sql
WITH parcial AS (
  SELECT cliente, venta_id % 8 AS sal,
         sum(importe) AS s, count(*) AS n
  FROM ventas
  GROUP BY 1, 2
)
SELECT cliente, sum(s), sum(n)
FROM parcial
GROUP BY cliente;
```

El primer paso reparte a `c0` en ocho grupos; el segundo junta ocho filas. Con 100.000 filas de prueba y
90 % en una clave, dio lo mismo que la consulta directa (ejecutado en SQLite, que comprueba el resultado y
no la velocidad). Los promedios parciales no se pueden promediar; por eso se llevan la suma y el conteo.

En un join, la tabla grande recibe la sal y la chica se copia una vez por cada valor posible,
para que toda fila encuentre a su pareja. Con ocho valores, la chica se multiplica por ocho. Por eso
conviene salar solo las claves pesadas y unir los resultados. La guía de AWS advierte que salar todas
termina «creating numerous tiny tasks for non-skewed keys».

> [!WARNING]
> Una sal al azar cambia si la tarea se reintenta. Si parte de la salida ya se había leído, el
> reintento puede repartir distinto. Por eso conviene calcularla con otra columna de la fila, como el
> número de venta del ejemplo (lectura de la base).

## Lo que no ayuda

- **Más máquinas.** La partición pesada sigue en un solo núcleo.
- **Ejecución especulativa.** Las copias «execute the same code on the same data and therefore do not complete in any less time» (Kwon y otros, 2012).
- **Redistribuir antes del join.** El join vuelve a repartir por su clave y el sesgo reaparece.
- **Matar el trabajo y relanzarlo.** Sin un punto guardado, se pierde lo hecho y se llega a la misma tarea.

Las funciones de ventana son el caso difícil. `OVER (PARTITION BY cliente ORDER BY fecha)` necesita
todas las filas del cliente en orden, y la sal rompe ese orden. Queda acotar la ventana, por ejemplo
partiéndola por mes si la pregunta lo admite, o tratar aparte la clave pesada (lectura de la base).

## Cómo elegir el remedio

Se empieza por los datos: nulos, valores de relleno y duplicados. Después se mira la operación. En una
agregación, resumir antes; en un join con una tabla chica, difundirla; en un join de dos grandes, la
división automática. La sal queda para cuando nada de eso alcanza, porque complica la consulta y hay
que mantenerla.

> [!IMPORTANT]
> **Cuánto preocuparse por adelantado.** DeWitt y otros (1992) decían que había «little or no empirical
> evidence that extreme degrees of skew occur commonly in practice» y que no convenía encarecer el caso
> normal. Con datos de una flota real, van Renen y otros (2024) reportan sesgo alto y colas largas
> «in essentially all dimensions». No miden lo mismo: los primeros hablan de joins extremos y los segundos, de
> la carga completa de un warehouse. Las dos lecturas apoyan medir primero y corregir donde aparece
> (lectura de la base).

## Otros sesgos y otras claves calientes

- Los [sesgos estadísticos](../../Datos/Estadistica/sesgos.md) llevan a una conclusión equivocada. Este no cambia el resultado, solo la demora.
- La clave caliente de una base repartida o de un [log de eventos](../Eventos/log-de-eventos.md) dura lo que dura el sistema; acá dura un cálculo. La causa es la misma y se explica en [particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md).
- Muchos archivos chicos también dan tareas desparejas, pero es un problema de [mantenimiento de tablas](../Tablas-abiertas/mantenimiento-de-tablas.md).

La sección 2 de DeWitt y otros (1992) separa los tipos de sesgo, y la guía de AWS trae
código para cada remedio.
