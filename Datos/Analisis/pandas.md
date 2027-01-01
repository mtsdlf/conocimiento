---
resumen: >-
  pandas es la biblioteca de Python para trabajar con tablas: leerlas, revisarlas, limpiarlas,
  cruzarlas y agruparlas con pasos escritos, que otra persona puede volver a correr y llegar al
  mismo número.
estado: borrador
estabilidad: semi
fuentes:
  - "pandas, 10 minutes to pandas: https://pandas.pydata.org/docs/user_guide/10min.html"
  - "pandas, Working with missing data: https://pandas.pydata.org/docs/user_guide/missing_data.html"
  - "pandas, Group by: https://pandas.pydata.org/docs/user_guide/groupby.html"
  - "pandas, pandas.merge: https://pandas.pydata.org/docs/reference/api/pandas.merge.html"
  - "pandas, pandas.read_csv: https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html"
  - "pandas, Migration guide (asignación encadenada): https://pandas.pydata.org/docs/user_guide/migration.html"
  - "El código se corrió con pandas 3.1.2 el 2027-01-01"
aliases: [pandas desde cero, python para análisis de datos, dataframe, limpiar datos con python]
creado: 2027-01-01
revisado:
---

# pandas

pandas es la biblioteca de Python para trabajar con tablas: leerlas, revisarlas, limpiarlas, cruzarlas y agruparlas con pasos escritos, que otra persona puede volver a correr y llegar al mismo número.

