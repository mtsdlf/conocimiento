---
resumen: >-
  Nueve pasos para aprender machine learning programando y viniendo de infraestructura: cada uno pide
  escribir una predicción antes de leer, se corre en una máquina común y el recorrido termina con un
  modelo chico promovido, vigilado y revertido.
estado: vigente
estabilidad: semi
fuentes:
  - "Ejercicios y cuentas propios, ejecutados el 2026-12-26 con Python 3.14.7, scikit-learn 1.10.0, numpy 2.5.5 y scipy 1.18.1; datos generados con semilla fija"
  - "scikit-learn, Common pitfalls (ajustar con las filas de entrenamiento, pasos 4 y 5): https://scikit-learn.org/stable/common_pitfalls.html"
  - "Elkan, The Foundations of Cost-Sensitive Learning (umbral por costos, paso 6), secciones 1 y 2: https://cseweb.ucsd.edu/~elkan/rescale.pdf"
  - "Breck y otros, The ML Test Score (compuertas y vuelta atrás, paso 8), secciones II a VII: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "Machine-learning/.investigacion/ (tres informes del 2026-12-26)"
aliases: [aprender machine learning, ejercicios de machine learning, curso de machine learning, machine learning roadmap, práctica de MLOps]
creado: 2026-12-26
revisado: 2026-12-27
---

# Ruta de machine learning

Nueve pasos para aprender machine learning programando y viniendo de infraestructura: cada uno pide
escribir una predicción antes de leer, se corre en una máquina común y el recorrido termina con un
modelo chico promovido, vigilado y revertido.

Un solo caso recorre los pasos 2 a 9: qué clientes van a abandonar un servicio. Los datos son
inventados y la fórmula que los produce está a la vista. Es una ventaja para aprender, porque se
puede comparar lo que el modelo encontró con lo que había. Con datos reales esa fórmula no se
conoce.

| Paso | Vertical | La pregunta que se aprende a contestar |
|---|---|---|
| 1 | [Aprendizaje](../Aprendizaje/aprendizaje.md) | ¿Qué quiere decir que un modelo «aprenda»? |
| 2 | [Aprendizaje](../Aprendizaje/aprendizaje.md) | ¿Cómo sé si aprendió o memorizó? |
| 3 | [Aprendizaje](../Aprendizaje/aprendizaje.md) | ¿Con qué modelo empiezo y a qué le tiene que ganar? |
| 4 | [Variables](../Variables/variables.md) | ¿Cómo se convierte un cliente en una fila? |
| 5 | [Variables](../Variables/variables.md) | ¿Se coló algo que no voy a saber al predecir? |
| 6 | [Medición de modelos](../Medicion-de-modelos/medicion-de-modelos.md) | ¿Desde qué puntaje conviene actuar? |
| 7 | [Medición de modelos](../Medicion-de-modelos/medicion-de-modelos.md) | ¿Le creo al puntaje, a la mejora y al promedio? |
| 8 | [Operación de modelos](../Operacion-de-modelos/operacion-de-modelos.md) | ¿Qué frena a una versión mala antes de publicarla? |
| 9 | [Operación de modelos](../Operacion-de-modelos/operacion-de-modelos.md) | ¿Cómo me entero de que anda mal y cómo vuelvo? |

## Qué hace falta para empezar

- **Python básico y una terminal.** Listas, funciones y leer un arreglo de numpy por columnas.
- **Probabilidad de todos los días.** Alcanza con «de cada 100, 7». La media, la mediana y el desvío están en [estadística descriptiva](../../Datos/Estadistica/estadistica-descriptiva.md).
- **Un entorno con las mismas versiones**, en una carpeta nueva y vacía:

```bash
python3 -m venv entorno
entorno/bin/pip install scikit-learn==1.10.0 numpy==2.5.5 scipy==1.18.1
```

Cada bloque de Python es un programa entero: se copia en un archivo de esa carpeta y se corre con
`entorno/bin/python archivo.py`. No descargan datos y cada uno tarda segundos. Las salidas salieron
de correrlos el 2026-12-26 con Python 3.14.7 en Linux y esas versiones. Con otras, o en otra
máquina, pueden cambiar los últimos decimales.

Los pasos 2 a 9 usan este archivo. Guardalo como `clientes.py`:

```python
import numpy as np

COLUMNAS = ["antigüedad", "compras", "atraso"]

def mes(numero, n=3000):
    azar = np.random.default_rng([7, numero])      # cada mes tiene su semilla
    antiguedad = azar.exponential(20, n).round()   # en meses
    compras = azar.poisson(2, n)                   # en los últimos 30 días
    atraso = azar.poisson(0.4, n)                  # cuotas sin pagar
    nuevo_inactivo = (antiguedad < 6) & (compras == 0)
    riesgo = -2.5 + 0.8 * atraso - 0.4 * compras - 0.01 * antiguedad + 2.5 * nuevo_inactivo
    abandona = azar.random(n) < 1 / (1 + np.exp(-riesgo))
    return np.column_stack([antiguedad, compras, atraso]), abandona.astype(int)

def meses(desde, hasta):
    partes = [mes(m) for m in range(desde, hasta + 1)]
    return np.vstack([X for X, _ in partes]), np.concatenate([y for _, y in partes])
```

`mes(9)` devuelve 3.000 clientes: una tabla con tres variables y una etiqueta, que vale 1 si el
cliente se fue. La etiqueta se conoce 60 días después. Por eso, entre los meses de entrenamiento y
los de prueba suelen quedar dos sin usar.

## Cómo usar cada paso

1. Leé el modelo mental y **escribí tu predicción** antes de abrir las notas. Varias resuelven un caso parecido.
2. Leé las notas enlazadas, corregí la predicción y recién entonces abrí la respuesta.
3. Corré el ejemplo resuelto, y cambiale un número anotando antes qué esperás.
4. Hacé el caso modificado y el ejercicio solo. Después abrí las respuestas.
5. Contestá la prueba del final sin mirar. Si no sale, volvé a la nota.

## Paso 1: aprender es achicar un número

**Modelo mental.** Un modelo es una función con perillas. La pérdida dice, con un número, cuánto se
equivoca sobre los ejemplos. Entrenar es mover las perillas para que ese número baje. El modelo
aprende lo que la pérdida premia, aunque no sea lo que se quería.

**Predicción.** De 100 clientes se fueron 20. Tu modelo solo puede contestar la misma probabilidad
para todos. ¿Qué número elige si la pérdida es la logarítmica? ¿Y si es la distancia entre la
probabilidad y lo que pasó (0 o 1)?

<details><summary>Respuesta</summary>

```python
from math import log

abandonos, total = 20, 100

def logaritmica(p, peso=1):
    return -(peso * abandonos * log(p) + (total - abandonos) * log(1 - p))

def absoluta(p):
    return abandonos * (1 - p) + (total - abandonos) * p

opciones = [i / 1000 for i in range(1, 1000)]
print("logarítmica:", min(opciones, key=logaritmica))
print("absoluta:", min(opciones, key=absoluta))
print("logarítmica, abandonos por cinco:", min(opciones, key=lambda p: logaritmica(p, 5)))
```

```text
logarítmica: 0.2
absoluta: 0.001
logarítmica, abandonos por cinco: 0.556
```

La logarítmica lleva a 0,2, la proporción real. La distancia absoluta empuja a cero (0,001 es la
menor opción probada): como la mayoría se queda, contestar «nadie se va» es lo más barato. La
tercera línea cuenta cada abandono cinco veces. El resultado sube a 0,556 y deja de ser la
probabilidad de irse. Este efecto vuelve en el paso 7.

</details>

**Notas, en orden.** [Pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) y, para
cuando se predice una cantidad, [error de
predicción](../Medicion-de-modelos/error-de-prediccion.md).

**Ejemplo resuelto.** El descenso por gradiente, escrito a mano, sobre ocho clientes. Una variable
va de 0 a 3 y la otra de 300 a 900:

