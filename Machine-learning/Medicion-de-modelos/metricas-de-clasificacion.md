---
resumen: >-
  Las métricas de clasificación cuentan de qué maneras se equivoca un modelo que separa casos en
  clases: cuántos positivos encuentra, cuántas de sus alertas son ciertas y qué tan bien ordena los
  casos.
estado: vigente
estabilidad: estable
fuentes:
  - "scikit-learn, Metrics and scoring, secciones citadas: https://scikit-learn.org/stable/modules/model_evaluation.html"
  - "Davis y Goadrich, The Relationship Between Precision-Recall and ROC Curves (ICML 2006), abstract: https://pages.cs.wisc.edu/~shavlik/abstracts/davis.icml06.abstract.html"
  - "Saito y Rehmsmeier (PLOS ONE, 2015), abstract, medidas y conclusión: https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432"
  - "McDermott y otros, A Closer Look at AUROC and AUPRC under Class Imbalance (NeurIPS 2024), introducción, secciones 4 y 5 y parte de la 3: https://arxiv.org/pdf/2401.06091"
  - "Van Calster y otros, guía del grupo STRATOS sobre medidas de desempeño para IA predictiva en medicina (preprint, primera versión de diciembre de 2024), abstract y pasajes: https://arxiv.org/pdf/2412.10288"
  - "Wong y otros, External Validation of a Widely Implemented Proprietary Sepsis Prediction Model (JAMA Intern Med 2021), abstract: https://pubmed.ncbi.nlm.nih.gov/34152373/"
  - "Wong y otros, Multicenter Prospective Validation of an Updated Proprietary Sepsis Prediction Model (JAMA Netw Open 2026), abstract: https://pubmed.ncbi.nlm.nih.gov/41758510/"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección 1)"
aliases: [matriz de confusión, confusion matrix, acierto, accuracy, precisión, precision, exhaustividad, recall, sensibilidad, especificidad, F1, AUC, AUROC, AUPRC, curva ROC, curva precisión-exhaustividad, clases desbalanceadas, class imbalance]
creado: 2026-12-26
revisado: 2026-12-27
---

# Métricas de clasificación

Las métricas de clasificación cuentan de qué maneras se equivoca un modelo que separa casos en
clases: cuántos positivos encuentra, cuántas de sus alertas son ciertas y qué tan bien ordena los
casos.

Un modelo antifraude con 98 % de acierto puede no encontrar ni un fraude. Si el 2 % de las operaciones es
fraude, decir siempre «no es fraude» acierta el 98 %. El acierto suma los dos tipos de caso, y la clase
común tapa a la rara. Por eso se cuentan los errores por separado.

## Los cuatro casilleros

Se llama **positivo** al caso que se busca, acá el fraude. El modelo da un puntaje y un
[umbral](umbral-de-decision.md) lo convierte en alerta. En el [ejemplo de la vertical](medicion-de-modelos.md)
hay 10.000 operaciones y 200 fraudes. Avisando desde 0,05 queda esta **matriz de confusión**:

| | Era fraude | No era fraude |
|---|---|---|
| **Avisó** | 180 verdaderos positivos (VP) | 920 falsos positivos (FP) |
| **No avisó** | 20 falsos negativos (FN) | 8.880 verdaderos negativos (VN) |

De ahí salen las medidas:

- **Exhaustividad** (*recall*, sensibilidad): de los fraudes, cuántos encontró. VP / (VP + FN) = 180/200 = 90 %.
- **Precisión** (*precision*): de las alertas, cuántas eran fraude. VP / (VP + FP) = 180/1.100 = 16,4 %.
- **Tasa de falsos positivos**: de las operaciones legítimas, a cuántas molestó. FP / (FP + VN) = 920/9.800 = 9,4 %. La **especificidad** es lo que falta para 100 %: 90,6 %.
- **Acierto** (*accuracy*): (VP + VN) / total = 90,6 %, peor que no avisar nunca.

La precisión y la tasa de falsos positivos cuentan los mismos 920 errores y dan impresiones opuestas.
Cambia el denominador: 920 es poco al lado de 9.800 legítimas y mucho al lado de 180 aciertos.

## Mover el umbral cambia una medida por otra

La matriz vale para un solo umbral. Con el mismo modelo:

| Avisa desde | Alertas | Precisión | Exhaustividad | Falsos positivos | Acierto | F1 |
|---|---|---|---|---|---|---|
| 0,80 | 100 | 80,0 % | 40 % | 0,2 % | 98,6 % | 0,53 |
| 0,30 | 300 | 46,7 % | 70 % | 1,6 % | 97,8 % | 0,56 |
| 0,05 | 1.100 | 16,4 % | 90 % | 9,4 % | 90,6 % | 0,28 |
| 0,01 | 2.100 | 9,0 % | 95 % | 19,5 % | 80,8 % | 0,17 |

(Cuentas propias, verificadas con un script en Python.) Bajar el umbral encuentra más fraudes y ensucia las
alertas. El **F1** es la media armónica de precisión y exhaustividad. Acá prefiere 0,30, pero nadie le dijo
cuánto cuesta perder un fraude. Con los costos del ejemplo gana 0,05, como muestra
[umbral de decisión](umbral-de-decision.md).

