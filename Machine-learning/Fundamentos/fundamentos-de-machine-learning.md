---
resumen: >-
  Fundamentos reúne lo que cruza todo machine learning: qué pregunta sumó cada época, dónde el campo no
  se pone de acuerdo, cuándo no hace falta un modelo y de dónde salen las cifras de fracaso que se repiten.
estado: vigente
estabilidad: semi
fuentes:
  - "Hand, Classifier Technology and the Illusion of Progress (2006), abstract, partes de la sección 2 y conclusión: https://arxiv.org/pdf/math/0606441"
  - "Zinkevich, Rules of ML, reglas 1 a 4; practicante de Google: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Christodoulou y otros, revisión sistemática (J Clin Epidemiol 2019), abstract: https://pubmed.ncbi.nlm.nih.gov/30763612/"
  - "Kapoor y Narayanan, Leakage and the reproducibility crisis (preprint, 2022), abstract y caso: https://arxiv.org/abs/2207.07048"
  - "Dressel y Farid, The accuracy, fairness, and limits of predicting recidivism (Science Advances 2018), abstract: https://pubmed.ncbi.nlm.nih.gov/29376122/"
  - "Lin y otros, The limits of human predictions of recidivism (Science Advances 2020), abstract: https://pubmed.ncbi.nlm.nih.gov/32110737/"
  - "Makridakis, Spiliotis y Assimakopoulos, Statistical and Machine Learning forecasting methods (PLOS ONE 2018), abstract: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0194889"
  - "Makridakis, Spiliotis y Assimakopoulos, The M5 Accuracy competition (preprint), partes: https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf"
  - "Hyndman y Athanasopoulos, FPP3, sección 5.2: https://otexts.com/fpp3/simple-methods.html"
  - "Rudin, Stop Explaining Black Box Machine Learning Models (2018), abstract y parte de la sección 2: https://arxiv.org/abs/1811.10154"
  - "Ryseff y otros, The Root Causes of Failure for Artificial Intelligence Projects (RAND, 2024), resumen, método y notas: https://www.rand.org/t/RRA2680-1"
  - "Kahn, nota sobre el director de un proveedor de IA (Fortune, 26-7-2022), pasaje: https://fortune.com/2022/07/26/a-i-success-business-sense-aible-sengupta/"
  - "Gartner, encuesta sobre IA (comunicado del 22-8-2022): https://gcom.pdo.aws.gartner.com/en/newsroom/press-releases/2022-08-22-gartner-survey-reveals-80-percent-of-executives-think-automation-can-be-applied-to-any-business-decision"
  - "VentureBeat, Why do 87% of data science projects never make it into production? (2019), a través de un resumidor; no volvió a abrir: https://venturebeat.com/ai/why-do-87-of-data-science-projects-never-make-it-into-production"
  - "CIO Dive, 4 reasons why most data science projects fail (2017), columna de una consultora, a través de un resumidor; no volvió a abrir: https://www.ciodive.com/news/4-reasons-why-most-data-science-projects-fail/439637/"
  - "Zillow Group, resultados del tercer trimestre de 2021 (comunicado), pasajes: https://prnewswire.com/news-releases/zillow-group-reports-third-quarter-2021-financial-results--shares-plan-to-wind-down-zillow-offers-operations-301414460.html"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección 5), aprendizaje.md y variables-y-operacion.md"
aliases: [historia de machine learning, mitos de machine learning, debates de machine learning, cuándo no usar machine learning, 87 % de los proyectos de datos, tasa de fracaso de proyectos de IA]
creado: 2026-12-26
revisado: 2026-12-27
---

# Fundamentos de machine learning

Fundamentos reúne lo que cruza todo machine learning: qué pregunta sumó cada época, dónde el campo
no se pone de acuerdo, cuándo no hace falta un modelo y de dónde salen las cifras de fracaso que se
repiten.

## De ajustar bien a sostenerlo en producción