Conviene cuando la [limpieza](limpieza-de-datos.md) tiene muchos pasos que se repiten. Si los datos ya están en una base y alcanza con una consulta, [SQL](sql-para-analisis.md) es más directo. Cuándo usar cada una está en [herramientas del analista](herramientas-del-analista.md#cuándo-cada-una).

Una tabla se llama **DataFrame** y una columna, **Series**. El ejemplo usa las diez filas de octubre de la [ruta de Data Analytics](../Fundamentos/ruta-de-data-analytics.md) y una tabla de clientes.

## Dejar todo listo

Con Python instalado, pandas se agrega con `python -m pip install pandas`. El código va en un archivo, por ejemplo `limpiar.py`, y se corre con `python limpiar.py` desde su carpeta. En un archivo, un resultado se ve solo si está dentro de `print( )`; en un cuaderno de Jupyter alcanza con escribirlo.

Para seguir el ejemplo, guardá estos dos archivos al lado del código:

<details>
<summary>ventas.csv y clientes.csv</summary>

```text
pedido,fecha,cliente,canal,monto,estado
1001,2026-10-02,C01,instagram,18000,pagado
1002,2026-10-03,C02,web,22000,pagado
1003,2026-10-05,C03,web,15000,pagado
1003,2026-10-05,C03,web,15000,pagado
1004,2026-10-09,C01,instagram,20000,pagado
1005,2026-10-12,C04,web,160000,pagado
1006,2026-10-15,C05,instagram,17000,anulado
1007,2026-10-20,C02,web,25000,pagado
1008,2026-10-24,C06,instagram,19000,pagado
1009,2026-10-28,C07,web,21000,pagado
```

```text
cliente,provincia
C01,Córdoba
C02,Buenos Aires
C03,Santa Fe
C04,Buenos Aires
C05,Córdoba
C06,
```

</details>

## Leer diciendo qué es cada columna

```python
import pandas as pd

ventas = pd.read_csv(
    "ventas.csv",
    dtype={"pedido": "string"},
    parse_dates=["fecha"],
)
```

El número de pedido es un nombre, no una cantidad: se lee como texto para que nadie lo sume y para no perder ceros adelante. La fecha se convierte al leer.

Dos trampas de archivos en español:

- **Números.** `18.000` se lee como dieciocho. Con `thousands=".", decimal=","` se lee como dieciocho mil. Si las columnas están separadas por punto y coma, va también `sep=";"`.
- **Fechas.** `pd.to_datetime("03/10/2026")` da 10 de marzo. Con `dayfirst=True` da 3 de octubre. No avisa.

## Mirar antes de tocar

```python
ventas.shape                       # (10, 6): filas y columnas
ventas.dtypes                      # el tipo de cada columna
ventas.isna().sum()                # vacíos por columna
ventas["estado"].value_counts()    # pagado 9, anulado 1
ventas.duplicated().sum()          # 1 fila repetida entera
```

Son las primeras preguntas del [análisis exploratorio](analisis-exploratorio.md): cuántas filas hay, qué falta y qué se repite.

## Limpiar dejando la cuenta escrita

```python
sin_repetidos = ventas.drop_duplicates()
pagadas = sin_repetidos[sin_repetidos["estado"] == "pagado"]

print("leídas:", len(ventas))                              # 10
print("repetidas:", len(ventas) - len(sin_repetidos))      # 1
print("anuladas:", len(sin_repetidos) - len(pagadas))      # 1
print("quedan:", len(pagadas))                             # 8

assert pagadas["pedido"].is_unique
```

Cada paso crea una tabla nueva con nombre y el archivo original no se toca. Los `print` son el registro de qué se sacó. `assert` frena el programa si la condición no se cumple: si mañana llega un pedido repetido con otro monto, avisa en vez de sumarlo dos veces.

La suma pasa de 332.000, con todo, a 300.000.

## Cambiar un valor se hace con .loc

```python
ventas[ventas["estado"] == "anulado"]["monto"] = 0       # no cambia nada
ventas.loc[ventas["estado"] == "anulado", "monto"] = 0   # sí
```

La primera línea elige filas, que da una copia, y cambia la copia. pandas 3 muestra un aviso y sigue: la suma queda en 332.000. Es la forma que aparece en muchos tutoriales viejos (lectura de la base).

## Agrupar

```python
pagadas.groupby("canal").agg(
    pedidos=("pedido", "nunique"),
    ventas=("monto", "sum"),
    mediana=("monto", "median"),
)
```

| canal | pedidos | ventas | mediana |
|---|---|---|---|
| instagram | 3 | 57.000 | 19.000 |
| web | 5 | 243.000 | 22.000 |

Es el `GROUP BY` de SQL.

## Cruzar dos tablas sin multiplicar filas

`clientes.csv` tiene una fila por cliente, con su provincia. A C06 le falta la provincia y C07 no está en la tabla.

```python
clientes = pd.read_csv("clientes.csv")
con_provincia = pagadas.merge(
    clientes, on="cliente", how="left",
    validate="many_to_one", indicator=True,
)
con_provincia["_merge"].value_counts()   # both 7, left_only 1
```

- `how="left"` conserva todas las ventas, aunque el cliente no esté.
- `validate="many_to_one"` exige que cada cliente aparezca una sola vez en `clientes`. Si uno está repetido, da error.
- `indicator=True` agrega una columna que dice qué filas no encontraron pareja.

Sin `validate`, con C02 repetido en la segunda tabla, las 8 ventas pasan a 10 filas y la suma, de 300.000 a 347.000. Nada avisa. Es el mismo problema que en [SQL](sql-para-analisis.md).

## La fila que falta al agrupar

```python
con_provincia.groupby("provincia")["monto"].sum()                 # suma 260.000
con_provincia.groupby("provincia", dropna=False)["monto"].sum()   # suma 300.000
```

`groupby` descarta, sin avisar, las filas que tienen vacía la columna por la que se agrupa. Con `dropna=False` aparecen los 40.000 de los dos clientes sin provincia. Después de agrupar conviene comparar la suma con el total de antes.

## Que otra persona llegue al mismo número

- Las versiones anotadas: pandas cambia, y la 3 rompió código de la 2. Están en [herramientas del analista](herramientas-del-analista.md#pandas-3-rompe-código-de-tutoriales-viejos).
- El código en [Git](../../Desarrollo/Construccion/Git/git-para-empezar.md), sin los datos.
- Si trabajás en un cuaderno de Jupyter, reinicialo y corré todo de arriba abajo antes de compartirlo: las celdas corridas en otro orden dejan resultados que no se repiten (lectura de la base).
- Un total comprobado por otro lado, con SQL o una planilla.

Para seguir, *10 minutes to pandas*, de la documentación oficial. Conviene leer selección, faltantes, unión y agrupación, y dejar el resto para cuando haga falta.

> [!NOTE]
> Sin fuente todavía: un curso de Python desde cero en español para recomendar. Esta nota da por sabido qué es una variable y cómo se corre un archivo de Python.
