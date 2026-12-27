---
resumen: >-
  Un modelo está calibrado cuando sus probabilidades se cumplen: de los casos a los que les pone
  0,7, ocurre cerca del 70 %.
estado: vigente
estabilidad: estable
fuentes:
  - "Niculescu-Mizil y Caruana, Predicting Good Probabilities With Supervised Learning (ICML 2005), abstract, métodos y tamaño de muestra: https://www.cs.cornell.edu/~alexn/papers/calibration.icml05.crc.rev3.pdf"
  - "Guo y otros, On Calibration of Modern Neural Networks (ICML 2017), abstract, definiciones y resultados: https://arxiv.org/pdf/1706.04599"
  - "scikit-learn, Probability calibration, pasajes: https://scikit-learn.org/stable/modules/calibration.html"
  - "Van Calster y otros, Calibration: the Achilles heel of predictive analytics (BMC Medicine 2019), abstract: https://pubmed.ncbi.nlm.nih.gov/31842878/"
  - "Van Calster y otros, guía del grupo STRATOS sobre medidas de desempeño para IA predictiva en medicina (preprint, primera versión de diciembre de 2024), abstract y pasajes: https://arxiv.org/pdf/2412.10288"
  - "Elkan, The Foundations of Cost-Sensitive Learning (IJCAI 2001), secciones 1 y 2 y cierre: https://cseweb.ucsd.edu/~elkan/rescale.pdf"
  - "van den Goorbergh y otros, The harm of class imbalance corrections for risk prediction models (2022), abstract e introducción: https://arxiv.org/pdf/2202.09101"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección 3)"
aliases: [calibration, probabilidad calibrada, diagrama de fiabilidad, reliability diagram, calibration plot, Platt scaling, regresión isotónica, temperature scaling, Brier score, ECE, error de calibración esperado]
creado: 2026-12-26
revisado: 2026-12-27
---

# Calibración

Un modelo está calibrado cuando sus probabilidades se cumplen: de los casos a los que les pone
0,7, ocurre cerca del 70 %.

Un modelo puede ordenar los casos a la perfección y dar números que no quieren decir lo que parecen. Si solo se toman
los 300 puntajes más altos, no importa. Si el número entra en una cuenta («0,05 por 500 de pérdida»), una probabilidad
falsa da una decisión equivocada. El [umbral por costos](umbral-de-decision.md) depende de que esté calibrado.

## El mismo orden con probabilidades falsas

En el [ejemplo de la vertical](medicion-de-modelos.md) hay 10.000 operaciones y 200 fraudes. El modelo A
se entrenó con la proporción real. El B se entrenó después de descartar operaciones legítimas hasta dejar tantas como
fraudes. Suponiendo que B aprendió bien ese mundo de mitad y mitad, sus puntajes quedan así:

| Operaciones | Fraude observado | Puntaje de A | Puntaje de B |
|---|---|---|---|
| 100 | 80 % | 0,80 | 0,99 |
| 200 | 30 % | 0,30 | 0,95 |
| 800 | 5 % | 0,05 | 0,72 |
| 1.000 | 1 % | 0,01 | 0,33 |
| 7.900 | 0,13 % | 0,001 | 0,06 |

Los dos ordenan igual y tienen la misma área ROC, 0,95. Pero sumando los puntajes de B se esperan 1.660 fraudes, y hubo
200. Con el umbral de 0,02 que piden los costos, B avisa sobre las 10.000 operaciones y cuesta 98.000. A cuesta
19.200. (Cuentas propias, verificadas con un script en Python.)

## Comparar lo anunciado con lo ocurrido

La tabla de arriba es la forma básica del diagnóstico. En general se hace así:

1. Tomá casos con respuesta que el modelo no usó para entrenar ni para calibrar.
2. Ordenalos por puntaje y partilos en grupos, por ejemplo diez del mismo tamaño.
3. En cada grupo, calculá el puntaje medio y la proporción real de positivos.
4. Graficá uno contra otro. Es el **diagrama de fiabilidad**: si está calibrado, los puntos siguen la diagonal.
5. Poné el [margen](incertidumbre-de-una-metrica.md) de cada punto. Un grupo con tres fraudes no prueba nada.

Puntos por debajo de la diagonal quieren decir que el modelo anuncia de más; por encima, de menos. Antes del gráfico
hay una prueba más rápida: dividir los positivos ocurridos por la suma de los puntajes. Cerca de 1 está bien en
promedio. En B da 200/1.660, 0,12.

Con una clase rara, los grupos de igual tamaño amontonan casi todo cerca de cero. Conviene agregar cortes finos
alrededor del umbral, que es donde la calibración decide algo (lectura de la base).

## Por qué un modelo sale descalibrado

