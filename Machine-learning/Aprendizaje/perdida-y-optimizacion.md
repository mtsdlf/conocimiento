---
resumen: >-
  La pérdida es el número que mide cuánto se equivoca un modelo sobre los ejemplos, y la optimización
  es el procedimiento que mueve sus parámetros para achicarlo.
estado: vigente
estabilidad: estable
fuentes:
  - "James y otros, ISLP, sección 10.7: https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html"
  - "Goodfellow, Bengio y Courville, Deep Learning, cap. 5, sección 5.9, pasajes: https://www.deeplearningbook.org/contents/ml.html"
  - "Goodfellow, Bengio y Courville, Deep Learning, cap. 8, secciones 8.1 a 8.3, pasajes: https://www.deeplearningbook.org/contents/optimization.html"
  - "Goodfellow, Bengio y Courville, Deep Learning, cap. 6, pasajes: https://www.deeplearningbook.org/contents/mlp.html"
  - "Wilson y otros, The Marginal Value of Adaptive Gradient Methods (2017), abstract: https://arxiv.org/abs/1705.08292"
  - "Choi y otros, On Empirical Comparisons of Optimizers (2019), abstract: https://arxiv.org/abs/1910.05446"
  - "Machine-learning/.investigacion/aprendizaje.md (sección 1)"
aliases: [función de pérdida, loss, loss function, función de costo, descenso por gradiente, gradient descent, SGD, tasa de aprendizaje, learning rate, log-loss, entropía cruzada]
creado: 2026-12-26
revisado: 2026-12-27
---

# Pérdida y optimización

La pérdida es el número que mide cuánto se equivoca un modelo sobre los ejemplos, y la optimización
es el procedimiento que mueve sus parámetros para achicarlo.

«Que aprenda» es una instrucción que una máquina no puede seguir; «hacé más chico este número», sí. La
pérdida traduce el objetivo a un número, y esa traducción decide qué aprende el modelo.

## La pérdida elige qué error duele más

Cinco entregas tardaron 2, 2, 3, 3 y 20 días. ¿Qué número único las predice mejor? Depende de cómo se
cobre el error:

| Predicción | Suma de errores absolutos | Suma de errores al cuadrado |
|---|---|---|
| 3 días (la mediana) | **19** | 291 |
| 6 días (el promedio) | 28 | **246** |

Los datos son los mismos y la respuesta cambia (cuenta propia). Por qué pasa y cuál conviene está en
[Error de predicción](../Medicion-de-modelos/error-de-prediccion.md).

Cuando se predice una probabilidad, la pérdida habitual es la **pérdida logarítmica** (*log-loss*):
el logaritmo, con signo cambiado, de la probabilidad que el modelo le dio a lo que ocurrió. Si el
cliente no pagó y el modelo había dicho 0,9 de riesgo, cuesta 0,105. Si había dicho 0,6, cuesta
0,51. Si había dicho 0,01, cuesta 4,6. Castiga sobre todo estar seguro y equivocado.

## Bajar la cuesta de a pasos

El **gradiente** dice cuánto cambia la pérdida al mover un poco cada parámetro. El descenso por
gradiente repite tres pasos:

1. Calcula la pérdida y su gradiente con los parámetros actuales.
2. Mueve cada parámetro un poco en contra de su gradiente.
3. Vuelve a empezar, hasta que la pérdida deja de bajar o se corta antes.

El tamaño del paso lo fija la **tasa de aprendizaje**. ISLP resume la garantía: «For a small enough
value of the learning rate ρ, this step will decrease the objective».

Un ejemplo con un solo parámetro `w`, pérdida `(w − 3)²` y punto de partida 0. El mínimo está en 3 y
el gradiente es `2(w − 3)`:

```python
def descenso(tasa, pasos=5):
    w, camino = 0, []
    for _ in range(pasos):
        w -= tasa * 2 * (w - 3)
        camino.append(round(w, 2))
    return camino
```

| Tasa | Valores de `w` en los cinco primeros pasos | Qué pasa |
|---|---|---|
| 0,01 | 0,06 · 0,12 · 0,18 · 0,23 · 0,29 | avanza, muy lento |
| 0,1 | 0,6 · 1,08 · 1,46 · 1,77 · 2,02 | se acerca a 3 |
| 1,1 | 6,6 · −1,32 · 8,18 · −3,22 · 10,47 | se pasa cada vez más y diverge |