Esta historia arranca en 2001, porque es lo que cubren las fuentes leídas. Las redes neuronales, los
árboles y la regresión son anteriores. Los trabajos fundadores de la retropropagación (1986) y del
*boosting* por gradiente (2001) no se abrieron.

| Cuándo | La pregunta que se sumó | La respuesta | Dónde sigue viva |
|---|---|---|---|
| 2001 | ¿Y si un error cuesta más que otro? | Separar la probabilidad de la decisión (Elkan) | [Umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md) |
| 2005 | ¿El puntaje es una probabilidad? | Medir la deformación de cada algoritmo y corregirla (Niculescu-Mizil y Caruana) | [Calibración](../Medicion-de-modelos/calibracion.md) |
| 2006 | ¿Los métodos nuevos mejoran tanto? | Hand duda: la ventaja puede ser menor que lo que el laboratorio no mide | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |
| 2011 | ¿Por qué un resultado excelente no se repite? | Nombrar y prevenir la fuga (Kaufman y otros) | [Fuga de datos](../Aprendizaje/fuga-de-datos.md) |
| 2014-2017 | ¿Qué cuesta mantenerlo? | El caso Google Flu, la deuda técnica (Sculley y otros) y las 28 pruebas de Breck y otros | [Operación de modelos](../Operacion-de-modelos/operacion-de-modelos.md) |
| 2016-2017 | ¿A quién le falla? | El caso COMPAS y la prueba de que algunos criterios de equidad chocan | [Medición por segmentos](../Medicion-de-modelos/medicion-por-segmentos.md) |
| 2017 | ¿Por qué contestó eso? | Repartir cada predicción entre sus variables (SHAP) | [Explicabilidad de modelos](../Aprendizaje/explicabilidad-de-modelos.md) |
| 2021-2026 | ¿Las redes también ganan en tablas? | Comparaciones con decenas de conjuntos, y modelos ya entrenados para tablas | [Familias de modelos](../Aprendizaje/familias-de-modelos.md) |

Las fechas son las de los trabajos. La selección es de esta base: otra historia pondría los avances
en imágenes y texto, que están en la [historia de la IA
generativa](../../IA/Fundamentos/historia-de-la-ia-generativa.md).

## Dónde el campo no se pone de acuerdo

> [!IMPORTANT]
> **Cuánto agrega un modelo complejo.** Hand (2006) sostiene que «simple methods typically yield
> performance almost as good as more sophisticated methods». Christodoulou y otros (2019) no
> hallaron ventaja sobre la regresión logística en las comparaciones clínicas con bajo riesgo de
> sesgo. Del otro lado, en M5, una competencia de pronósticos con 42.840 series de ventas, ganaron métodos con
> árboles. En tablas, la respuesta cambia según el tamaño y la partición. [Familias de
> modelos](../Aprendizaje/familias-de-modelos.md).

> [!IMPORTANT]
> **Explicar una caja negra o usar un modelo legible.** SHAP y sus derivados describen cualquier
> modelo. Rudin (2018) propone lo contrario para decisiones de alto impacto: usar desde el comienzo
> uno que se entienda. Llama mito a que siempre haya que resignar exactitud, sobre todo con datos
> estructurados. Es una posición argumentada, no un experimento. [Explicabilidad de
> modelos](../Aprendizaje/explicabilidad-de-modelos.md).

Otras cinco discusiones, con la evidencia en su nota:

| Discusión | Una posición | La otra |
|---|---|---|
| [Qué es ser justo](../Medicion-de-modelos/medicion-por-segmentos.md) | Igualar los errores entre grupos (Hardt y otros) | Que el puntaje signifique lo mismo para todos; con distinta proporción de positivos no se logra todo a la vez |
| [Qué curva mirar con pocos positivos](../Medicion-de-modelos/metricas-de-clasificacion.md) | Precisión-exhaustividad (Saito y Rehmsmeier, 2015) | Depende del uso y no del desbalance (McDermott y otros, 2024) |
| [Cuánto pesa la deriva](../Operacion-de-modelos/monitoreo-de-modelos.md) | Es la primera defensa (Breck y otros) | No dice si el modelo empeoró (Viquez, que trabaja en un proveedor de la alternativa) |
| [Cuándo reentrenar](../Operacion-de-modelos/reentrenamiento.md) | Por calendario | Cuando algo lo dispara; no hay comparación revisada con etiquetas que tardan |
| [Si hace falta un almacén de variables](../Variables/variables-correctas-en-el-tiempo.md) | Resuelve el desvío entre entrenar y servir (Feast, que lo ofrece) | Se resuelve sin él (consultores de Xebia) |

