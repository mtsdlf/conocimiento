---
resumen: >-
  Una tabla abierta es un conjunto de archivos en un almacenamiento barato, más una capa de metadatos
  que dice cuáles forman cada versión; con eso, varios motores pueden leerla y escribirla sin ver
  cambios a medio hacer.
estado: vigente
estabilidad: estable
fuentes:
  - "Apache Iceberg, Table Spec, secciones Overview, Goals, Optimistic Concurrency y Commit Conflict Resolution: https://iceberg.apache.org/spec/"
  - "Armbrust y otros, Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores (VLDB 2020), secciones 1 a 3; autores de Databricks: https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf"
  - "Jain y otros, Analyzing and Comparing Lakehouse Storage Systems (CIDR 2023), secciones 1 a 3.2; con coautores de Databricks: https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf"
  - "DuckLake, manifiesto; autores del producto: https://ducklake.select/manifesto/"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.2)"
aliases: [open table formats, tablas de lakehouse, lakehouse por dentro, open tables]
creado: 2026-12-26
revisado: 2026-12-27
---

# Tablas abiertas

Una tabla abierta es un conjunto de archivos en un almacenamiento barato, más una capa de metadatos
que dice cuáles forman cada versión; con eso, varios motores pueden leerla y escribirla sin ver
cambios a medio hacer.

Es la pieza que sostiene al lakehouse, la idea de dar garantías de warehouse sobre archivos de un lago.
Qué es cada uno está en
[almacenes analíticos](../../Datos/Modelado-y-almacenamiento/almacenes-analiticos.md). La vertical termina
en la tabla: quién la llena es de [Pipelines](../Pipelines/pipelines.md) y quién calcula sobre ella, de
[Procesamiento](../Procesamiento/procesamiento.md).

## Por qué una carpeta de archivos no es una tabla

La versión ingenua de una tabla es una carpeta: todo lo que hay adentro son sus datos. Funciona hasta
que alguien escribe mientras otro lee. Una carga que deja 200 archivos los sube de a uno, y quien
lista la carpeta en el medio ve 130. Si la carga se cae, esos 130 quedan ahí y nadie sabe cuáles
sobran.

La solución es dejar de preguntarle a la carpeta. Los archivos se suben primero, sin que nadie los vea, y
después un solo cambio atómico, que entra entero o no entra, publica la lista nueva. La especificación de
Apache Iceberg, uno de los formatos que lo hacen, lo dice así: «This table format tracks individual data
files in a table instead of directories».

Para quien viene de infraestructura, se parece a publicar una imagen de contenedor. Las capas se
suben antes y no cambian; el manifiesto dice cuáles la forman; el tag apunta al manifiesto vigente, y
moverlo es lo que publica la versión (lectura de la base).

## Las cinco piezas que atraviesa una consulta

```mermaid
flowchart LR
  M[Motor] -->|pregunta por ventas a| C[Catálogo]
  C -->|devuelve la versión vigente de| T[Metadatos de la tabla]
  T -->|listan los archivos de la versión| P[Archivos columnares y borrados]
  P -->|viven en| O[Almacenamiento de objetos]
  E[Escritor] -->|1. sube archivos nuevos a| O
  E -->|2. pide cambiar la versión a| C
```

Cada pieza responde una pregunta distinta, y confundirlas es el error más común del tema:

| Pieza | Pregunta que responde |
|---|---|
| Almacenamiento de objetos | ¿dónde están los bytes y qué garantiza una escritura? |
| Formato de archivo | ¿cómo se ordenan los valores dentro de un archivo? |
| Formato de tabla | ¿qué archivos forman esta versión? |
| Catálogo | ¿cuál es la versión vigente de la tabla que se llama así? |
| Motor | ¿cómo se calcula la consulta? |

El dibujo muestra el caso con catálogo. Hay formatos que guardan el orden de las versiones en la
propia carpeta de la tabla; la diferencia está en [formato de tabla](formato-de-tabla.md).

