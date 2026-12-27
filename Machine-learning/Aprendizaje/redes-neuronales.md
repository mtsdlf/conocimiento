---
resumen: >-
  Una red neuronal es una función hecha de capas que alternan sumas ponderadas con una operación no
  lineal; se ajusta por descenso por gradiente y se justifica sobre todo con texto, imágenes o sonido.
estado: vigente
estabilidad: estable
fuentes:
  - "Goodfellow, Bengio y Courville, Deep Learning, cap. 6, pasajes: https://www.deeplearningbook.org/contents/mlp.html"
  - "James y otros, ISLP, secciones 10.1, 10.6, 10.7 y 10.8: https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html"
  - "Zhang y otros, Understanding deep learning requires rethinking generalization (2016), introducción: https://arxiv.org/abs/1611.03530"
  - "Grinsztajn y otros, Why do tree-based models still outperform deep learning on tabular data? (NeurIPS 2022), introducción y hallazgos: https://arxiv.org/abs/2207.08815"
  - "Machine-learning/.investigacion/aprendizaje.md (sección 5)"
aliases: [red neuronal, neural network, deep learning, aprendizaje profundo, MLP, perceptrón multicapa, retropropagación, backpropagation, ReLU, función de activación]
creado: 2026-12-26
revisado: 2026-12-27
---

# Redes neuronales

Una red neuronal es una función hecha de capas que alternan sumas ponderadas con una operación no
lineal; se ajusta por descenso por gradiente y se justifica sobre todo con texto, imágenes o sonido.

Un modelo lineal necesita que alguien le arme las variables útiles. En una foto, esa tarea es casi
imposible a mano: ningún píxel solo dice «hay un gato». La red aprende sus propias variables
intermedias en cada capa, a partir del dato crudo.

## Sumas ponderadas con un quiebre en el medio

Cada **neurona** hace dos cosas: suma sus entradas multiplicadas por un peso, más una constante, y
pasa el resultado por una función no lineal. Una muy usada es ReLU, que deja pasar lo positivo y
convierte lo negativo en cero. Las salidas de una capa son las entradas de la siguiente.

El quiebre es indispensable. Una suma ponderada de sumas ponderadas es otra suma ponderada, así que
cien capas sin ReLU equivalen a un modelo lineal.

El caso clásico es la **o exclusiva**: la respuesta es 1 si exactamente una de dos entradas es 1.
Ninguna recta separa los cuatro casos. Con dos neuronas ReLU y pesos puestos a mano, sale:

`respuesta = ReLU(a + b) − 2 · ReLU(a + b − 1)`

| a | b | ReLU(a + b) | ReLU(a + b − 1) | Respuesta |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 2 | 1 | 0 |

La segunda neurona detecta «están las dos», una variable intermedia que nadie cargó en la tabla.

## La retropropagación reparte la culpa; el optimizador corrige

Para bajar la [pérdida](perdida-y-optimizacion.md) hay que saber cuánto influyó cada peso, aunque
esté a diez capas de la salida. La **retropropagación** lo calcula con la regla de la cadena, en
cuatro pasos:

1. **Ida.** Se calcula la predicción y se guardan los valores intermedios.
2. **Error.** Se compara con la etiqueta.
3. **Vuelta.** De la última capa a la primera, cada peso recibe su parte del error, usando los valores guardados.
4. **Paso.** El optimizador mueve cada peso en contra de su gradiente.

Los tres primeros calculan; solo el cuarto cambia algo. Se suele llamar «retropropagación» a todo el
entrenamiento, pero la actualización es del descenso por gradiente.

Un paso completo, con una sola neurona. La entrada es 2, el peso de entrada `w` vale 0,5, el de
salida `v` vale 1 y la etiqueta es 1:

- **Ida:** la neurona da ReLU(0,5 · 2) = 1. La probabilidad es 1 / (1 + e⁻¹) = 0,731 y la pérdida logarítmica, 0,313.
- **Vuelta:** el error en la salida es 0,731 − 1 = −0,269. Para `v` se multiplica por la salida de la neurona: −0,269. Para `w` se multiplica por `v` y por la entrada: −0,538.
- **Paso con tasa 0,1:** `v` pasa a 1,027 y `w` a 0,554. La probabilidad sube a 0,757 y la pérdida baja a 0,278.