```python
from math import exp, log

# (cuotas atrasadas, ingreso en miles, abandonó)
filas = [(0, 900, 0), (0, 400, 0), (1, 700, 0), (1, 300, 1),
         (2, 800, 1), (3, 500, 1), (0, 600, 0), (2, 350, 0)]

def entrenar(filas, tasa, pasos=300):
    w1 = w2 = b = 0.0
    for paso in range(pasos + 1):
        perdida = g1 = g2 = gb = 0.0
        for x1, x2, y in filas:
            z = max(-30, min(30, w1 * x1 + w2 * x2 + b))   # evita desbordar exp
            p = 1 / (1 + exp(-z))
            perdida -= log(p if y else 1 - p) / len(filas)
            g1 += (p - y) * x1 / len(filas)
            g2 += (p - y) * x2 / len(filas)
            gb += (p - y) / len(filas)
        w1, w2, b = w1 - tasa * g1, w2 - tasa * g2, b - tasa * gb
    return round(perdida, 3)

escaladas = [(x1, (x2 - 569) / 206, y) for x1, x2, y in filas]   # media y desvío del ingreso
print("sin entrenar:", round(log(2), 3))
for tasa in (0.5, 0.000001):
    print("tasa", tasa, "cruda:", entrenar(filas, tasa), "escalada:", entrenar(escaladas, tasa))
```

```text
sin entrenar: 0.693
tasa 0.5 cruda: 11.25 escalada: 0.426
tasa 1e-06 cruda: 0.653 escalada: 0.693
```

Con la tabla cruda y una tasa de 0,5, el modelo termina mucho peor que sin entrenar: el ingreso da
gradientes cientos de veces mayores que las cuotas y cada paso se pasa de largo. Con una tasa
minúscula no se dispara, pero apenas avanza. Llevar el ingreso a la misma escala deja usar una tasa
normal, sin cambiar el modelo ni la información que recibe.

**Caso modificado.** Un compañero entrena una red, la pérdida oscila y propone el doble de pasos.
¿Sirve? ¿Qué cambiás primero? ¿Y si la pérdida bajara siempre, pero muy despacio?

<details><summary>Respuesta</summary>

Con una tasa que se pasa de largo, más pasos no arreglan nada. Primero se baja la tasa y se revisa
la escala de las variables. Si baja despacio, puede servir subir la tasa o dar más pasos.

</details>

**Para hacer solo.** Agregale al ejemplo un caso con 0 cuotas, 900 de ingreso y abandono 1, que
contradice al primero. ¿Puede llegar la pérdida a cero con más pasos? Probalo con 300 y con 30.000.

<details><summary>Respuesta</summary>

No puede. Con las variables escaladas queda en 0,563 en los dos casos: ya no hay para dónde bajar.
Dos filas tienen la misma entrada y distinta respuesta, y lo mejor para ese par es contestar 0,5,
que cuesta 0,693 en cada una. Repartido entre nueve filas, ningún modelo baja de 2 × 0,693 / 9 =
0,154. Este queda más arriba porque además solo puede sumar. Lo que las variables no distinguen, el
entrenamiento no lo resuelve.

</details>

**Para seguir, tenés que poder:** explicar la diferencia entre pérdida, métrica y costo de decidir,
y decir qué mirás en la curva de pérdida antes de tocar el modelo.

<details><summary>Qué tiene que decir la respuesta</summary>

- La pérdida guía el ajuste, la métrica compara modelos y el costo fija desde qué puntaje se actúa.
- Si oscila o sube, la tasa es alta. Si baja en entrenamiento y sube en validación, empezó el sobreajuste.

</details>

## Paso 2: memorizar no es aprender

**Modelo mental.** El acierto sobre los ejemplos vistos no dice nada de los nuevos. Hacen falta
datos apartados, y separados como se va a usar el modelo. Elegir mirando un conjunto también es
ajustarse a él, como un entorno de prueba que se toca hasta que pasa.

**Predicción.** Mil filas con cinco variables al azar y una etiqueta tirada con una moneda. Se
entrena un árbol sin límite de profundidad. ¿Cuánto acierta sobre esas mil filas? ¿Y sobre mil
nuevas?

<details><summary>Respuesta</summary>

```python
import numpy as np
from sklearn.tree import DecisionTreeClassifier

azar = np.random.default_rng(1)
X, y = azar.normal(size=(1000, 5)), azar.integers(0, 2, 1000)            # etiqueta: moneda al aire
X_nuevo, y_nuevo = azar.normal(size=(1000, 5)), azar.integers(0, 2, 1000)
arbol = DecisionTreeClassifier(random_state=0).fit(X, y)
print("vistos:", arbol.score(X, y), "nuevos:", arbol.score(X_nuevo, y_nuevo))
```

```text
vistos: 1.0 nuevos: 0.491
```

Acierta todas las que vio y la mitad de las nuevas. Armó una hoja para cada caso, sin que hubiera
nada que aprender.

</details>

**Notas.** [Generalización](../Aprendizaje/generalizacion.md).

**Ejemplo resuelto.** ¿Cuánta profundidad conviene para el caso de los clientes? Se elige con
validación cruzada sobre un mes y se compara con lo que pasa en seis meses que vienen después. El
número es el área ROC: 0,5 es ordenar al azar y 1, perfecto.

```python
import numpy as np
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import cross_val_score
from sklearn.tree import DecisionTreeClassifier
from clientes import meses

X, y = meses(1, 1)
X_prueba, y_prueba = meses(3, 8)
for hondo in (1, 2, 3, 4, 6, 10, None):
    arbol = DecisionTreeClassifier(max_depth=hondo, random_state=0)
    cruzada = cross_val_score(arbol, X, y, cv=5, scoring="roc_auc").mean()
    arbol.fit(X, y)
    vistos = roc_auc_score(y, arbol.predict_proba(X)[:, 1])
    nuevos = roc_auc_score(y_prueba, arbol.predict_proba(X_prueba)[:, 1])
    print(f"{hondo}: vistos {vistos:.3f}  cruzada {cruzada:.3f}  nuevos {nuevos:.3f}")
```

```text
1: vistos 0.659  cruzada 0.660  nuevos 0.654
2: vistos 0.715  cruzada 0.715  nuevos 0.709
3: vistos 0.761  cruzada 0.750  nuevos 0.742
4: vistos 0.785  cruzada 0.752  nuevos 0.763
6: vistos 0.841  cruzada 0.738  nuevos 0.751
10: vistos 0.912  cruzada 0.665  nuevos 0.691
None: vistos 0.952  cruzada 0.655  nuevos 0.663
```

La columna «vistos» mejora hasta el final. La cruzada sube hasta profundidad 4 y después cae, igual
que los clientes nuevos. Sin mirar los meses futuros, la validación cruzada eligió bien.

**Caso modificado.** El modelo predice si un cliente se va en los próximos 60 días. Hoy es 1 de
julio de 2026. ¿Hasta qué fecha de predicción tenés etiquetas completas? Si vas a probar el modelo
con los casos de abril, ¿hasta qué fecha llegan los ejemplos con que lo podrías haber entrenado el 1
de abril?

<details><summary>Respuesta</summary>

Hasta el 2 de mayo: 60 días antes de hoy. Para una prueba honesta en abril, los ejemplos llegan
hasta el 31 de enero, porque el 1 de abril no se sabía más. Los casos de febrero y marzo quedan en
el hueco: usarlos sería entrenar con etiquetas que todavía no existían.

</details>

**Para hacer solo.** Simulá 200 modelos que contestan al azar. Medilos sobre 100 casos de
validación, quedate con el mejor y medilo en 100 casos de prueba. Anotá antes los dos números que
esperás.

<details><summary>Respuesta</summary>

```python
import random

random.seed(3)
moneda = lambda n: [random.randrange(2) for _ in range(n)]
acierto = lambda a, b: sum(x == y for x, y in zip(a, b)) / len(b)

validacion, prueba = moneda(100), moneda(100)
modelos = [(moneda(100), moneda(100)) for _ in range(200)]     # lo que contesta cada uno en cada conjunto
en_validacion = [acierto(v, validacion) for v, _ in modelos]
mejor = en_validacion.index(max(en_validacion))
print("el mejor de 200, en validación:", en_validacion[mejor])
print("el mismo, en prueba:", acierto(modelos[mejor][1], prueba))
```

```text
el mejor de 200, en validación: 0.6
el mismo, en prueba: 0.52
```

El ganador parece mejor que una moneda y no lo es. Los diez puntos de más salen de haber elegido uno
entre doscientos. Por eso el resultado de validación del elegido no se informa como si fuera su
calidad.

</details>

**Para seguir, tenés que poder:** decir cuándo se parte por fecha, cuándo por cliente y cuándo las
dos cosas; y qué significa un error bajo en entrenamiento y alto en validación, y uno alto en los
dos.