## Cuándo no hace falta machine learning

La primera regla de Zinkevich, de Google, es «Don't be afraid to launch a product without machine
learning». Sigue: «If machine learning is not absolutely required for your product, don't use it
until you have data». Sus ejemplos son ordenar aplicaciones por instalaciones y filtrar a quienes ya
mandaron spam.

El criterio que propone esta base es más concreto. No hace falta un modelo si se cumple **una** de
estas:

- **La regla se conoce y se puede escribir.** Un impuesto o una validación no se aprenden de ejemplos.
- **No hay historia con la respuesta**, y no se la va a empezar a registrar.
- **Nadie actuaría distinto** según la predicción.
- **La pregunta es sobre lo que pasó.** La contesta una consulta o la [estadística](../../Datos/Estadistica/estadistica.md).
- **El error no se puede medir.** Sin eso no se sabe si ayuda ni cuándo dejó de ayudar.
- **La línea base ya cumple**, y la mejora no paga operar un modelo durante años.

El libro de pronósticos de Hyndman y Athanasopoulos lo dice de los métodos ingenuos: si el nuevo no
les gana, «the new method is not worth considering».

**El consejo tiene un límite.** La tercera regla de Zinkevich es preferir el modelo a una
heurística, una regla práctica, cuando se complica: «A complex heuristic is unmaintainable». Cuando la regla ya tiene cuarenta
excepciones, hay datos y hay una métrica, el modelo puede ser lo más simple de mantener.

### La evidencia a favor de lo simple, con sus límites

- **Clasificadores (Hand, 2006).** En los conjuntos que revisa, un método lineal logra como mínimo el 85 %, y en la mayoría más del 90 %, de la mejora alcanzable sobre la línea base. Tiene veinte años.
- **Medicina (Christodoulou y otros, 2019).** En 145 comparaciones con bajo riesgo de sesgo la diferencia fue nula. Son muestras chicas: la mediana es de 1.250 casos.
- **Guerras civiles (Kapoor y Narayanan, 2022).** Corregida la fuga, los modelos complejos no rinden sustancialmente mejor que la regresión logística.
- **Reincidencia (Dressel y Farid, 2018).** Un predictor lineal con dos variables fue casi equivalente a COMPAS, un puntaje comercial de riesgo de reincidencia que usa 137.

Ese último trabajo decía también que personas sin experiencia empataban con el algoritmo. Lin y
otros (2020) lo repitieron: en condiciones parecidas dio lo mismo, pero en otros tres conjuntos
ganaron los algoritmos.

### La evidencia en contra

En 2018, Makridakis y otros compararon métodos sobre 1.045 series mensuales, y los estadísticos
superaron a los de machine learning en todos los plazos. No se sostuvo como regla. En M5 el equipo
ganador mejoró un 22,4 % sobre la mejor referencia estadística. Tampoco alcanza con intentarlo: solo
415 equipos, el 7,5 %, le ganaron a esa referencia, y el 35,8 % a repetir el valor de la misma época
del ciclo anterior.

La lectura de la base es la misma en los dos sentidos: medir lo simple primero cuesta poco y es lo
único que dice cuánto agregó lo demás.

## De dónde salen las cifras de fracaso

**No hay una tasa de fracaso confiable.** Estas son las que circulan y lo que se encontró al buscar
el origen:

| La cifra | De dónde viene | Qué se puede decir |
|---|---|---|
| «El 87 % nunca llega a producción» | Un artículo de VentureBeat de 2019, sin estudio enlazado. El 13 % complementario aparece antes en una columna de 2017 en CIO Dive, firmada por alguien de una consultora | Tampoco la columna da fuente, y habla de proyectos de datos que se completan, no de modelos en producción |
| «Más del 80 % de los proyectos de IA fracasa» | RAND (2024), que escribe «By some estimates» y cita una nota de Fortune | RAND no lo midió: entrevistó a 65 personas sobre las causas. Fortune habla de «recent surveys», entre 83 % y 92 %, sin decir cuáles |
| «El doble que los proyectos de TI» | La misma frase de RAND; una de sus notas remite a un artículo de Bojinov | Ese artículo no se pudo abrir. El respaldo queda sin verificar |
| «El 85 % falla, según Gartner» | Un pronóstico de 2018 sobre resultados erróneos hasta 2022, según resúmenes | Era una predicción, y no hablaba de proyectos que fracasan. El comunicado original no se pudo abrir |

Que la cifra de VentureBeat salga de la columna de 2017 es probable y no está probado. El vínculo lo
cuenta una crítica publicada en Medium que no se pudo abrir. Los dos artículos se leyeron a través
de una herramienta que resume; al querer abrirlos de nuevo, los sitios rechazaron el pedido.

Lo más parecido a un dato es una encuesta de Gartner de fines de 2021, a 699 personas de
organizaciones de tres países que usaban o pensaban usar IA. Informa que «on average, 54% of AI
projects make it from pilot to production». Es lo que declaran los encuestados. Y quedarse en piloto
no siempre es fracasar: puede servir para descartar una idea barata.

Completarse, llegar a producción, dar valor y dar resultados correctos son cuatro cosas distintas.
Una cifra que no dice cuál mide no sirve para comparar. La que circula sobre IA generativa, del
95 %, está analizada en [planificar una
aplicación](../../IA/planificar-una-aplicacion.md#qué-dicen-los-estudios-sobre-por-qué-fracasan).

De RAND sí sirven las causas. Encuentra cinco: el problema mal entendido o mal comunicado, la falta
de datos adecuados, la tecnología antes que el problema, la infraestructura insuficiente y los
problemas demasiado difíciles. Las dos primeras las citó espontáneamente más de la mitad de los
entrevistados de la industria. Es un conteo de opiniones, no de proyectos.

## Lo que se repite y no se sostiene

| La frase | Lo que dice la evidencia |
|---|---|
| «Tiene 98 % de acierto» | Con 2 % de positivos, no detectar nada también acierta 98 %. [Métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md) |
| «Hay pocos positivos: hay que rebalancear» | En regresión logística, rebalancear arruinó las probabilidades sin ordenar mejor. Para otros modelos hay que medirlo. [Umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md) |
| «El 91 % de los modelos se degrada» | Es un solo estudio, de regresión, y no dice cuánto le cuesta a un negocio. [Reentrenamiento](../Operacion-de-modelos/reentrenamiento.md) |
| «Zillow cerró por culpa de un algoritmo» | Su comunicado de 2021 habla de lo impredecible de los precios de las casas. No atribuye la falla a un modelo ni a la deriva |

## Lo que no se encontró medido

- Cada cuánto alcanza con una regla en proyectos de empresas, y no en trabajos académicos.
- Si adoptar una lista de control como la de Breck y otros reduce los incidentes.
- Si un almacén de variables se paga.
- Qué rinde más con etiquetas que tardan: reentrenar por calendario o por disparador.

La búsqueda fue acotada, así que puede haber estudios que no aparecieron. Hasta tenerlos, la
respuesta sale de medir el caso propio.

## Para seguir

- [Ruta de machine learning](ruta-de-machine-learning.md) — nueve pasos con ejercicios que se corren, hasta revertir un modelo en producción. Para aprender desde cero.
- [Glosario](glosario-de-machine-learning.md) — cada término en una línea, y las palabras con más de un significado. Para leer una nota suelta.
- [Fuentes](fuentes-de-machine-learning.md) — qué leer según la necesidad y cuánto se leyó de cada cosa. Para ir más hondo.