## Las curvas recorren todos los umbrales

- La **curva ROC** pone la exhaustividad contra la tasa de falsos positivos. Su área, AUC ROC, es la probabilidad de que un positivo al azar tenga más puntaje que un negativo al azar. Ordenar al azar da 0,5. El modelo del ejemplo da 0,95.
- La **curva precisión-exhaustividad** pone una contra la otra. La precisión media (*average precision*) la resume. Ordenar al azar da la proporción de positivos: 0,02 en el ejemplo, donde el modelo llega a 0,50.

El 0,95 y el 0,50 describen el mismo modelo. Ninguno es un porcentaje de acierto. Los dos miden **orden**: si se
dividen todos los puntajes por cien, no cambian. Para saber si el puntaje sirve como probabilidad hay que
mirar la [calibración](calibracion.md).

Como la línea base de la precisión media es la proporción de positivos, no se la puede comparar entre dos
poblaciones con distinta proporción. Un 0,50 donde hay 2 % de fraude no equivale a un 0,50 donde hay 20 %.

> [!IMPORTANT]
> **Qué curva mirar cuando los positivos son pocos está en discusión.**
> - **A favor de precisión-exhaustividad.** Davis y Goadrich (2006) dicen que con datos muy desbalanceados esas curvas «give a more informative picture». Saito y Rehmsmeier (2015) las recomiendan como la herramienta visual más informativa, porque la ROC invita a una lectura equivocada de la especificidad.
> - **En contra de tomarlo como regla.** McDermott y otros (2024) sostienen que el área bajo esa curva «is not generally superior in cases of class imbalance». Prioriza las mejoras en los puntajes altos y puede favorecer al grupo con más positivos. Para ellos decide el uso, no el desbalance. Aclaran que Davis y Goadrich hablaban de la curva, no de elegir modelos por su área. Van Calster y otros, en medicina, recomiendan el área ROC y no opinan sobre casos sin verdaderos negativos bien definidos.
>
> La base no encontró una réplica publicada a McDermott, ni la buscó de manera sistemática.

La guía de McDermott, resumida: el área ROC si todavía no se sabe cómo se va a usar el modelo, si perder un
positivo es muy caro o si hay que repartir recursos con equidad entre poblaciones; el área
precisión-exhaustividad si solo se van a tomar los pocos primeros, un falso positivo sale mucho más caro que un
falso negativo y no hay que cuidar la equidad entre grupos. Sugieren que informar las dos sigue siendo válido.

Para decidir sobre un producto, la base mira antes la precisión y la exhaustividad en el umbral que se va a
usar. El área promedia zonas de la curva donde nadie va a operar.

## La precisión depende de cuántos positivos hay

Con la exhaustividad en 90 % y los falsos positivos en 9,4 %, la precisión cambia según la proporción de
fraude:

| Fraude en los datos | Precisión |
|---|---|
| 50 % (prueba rebalanceada) | 90,6 % |
| 2 % (el ejemplo) | 16,4 % |
| 0,5 % | 4,6 % |

Un error caro es medir sobre un conjunto de prueba con mitad de fraudes y prometer un 90 % de precisión. El
conjunto de prueba conserva la proporción de producción. Si no se puede, se recalcula la precisión con la
proporción real, suponiendo que las otras dos tasas se mantienen.

## Un modelo comprado que rindió distinto en otro hospital

Wong y otros (2021) probaron un modelo comercial que predice sepsis en 38.455 internaciones de un sistema de salud
de Michigan. Hubo sepsis en el 7 %. El área ROC fue 0,63. El modelo alertó en el 18 % de las internaciones y
no identificó al 67 % de los pacientes con sepsis. De esas cifras sale una precisión cercana al 12 %
(843 de 6.971, cuenta de la base).

En 2026, un grupo con parte de los mismos autores midió la segunda versión en cuatro sistemas de salud. El área
ROC por internación fue de 0,82 a 0,92 según el lugar, y la precisión siguió baja, de 0,13 a 0,26. Las dos
lecturas son de los abstracts, y las definiciones de sepsis de los estudios no son la misma. Dejan dos
enseñanzas: la métrica de un modelo ajeno se vuelve a medir con datos propios, y un área alta puede convivir con
muchas alertas falsas.

## Qué revisar cuando un número no cierra

| Lo que se ve | Lo más probable |
|---|---|
| Acierto alto y ningún positivo encontrado | clase rara y umbral en 0,5 |
| Precisión buena en prueba y mala en producción | la prueba tenía otra proporción de positivos |
| Área ROC alta y analistas tapados de alertas | muchos negativos: mirá la precisión en el umbral |
| Área casi perfecta | [fuga de datos](../Aprendizaje/fuga-de-datos.md) |
| Mejora de un punto con pocos positivos | [ruido](incertidumbre-de-una-metrica.md) |

La tabla es lectura de la base. En castellano corriente «precisión» también quiere decir exactitud; en un
informe conviene escribir la cuenta: «16 de cada 100 alertas son fraude».

> [!NOTE] Sin fuente todavía: las métricas para más de dos clases y para ordenar listas de resultados.

La guía de Van Calster y otros es la lectura más completa: conviene fijarse en cómo separa ordenar, calibrar y
servir para decidir. Está escrita para medicina.
