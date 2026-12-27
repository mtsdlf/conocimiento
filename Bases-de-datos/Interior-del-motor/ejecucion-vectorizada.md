---
resumen: >-
  La ejecución vectorizada corre un plan pasando lotes de unos mil valores por columna de un paso al
  siguiente, en lugar de una fila por vez; así reparte el costo de cada llamada y aprovecha el procesador.
estado: vigente
estabilidad: estable
fuentes:
  - "Boncz, Zukowski y Nes, MonetDB/X100: Hyper-Pipelining Query Execution (CIDR 2005), abstract y §5.1.1: https://www.cidrdb.org/cidr2005/papers/P19.pdf"
  - "Kersten y otros, Everything You Always Wanted to Know About Compiled and Vectorized Queries But Were Afraid to Ask (PVLDB 11(13), 2018), abstract, introducción y párrafos pertinentes: https://www.vldb.org/pvldb/vol11/p2209-kersten.pdf"
  - "Neumann, Efficiently Compiling Efficient Query Plans for Modern Hardware (PVLDB 4(9), 2011), abstract y párrafos pertinentes: https://www.vldb.org/pvldb/vol4/p539-neumann.pdf"
  - "Abadi, Madden y Hachem, Column-Stores vs. Row-Stores (SIGMOD 2008), abstract: https://www.cs.umd.edu/~abadi/papers/abadi-sigmod08.pdf"
  - "Behm y otros, Photon: A Fast Query Engine for Lakehouse Systems (SIGMOD 2022), de Databricks (proveedor), párrafos pertinentes: https://www.databricks.com/wp-content/uploads/2022/07/Photon-A-Fast-Query-Engine-for-Lakehouse-Systems.pdf"
  - "DuckDB, Execution Format: https://duckdb.org/docs/2.0/internals/vector.html (párrafos pertinentes)"
  - "Bases-de-datos/.investigacion/interior-del-motor.md (sección 7)"
aliases: [vectorización, vectorized execution, modelo Volcano, modelo iterador, tuple-at-a-time, compilación de consultas, query compilation, JIT, ejecutor]
creado: 2026-12-26
revisado: 2026-12-27
---

# Ejecución vectorizada

La ejecución vectorizada corre un plan pasando lotes de unos mil valores por columna de un paso al
siguiente, en lugar de una fila por vez; así reparte el costo de cada llamada y aprovecha el procesador.

El [optimizador](optimizador-de-consultas.md) entrega un plan: leer, filtrar, sumar. El **ejecutor** es la
parte del motor que lo corre, y hay tres formas de hacerlo. La diferencia no se nota al buscar un pedido,
pero decide cuánto tarda en sumar cien millones.

## Fila por fila: el modelo Volcano

En el modelo clásico, cada paso del plan tiene una función `next()` que devuelve una fila. El de arriba le
pide una al de abajo, que se la pide al siguiente. Es simple, y cualquier paso se combina con cualquier
otro. Se lo conoce como **modelo iterador** o **Volcano**, por el sistema que lo popularizó.

Se pensó cuando el disco era lo lento. Con los datos en memoria, el costo queda a la vista: por cada fila
hay varias llamadas a función y decisiones sobre el tipo de cada dato, para terminar haciendo una sola suma.
Boncz y otros señalan dos problemas, «high interpretation overhead» y que el procesador no encuentra trabajo
para hacer en paralelo.

## Por lotes: la misma cadena con mil valores por llamada

El modelo vectorizado conserva `next()`, pero cada llamada devuelve un **vector**: un lote de valores de una
columna. Para `SELECT sum(importe) FROM pedidos WHERE pais = 'AR'`:

1. La lectura entrega un lote con 1000 países y 1000 importes.
2. El filtro compara los 1000 países en un bucle corto y anota las posiciones que coinciden.
3. La suma recorre solo esos importes en otro bucle.

Cada bucle hace una sola operación sobre un solo tipo de dato. El procesador resuelve bien ese caso: los
valores están juntos en memoria y varios se pueden procesar con una instrucción (**SIMD**).

Un programa de prueba propio, con esos tres pasos, contó las llamadas sobre un millón de filas:

| Tamaño del lote | Llamadas entre pasos |
|---|---|
| 1 (fila por fila) | 3.000.000 |
| 1000 | 3000 |
| 2048 | 1467 |

El resultado de la suma fue el mismo. El programa mide llamadas y no velocidad.

Un lote más grande no siempre es mejor. En X100, con la consulta 1 de TPC-H (una prueba analítica
estándar) y su hardware, lo óptimo estuvo cerca de 1000, y «all values between 128 and 8K actually work
well». Más allá, los lotes dejan de entrar en la caché del procesador y el tiempo sube. DuckDB, una base
analítica que corre dentro de la aplicación, usa 2048.