La cuenta se verificó con Python. Guardar los valores intermedios de la ida explica por qué entrenar
ocupa más memoria que predecir (lectura de la base).

## Poder representar una función no es aprenderla

El teorema de aproximación universal dice que una red grande puede representar casi cualquier
función. *Deep Learning* agrega la salvedad: «We are not guaranteed, however, that the training
algorithm will be able to learn that function». La optimización puede no encontrarla, o encontrar
otra que sobreajusta.

Se ve con la misma o exclusiva. La fórmula de arriba prueba que dos neuronas ocultas alcanzan. Se
entrenó la red desde 50 puntos de partida al azar por cada tamaño:

| Neuronas ocultas | Corridas que aprendieron la función |
|---|---|
| 2 | 10 de 50 |
| 4 | 26 de 50 |
| 8 | 48 de 50 |

La red más chica podía resolverlo y falló cuatro de cada cinco veces, según con qué pesos arrancó.
(Simulación propia en Python sin bibliotecas: pesos iniciales uniformes entre −1 y 1, semillas 0 a
49, 2.000 pasos con los cuatro casos, tasa 0,5; «aprendió» es pérdida media menor que 0,05.) El
tamaño extra acá ayudó a encontrar la solución, y no a representarla.

El tamaño también permite memorizar. Zhang y otros (2016) mostraron que redes corrientes «easily
fit a random labeling of the training data»: aprenden hasta etiquetas sorteadas. Que aun así
generalicen con datos reales no tiene todavía una explicación cerrada. Esa discusión sigue en
[Generalización](generalizacion.md), con el doble descenso.

## Dónde se justifica el gasto

- **Texto, imágenes y sonido.** Es donde ISLP ubica sus éxitos. Conviene partir de una red ya entrenada antes que empezar de cero (lectura de la base).
- **Tablas mezcladas con texto o fotos.** Una red puede ajustar todo junto. Grinsztajn y otros señalan que los árboles no son diferenciables y por eso no se entrenan unidos a otros bloques de una red.
- **Tablas solas.** Primero van las opciones más simples. En el ejemplo de ISLP con 176 filas de entrenamiento, una red de 1.345 parámetros no superó a la regresión lineal; los autores admiten que con más ajuste quizá la igualaría. El estado de la discusión está en [Familias de modelos](familias-de-modelos.md).

A cambio de flexibilidad se paga más ajuste, más cómputo, resultados que dependen de la semilla y
una función difícil de leer.

Los modelos de lenguaje son redes con una arquitectura particular. Cómo procesan texto se explica en
[Transformer](../../IA/Modelos/transformer.md), y cómo se entrenan, en
[Preentrenamiento](../../IA/Modelos/preentrenamiento.md).

## Una red que no aprende: qué revisar primero

Es un orden de la base; los pasos 1 y 3 son costumbre del oficio.

1. **Probá que pueda memorizar veinte filas.** Si no llega a una pérdida casi nula, hay un error en el código, en las etiquetas o en la tasa. Más datos no lo arreglan.
2. **Graficá la pérdida** de entrenamiento y validación. Si oscila o sube, bajá la tasa; si validación empeora, cortá antes o regularizá.
3. **Escalá las variables.** Un ingreso en millones al lado de una antigüedad en años desbalancea los gradientes. Los árboles no tienen ese problema, porque solo comparan contra un corte.
4. **Repetí con varias semillas** antes de decir que una versión es mejor. La diferencia puede ser el punto de partida.

> [!NOTE]
> Sin fuente todavía: las heurísticas de los pasos 1 y 3.

Una neurona de estas es una cuenta, y el parecido con una del cerebro es sobre todo el nombre
(lectura de la base). *Deep learning* es la parte de machine learning que usa redes con varias
capas.

Para seguir, la sección 10.7 de ISLP deriva la retropropagación con pocas fórmulas; el capítulo 6 de
*Deep Learning* da el detalle.
