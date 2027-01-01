---
resumen: >-
  La tendencia es hacia dónde va una serie a lo largo del tiempo y la estacionalidad, lo que se
  repite en un período fijo como el año o la semana; separarlas evita tomar diciembre por un éxito
  y enero por un problema.
estado: borrador
estabilidad: estable
fuentes:
  - "Hyndman y Athanasopoulos, Forecasting: Principles and Practice, 3.ª ed., 2.3 Time series patterns y 2.4 Seasonal plots: https://otexts.com/fpp3/graphics.html"
  - "Hyndman y Athanasopoulos, Forecasting: Principles and Practice, 3.ª ed., cap. 3 Time series decomposition: https://otexts.com/fpp3/decomposition.html"
aliases: [series de tiempo, serie temporal, time series, estacionalidad, desestacionalizar, media móvil, promedio móvil, comparación interanual]
creado: 2027-01-01
revisado:
---

# Tendencia y estacionalidad

La tendencia es hacia dónde va una serie a lo largo del tiempo y la estacionalidad, lo que se repite en un período fijo como el año o la semana; separarlas evita tomar diciembre por un éxito y enero por un problema.

Una **serie de tiempo** es un número medido cada tanto: ventas por mes, pedidos por día, minutos de demora por semana. Casi todo tablero muestra alguna.

## De qué está hecho un número de la serie

Hyndman y Athanasopoulos distinguen tres patrones:

| Patrón | Qué es | Ejemplo en un comercio |
|---|---|---|
| Tendencia | Suba o baja de largo plazo; no tiene que ser una recta | Cada año se vende más |
| Estacionalidad | Se repite con un período «fixed and known», atado al calendario | Diciembre, los sábados |
| Ciclo | Sube y baja sin período fijo, en general por la economía; suele durar al menos dos años | Una recesión |

Lo que sobra después de sacarlos es el **resto**: lo que ese mes tuvo de particular, más el azar. Ahí se busca si pasó algo. Una serie puede tener más de una estacionalidad: los llamados a una guardia cambian según la hora, el día de la semana y la época del año (ejemplo de la base).

## Dos comparaciones, dos respuestas

Una serie inventada de ventas mensuales, en unidades. Crece 2 por mes y repite cada año el mismo dibujo:

| | ene | feb | mar | abr | may | jun | jul | ago | sep | oct | nov | dic |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Año 1 | 90 | 82 | 104 | 106 | 108 | 120 | 122 | 114 | 116 | 113 | 125 | 132 |
| Año 2 | 114 | 106 | 128 | 130 | 132 | 144 | 146 | 138 | 140 | 137 | 149 | 156 |

En enero del año 2 se venden 114:

- Contra diciembre, 132, cayó 13,6 %.
- Contra enero del año 1, 90, subió 26,7 %.

El negocio creció todos los meses a la misma velocidad. La caída es toda estacional. Comparar con el **mismo mes del año anterior** la saca, porque los dos meses tienen la misma.

El porcentaje igual se mueve de un mes a otro: enero da 26,7 % y julio 19,7 %, con la misma suba de 24 unidades, porque julio parte de un número más alto.

Esa comparación tiene un costo: mira doce meses para atrás y se entera tarde de un cambio reciente. Si la suba se frenó hace dos meses, la interanual todavía puede mostrar un número alto (lectura de la base).

## La media móvil deja ver la tendencia

Una media móvil reemplaza cada punto por el promedio de sus vecinos. Si la ventana dura justo un período, cada promedio incluye todas las estaciones y la estacionalidad se cancela: 7 días para datos diarios con ritmo semanal, 12 meses para datos mensuales con ritmo anual.

Con 12, que es par, la ventana no queda centrada en un mes. El libro lo resuelve con 13 meses, donde el primero y el último pesan la mitad: para julio, medio enero, de febrero a diciembre enteros y medio enero siguiente, todo dividido 12. En la serie de arriba, julio del año 1 da 112 y cada mes siguiente suma 2: aparece la tendencia, limpia.

Una media móvil centrada no llega hasta el último dato, porque le faltan los meses que vienen. La que usan muchos tableros, con los últimos 12 meses, llega pero reacciona con atraso (lectura de la base).

**Desestacionalizar** es sacar el efecto de cada mes y dejar la tendencia más el resto. Se resta, o se divide si la estacionalidad crece junto con la serie. Sirve para comparar meses seguidos. El libro avisa que esa serie conserva el ruido, así que para buscar un cambio de dirección conviene mirar la tendencia.

## Primero, lo que no es estación

El libro recomienda sacar antes las variaciones de origen conocido:

- **Los días.** Un mes con más días hábiles vende más. Se compara el promedio por día hábil.
- **La población.** Más clientes o más habitantes dan más casos. Se compara por cliente o por habitante.
- **Los precios.** En pesos corrientes, la suba mezcla ventas con inflación. Se mide en unidades o en pesos de un mismo mes, como explica [BI de gestión en la Argentina](../Visualizacion-y-BI/BI-sobre-software-de-gestion/bi-de-gestion-en-argentina.md).

Las fechas que se corren, como Semana Santa, son otra trampa: caen en marzo un año y en abril otro (lectura de la base).

## Cómo mirar una serie antes de explicarla

1. Graficala entera, con todos los años que tengas.
2. Hacé un gráfico estacional: los meses en el eje horizontal y una línea por año. Si las líneas tienen la misma forma, hay estacionalidad.
3. Buscá el mes raro: el que se aparta de la forma de los otros años.
4. Compará ese mes con el mismo del año anterior, y mirá cuánto variaron los meses de alrededor.
5. Recién ahí buscá la causa, con las preguntas de [correlación y causalidad](correlacion-y-causalidad.md).

La cantidad de años importa. Con uno solo no se puede separar estación de tendencia. Con dos se comparan meses, pero no se sabe cuánto varía normalmente un enero: una diferencia chica puede ser azar (lectura de la base; cómo se mide está en [muestreo e inferencia](muestreo-e-inferencia.md)).

## Cómo engaña una serie

- **Anunciar una caída estacional**: «las ventas bajaron 13,6 % en enero».
- **Elegir desde dónde se cuenta.** La misma serie sube o baja según el mes de partida.
- **Comparar un mes sin terminar** con uno completo.
- **Atribuir a una acción lo que ya venía subiendo.** Hace falta saber qué habría pasado sin ella.
- **Empezar a medir después de un mes malísimo.** El siguiente suele ser mejor solo: es la [regresión a la media](sesgos.md#regresión-a-la-media).

En Power BI, la comparación con el año anterior se escribe con [DAX](../Visualizacion-y-BI/dax.md#comparar-con-el-año-anterior).

*Forecasting: Principles and Practice* es gratis en la web. Para analizar alcanzan las secciones 2.3 y 2.4 y el comienzo del capítulo 3. El código está en R; conviene fijarse en los gráficos.