<details><summary>Qué tiene que decir la respuesta</summary>

- Por fecha, si se va a predecir el futuro. Por cliente, si el modelo va a ver clientes que no conoce y hay varias filas de cada uno. Las dos, si pasan ambas cosas.
- El primero es sobreajuste. El segundo, falta de capacidad o de variables; más filas iguales no ayudan.

</details>

## Paso 3: a qué le tiene que ganar

**Modelo mental.** Un número solo no dice si un modelo sirve. Lo dice la distancia a una línea base:
la regla de hoy, el promedio, un modelo lineal. La complejidad se paga todos los días, así que la
mejora tiene que justificar ese costo.

**Predicción.** Abrí `clientes.py` y mirá la fórmula: hay un cruce (nuevo **y** sin compras) que una
suma de variables no puede representar. Ordená por área ROC, con 18.000 clientes para entrenar:
ordenar por cuotas atrasadas, un modelo lineal y un *boosting* (árboles en serie, cada uno corrige a
los anteriores) con valores por defecto. ¿Qué pasa si solo hay 200 clientes?

**Notas, en orden.** [Familias de modelos](../Aprendizaje/familias-de-modelos.md). Si vas a trabajar
con texto o imágenes, también [redes neuronales](../Aprendizaje/redes-neuronales.md).

**Ejemplo resuelto.** Contesta la predicción y prueba una idea más, darle al lineal el cruce como
columna:

```python
import numpy as np
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from clientes import meses

lineal = lambda: make_pipeline(StandardScaler(), LogisticRegression())
boosting = lambda: HistGradientBoostingClassifier(random_state=0)
X, y = meses(1, 6)
X_prueba, y_prueba = meses(9, 12)          # deja dos meses para que maduren las etiquetas

def area(modelo, columnas=lambda X: X, filas=None):
    modelo.fit(columnas(X[:filas]), y[:filas])
    return round(roc_auc_score(y_prueba, modelo.predict_proba(columnas(X_prueba))[:, 1]), 3)

print("abandono:", round(y_prueba.mean(), 3))
print("constante:", roc_auc_score(y_prueba, np.zeros(len(y_prueba))))
print("regla, más cuotas atrasadas:", round(roc_auc_score(y_prueba, X_prueba[:, 2]), 3))
print("lineal:", area(lineal()))
print("boosting:", area(boosting()))

con_cruce = lambda X: np.column_stack([X, (X[:, 0] < 6) & (X[:, 1] == 0)])
print("lineal con la columna del cruce:", area(lineal(), con_cruce))
for filas in (200, 500, 1000, 3000, 18000):
    print(filas, "filas: lineal", area(lineal(), filas=filas), "boosting", area(boosting(), filas=filas))
```

```text
abandono: 0.066
constante: 0.5
regla, más cuotas atrasadas: 0.599
lineal: 0.758
boosting: 0.751
lineal con la columna del cruce: 0.77
200 filas: lineal 0.759 boosting 0.683
500 filas: lineal 0.758 boosting 0.705
1000 filas: lineal 0.757 boosting 0.712
3000 filas: lineal 0.758 boosting 0.72
18000 filas: lineal 0.758 boosting 0.751
```

Con los valores por defecto, el lineal gana en todos los tamaños aunque no puede ver el cruce. El
*boosting* puede verlo, pero gasta parte de su libertad en copiar ruido, y se acerca recién con
18.000 filas. Lo que más suma es una columna escrita por alguien que entendía el problema. Vale para
estos datos, armados con una fórmula casi lineal: en otros gana el *boosting*. Por eso se miden los
dos.

**Caso modificado.** El lineal da 0,758 y ordenar por cuotas atrasadas da 0,599. Un colega mide otro
modelo en su empresa y da 0,82. ¿Es mejor que el tuyo? ¿Qué le preguntás?

<details><summary>Respuesta</summary>

No se sabe: son otros clientes, otra definición de abandono y quizás otra partición. Se le pregunta
cuánto da su línea base sobre los mismos casos y si probó con meses posteriores a los de
entrenamiento.

</details>

**Para hacer solo.** Al *boosting* se le puede dar menos libertad. Cambiá su definición por
`HistGradientBoostingClassifier(random_state=0, learning_rate=0.03, max_leaf_nodes=4)` y volvé a
correr. ¿Alcanza al lineal? ¿Al lineal con el cruce? Ojo con lo que hiciste al comparar varias
configuraciones sobre los meses 9 a 12.

<details><summary>Respuesta</summary>

Con 18.000 filas da 0,769: le gana al lineal y queda a una milésima del lineal con el cruce. Con
1.000 ya da 0,764, pero con 500 o menos sigue ganando el lineal. La familia es la misma; cambió cuánto
se ajustó. Un «le gané al *boosting*» medido contra valores por defecto vale poco.

Esos meses eran la prueba, y ahora elegiste mirándolos. Para hacerlo bien se comparan las
configuraciones con validación cruzada dentro de los meses 1 a 6 y se mira la prueba una vez.

</details>

**Para seguir, tenés que poder:** decir qué tres cosas probarías antes de una red en una tabla, y
por qué un modelo de árboles predice siempre un máximo parecido cuando los precios suben.

<details><summary>Qué tiene que decir la respuesta</summary>

- La regla actual, un lineal regularizado y un *boosting*, con la misma partición.
- Un árbol contesta con promedios de casos vistos y no sigue una tendencia fuera de su rango.

</details>

## Paso 4: del cliente a la fila

**Modelo mental.** El modelo no ve clientes, ve filas de números. Las cuentas que producen esos
números (una mediana, una escala, la lista de categorías) se aprenden al entrenar y viajan con el
modelo, como las bibliotecas viajan adentro de una imagen.

**Predicción.** Se entrena un modelo con las variables escaladas: a cada una se le resta la media y
se la divide por el desvío. En producción llega un cliente por vez, y el servicio calcula la media y
el desvío **con lo que llegó**. ¿Qué contesta para un cliente antiguo y al día? ¿Y para uno nuevo
con tres cuotas atrasadas?

<details><summary>Respuesta</summary>

```python
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from clientes import meses

X, y = meses(1, 6)
bien = make_pipeline(StandardScaler(), LogisticRegression()).fit(X, y)
suelto = LogisticRegression().fit(StandardScaler().fit_transform(X), y)

for cliente in ([[40, 5, 0]], [[2, 0, 3]]):              # antigüedad, compras, atraso
    recalculado = StandardScaler().fit_transform(cliente)
    print(cliente[0], "guardada:", round(bien.predict_proba(cliente)[0, 1], 3),
          "recalculada:", round(suelto.predict_proba(recalculado)[0, 1], 3))
```

```text
[40, 5, 0] guardada: 0.002 recalculada: 0.041
[2, 0, 3] guardada: 0.673 recalculada: 0.041
```

Contesta lo mismo para todos. La media de una sola fila es esa fila: después de restar, cualquier
cliente queda en cero. No hay ningún error y el servicio responde 200. Con la escala guardada, los
dos clientes dan 0,002 y 0,673.

</details>

**Notas.** [Construcción de variables](../Variables/construccion-de-variables.md).

**Ejemplo resuelto.** A un modelo que usa el ingreso le faltan valores. Se rellenan con la mediana,
con y sin una columna que marque el hueco. En un caso el dato falta al azar; en el otro, sobre todo
en quienes se van:

```python
import numpy as np
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

azar = np.random.default_rng(4)

def clientes(n, faltan_a):
    ingreso = azar.normal(900, 200, n)
    y = (azar.random(n) < 1 / (1 + np.exp(1.5 + (ingreso - 900) / 200))).astype(int)
    prob = {"cualquiera": np.full(n, 0.2), "los que abandonan": np.where(y, 0.5, 0.1)}[faltan_a]
    ingreso[azar.random(n) < prob] = np.nan
    return ingreso.reshape(-1, 1), y

for faltan_a in ("cualquiera", "los que abandonan"):
    (X, y), (X_prueba, y_prueba) = clientes(20_000, faltan_a), clientes(20_000, faltan_a)
    for marca in (False, True):
        modelo = make_pipeline(SimpleImputer(strategy="median", add_indicator=marca),
                               StandardScaler(), LogisticRegression()).fit(X, y)
        area = roc_auc_score(y_prueba, modelo.predict_proba(X_prueba)[:, 1])
        print(f"le falta a {faltan_a}, con marca {marca}: {area:.3f}")
```

