---
resumen: >-
  Los requisitos de una plataforma de datos son los números de volumen, frescura, concurrencia y
  restricciones que un diseño tiene que cumplir; sirven para descartar opciones antes de construir.
estado: vigente
estabilidad: estable
fuentes:
  - "Google, SRE Workbook, cap. 13 Data Processing Pipelines, apartado de SLO y caso Spotify: https://sre.google/workbook/data-processing/"
  - "van Renen y otros, Why TPC Is Not Enough (PVLDB 17(11), 2024), secciones 1, 3.1, 4.1 y 5.4; autores de AWS: https://vldb.org/pvldb/vol17/p3694-saxena.pdf"
  - "Little, Little's Law as Viewed on Its 50th Anniversary (Operations Research 59(3), 2011), fragmentos: https://people.cs.umass.edu/~emery/classes/cmpsci691st/readings/OS/Littles-Law-50-Years-Later.pdf"
  - "AWS Well-Architected, objetivos de recuperación, fragmentos: https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/disaster-recovery-dr-objectives.html"
  - "McSherry, Isard y Murray, Scalability! But at what COST? (HotOS 2015), secciones 1, 4 y 5: https://www.usenix.org/system/files/conference/hotos15/hotos15-paper-mcsherry.pdf"
  - "Appuswamy y otros, Scale-up vs Scale-out for Hadoop (SoCC 2013), abstract e introducción: https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/a20-appuswamy.pdf"
  - "Ingenieria-de-datos/.investigacion/arquitectura-de-datos.md (sección 1)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.1)"
aliases: [requisitos no funcionales de datos, dimensionar una plataforma de datos, frescura, freshness, RTO, RPO]
creado: 2026-12-26
revisado: 2026-12-27
---

# Requisitos de una plataforma

Los requisitos de una plataforma de datos son los números de volumen, frescura, concurrencia y
restricciones que un diseño tiene que cumplir; sirven para descartar opciones antes de construir.

«Queremos los datos rápido» admite cualquier diseño. «El 99 % de las ventas, visibles en menos de una
hora» ya descarta la carga nocturna, y muestra que procesar en continuo sobra. Ese es el uso de un
requisito: si ningún valor del número cambia el diseño, no vale la pena discutirlo.

## Cuatro familias de números

La agrupación es de esta base; ninguna de las fuentes leídas la propone así.

| Familia | Qué se pregunta | Qué decide |
|---|---|---|
| Volumen | cuánto se guarda, cuánto entra por día, cuánto lee cada consulta | una máquina o varias, el diseño físico de las tablas |
| Frescura | cuánto puede tardar un hecho en verse | [lote o flujo](../Procesamiento/lote-o-flujo.md) |
| Concurrencia | cuántas consultas hay en vuelo y cuánto pueden esperar | tamaño del motor, caché, aislar cargas |
| Restricciones | qué error se tolera, cuánto se puede perder, dónde pueden vivir los datos, cuánto se gasta | copias, región, proveedor |

Los requisitos sobre datos personales salen de
[privacidad](../../Datos/Gobierno-y-calidad/privacidad-de-datos-personales.md), y la definición de
un dato bueno, de [calidad de datos](../../Datos/Gobierno-y-calidad/calidad-de-datos.md).

## Volumen: lo que lee una consulta pesa más que lo guardado

Una tienda inventada registra 20 millones de eventos por día, de 1 KB cada uno. Las cuentas:

- **Entra**: 20 GB por día.
- **Se guarda en un año**: unos 7,3 TB, sin comprimir.
- **Lee el tablero semanal**: siete días son 140 GB. Si usa 3 de 30 columnas de tamaño parecido, y el
  [formato es columnar](../Tablas-abiertas/formato-columnar.md), lee unos 14 GB.

Los 7,3 TB hacen pensar en un clúster. Los 14 GB, no necesariamente. Dimensionar por lo guardado es
un error frecuente cuando el costo y el tiempo dependen de lo leído (lectura de la base).

> [!IMPORTANT]
> **Cuándo hace falta repartir el cálculo.** McSherry y otros midieron un solo hilo que terminaba
> PageRank en 300 segundos contra 857 y 419 de dos sistemas con 128 núcleos. Son problemas de grafos
> y sistemas de 2014, y los autores admiten otros motivos para distribuir, como la disponibilidad.
> Appuswamy y otros (2013) reportan que la mayoría de los trabajos analíticos reales procesaba menos
> de 100 GB.
>
> Más cerca en el tiempo, van Renen y otros (2024, con autores de AWS) midieron la flota de Redshift, un
> warehouse en la nube. El 98 % de las tablas tiene menos de mil millones de filas, y más de la mitad de
> las consultas termina en menos de 100 ms.
>
> Del otro lado están los casos extremos. En esa flota, menos del 0,1 % de las consultas pasa de una
> hora y consume cerca del 25 % de los recursos. Que la consulta típica sea chica no dice nada de los
> pocos trabajos grandes. Hay que listar los propios.