Se ejecutó en Python 3 sin bibliotecas. Es parecido a un autoescalador: con poca ganancia reacciona
tarde y con demasiada oscila (analogía de la base).

## Con millones de filas se mira una muestra por paso

Calcular el gradiente con toda la tabla para dar un solo paso es caro. El descenso **estocástico**
(SGD) lo estima con un lote chico de filas, distinto en cada paso. Según *Deep Learning*, «Nearly
all of deep learning is powered by one very important algorithm: stochastic gradient descent». Los
lotes más grandes estiman mejor, «but with less than linear returns»: cuadruplicar el lote no da un
gradiente cuatro veces más exacto.

El precio es ruido. La pérdida de un lote sube y baja aunque el entrenamiento ande bien, y por eso
se mira la tendencia. Una vuelta completa a los datos se llama **época**.

No todos los modelos se ajustan así. Un árbol se arma eligiendo cortes, y el *boosting* agrega
árboles que corrigen el error anterior ([Familias de modelos](familias-de-modelos.md)). Cómo se
obtiene el gradiente en una red de muchas capas es la retropropagación ([Redes
neuronales](redes-neuronales.md)).

## Lo que se minimiza no es lo que importa

Al negocio le importa cuántos fraudes se frenan o cuánta plata se pierde. Eso casi nunca se puede
optimizar directo. El acierto, por ejemplo, no cambia si un parámetro se mueve apenas: el gradiente
es cero y no dice para dónde ir. *Deep Learning* lo reconoce: a veces la función que importa «is not
one that can be optimized efficiently», y en su lugar se minimiza una **pérdida sustituta**
(*surrogate*).

Quedan entonces tres números, y conviene no mezclarlos (lectura de la base):

- **La pérdida** guía el ajuste, sobre entrenamiento.
- **La métrica** compara modelos, sobre validación. Por ejemplo, [precisión y exhaustividad](../Medicion-de-modelos/metricas-de-clasificacion.md).
- **El costo de decidir** fija desde qué puntaje se actúa ([Umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md)).

Una pérdida que baja con una métrica quieta es normal: el modelo gana seguridad sin cambiar sus
decisiones.

## Leer la curva antes de cambiar el modelo

Lo primero ante un entrenamiento que anda mal es graficar la pérdida por paso, en entrenamiento y en
validación.

- **Oscila fuerte o sube:** la tasa es alta. Bajala.
- **Baja muy despacio, o se queda en un valor alto:** la tasa puede ser baja. *Deep Learning* avisa que con una tasa inicial demasiado baja «learning may become stuck with a high cost value».
- **Baja en entrenamiento y sube en validación:** empezó el sobreajuste. Se corta ahí ([Generalización](generalizacion.md)).
- **Da infinito o deja de ser un número:** el paso divergió, o hay un dato roto en la entrada (lectura de la base).

En la regresión lineal y la logística, la superficie tiene un solo valle. Un descenso bien configurado
llega al mismo mínimo desde cualquier lado si hay regularización cuadrática, o si no hay columnas
redundantes ni clases perfectamente separables. En una red no hay esa garantía: el resultado
«is sensitive to the values of the initial parameters». Por eso dos corridas con distinta semilla
dan modelos distintos, y conviene [guardar la
semilla](../Operacion-de-modelos/reproducibilidad-de-modelos.md).

> [!IMPORTANT]
> **Qué optimizador conviene en una red.** Wilson y otros (2017) sostienen que las soluciones de los
> métodos adaptativos, que ajustan el paso de cada parámetro, «generalize worse (often significantly
> worse) than SGD». Choi y otros (2019) responden que el espacio de hiperparámetros explorado «may be
> the single most important factor explaining the rankings»: con ajuste suficiente, los adaptativos no
> deberían rendir peor. La lección sirve para cualquier comparación: antes de creer que A le gana a B,
> hay que preguntar cuánto se ajustó cada uno (lectura de la base).

## Cuánto hay que tocar

Con modelos lineales o árboles de una biblioteca, casi nunca hace falta elegir el optimizador: el que
trae por defecto suele alcanzar (lectura de la base). Sí conviene revisar
que la pérdida corresponda al problema: absoluta o cuadrática para cantidades, logarítmica para
probabilidades. En una red, el punto de partida de esta base es un optimizador adaptativo como Adam,
y el primer hiperparámetro a ajustar es la tasa.

La sección 10.7 de ISLP trae la regla de actualización y una figura que muestra cómo el descenso
puede quedar en un mínimo que no es el mejor.