```text
le falta a cualquiera, con marca False: 0.713
le falta a cualquiera, con marca True: 0.715
le falta a los que abandonan, con marca False: 0.640
le falta a los que abandonan, con marca True: 0.808
```

Si falta al azar, la marca casi no cambia nada. Si el hueco depende de lo que se quiere predecir,
rellenar en silencio tira la mejor señal. Hay que averiguar por qué falta antes de festejar: si el
ingreso se borra **cuando** el cliente se va, es la fuga del paso 5.

**Caso modificado.** Ana se dio de alta el 10 de enero de 2025 y compró el 2 de febrero, el 15 de
febrero y el 1 de marzo de 2026. Armá su fila al 25 de marzo de 2026: meses completos de antigüedad,
compras en los últimos 30 días y días desde la última. ¿Qué cambia si la consulta usa la fecha de
hoy en lugar del 25 de marzo?

<details><summary>Respuesta</summary>

14 meses, 1 compra y 24 días. La ventana empieza el 23 de febrero y deja afuera las dos primeras.
Con la fecha de hoy, la ventana se corre, las compras posteriores entran en la cuenta y la fila
describe a otra Ana.

</details>

**Para hacer solo.** Un comercio tiene 2 clientes y los 2 se fueron. El promedio general es 10 %.
Con `m` = 10, ¿con qué valor reemplazás el nombre del comercio? ¿Y si tuviera 200 clientes y 60
idos? ¿Qué error queda si calculás esos promedios con todas las filas?

<details><summary>Respuesta</summary>

(2 + 10 × 0,10) / (2 + 10) = 0,25 y (60 + 1) / 210 = 0,29. Con dos casos manda el promedio general;
con 200, los datos. Si se usan todas las filas, cada una lleva adentro su propia respuesta: hay que
calcularlos con otras filas.

</details>

**Para seguir, tenés que poder:** decir qué hace tu servicio cuando llega un plan que no existía al
entrenar, y nombrar tres cosas que se guardan junto con los pesos.

<details><summary>Qué tiene que decir la respuesta</summary>

- Una regla decidida antes: todo en cero o el grupo «otros». El codificador de scikit-learn, si no se le dice nada, falla.
- Por ejemplo, la mediana de relleno, la escala y la lista de categorías.

</details>

## Paso 5: el dato que no ibas a tener

**Modelo mental.** Una tabla muestra el presente. Para entrenar hace falta lo que se sabía en el
momento de predecir. Si el resultado cambia una columna, esa columna trae la respuesta. La prueba
sale excelente y producción, mal.

**Predicción.** Se agrega la columna «reclamos abiertos», leída hoy de la tabla. Cuando un cliente
se va, sus reclamos se cierran y quedan en cero. En realidad los reclamos no anticipan nada. ¿Cuánto
da el área ROC en la prueba? ¿Y cuando el modelo recibe el número que había al momento de predecir?

<details><summary>Respuesta</summary>

```python
import numpy as np
from sklearn.inspection import permutation_importance
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.metrics import roc_auc_score
from clientes import COLUMNAS, mes, meses

def reclamos(y, semilla, a_la_fecha):
    azar = np.random.default_rng(semilla)
    abiertos = azar.poisson(1, len(y))          # lo que había al momento de predecir
    if not a_la_fecha:
        abiertos[y == 1] = 0                    # la baja cierra los reclamos: así está la tabla hoy
    return abiertos

X, y = meses(1, 6)
X_prueba, y_prueba = mes(9)
armar = lambda X, y, semilla, a_la_fecha: np.column_stack([X, reclamos(y, semilla, a_la_fecha)])

modelo = HistGradientBoostingClassifier(random_state=0).fit(armar(X, y, 1, False), y)
for nombre, a_la_fecha in (("tabla de hoy", False), ("lo que se sabía", True)):
    datos = armar(X_prueba, y_prueba, 2, a_la_fecha)
    print(nombre, round(roc_auc_score(y_prueba, modelo.predict_proba(datos)[:, 1]), 3))

peso = permutation_importance(modelo, armar(X_prueba, y_prueba, 2, False), y_prueba,
                              scoring="roc_auc", random_state=0)
for nombre, valor in zip(COLUMNAS + ["reclamos"], peso.importances_mean):
    print(f"  {nombre}: {valor:.3f}")
```

```text
tabla de hoy 0.902
lo que se sabía 0.528
  antigüedad: 0.024
  compras: 0.059
  atraso: 0.021
  reclamos: 0.366
```

De 0,902 a 0,528, casi una moneda. Es peor que no haber tenido la columna, porque el modelo se apoyó
en ella y dejó de usar lo que servía. Las cuatro líneas de abajo mezclan una columna por vez y miden
cuánto cae el área: una sola variable que pesa más que todas las otras juntas es la señal para
sospechar.

</details>

**Notas, en orden.** [Fuga de datos](../Aprendizaje/fuga-de-datos.md), [variables correctas en el
tiempo](../Variables/variables-correctas-en-el-tiempo.md) y [explicabilidad de
modelos](../Aprendizaje/explicabilidad-de-modelos.md).

**Ejemplo resuelto.** La otra forma de fuga no depende de ninguna columna. Hay 10 % de positivos y
alguien los copia nueve veces para emparejar. Las variables son ruido, así que lo honesto es cerca
de 0,5:

```python
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import train_test_split

def repetir_raros(X, y):                          # sobremuestreo: nueve copias de cada positivo
    raros = np.flatnonzero(y)
    filas = np.concatenate([np.arange(len(y)), np.repeat(raros, 9)])
    return X[filas], y[filas]

def medir(X, y, X_prueba, y_prueba):
    bosque = RandomForestClassifier(50, random_state=0).fit(X, y)
    return roc_auc_score(y_prueba, bosque.predict_proba(X_prueba)[:, 1])

antes, despues = [], []
for semilla in range(10):
    azar = np.random.default_rng(semilla)
    X, y = azar.normal(size=(2000, 5)), (azar.random(2000) < 0.1).astype(int)   # nada que aprender
    A, B, a, b = train_test_split(*repetir_raros(X, y), random_state=0)
    antes.append(medir(A, a, B, b))
    A, B, a, b = train_test_split(X, y, random_state=0)
    despues.append(medir(*repetir_raros(A, a), B, b))
print(f"copiar y después partir: {np.mean(antes):.2f}")
print(f"partir y después copiar: {np.mean(despues):.2f}")
```

```text
copiar y después partir: 1.00
partir y después copiar: 0.48
```

Al copiar primero, las copias de un mismo caso caen a los dos lados y el bosque las reconoce. Toda
preparación que mira varias filas va después de partir, y solo sobre entrenamiento.

**Caso modificado.** El límite de crédito de Ana cambió varias veces. La predicción es del 10 de
abril de 2026. ¿Qué monto devuelve la consulta sin filtro, la que filtra por la fecha del hecho y la
que filtra también por la fecha en que el sistema lo supo?

| Pasó | Se cargó | Monto |
|---|---|---|
| 10-01 | 10-01 | 100 |
| 02-04 | 06-04 | 300 |
| 02-04 | 20-04, corrección | 250 |
| 15-05 | 15-05 | 500 |

<details><summary>Respuesta</summary>

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
create table limite (cliente, t_hecho, t_disponible, monto);
insert into limite values
 ('ana','2026-01-10','2026-01-10',100),
 ('ana','2026-04-02','2026-04-06',300),
 ('ana','2026-04-02','2026-04-20',250),   -- corrección del mismo hecho
 ('ana','2026-05-15','2026-05-15',500);