- **Cambió la proporción de positivos**, porque se rebalanceó el entrenamiento o porque producción es distinta. En regresión logística, van den Goorbergh y otros midieron una fuerte sobreestimación de la clase rara al rebalancear.
- **El algoritmo deforma.** Niculescu-Mizil y Caruana (2005) encontraron que el *boosting* (árboles en serie) y las máquinas de vectores de soporte alejaban las probabilidades de 0 y de 1, y que Naive Bayes las empujaba hacia los extremos.
- **El modelo sobreajusta** y queda demasiado seguro de casos que memorizó (lectura de la base).

Los resultados por algoritmo envejecen. En 2005 las redes neuronales salían bien calibradas. En 2017, Guo y otros
midieron, en imágenes y texto, que las modernas «are poorly calibrated». Para un conjunto de árboles actual, entrenado
con otra pérdida que los de 2005, no conviene suponer ninguna deformación: se mide.

## Corregir la escala sin tocar el modelo

La recalibración aprende una función que lleva el puntaje a una probabilidad. Se ajusta con datos que el
modelo **no usó para entrenar**. Con los de entrenamiento, el modelo parece más seguro de lo que es y
la corrección hereda ese error.

| Método | Qué ajusta | Qué paga |
|---|---|---|
| Sigmoide (Platt) | una curva en S con dos números | solo corrige deformaciones de esa forma |
| Isotónica | escalones que nunca bajan | se sobreajusta con pocos datos y crea empates, que pueden mover el área ROC |
| Temperatura | un solo número que enfría o calienta la salida | corrige exceso o falta de confianza, no otra forma |

En el estudio de 2005, con menos de unos 200 a 1.000 casos de calibración la sigmoide superó a la isotónica.
La documentación de scikit-learn pone el cambio cerca de los 1.000. La cantidad de positivos también importa: mil
casos con 2 % de fraude son veinte fraudes (lectura de la base).

Si la causa es un rebalanceo conocido, alcanza una cuenta. En el ejemplo, por cada legítima que quedó había 49.
Un puntaje q de B se corrige con:

p = q / (q + 49 × (1 − q))

Con q = 0,72 da 0,05. Es la idea del teorema 2 de Elkan, que ajusta probabilidades cuando cambia la proporción de
positivos. Vale si lo único que cambió fue esa proporción y las probabilidades eran correctas en los datos de origen.
Si cambió también cómo son los fraudes, hay que recalibrar con casos nuevos o
[reentrenar](../Operacion-de-modelos/reentrenamiento.md).

## Un solo número no alcanza para medirla

El **puntaje de Brier** es el promedio de (probabilidad − resultado)², con resultado 1 o 0. Más bajo es
mejor, pero mezcla calibración con capacidad de distinguir. Con los mismos datos:

| Modelo | ¿Calibrado? | Brier |
|---|---|---|
| A | sí | 0,0116 |
| A con todos los puntajes divididos por dos | no: anuncia 100 fraudes y hay 200 | 0,0137 |
| Decir 0,02 a todos | sí | 0,0196 |
| B | no | 0,0694 |

La segunda fila está mal calibrada y le gana a la tercera, que está calibrada y no distingue nada. La documentación de
scikit-learn hace la misma advertencia.

El **error de calibración esperado** (ECE) promedia la distancia a la diagonal, ponderada por el tamaño
de cada grupo. Depende de cómo se armen los grupos, así que dos ECE con cortes distintos no se comparan.
Van Calster y otros consideran anticuada la prueba de Hosmer-Lemeshow: con pocos casos, un resultado «no
significativo» se toma por buena calibración. Su herramienta principal es el gráfico con intervalos.

## Lo que una buena calibración no garantiza

- **No garantiza utilidad.** Decir la proporción general a todos está calibrado en promedio y no ayuda a elegir a quién revisar.
- **No vale para cada grupo.** El promedio puede compensar un segmento sobreestimado con otro subestimado. Se comprueba [por segmento](medicion-por-segmentos.md).
- **No dura sola.** Si cambia la proporción de positivos, se pierde. Entra en el [monitoreo](../Operacion-de-modelos/monitoreo-de-modelos.md), con la demora que tarde en llegar la respuesta.
- **No es certeza sobre un caso.** El 0,7 habla del conjunto de casos parecidos para el modelo.

## Cuándo vale el trabajo

Calibrá si el puntaje se multiplica por plata, se compara con un umbral calculado, se combina con otro modelo o lo
lee una persona como probabilidad. Si solo se ordena y se toman los primeros, alcanza con medir el orden. Igual conviene
que el campo no se llame «probabilidad» en la interfaz: alguien lo va a leer así (criterio de la base).

El calibrador es una pieza más del modelo. Se versiona y se despliega con él; uno viejo sobre un modelo nuevo
da números falsos sin ningún error visible.

Niculescu-Mizil y Caruana (2005) es la lectura para entender las deformaciones: conviene mirar sus diagramas y la
comparación de métodos según la cantidad de datos.
