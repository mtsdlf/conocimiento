---
resumen: >-
  Los términos de machine learning en una línea cada uno, con su nombre en inglés y la nota que los
  explica, más las palabras que cambian de significado según quién las use.
estado: vigente
estabilidad: semi
fuentes:
  - "Las notas que enlaza cada término, con sus propias fuentes; las definiciones de una línea son de esta base"
  - "Machine-learning/.investigacion/ (tres informes del 2026-12-26)"
aliases: [glosario de ML, términos de machine learning, vocabulario de machine learning, machine learning glossary]
creado: 2026-12-26
revisado: 2026-12-27
---

# Glosario de machine learning

Los términos de machine learning en una línea cada uno, con su nombre en inglés y la nota que los
explica, más las palabras que cambian de significado según quién las use.

Los términos de los modelos de lenguaje (token, contexto, *finetuning*) están en
[IA](../../IA/ia.md). Los de tablas y eventos, en el [glosario de ingeniería de
datos](../../Ingenieria-de-datos/Fundamentos/glosario-de-ingenieria-de-datos.md).

## Palabras con más de un significado

| Palabra | Un sentido | Otro |
|---|---|---|
| Precisión | *Precision*: de las alertas, cuántas eran ciertas. [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) | Exactitud, en el habla corriente. El porcentaje de respuestas correctas se llama acierto |
| Sesgo | Error de un modelo demasiado rígido: [generalización](../Aprendizaje/generalizacion.md) | Perjuicio a un grupo: [medición por segmentos](../Medicion-de-modelos/medicion-por-segmentos.md). También, un error al elegir la muestra: [sesgos](../../Datos/Estadistica/sesgos.md) |
| Sesgo de predicción | Diferencia entre lo anunciado en promedio y lo ocurrido: [monitoreo](../Operacion-de-modelos/monitoreo-de-modelos.md) | No es el sesgo de la fila anterior |
| Fuga | Información que no va a estar al predecir: [fuga de datos](../Aprendizaje/fuga-de-datos.md) | Una filtración de seguridad |
| Lote | Las filas que se usan en un paso del entrenamiento: [pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) | Calcular muchas predicciones de una vez: [modos de predicción](../Operacion-de-modelos/modos-de-prediccion.md) |
| Validación | Los datos con que se elige entre opciones: [generalización](../Aprendizaje/generalizacion.md) | Controlar que un dato cumpla reglas: [calidad de datos](../../Datos/Gobierno-y-calidad/calidad-de-datos.md) |
| Inferencia | Pedirle una respuesta al modelo: [modos de predicción](../Operacion-de-modelos/modos-de-prediccion.md) | Concluir sobre una población desde una muestra: [muestreo e inferencia](../../Datos/Estadistica/muestreo-e-inferencia.md) |
| Deriva | Cambio de los datos después de entrenar: [monitoreo](../Operacion-de-modelos/monitoreo-de-modelos.md) | Un pronóstico simple que extiende la tendencia: [pronóstico de demanda](../../Cadena-de-suministro-y-logistica/Planificacion/pronostico-de-demanda.md) |
| Gradiente | Cuánto cambia la pérdida al mover un parámetro: [pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) | En *gradient boosting*, la guía para agregar árboles: [familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Regresión | Predecir una cantidad: [error de predicción](../Medicion-de-modelos/error-de-prediccion.md) | La regresión **logística** predice una probabilidad: [familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Desvío | Entre entrenar y servir, la misma variable con dos valores: [variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) | Desvío estándar, cuánto se dispersan los datos: [estadística descriptiva](../../Datos/Estadistica/estadistica-descriptiva.md) |
| Viaje en el tiempo | La variable que se consulta hoy y trae el futuro, un error: [variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) | Leer una versión anterior de la tabla, una función: [formato de tabla](../../Ingenieria-de-datos/Tablas-abiertas/formato-de-tabla.md) |
| Plazo | Hasta qué antigüedad se acepta un dato (TTL): [variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) | El tiempo máximo para responder un pedido: [modos de predicción](../Operacion-de-modelos/modos-de-prediccion.md). También, lo que tarda en conocerse la etiqueta: [reentrenamiento](../Operacion-de-modelos/reentrenamiento.md) |
| Etiqueta | La respuesta conocida de un ejemplo: [aprendizaje](../Aprendizaje/aprendizaje.md) | El *tag*, un nombre que apunta a una versión de una imagen o de una tabla: [reproducibilidad](../Operacion-de-modelos/reproducibilidad-de-modelos.md) |

## Lo que entra y lo que sale

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Aprendizaje supervisado | Supervised learning | Ajustar un modelo con casos que traen la respuesta | [Machine learning](../machine-learning.md) |
| Ejemplo | Example | Una fila: lo que se sabía de un caso y, para entrenar, su respuesta | [Variables](../Variables/variables.md) |
| Variable | Feature | Una columna con la que el modelo ve el caso | [Variables](../Variables/variables.md) |
| Etiqueta | Label | La respuesta conocida de un ejemplo | [Aprendizaje](../Aprendizaje/aprendizaje.md) |
| Modelo | Model | La función con sus números ya ajustados sobre unos datos | [Aprendizaje](../Aprendizaje/aprendizaje.md) |
| Puntaje | Score | El número que da el modelo para un caso; no siempre es una probabilidad | [Calibración](../Medicion-de-modelos/calibracion.md) |
| Parámetro | Parameter | Un número que encuentra el entrenamiento | [Aprendizaje](../Aprendizaje/aprendizaje.md) |
| Hiperparámetro | Hyperparameter | Una opción que se fija por fuera, como la profundidad de un árbol | [Aprendizaje](../Aprendizaje/aprendizaje.md) |

## Aprendizaje

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Pérdida | Loss | El número que mide el error y que el entrenamiento achica | [Pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) |
| Pérdida logarítmica | Log-loss, cross-entropy | La que castiga estar seguro y equivocado; se usa con probabilidades | [Pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) |
| Pérdida sustituta | Surrogate loss | La que se minimiza porque la que importa no se puede optimizar directo | [Pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) |
| Descenso por gradiente | Gradient descent | Mover los parámetros de a pasos en la dirección que baja la pérdida | [Pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) |
| Tasa de aprendizaje | Learning rate | El tamaño de cada paso | [Pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) |
| Época | Epoch | Una vuelta completa a los datos de entrenamiento | [Pérdida y optimización](../Aprendizaje/perdida-y-optimizacion.md) |
| Generalizar | Generalization | Acertar en casos que no se vieron | [Generalización](../Aprendizaje/generalizacion.md) |
| Sobreajuste | Overfitting | Copiar el ruido de los ejemplos y fallar en los nuevos | [Generalización](../Aprendizaje/generalizacion.md) |
| Subajuste | Underfitting | Ser tan rígido que falla hasta con los ejemplos vistos | [Generalización](../Aprendizaje/generalizacion.md) |
| Varianza | Variance | Cuánto cambiaría el modelo con otra muestra | [Generalización](../Aprendizaje/generalizacion.md) |
| Regularización | Regularization | Limitar la libertad del modelo para que generalice mejor | [Generalización](../Aprendizaje/generalizacion.md) |
| Corte temprano | Early stopping | Dejar de entrenar cuando la validación deja de mejorar | [Generalización](../Aprendizaje/generalizacion.md) |
| Conjunto de prueba | Test set | Los datos que miden al modelo elegido, una vez, al final | [Generalización](../Aprendizaje/generalizacion.md) |
| Validación cruzada | Cross-validation | Entrenar varias veces dejando una parte distinta afuera, y promediar | [Generalización](../Aprendizaje/generalizacion.md) |
| Pliegue | Fold | Cada una de esas partes | [Generalización](../Aprendizaje/generalizacion.md) |
| Partición temporal | Temporal split | Entrenar con lo anterior a una fecha y probar con lo posterior | [Generalización](../Aprendizaje/generalizacion.md) |
| Partición por grupo | Grouped split | Dejar todas las filas de una entidad del mismo lado | [Generalización](../Aprendizaje/generalizacion.md) |
| Doble descenso | Double descent | El error que vuelve a bajar después de haber subido al agrandar el modelo | [Generalización](../Aprendizaje/generalizacion.md) |
| Fuga de datos | Data leakage | Entrenar o evaluar con información que no va a estar al predecir | [Fuga de datos](../Aprendizaje/fuga-de-datos.md) |
| Línea base | Baseline | Lo simple a lo que hay que ganarle: una regla, el promedio | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Regresión logística | Logistic regression | Una suma ponderada convertida en probabilidad | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Árbol de decisión | Decision tree | Preguntas encadenadas; cada hoja contesta con el promedio de sus casos | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Bosque aleatorio | Random forest | Muchos árboles entrenados por separado y promediados | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Boosting | Boosting | Árboles en serie, cada uno sobre el error que dejaron los anteriores | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Modelo fundacional tabular | Tabular foundation model | Una red ya entrenada que recibe tu tabla como contexto y predice sin ajustar pesos | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| Red neuronal | Neural network | Capas de sumas ponderadas con una operación no lineal en el medio | [Redes neuronales](../Aprendizaje/redes-neuronales.md) |
| Retropropagación | Backpropagation | El cálculo que dice cuánto influyó cada peso en el error | [Redes neuronales](../Aprendizaje/redes-neuronales.md) |
| Valores de Shapley, SHAP | Shapley values | El reparto de una predicción entre sus variables | [Explicabilidad de modelos](../Aprendizaje/explicabilidad-de-modelos.md) |
| Importancia por permutación | Permutation importance | Cuánto empeora la métrica si se mezcla una columna | [Explicabilidad de modelos](../Aprendizaje/explicabilidad-de-modelos.md) |
| Interpretable | Interpretable | Que se entiende leyendo el modelo, sin otra herramienta | [Explicabilidad de modelos](../Aprendizaje/explicabilidad-de-modelos.md) |

## Variables

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Construcción de variables | Feature engineering | Convertir los datos de un caso en columnas que el modelo aproveche | [Construcción de variables](../Variables/construccion-de-variables.md) |
| Una columna por valor | One-hot encoding | Representar una categoría con ceros y un uno | [Construcción de variables](../Variables/construccion-de-variables.md) |
| Codificación por la etiqueta | Target encoding | Reemplazar una categoría por el promedio de la respuesta en ella | [Construcción de variables](../Variables/construccion-de-variables.md) |
| Codificación cruzada | Cross fitting | Calcular ese promedio con filas distintas de la que se codifica | [Construcción de variables](../Variables/construccion-de-variables.md) |
| Imputación | Imputation | Rellenar un dato faltante con un valor aprendido | [Construcción de variables](../Variables/construccion-de-variables.md) |
| Unión por instante | Point-in-time join | Traer, para cada fila, el último valor conocido a su fecha | [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) |
| Viaje en el tiempo | Time travel | La variable que se consulta hoy y trae lo que pasó después de predecir | [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) |
| Plazo | Time to live, TTL | Cuánto se mira hacia atrás antes de dar un valor por viejo | [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) |
| Desvío entre entrenar y servir | Training-serving skew | La misma variable calculada distinto en los dos lados | [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) |
| Almacén de variables | Feature store | Un sistema que guarda cada definición y la sirve para entrenar y para responder | [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md) |

## Medición

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Matriz de confusión | Confusion matrix | La cuenta de aciertos y errores según lo avisado y lo ocurrido | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Falso positivo | False positive | Avisó y no era | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Falso negativo | False negative | Era y no avisó | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Acierto | Accuracy | La proporción de respuestas correctas; engaña con clases raras | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Precisión | Precision | De las alertas, cuántas eran ciertas | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Exhaustividad | Recall, sensitivity | De los positivos, cuántos encontró | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Especificidad | Specificity | De los negativos, a cuántos no molestó | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| F1 | F1 score | La media armónica de precisión y exhaustividad | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Área ROC | AUC, AUROC | La probabilidad de que un positivo al azar tenga más puntaje que un negativo; 0,5 es azar | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| Precisión media | Average precision | El resumen de la curva precisión-exhaustividad; al azar da la proporción de positivos | [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| MAE | Mean absolute error | El promedio de los errores sin signo; lleva a la mediana | [Error de predicción](../Medicion-de-modelos/error-de-prediccion.md) |
| RMSE | Root mean squared error | La raíz del error cuadrático medio; pesa los errores grandes y lleva a la media | [Error de predicción](../Medicion-de-modelos/error-de-prediccion.md) |
| MAPE | Mean absolute percentage error | El error como porcentaje del real; falla con valores cercanos a cero | [Error de predicción](../Medicion-de-modelos/error-de-prediccion.md) |
| MASE | Mean absolute scaled error | El error dividido por el de un pronóstico ingenuo | [Error de predicción](../Medicion-de-modelos/error-de-prediccion.md) |
| Bootstrap | Bootstrap | Sortear los casos con reposición para ver cuánto se mueve una métrica | [Incertidumbre de una métrica](../Medicion-de-modelos/incertidumbre-de-una-metrica.md) |
| Umbral | Threshold | El puntaje desde el que se actúa | [Umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md) |
| Beneficio neto | Net benefit | Aciertos menos falsos positivos, pesados según el umbral | [Umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md) |
| Rebalanceo | Resampling | Copiar o descartar casos hasta emparejar las clases | [Umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md) |
| Calibrado | Calibrated | Que de los casos con 0,7 ocurra cerca del 70 % | [Calibración](../Medicion-de-modelos/calibracion.md) |
| Diagrama de fiabilidad | Reliability diagram | El gráfico de lo anunciado contra lo ocurrido | [Calibración](../Medicion-de-modelos/calibracion.md) |
| Puntaje de Brier | Brier score | El error cuadrático medio de una probabilidad | [Calibración](../Medicion-de-modelos/calibracion.md) |
| Segmento | Slice | Un grupo de casos que se mide aparte | [Medición por segmentos](../Medicion-de-modelos/medicion-por-segmentos.md) |
| Equidad algorítmica | Fairness | Esa medición cuando los grupos son personas protegidas | [Medición por segmentos](../Medicion-de-modelos/medicion-por-segmentos.md) |
| Paridad predictiva | Predictive parity | Que una misma marca tenga igual precisión en todos los grupos | [Medición por segmentos](../Medicion-de-modelos/medicion-por-segmentos.md) |

## Operación

| Término | Inglés | En una línea | Nota |
|---|---|---|---|
| Operación de modelos | MLOps | Mantener útil un modelo después de entrenarlo | [Operación de modelos](../Operacion-de-modelos/operacion-de-modelos.md) |
| CACE | Changing anything changes everything | Tocar una entrada mueve el peso de todas las demás | [Variables](../Variables/variables.md) |
| Semilla | Random seed | El número que fija la secuencia de azar | [Reproducibilidad de modelos](../Operacion-de-modelos/reproducibilidad-de-modelos.md) |
| Seguimiento de experimentos | Experiment tracking | Guardar todas las corridas, también las descartadas | [Registro y promoción](../Operacion-de-modelos/registro-y-promocion.md) |
| Registro de modelos | Model registry | Donde vive cada versión con su origen | [Registro y promoción](../Operacion-de-modelos/registro-y-promocion.md) |
| Compuerta | Gate | El control que aprueba o veta una versión antes del tráfico | [Registro y promoción](../Operacion-de-modelos/registro-y-promocion.md) |
| Sombra | Shadow deployment | Correr la versión nueva con pedidos reales sin usar su respuesta | [Registro y promoción](../Operacion-de-modelos/registro-y-promocion.md) |
| Canario | Canary | Dar la respuesta nueva a una parte chica de los pedidos | [Registro y promoción](../Operacion-de-modelos/registro-y-promocion.md) |
| Deserialización insegura | Insecure deserialization | Cargar un archivo que ejecuta código al abrirse | [Registro y promoción](../Operacion-de-modelos/registro-y-promocion.md) |
| Predicción por lote | Batch inference | Calcular antes y guardar en una tabla | [Modos de predicción](../Operacion-de-modelos/modos-de-prediccion.md) |
| Predicción en línea | Online inference | Calcular cuando llega el pedido | [Modos de predicción](../Operacion-de-modelos/modos-de-prediccion.md) |
| Respuesta de reserva | Fallback | Lo que contesta el sistema cuando el modelo no puede | [Modos de predicción](../Operacion-de-modelos/modos-de-prediccion.md) |
| Deriva de datos | Data drift | Cambian las entradas respecto del entrenamiento | [Monitoreo de modelos](../Operacion-de-modelos/monitoreo-de-modelos.md) |
| Deriva de concepto | Concept drift | Cambia la relación entre las entradas y la respuesta | [Monitoreo de modelos](../Operacion-de-modelos/monitoreo-de-modelos.md) |
| PSI | Population stability index | Un índice de cuánto difieren dos distribuciones; 0 es iguales | [Monitoreo de modelos](../Operacion-de-modelos/monitoreo-de-modelos.md) |
| Reentrenar | Retraining | Repetir la receta con datos más nuevos | [Reentrenamiento](../Operacion-de-modelos/reentrenamiento.md) |
| Etiqueta demorada | Delayed feedback | La respuesta que llega días o meses después | [Reentrenamiento](../Operacion-de-modelos/reentrenamiento.md) |
| Etiquetas selectivas | Selective labels | Solo se conoce la respuesta de los casos que la decisión dejó pasar | [Reentrenamiento](../Operacion-de-modelos/reentrenamiento.md) |
| Bucle de realimentación | Feedback loop | Las decisiones del modelo cambian los datos con que va a aprender | [Reentrenamiento](../Operacion-de-modelos/reentrenamiento.md) |

Las herramientas por nombre, con versión y licencia, están en la [ficha de
herramientas](../Operacion-de-modelos/herramientas-de-machine-learning.md).