## Qué nota leer según la pieza

De abajo hacia arriba, que es también el orden de lectura:

- [Almacenamiento de objetos](almacenamiento-de-objetos.md) — qué garantiza el piso de todo esto, y por
  qué cambió entre 2020 y 2024.
- [Formato columnar](formato-columnar.md) — cómo un archivo guarda columnas en bloques con estadísticas
  para leer solo una parte.
- [Formato de tabla](formato-de-tabla.md) — la tabla como una cadena de versiones descriptas en metadatos.
- [Commit concurrente](commit-concurrente.md) — qué pasa cuando dos escritores publican a la vez, y qué se
  puede reintentar.
- [Cambios por fila](cambios-por-fila.md) — cómo se borra o corrige una fila en archivos que no se modifican.
- [Evolución de tabla](evolucion-de-tabla.md) — cambiar columnas y particiones sin reescribir la historia.
- [Mantenimiento de tablas](mantenimiento-de-tablas.md) — el diseño físico, compactar, vencer versiones y
  limpiar sin perder datos.
- [Catálogo de tablas](catalogo-de-tablas.md) — el servicio que dice cuál es la versión vigente y quién
  puede verla.
- [Formatos de tabla y catálogos](formatos-de-tabla-y-catalogos.md) — la ficha fechada: versiones, soporte
  por motor, valores por defecto e interoperabilidad.

## La limpieza y el catálogo pasan a ser trabajo propio

Se gana una copia de los datos que varios motores pueden usar, con versiones que no se pisan y con
lectores que no bloquean. También se puede leer una versión anterior mientras no se haya vencido.

Se paga con operación. Una base de datos esconde la limpieza, el catálogo y la elección de archivos;
acá quedan a la vista (lectura de la base):

- Los archivos chicos se acumulan hasta que alguien los compacta, es decir, los junta en otros más
  grandes.
- Las versiones viejas ocupan lugar hasta que alguien las vence.
- Una limpieza mal configurada borra archivos que un escritor todavía no publicó.
- El ritmo de escritura tiene techo. El paper de Delta Lake, otro formato, habla de «several transactions per
  second» por tabla, con latencias de 2020. Es poco para una aplicación y suele alcanzar para cargas
  analíticas (lectura de la base).

Por eso una tabla abierta no reemplaza a la base de la aplicación, que es trabajo
[OLTP](../../Datos/Modelado-y-almacenamiento/oltp-y-olap.md).

> [!IMPORTANT]
> **Dónde deberían vivir los metadatos.** Hay tres respuestas en uso.
> - En archivos al lado de los datos: el paper de Delta Lake (2020, Databricks) lo defiende porque no
>   hace falta tener ningún servidor prendido.
> - En archivos, con un catálogo que apunta al vigente: es el diseño de Iceberg.
> - En una base SQL: los autores de DuckLake, un tercer formato, sostienen que, si hace falta una base para
>   el catálogo, conviene guardar ahí todos los metadatos.
>
> Las tres vienen de quien construye el producto. No hay una comparación independiente y reciente.

## Abierto no quiere decir intercambiable

Que la especificación sea pública no asegura que todos los motores la implementen entera. Una tabla
puede usar una función que otro motor no sabe leer, y eso se descubre tarde. La matriz de la
[ficha](formatos-de-tabla-y-catalogos.md) es lo primero que hay que mirar antes de sumar un motor.

Tampoco iguala el rendimiento. LHBench, un estudio de 2023 con coautores de Databricks, comparó tres
formatos sobre el mismo motor y encontró diferencias de 1,7 veces en promedio y de hasta 10 en consultas
sueltas. Las versiones son viejas y no sirven para elegir hoy; sirven para ver que la implementación pesa.

Y el encierro puede mudarse de los archivos al [catálogo](catalogo-de-tablas.md). Si conviene este camino
o un sistema integrado lo decide [warehouse o
lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md).
