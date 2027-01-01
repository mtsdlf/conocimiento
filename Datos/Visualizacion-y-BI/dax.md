---
resumen: >-
  DAX es el lenguaje de fórmulas de Power BI: con él se escriben las medidas, cálculos que dan un
  resultado distinto en cada celda según los filtros que estén puestos ahí.
estado: borrador
estabilidad: semi
fuentes:
  - "Microsoft, DAX overview: https://learn.microsoft.com/en-us/dax/dax-overview"
  - "Microsoft, CALCULATE: https://learn.microsoft.com/en-us/dax/calculate-function-dax"
  - "Microsoft, DIVIDE function vs. divide operator: https://learn.microsoft.com/en-us/dax/best-practices/dax-divide-function-operator"
  - "Microsoft, SAMEPERIODLASTYEAR: https://learn.microsoft.com/en-us/dax/sameperiodlastyear-function-dax"
  - "Microsoft, Set and use date tables in Power BI Desktop: https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-date-tables"
  - "Microsoft, Time intelligence in Power BI Desktop: https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-time-intelligence"
  - "Russo, SQLBI, Standard DAX separators in Power BI Desktop (2020-05-20): https://www.sqlbi.com/blog/marco/2020/05/20/standard-dax-separators-in-power-bi-desktop/"
aliases: [Data Analysis Expressions, medidas de Power BI, CALCULATE, contexto de filtro]
creado: 2027-01-01
revisado:
---

# DAX

DAX es el lenguaje de fórmulas de Power BI: con él se escriben las medidas, cálculos que dan un resultado distinto en cada celda según los filtros que estén puestos ahí.

Se parece a las fórmulas de Excel y comparte nombres de funciones, pero no trabaja con celdas: trabaja con columnas y tablas enteras. Una medida es una [definición de métrica](../Analitica-de-producto/definicion-de-metrica.md) escrita para la herramienta, y el conjunto de medidas y relaciones es la [capa semántica](capa-semantica.md) de Power BI.

Los ejemplos usan la tabla `ventas` de la [ruta de Data Analytics](../Fundamentos/ruta-de-data-analytics.md), ya sin el pedido duplicado: nueve pedidos, uno de ellos anulado.

## La misma medida da otro número en cada celda

```dax
Ventas = CALCULATE ( SUM ( ventas[monto] ), ventas[estado] = "pagado" )
Pedidos = CALCULATE ( DISTINCTCOUNT ( ventas[pedido] ), ventas[estado] = "pagado" )
Ticket promedio = DIVIDE ( [Ventas], [Pedidos] )
```

| canal | Ventas | Pedidos | Ticket promedio |
|---|---|---|---|
| instagram | 57.000 | 3 | 19.000 |
| web | 243.000 | 5 | 48.600 |
| **Total** | **300.000** | **8** | **37.500** |

En la fila `web` la medida se calcula solo con los pedidos de la web, aunque la fórmula no los nombre. Lo que filtra es el **contexto de filtro**: las filas y columnas de la tabla, los segmentadores y los filtros de la página. Microsoft lo dice así: «a separate query is run for each cell in the results».

Por eso el total no es la suma ni el promedio de las filas de arriba. Es otra cuenta, sin el filtro de canal. El promedio de 19.000 y 48.600 da 33.800, que no es el ticket de nadie; 37.500 sale de dividir 300.000 por 8.

`DIVIDE` devuelve vacío si el divisor es cero o está vacío. Microsoft la recomienda cada vez que el divisor puede dar cero.

## Medida o columna calculada

| | Columna calculada | Medida |
|---|---|---|
| Cuándo se calcula | Al escribirla y al actualizar los datos | Al mirar el informe |
| Qué ve | Su fila (**contexto de fila**) | Lo que dejan los filtros |
| Para qué | Una etiqueta por la que después se corta: tramo de monto, año y trimestre | Todo número que se suma, promedia o divide |

El error típico es calcular un porcentaje en una columna y promediarlo después: cada fila pesa lo mismo, tenga una venta o mil. Los porcentajes y promedios van en medidas (lectura de la base). Y si la columna se puede armar antes, en [Power Query](../../Planillas-de-calculo/Datos-en-la-planilla/power-query.md) o en la tabla de origen, mejor: la usan también las demás herramientas.

## CALCULATE cambia los filtros

`CALCULATE` evalúa una expresión con otros filtros. Con eso se arma una parte sobre el total:

```dax
% del total = DIVIDE ( [Ventas], CALCULATE ( [Ventas], REMOVEFILTERS ( ventas[canal] ) ) )
```

`REMOVEFILTERS` saca el filtro de canal en el divisor. Da 19 % para Instagram y 81 % para la web.

> [!WARNING]
> Un filtro de `CALCULATE` **reemplaza** al que ya había en la misma columna. Si alguien elige `anulado` en un segmentador de estado, `Ventas` sigue mostrando 300.000, porque la fórmula pisa esa elección con `pagado`. Con `KEEPFILTERS ( ventas[estado] = "pagado" )` los dos filtros se combinan y el resultado queda vacío. Ninguno está mal: hay que saber cuál se eligió.

## Comparar con el año anterior

```dax
Ventas año anterior = CALCULATE ( [Ventas], SAMEPERIODLASTYEAR ( calendario[fecha] ) )
Variación = DIVIDE ( [Ventas] - [Ventas año anterior], [Ventas año anterior] )
```

`SAMEPERIODLASTYEAR` corre las fechas un año atrás. Usada así, sobre una columna de fechas, es la forma clásica y pide una **tabla de fechas**: una fila por día, sin huecos, sin repetidos y sin vacíos, relacionada con `ventas` y marcada como tabla de fechas. Si faltan días, da error.

Microsoft recomienda ahora otra forma, basada en calendarios, que no exige fechas completas y maneja semanas. Al 2027-01-01 su documentación todavía la marca como versión preliminar.

Comparar contra el mismo mes del año anterior saca la estacionalidad, no la inflación: ver [tendencia y estacionalidad](../Estadistica/tendencia-y-estacionalidad.md) y [BI de gestión en la Argentina](BI-sobre-software-de-gestion/bi-de-gestion-en-argentina.md).

## Cómo comprobar una medida

1. Escribí la definición en palabras antes que la fórmula: qué cuenta, sobre qué total y qué deja afuera.
2. Poné la medida en una tabla simple, por una sola categoría.
3. Calculá una fila y el total por otro lado, con [SQL](../Analisis/sql-para-analisis.md) o una planilla.
4. Agregá un segmentador y mirá si cambia como esperabas.
5. Probá el caso vacío: una categoría sin datos.

Si el total coincide y las filas no, casi siempre falta una relación entre tablas o está al revés (lectura de la base). Conviene tener los hechos en una tabla y las categorías en otras, como en el [modelado dimensional](../Modelado-y-almacenamiento/modelado-dimensional.md).

## Cuando la fórmula copiada da error

Los argumentos se separan con coma y los decimales con punto, también con la computadora en español. Así viene Power BI Desktop desde mayo de 2020, según SQLBI. Si una fórmula copiada usa punto y coma, es de una versión anterior o de alguien que activó los separadores locales en las opciones.

Para seguir, la página *DAX overview* de Microsoft. Conviene leer la parte de contexto dos veces y dejar la lista de funciones para consultar.

> [!NOTE]
> Las fórmulas de esta nota siguen la documentación y los números se calcularon aparte, sobre la misma tabla; no se corrieron en Power BI.