""")
prediccion = "2026-04-10"
for nombre, filtro in (("sin filtro", ":p = :p"), ("por hecho", "t_hecho <= :p"),
                       ("por instante", "t_hecho <= :p and t_disponible <= :p")):
    fila = db.execute(f"""select monto from limite where {filtro}
        order by t_hecho desc, t_disponible desc limit 1""", {"p": prediccion}).fetchone()
    print(nombre, fila[0])
```

```text
sin filtro 500
por hecho 250
por instante 300
```

El 10 de abril el sistema decía 300. Era un valor equivocado, y es el que hay que usar: producción
habría decidido con ese.

</details>

**Para hacer solo.** Revisá estas columnas para predecir abandono y decí cuáles sacás:
`motivo_de_baja`, `cuotas_atrasadas` con fecha de carga, `ultima_actualizacion` de la fila,
`cantidad_de_llamadas_de_retencion`, `provincia`.

<details><summary>Respuesta</summary>

- `motivo_de_baja` sale: solo existe si se fue.
- `cuotas_atrasadas` queda, reconstruida a la fecha de predicción.
- `ultima_actualizacion` es sospechosa: la baja modifica la fila, así que la fecha delata el resultado.
- `cantidad_de_llamadas_de_retencion` sale si las llamadas empiezan cuando el cliente pide la baja. Si son anteriores, se reconstruye a la fecha.
- `provincia` queda, si no se pisa con la baja. Que sea legítimo usarla es otra pregunta, la de los segmentos del paso 7.

</details>

**Para seguir, tenés que poder:** ante un modelo con 0,97 de área, decir qué tres preguntas hacés
por cada variable importante y qué comparación entre particiones corrés.

<details><summary>Qué tiene que decir la respuesta</summary>

- Si ese valor existía con ese contenido al predecir, si cambia como consecuencia del resultado, y quién lo escribe y cuándo.
- La misma medición con partición al azar, por fecha y por cliente. Si se derrumba, algo cruzaba.

</details>

## Paso 6: del puntaje a la decisión

**Modelo mental.** El modelo da un puntaje y alguien decide desde dónde actuar. Ese corte sale de lo
que cuesta cada error, o de cuántos casos se pueden atender. El acierto no mira ninguna de las dos cosas.

**Predicción.** Se va el 6,5 % de los clientes. Llamar a uno cuesta 20. Perderlo cuesta 400. La
llamada retiene a uno de cada cuatro de los que se iban a ir. ¿Desde qué probabilidad conviene
llamar? ¿Qué acierto tiene no llamar a nadie?

<details><summary>Respuesta</summary>

Llamar a alguien que se iba a ir ahorra, en promedio, 0,25 × 400 = 100. Conviene cuando p × 100
supera a 20: desde **0,20**. No llamar a nadie acierta el 93,5 %. Con la fórmula completa de Elkan
da lo mismo: la llamada se paga aunque acierte, y solo recupera una parte de la pérdida.

</details>

**Notas, en orden.** [Métricas de
clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) y [umbral de
decisión](../Medicion-de-modelos/umbral-de-decision.md).

**Ejemplo resuelto.** El modelo lineal del paso 3 sobre los clientes del mes 9:

```python
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from clientes import mes, meses

modelo = make_pipeline(StandardScaler(), LogisticRegression()).fit(*meses(1, 6))
X, y = mes(9)
p = modelo.predict_proba(X)[:, 1]

def contar(umbral, llamada=20, perdida=400, retiene=0.25):
    llama = p >= umbral
    vp, fp, fn = (llama & (y == 1)).sum(), (llama & (y == 0)).sum(), (~llama & (y == 1)).sum()
    costo = llamada * (vp + fp) + perdida * (fn + (1 - retiene) * vp)
    return vp, fp, fn, costo

print("abandonan", y.sum(), "de", len(y))
for umbral in (1, 0.5, 0.3, 0.2, 0.1, 0.05, 0):
    vp, fp, fn, costo = contar(umbral)
    precision = f"{vp / (vp + fp):.0%}" if vp + fp else "sin alertas"
    print(f"desde {umbral}: llama a {vp + fp}, precisión {precision}, "
          f"exhaustividad {vp / (vp + fn):.0%}, acierto {1 - (fp + fn) / len(y):.1%}, costo {costo:.0f}")
for llamada in (20, 5):
    costos = {u / 100: contar(u / 100, llamada)[3] for u in range(1, 60)}
    print(f"si llamar cuesta {llamada}: fórmula {llamada / (0.25 * 400)}, medido {min(costos, key=costos.get)}")
```

```text
abandonan 196 de 3000
desde 1: llama a 0, precisión sin alertas, exhaustividad 0%, acierto 93.5%, costo 78400
desde 0.5: llama a 4, precisión 50%, exhaustividad 1%, acierto 93.5%, costo 78280
desde 0.3: llama a 60, precisión 40%, exhaustividad 12%, acierto 93.1%, costo 77200
desde 0.2: llama a 123, precisión 33%, exhaustividad 20%, acierto 92.0%, costo 76860
desde 0.1: llama a 592, precisión 18%, exhaustividad 53%, acierto 80.7%, costo 79840
desde 0.05: llama a 1299, precisión 11%, exhaustividad 73%, acierto 59.8%, costo 89980
desde 0: llama a 3000, precisión 7%, exhaustividad 100%, acierto 6.5%, costo 118800
si llamar cuesta 20: fórmula 0.2, medido 0.16
si llamar cuesta 5: fórmula 0.05, medido 0.04
```

El corte de 0,2 es el más barato de la lista, con menos acierto que no hacer nada. El ahorro es
chico, 1.540 sobre 78.400, y eso también es un resultado: antes de operar un modelo hay que
preguntarse si lo paga. El mínimo medido (0,16) no cae justo en la fórmula porque hay un solo mes y
las probabilidades no son perfectas.

**Caso modificado.** Llamar pasa a costar 5. ¿Cuál es el umbral nuevo? ¿Hay que reentrenar? ¿Y si el
equipo solo puede hacer 100 llamadas por mes?

<details><summary>Respuesta</summary>

5 / 100 = 0,05, sin reentrenar: cambió el costo, no los clientes. En producción, el umbral nuevo sale
como otra versión del modelo. La última línea de la salida da
0,04 medido. Con un cupo de 100, se ordena y se llama a los 100 primeros. El umbral lo pone la
capacidad y se mide la precisión en esos 100.

</details>

**Para hacer solo.** Un proveedor ofrece un detector con 80 % de exhaustividad y 10 % de falsos
positivos, medido con mitad y mitad. En tu caso los positivos son el 1 %. ¿Qué precisión vas a ver?

<details><summary>Respuesta</summary>

De 10.000 casos, 100 son positivos: encuentra 80 y suma 990 alertas falsas. La precisión es 80 /
1.070 = 7,5 %. En la prueba del proveedor era 80 / 90, 89 %. Supone que las otras dos tasas se
mantienen en tus datos.

</details>

**Para seguir, tenés que poder:** contestar «tiene 98 % de acierto, ¿es bueno?» con dos preguntas, y
explicar por qué un área ROC de 0,95 puede convivir con un equipo tapado de alertas falsas.

<details><summary>Qué tiene que decir la respuesta</summary>

- Cuánto acierta no hacer nada, y qué precisión y exhaustividad tiene en el umbral que se va a usar.
- El área mide orden sobre todos los umbrales. Con muchos negativos, una tasa chica de falsos positivos ya son muchas alertas.

</details>

## Paso 7: cuándo creerle al número

**Modelo mental.** Tres dudas distintas. ¿El 0,2 quiere decir 20 %? ¿La mejora se repetiría con
otros clientes? ¿A quién le falla el promedio? Un modelo puede pasar una y reprobar las otras.

**Predicción.** Como los abandonos son pocos, alguien entrena con `class_weight="balanced"`, que les
da más peso, igual que en la tercera línea del paso 1. ¿Qué pasa con el área ROC? ¿Y con la suma de
las probabilidades, comparada con los abandonos reales?

<details><summary>Respuesta</summary>

```python
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from clientes import meses

X, y = meses(1, 6)
X_prueba, y_prueba = meses(9, 12)
for peso in (None, "balanced"):
    modelo = make_pipeline(StandardScaler(), LogisticRegression(class_weight=peso)).fit(X, y)
    p = modelo.predict_proba(X_prueba)[:, 1]
    print(f"peso {peso}: área {roc_auc_score(y_prueba, p):.3f}, anuncia {p.sum():.0f} abandonos "
          f"y hubo {y_prueba.sum()}, sobre 0.2 queda el {(p >= 0.2).mean():.0%}")
```

```text
peso None: área 0.758, anuncia 815 abandonos y hubo 791, sobre 0.2 queda el 5%
peso balanced: área 0.757, anuncia 4896 abandonos y hubo 791, sobre 0.2 queda el 82%
```

El orden es prácticamente el mismo y las probabilidades quedan infladas seis veces. Con el umbral de
0,2 del paso 6, el modelo rebalanceado manda a llamar al 82 % de los clientes.

</details>

**Notas, en orden.** [Calibración](../Medicion-de-modelos/calibracion.md), [incertidumbre de una
métrica](../Medicion-de-modelos/incertidumbre-de-una-metrica.md) y [medición por
segmentos](../Medicion-de-modelos/medicion-por-segmentos.md).

**Ejemplo resuelto.** La columna del cruce mejoró al lineal en el paso 3. ¿Es una mejora o suerte?
Se sortean clientes con reposición mil veces y se mira cuánto baila la diferencia:

```python
import numpy as np
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from clientes import mes, meses

X, y = meses(1, 6)
con_cruce = lambda X: np.column_stack([X, (X[:, 0] < 6) & (X[:, 1] == 0)])
lineal = lambda: make_pipeline(StandardScaler(), LogisticRegression())
A, B = lineal().fit(X, y), lineal().fit(con_cruce(X), y)

azar = np.random.default_rng(0)
for nombre, (Xp, yp) in (("un mes", mes(9)), ("cuatro meses", meses(9, 12))):
    a, b = A.predict_proba(Xp)[:, 1], B.predict_proba(con_cruce(Xp))[:, 1]
    difs = []
    for _ in range(1000):
        i = azar.integers(0, len(yp), len(yp))      # sortea clientes con reposición
        difs.append(roc_auc_score(yp[i], b[i]) - roc_auc_score(yp[i], a[i]))
    bajo, alto = np.quantile(difs, [0.025, 0.975])
    mejora = roc_auc_score(yp, b) - roc_auc_score(yp, a)
    print(f"{nombre}: {yp.sum()} abandonos, mejora {mejora:+.3f}, entre {bajo:+.3f} y {alto:+.3f}")
```

```text
un mes: 196 abandonos, mejora +0.008, entre -0.004 y +0.022
cuatro meses: 791 abandonos, mejora +0.012, entre +0.005 y +0.018
```

Con un mes, el intervalo incluye el cero: no se puede descartar que no mejore. Con cuatro meses ya
no. El modelo es el mismo; lo que cambió es cuántos abandonos hay para medirlo.

**Caso modificado.** Querés medir una exhaustividad cercana al 50 % con un margen de ±5 puntos.
¿Cuántos abandonos necesitás? ¿Cuántos clientes, si se va el 6,5 %?

<details><summary>Respuesta</summary>

n = 1,96² × 0,5 × 0,5 / 0,05² = 384 abandonos, unos 5.900 clientes: dos meses de este caso. Agregar
clientes que se quedan no ayuda a esa cuenta.

</details>

**Para hacer solo.** El modelo del paso 6 está calibrado en total: anuncia 815 abandonos y hubo 791.
Separalo en clientes nuevos sin compras y el resto. Escribí antes si esperás que siga calibrado en
los dos.

<details><summary>Respuesta</summary>

```python
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from clientes import meses

modelo = make_pipeline(StandardScaler(), LogisticRegression()).fit(*meses(1, 6))
X, y = meses(9, 12)
p = modelo.predict_proba(X)[:, 1]
nuevo = (X[:, 0] < 6) & (X[:, 1] == 0)
for nombre, grupo in (("nuevos sin compras", nuevo), ("el resto", ~nuevo)):
    llama = p[grupo] >= 0.2
    print(f"{nombre}: {grupo.sum()} clientes, anuncia {p[grupo].mean():.1%}, abandona {y[grupo].mean():.1%}, "
          f"exhaustividad {llama[y[grupo] == 1].mean():.0%}")
```

```text
nuevos sin compras: 375 clientes, anuncia 22.7%, abandona 56.5%, exhaustividad 42%
el resto: 11625 clientes, anuncia 6.3%, abandona 5.0%, exhaustividad 13%
```

En los nuevos sin compras anuncia menos de la mitad de lo que ocurre, y lo compensa anunciando de
más en el resto. El total cerraba porque los dos errores se tapan. Es el cruce que el lineal no
puede ver. Con la columna agregada anuncia 58,3 % en los nuevos sin compras y 5,0 % en el resto.

</details>

**Para seguir, tenés que poder:** decir en qué caso no hace falta calibrar, y qué hacés con una
mejora cuyo intervalo incluye el cero.

<details><summary>Qué tiene que decir la respuesta</summary>

- Cuando solo se ordena y se toman los primeros.
- Si el modelo nuevo es más caro o complejo, queda el viejo. Si importa mucho, se juntan más positivos. No se concluye que son iguales.

</details>

## Paso 8: un modelo es una versión que se puede cambiar

**Modelo mental.** El registro guarda versiones que no cambian y un puntero dice cuál responde, como
un digest y un tag. Una compuerta compara la candidata con la actual y con un piso antes de mover el
puntero. La compuerta solo ve lo que hay en la prueba.

**Predicción.** La compuerta deja pasar una versión si su área no baja más de 0,005 contra la
anterior. Cada mes sale una que pierde 0,004. ¿Qué pasa en diez meses? ¿Cuándo salta un piso fijo de
0,70 si se empezó en 0,776?

<details><summary>Respuesta</summary>

Pasan las diez y se perdieron 0,040: queda 0,736. El piso salta recién con la versión número veinte,
que tendría 0,696. Hacen falta los dos controles, y un piso cerca de lo que el negocio necesita, no
uno que nunca se toca.

</details>

**Notas, en orden.** [Reproducibilidad de
modelos](../Operacion-de-modelos/reproducibilidad-de-modelos.md), [registro y
promoción](../Operacion-de-modelos/registro-y-promocion.md) y [modos de
predicción](../Operacion-de-modelos/modos-de-prediccion.md).

**Ejemplo resuelto.** Son tres archivos. Primero, un registro en miniatura, `registro.py`:

```python
import hashlib, json, pickle
from pathlib import Path
import numpy as np

RAIZ = Path("registro")

def guardar(version, modelo, ficha):
    carpeta = RAIZ / version
    carpeta.mkdir(parents=True)                  # falla si la versión ya existe
    binario = pickle.dumps(modelo)
    (carpeta / "modelo.pkl").write_bytes(binario)
    ficha = {"version": version, "huella": hashlib.sha256(binario).hexdigest()[:12], **ficha}
    (carpeta / "ficha.json").write_text(json.dumps(ficha, ensure_ascii=False, indent=1))

def promover(version, motivo):
    with open(RAIZ / "historia.txt", "a") as f:  # producción es la última línea
        f.write(f"{version}\t{motivo}\n")

def cargar(version=None):
    if version is None:
        version = (RAIZ / "historia.txt").read_text().splitlines()[-1].split("\t")[0]
    ficha = json.loads((RAIZ / version / "ficha.json").read_text())
    binario = (RAIZ / version / "modelo.pkl").read_bytes()
    if hashlib.sha256(binario).hexdigest()[:12] != ficha["huella"]:
        raise ValueError("el archivo no es el que se registró")
    return pickle.loads(binario), ficha          # solo archivos propios: pickle ejecuta código

def puntuar(modelo, ficha, tabla):
    filas = np.column_stack([tabla[c] for c in ficha["columnas"]])
    return modelo.predict_proba(filas)[:, 1]
```

Después las tablas, `tablas.py`. El argumento `a_la_fecha` elige entre lo que se sabía al predecir y
lo que la tabla dice hoy:

```python
import numpy as np
from clientes import COLUMNAS, mes

def tabla(numero, a_la_fecha):
    X, y = mes(numero)
    t = dict(zip(COLUMNAS, X.T))
    t["nuevo_inactivo"] = ((t["antigüedad"] < 6) & (t["compras"] == 0)).astype(int)
    t["reclamos"] = np.random.default_rng([8, numero]).poisson(1, len(y))
    if not a_la_fecha:
        t["reclamos"][y == 1] = 0        # la baja cierra los reclamos y pisa el valor
    return t, y

def juntar(numeros, a_la_fecha):
    partes = [tabla(m, a_la_fecha) for m in numeros]
    return ({c: np.concatenate([t[c] for t, _ in partes]) for c in partes[0][0]},
            np.concatenate([y for _, y in partes]))
```

Y el entrenamiento con sus compuertas, `paso8.py`. Crea la carpeta `registro/`, y si ya existe **la
borra**: por eso conviene una carpeta vacía. La versión 2 suma los reclamos, leídos de la tabla de
hoy:

```python
import shutil
import numpy as np
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from registro import RAIZ, cargar, guardar, promover, puntuar
from tablas import juntar

ENTRENA, PRUEBA, UMBRAL = range(1, 5), range(7, 9), 0.2

def registrar(version, modelo, columnas, a_la_fecha=False):
    t, y = juntar(ENTRENA, a_la_fecha)
    modelo.fit(np.column_stack([t[c] for c in columnas]), y)
    ficha = {"columnas": columnas, "umbral": UMBRAL, "entrena": list(ENTRENA), "prueba": list(PRUEBA)}
    t, y = juntar(PRUEBA, a_la_fecha)
    p = puntuar(modelo, ficha, t)
    ficha["area"] = round(roc_auc_score(y, p), 3)
    ficha["sobre_umbral"] = round(float((p >= UMBRAL).mean()), 3)
    guardar(version, modelo, ficha)

def compuertas(version, anterior=None):
    ficha = cargar(version)[1]
    pasa = {"piso de 0,70": ficha["area"] >= 0.70,
            "entre 1 % y 15 % sobre el umbral": 0.01 <= ficha["sobre_umbral"] <= 0.15}
    if anterior:
        pasa["no baja más de 0,005"] = ficha["area"] >= cargar(anterior)[1]["area"] - 0.005
    print(version, ficha["area"], ficha["sobre_umbral"], pasa)
    return all(pasa.values())

if __name__ == "__main__":
    shutil.rmtree(RAIZ, ignore_errors=True)      # borra la carpeta registro de la corrida anterior
    base = ["antigüedad", "compras", "atraso"]
    registrar("v1", make_pipeline(StandardScaler(), LogisticRegression()), base)
    if compuertas("v1"):
        promover("v1", "primera versión")
    registrar("v2", HistGradientBoostingClassifier(random_state=0), base + ["reclamos"])
    if compuertas("v2", "v1"):
        promover("v2", "suma reclamos")
    print((RAIZ / "historia.txt").read_text())
```

```text
v1 0.776 0.05 {'piso de 0,70': True, 'entre 1 % y 15 % sobre el umbral': True}
v2 0.913 0.092 {'piso de 0,70': True, 'entre 1 % y 15 % sobre el umbral': True, 'no baja más de 0,005': True}
v1	primera versión
v2	suma reclamos
```

La versión 2 pasó todo. Ganó 0,137 de área con una sola columna, y ninguna compuerta pregunta si una
mejora es demasiado buena. Vos ya sabés por el paso 5 qué hay adentro. En un equipo real, esto sale
a producción.

El límite de 0,005 sirve para ver el mecanismo, pero es más chico que el ruido de la prueba. La
versión 3 del paso 9 vale casi lo mismo que la 1. Con estos dos meses, el *bootstrap* del paso 7
pone la diferencia entre las dos en cualquier punto de −0,011 a +0,013. Con un límite tan ajustado,
la compuerta aprueba o veta en parte por azar. En un caso real, medí antes ese intervalo y poné el
límite por encima, o sumá meses de prueba.

**Caso modificado.** Antes de promover, la versión 2 podría haber corrido un mes en sombra: recibe
los pedidos reales y su respuesta no se usa. ¿Qué se ve sin esperar ninguna etiqueta?

<details><summary>Respuesta</summary>

```python
from registro import cargar, puntuar
from tablas import tabla

t, _ = tabla(9, a_la_fecha=True)                 # los pedidos reales del mes 9
decide = {}
for version in ("v1", "v2"):
    modelo, ficha = cargar(version)
    decide[version] = puntuar(modelo, ficha, t) >= ficha["umbral"]
    print(version, f"sobre el umbral {decide[version].mean():.1%}, en la prueba {ficha['sobre_umbral']:.1%}")
print("deciden distinto en", (decide["v1"] != decide["v2"]).sum(), "de", len(t["atraso"]))
```

```text
v1 sobre el umbral 4.1%, en la prueba 5.0%
v2 sobre el umbral 6.3%, en la prueba 9.2%
deciden distinto en 236 de 3000
```

Con datos reales manda sobre el umbral al 6,3 %, y en la prueba mandaba al 9,2 %. Con 3.000
clientes, el azar mueve ese número alrededor de medio punto; tres puntos piden una explicación. La
sombra no dijo que el modelo es malo: dijo que la prueba y producción no se parecen.

</details>

**Para hacer solo.** Entrená dos veces el mismo *boosting* y compará la huella del archivo. Después
cambiá la semilla, y después solo el orden de las filas. ¿Cuáles esperás iguales?

<details><summary>Respuesta</summary>

```python
import hashlib, pickle
import numpy as np
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.metrics import roc_auc_score
from clientes import meses

X, y = meses(1, 4)
X_prueba, y_prueba = meses(7, 8)
otro_orden = np.random.default_rng(0).permutation(len(y))
for nombre, semilla, filas in (("original", 0, slice(None)), ("repetido", 0, slice(None)),
                               ("otra semilla", 1, slice(None)), ("otro orden de filas", 0, otro_orden)):
    modelo = HistGradientBoostingClassifier(random_state=semilla).fit(X[filas], y[filas])
    huella = hashlib.sha256(pickle.dumps(modelo)).hexdigest()[:8]
    area = roc_auc_score(y_prueba, modelo.predict_proba(X_prueba)[:, 1])
    print(f"{nombre}: huella {huella}, área {area:.4f}")
```

```text
original: huella f3d48008, área 0.7716
repetido: huella f3d48008, área 0.7716
otra semilla: huella abdb758b, área 0.7730
otro orden de filas: huella 7bca074e, área 0.7703
```

Con todo igual sale el mismo archivo. Con otro orden de filas sale otro modelo, y la semilla era la
misma: una consulta sin `ORDER BY` alcanza para no poder rehacerlo. Las áreas quedan a menos de
0,003 entre sí: son modelos equivalentes, no idénticos. En tu máquina la huella puede ser otra; lo
que importa es cuáles coinciden.

</details>

**Para seguir, tenés que poder:** decir por qué el umbral va en la ficha de la versión y por qué no
cargarías con `pickle` un modelo bajado de internet.

<details><summary>Qué tiene que decir la respuesta</summary>

- Otra versión puede repartir distinto los puntajes; con el corte viejo cambia cuántos casos se accionan. Por lo mismo, cambiar solo el umbral es publicar una versión nueva, con los mismos pesos, que pasa por las compuertas.
- Cargarlo puede ejecutar código. La huella dice que el archivo es el mismo que se registró, no que sea inofensivo.

</details>

## Paso 9: vigilar y volver

**Modelo mental.** Un modelo que falla sigue contestando. La etiqueta tarda, así que primero se miran señales
que no la necesitan: datos que llegan mal y puntajes que se reparten distinto. Volver a la versión
anterior corta el daño si la causa está en el modelo.

**Predicción.** La versión 2 ya está en producción y responde el mes 10. Nadie sabe todavía quién se
va a ir. ¿Qué número mirás primero? ¿Volver a la 1 arregla el problema? ¿Y si lo que falló fuera la
tabla de cuotas atrasadas, que usan las dos?

**Notas, en orden.** [Monitoreo de modelos](../Operacion-de-modelos/monitoreo-de-modelos.md) y
[reentrenamiento](../Operacion-de-modelos/reentrenamiento.md).

**Ejemplo resuelto.** `paso9.py` sirve tres meses, compara cada uno con la prueba y, si algo no
cierra, mueve el puntero. Usa el registro que dejó `paso8.py`. Para repetirlo, corré antes
`paso8.py` otra vez.

```python
from sklearn.metrics import roc_auc_score
from registro import RAIZ, cargar, promover, puntuar
from tablas import tabla

servido = {}                                     # lo que recibió y contestó cada mes
for numero in (10, 11, 12):
    modelo, ficha = cargar()
    t, _ = tabla(numero, a_la_fecha=True)        # al responder se ven los reclamos de ese día
    p = puntuar(modelo, ficha, t)
    servido[numero] = (ficha["version"], t, p)
    sobre = (p >= ficha["umbral"]).mean()
    alarma = abs(sobre - ficha["sobre_umbral"]) > 0.02
    print(f"mes {numero}, {ficha['version']}: sobre el umbral {sobre:.1%}, en la prueba "
          f"{ficha['sobre_umbral']:.1%}{'  ALARMA' if alarma else ''}")
    if alarma:
        promover("v1", f"mes {numero}: {ficha['version']} no reparte como en la prueba")

print("\nCuando maduran las etiquetas:")
for numero, (version, t, p) in servido.items():
    hoy, y = tabla(numero, a_la_fecha=False)     # la tabla, leída después
    con_v1 = puntuar(*cargar("v1"), t)
    cambio = hoy["reclamos"] != t["reclamos"]
    print(f"mes {numero}, {version}: área {roc_auc_score(y, p):.3f} (v1: {roc_auc_score(y, con_v1):.3f}), "
          f"anunció {p.sum():.0f} abandonos y hubo {y.sum()}")
    print(f"  reclamos que cambiaron desde entonces: {cambio.sum()}, "
          f"de clientes que se fueron: {(cambio & (y == 1)).sum()}")
print("\n" + (RAIZ / "historia.txt").read_text())
```

```text
mes 10, v2: sobre el umbral 6.1%, en la prueba 9.2%  ALARMA
mes 11, v1: sobre el umbral 4.6%, en la prueba 5.0%
mes 12, v1: sobre el umbral 4.9%, en la prueba 5.0%

Cuando maduran las etiquetas:
mes 10, v2: área 0.527 (v1: 0.764), anunció 150 abandonos y hubo 184
  reclamos que cambiaron desde entonces: 120, de clientes que se fueron: 120
mes 11, v1: área 0.759 (v1: 0.759), anunció 211 abandonos y hubo 208
  reclamos que cambiaron desde entonces: 122, de clientes que se fueron: 122
mes 12, v1: área 0.766 (v1: 0.766), anunció 208 abandonos y hubo 203
  reclamos que cambiaron desde entonces: 127, de clientes que se fueron: 127

v1	primera versión
v2	suma reclamos
v1	mes 10: v2 no reparte como en la prueba
```

Es el ciclo completo, y conviene leerlo en orden:

1. **La alarma sonó sin etiquetas**, al terminar el primer mes. La tolerancia de dos puntos es unas cuatro veces el ruido de una muestra de 3.000.
2. **Volver funcionó** porque la causa estaba en el modelo, la versión 1 todavía recibía todas sus columnas y su umbral viajó con ella.
3. **Las etiquetas confirmaron después.** La versión 2 ordenaba casi al azar, 0,527, donde la 1 habría dado 0,764.
4. **La causa apareció al comparar lo servido con la tabla de ahora.** Solo cambiaron clientes que se fueron: la columna se pisa con el resultado.
5. **Lo decidido en el mes 10 no se deshizo.** Esas llamadas ya se hicieron y hay que tratarlas aparte.

La historia del registro conserva los tres movimientos con su motivo. Es lo que va a leer quien
pregunte dentro de un año qué pasó.

**Caso modificado.** En el mes 13 la tabla de cobranzas no se carga y `atraso` llega en cero para
todos. Escribí qué va a pasar con cada versión y qué control lo ve primero.

<details><summary>Respuesta</summary>

```python
from sklearn.metrics import roc_auc_score
from registro import cargar, puntuar
from tablas import tabla

t, y = tabla(13, a_la_fecha=True)
rota = {**t, "atraso": t["atraso"] * 0}          # la tabla de cobranzas no se cargó
for version in ("v1", "v2"):
    modelo, ficha = cargar(version)
    for nombre, datos in (("sana", t), ("rota", rota)):
        p = puntuar(modelo, ficha, datos)
        print(f"{version} {nombre}: atraso en cero {(datos['atraso'] == 0).mean():.0%}, "
              f"sobre el umbral {(p >= 0.2).mean():.1%}, área {roc_auc_score(y, p):.3f}")
```

```text
v1 sana: atraso en cero 68%, sobre el umbral 4.3%, área 0.773
v1 rota: atraso en cero 100%, sobre el umbral 0.0%, área 0.726
v2 sana: atraso en cero 68%, sobre el umbral 7.2%, área 0.533
v2 rota: atraso en cero 100%, sobre el umbral 1.6%, área 0.523
```

Volver no arregla nada, porque la versión 1 recibe la misma tabla rota. Con ella no se llama a
nadie, y ningún proceso da error. El control más directo es el del dato: cero atrasos en el 100 % de los
clientes, cuando lo normal es 68 %. Corresponde arreglar la carga y, mientras tanto, pasar a una
respuesta de reserva que no use esa tabla: el puntaje del mes anterior o no llamar. No hay que reentrenar con ese mes: el modelo aprendería que el atraso no existe.

</details>

**Para hacer solo.** Corregí el error y proponé la versión siguiente. Entrená una 3 con los reclamos
a la fecha, y una 4 sin reclamos y con la columna del cruce. Con las compuertas de `paso8.py`, ¿cuál
promovés?

<details><summary>Respuesta</summary>

```python
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from paso8 import compuertas, registrar

base = ["antigüedad", "compras", "atraso"]
registrar("v3", HistGradientBoostingClassifier(random_state=0),
          base + ["reclamos"], a_la_fecha=True)
registrar("v4", make_pipeline(StandardScaler(), LogisticRegression()),
          base + ["nuevo_inactivo"], a_la_fecha=True)
for version in ("v3", "v4"):
    print("  se puede promover:", compuertas(version, "v1"))
```

```text
v3 0.776 0.046 {'piso de 0,70': True, 'entre 1 % y 15 % sobre el umbral': True, 'no baja más de 0,005': True}
  se puede promover: True
v4 0.791 0.05 {'piso de 0,70': True, 'entre 1 % y 15 % sobre el umbral': True, 'no baja más de 0,005': True}
  se puede promover: True
```

Las dos pasan. La 3 es un *boosting* con una columna más y empata con la 1: no hay motivo para
operarla. La 4 mejora 0,015 con una columna que se calcula con datos que ya estaban, y el intervalo
de esa mejora, de +0,008 a +0,024, no incluye el cero. Es la candidata, y ahora falta lo que la 2 se
salteó: un mes en sombra. Pasar las compuertas habilita a promover; no obliga.

</details>

**Para seguir, tenés que poder:** ordenar qué revisás cuando suena una alerta, y contestar «¿cada
cuánto reentrenamos?» sin decir un número.

<details><summary>Qué tiene que decir la respuesta</summary>

- Qué cambió de lo nuestro, si el dato está roto, si lo servido coincide con lo recalculado, si empezó con una versión nueva y, al final, si cambió el mundo.
- Se mide con historia: se entrena hasta un mes, se evalúa en los siguientes y se ve a qué edad cae por debajo de lo tolerable. Lo acota cuánto tarda la etiqueta. Una alarma de deriva sola no alcanza.

</details>

## Las seis preguntas del final

Con los nueve pasos hechos, tendrías que poder contestarlas sin abrir una nota. Cada enlace lleva a
donde se controla la respuesta.

1. ¿Por qué mi modelo anda bien en las pruebas y mal en producción? [Fuga de datos](../Aprendizaje/fuga-de-datos.md) y [variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md).
2. Tiene 98 % de acierto: ¿es bueno, y desde qué puntaje actúo? [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) y [umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md).
3. Tengo una tabla con historia: ¿con qué empiezo? [Familias de modelos](../Aprendizaje/familias-de-modelos.md).
4. ¿Cómo armo los datos sin que se cuele el futuro? [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md).
5. ¿Cómo publico una versión y cómo vuelvo? [Registro y promoción](../Operacion-de-modelos/registro-y-promocion.md).
6. ¿Cuándo hay que reentrenar? [Reentrenamiento](../Operacion-de-modelos/reentrenamiento.md).

## Repetirlo con un caso propio

Estos datos eran limpios, independientes y no cambiaban con el tiempo. Los tuyos no van a ser así.
Elegí una decisión que alguien ya toma con una regla, y empezá por lo que en la ruta vino dado: qué
es la etiqueta, cuándo se conoce y qué se sabía en cada fecha. Si la regla alcanza, terminaste: es
uno de los casos en que [no hace falta un modelo](fundamentos-de-machine-learning.md).

Para ir más hondo están las [fuentes](fuentes-de-machine-learning.md); para los términos, el
[glosario](glosario-de-machine-learning.md); para las bibliotecas y sus valores por defecto, la
[ficha de herramientas](../Operacion-de-modelos/herramientas-de-machine-learning.md).