## Código a medida: la compilación

La tercera forma genera un programa para cada consulta. En vez de tres pasos que se llaman, produce un solo
bucle que lee, filtra y suma, y lo compila antes de correrlo. Neumann lo describió en 2011. Las filas se
empujan hacia arriba hasta un punto donde hay que juntarlas todas, como una tabla hash.

Tiene un costo de entrada, porque compilar lleva tiempo, y es más difícil de depurar: el código que falla no
lo escribió nadie. Kersten y otros señalan que además cuesta separar cuánto tardó cada paso.

> [!IMPORTANT]
> **Lotes o compilación.** Kersten y otros implementaron los dos en un mismo sistema de prueba y no hubo
> ganador: «Vectorization is better at hiding cache miss latency, whereas data-centric compilation requires
> fewer CPU instructions, which benefits cache-resident workloads». Los autores de Photon, el motor de un
> proveedor, encontraron casos donde compilar rendía más y eligieron lotes igual, porque era «easier to
> build, profile, debug, and operate at scale». Para quien elige una base, la distancia que importa es la de
> cualquiera de los dos contra fila por fila (lectura de la base).

## Cuánto se gana y dónde no

X100 informó en 2005 una potencia «between one and two orders of magnitude higher than previous
technology», en una prueba analítica de 100 GB y con el hardware de entonces. La ganancia viene de
repartir el costo de cada llamada entre muchos valores. Por eso crece con la cantidad de filas que se
recorren y desaparece cuando son pocas: para traer un pedido por su clave, un lote de mil no tiene con
qué llenarse (lectura de la base).

Ese límite coincide con la división entre
[OLTP y OLAP](../../Datos/Modelado-y-almacenamiento/oltp-y-olap.md). Recorridos, filtros y agregaciones
sobre muchas filas ganan; altas y búsquedas de a una, no.

## Cuando la consulta se sale del camino rápido

La ventaja se pierde si un paso no sabe trabajar por lotes. El caso común es una función escrita por el
usuario que recibe una fila por vez. Un motor puede además resolver por lotes solo una parte del plan. Las
consultas de Photon «can partially run in Photon and fall back to Spark SQL for unsupported operations». En
una prueba de sus autores, con una función que no hacía nada, cerca del 95 % del tiempo se fue en convertir
filas a objetos para poder llamarla, igual con Photon que sin él. Pasar de columnas a filas no agregó costo:
el peso era de la función.

Si una consulta analítica rinde mucho menos que otra parecida:

1. Mirá el plan o el perfil y buscá qué parte quedó fuera del motor por lotes.
2. Sacá la función propia y reescribila con funciones del motor. Si el tiempo cae, era eso.
3. Si no hay ninguna, descartá antes las causas más comunes: una estimación mala, o más datos leídos de los
   necesarios.

El método es lectura de la base; no se encontró una guía de operación que lo describa.

## Se elige con el motor, no con un ajuste

El modelo de ejecución es parte del diseño del motor. La decisión se toma al
[elegir motores por patrón de acceso](../../Ingenieria-de-datos/Arquitectura-de-datos/eleccion-de-motores.md):
si el trabajo es recorrer y agregar, conviene uno por lotes o compilado; si es atender pedidos, pesan más los
índices y las transacciones. Una base fila por fila alcanza mientras el análisis sea chico.

Se la confunde con cuatro cosas:

- **Almacenamiento por columnas**: es cómo están los datos en el disco, y lo explica
  [formato columnar](../../Ingenieria-de-datos/Tablas-abiertas/formato-columnar.md). Se llevan bien, pero son
  dos capas. Abadi y otros mostraron que imitar columnas en una base de filas no alcanza, porque el ejecutor
  también importa.
- **SIMD**: una instrucción sobre varios valores. Es una de las cosas que los lotes permiten aprovechar.
- **Base vectorial**: busca elementos parecidos, y está en
  [modelos especializados](../Modelos-de-datos/modelos-especializados.md#vectores-buscar-por-parecido). Solo
  comparte la palabra.
- **[Ejecución distribuida](../../Ingenieria-de-datos/Procesamiento/ejecucion-distribuida.md)**: reparte el
  trabajo entre máquinas. Esto pasa dentro de cada una, y se pueden combinar.

Para ir más hondo conviene leer la introducción de X100 y su figura de tamaño de vector. Después, la
introducción y las conclusiones de Kersten y otros, para el contraste con la compilación.