## Frescura: de punta a punta, con porcentaje

La frescura es la edad del dato cuando alguien lo lee. El SRE Workbook de Google la escribe como un
objetivo de servicio: «99% of all user actions that impact the user score to be reflected in the
scoreboard within 30 minutes». Tiene tres partes: qué hechos, qué porcentaje y cuánto tiempo.

Se mide desde el hecho hasta quien lee, porque «customers only care about the SLO for the sum of all
stages», según el mismo capítulo. Medir por etapa esconde fallas. Por ejemplo, una etapa agrega un
campo y la siguiente lo descarta: «Both jobs think they are correct, but the user doesn't see the
data».

No todo merece el mismo número. En el caso de Spotify que cuenta el capítulo hay tres niveles de
prioridad para la puntualidad. Cómo se opera después ese objetivo está en
[confiabilidad de datos](../Pipelines/confiabilidad-de-datos.md).

## Concurrencia: las consultas en vuelo se calculan

La ley de Little dice que la cantidad promedio en un sistema es la tasa de llegada por el tiempo que
cada elemento pasa adentro. Si llegan 20 consultas por segundo y cada una tarda 3 segundos, hay 60
en vuelo en promedio. Si tardan 30, hay 600. Bajar la duración alivia la concurrencia igual que
sumar capacidad.

El promedio no da el pico. El de un lunes a las nueve, por ejemplo, se calcula aparte, con la tasa de
esa hora. Cuando la capacidad no alcanza, un motor encola o suma cómputo, y conviene decidir cuál de
las dos antes de que pase, porque una se paga en espera y la otra en dinero.

La repetición ayuda. En la mitad de los clústeres de la flota de Redshift, el 80 % de las consultas
era repetición exacta de otra ya vista. Con una carga así, guardar resultados rinde antes que un
motor más grande (lectura de la base).

## Restricciones: error, pérdida y tiempo de vuelta

- **Corrección.** Es otro requisito, separado de la frescura: un dato puede llegar a tiempo y mal. El
  Workbook da un ejemplo: «no more than 0.1% of your invoices are incorrect per quarter».
- **RPO.** Cuánto se puede perder, medido en tiempo desde el último punto recuperable.
- **RTO.** Cuánto puede tardar la vuelta desde la interrupción.

Si una tabla se puede rehacer desde la fuente, su RPO depende de cuánto guarda la fuente, y su RTO,
de cuánto tarda el [reproceso](../Pipelines/reproceso-de-datos.md). Cómo se cumple está en
[migración y recuperación](migracion-y-recuperacion.md).

## De la conversación al número

1. Preguntá qué decisión cambia con el dato y cada cuánto se toma.
2. Proponé un número y su precio: «una hora con lo que hay; un minuto suma esta pieza».
3. Medí la carga actual: distribución de duraciones, bytes leídos por consulta, consultas por hora y
   repetidas. Los promedios tapan los casos extremos.
4. Escribí qué opción descarta cada número. El que no descarta nada queda como dato, no como
   requisito.
5. Probá el diseño con tus consultas. Van Renen y otros concluyen que los benchmarks públicos TPC no
   representan la carga de su flota.

## Requisitos que engañan

- **«Tiempo real» sin número.** Se construye para segundos y se mira una vez por día. Se detecta
  comparando la frescura con la frecuencia de lectura.
- **Todas las etapas en verde y el usuario sin dato.** Se diagnostica midiendo donde se lee: la hora
  del último hecho visible y cuántos faltan.
- **Un número inventado con holgura.** Multiplicar por diez «por las dudas» compra una arquitectura
  distinta, no la misma más grande.

La frescura se confunde con la latencia de consulta: un tablero puede abrir en un segundo y mostrar
datos de ayer. Y el objetivo interno (SLO) se confunde con el compromiso con consecuencias (SLA).

El capítulo 13 del SRE Workbook desarrolla los objetivos, en el apartado de SLO y el caso de Spotify. Las
secciones 3.1 y 4 de van Renen y otros muestran qué medir de una carga.
