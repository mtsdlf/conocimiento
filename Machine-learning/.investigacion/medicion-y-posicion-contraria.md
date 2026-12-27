# Medición de modelos y posición contraria

Investigado el 2026-12-26. Cubre `Medicion-de-modelos/` (métricas, umbral, calibración, segmentos) y el «cuándo no hace falta» de la entrada del tema.

## Cómo leer las marcas

- **[L]** leí el texto de la sección citada (PDF pasado a texto o la página). **[M]** abstract o metadatos. **[S]** resumen secundario o resultado de buscador.
- **(lit)** la cita entre «» o "" la copié de texto que vi yo. **(lit-r)** me la devolvió el resumidor de páginas como literal: verificar contra la página antes de publicarla entrecomillada.
- Puntaje: A autoridad, P profundidad, E ejemplos, U unicidad (1 a 3).
- «Cálculo propio» marca aritmética mía, no de una fuente.

## Desvíos sugeridos al árbol

1. `metricas-de-modelos` junta dos cosas que el campo separa: clasificación (discriminación) y error de regresión y pronóstico. Puede ser una nota con dos partes; si crece, separar pronóstico.
2. La **incertidumbre de una métrica** (cuánto es ruido) no figura en el árbol. Va en `metricas-de-modelos` o junto a `generalizacion`.
3. La literatura clínica ordena la medición en cinco dominios: «discrimination, calibration, overall, classification, and clinical utility» ([Van Calster y otros 2025](https://arxiv.org/pdf/2412.10288), lit). Coincide bien con el árbol (métricas, calibración, umbral) y sirve de esqueleto.
4. «Medición por segmentos» en la bibliografía se llama *fairness* cuando los segmentos son personas protegidas. La nota debería decir las dos cosas: el caso de negocio (un país, un canal) y el caso de equidad.

---

# 1. Métricas de modelos

## Fuentes

| Fuente | Tipo | Marca | A P E U |
|---|---|---|---|
| [scikit-learn, Metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html) | doc. oficial | [L] secciones citadas | 3 3 3 1 |
| [Davis y Goadrich, ICML 2006](https://pages.cs.wisc.edu/~shavlik/abstracts/davis.icml06.abstract.html) | paper, primaria | [M] | 3 3 2 3 |
| [Saito y Rehmsmeier, PLOS ONE 2015](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432) | primaria | [L] abstract, medidas, conclusión | 2 2 3 2 |
| [McDermott y otros, NeurIPS 2024](https://arxiv.org/pdf/2401.06091) (v4, 2025-01-13) | primaria | [L] intro, §4, parte de §3 | 3 3 2 3 |
| [Van Calster y otros 2025, grupo STRATOS](https://arxiv.org/pdf/2412.10288) | guía de consenso, preprint | [L] abstract, AUPRC, calibración | 3 3 3 3 |
| [Hyndman y Koehler, 2006](https://robjhyndman.com/papers/mase.pdf) (preprint 2005) | primaria | [L] | 3 3 3 3 |
| [Hyndman y Athanasopoulos, FPP3, §5.8](https://otexts.com/fpp3/accuracy.html) | libro abierto | [L] | 3 2 3 2 |
| [Bouthillier y otros, MLSys 2021](https://arxiv.org/pdf/2103.03098) | primaria | [L] muestreo del test y recomendaciones | 3 3 2 3 |

## Qué es y mecanismo

- Matriz de confusión: verdaderos y falsos positivos y negativos. De ella salen precisión = VP/(VP+FP), exhaustividad o *recall* = VP/(VP+FN), especificidad = VN/(VN+FP). Toda matriz supone **un umbral ya elegido**; las curvas ROC y PR recorren todos los umbrales.
- Acierto con clases desbalanceadas (cálculo propio): con 2 % de fraude, decir siempre «no es fraude» acierta 98 % y detecta cero. Responde directo la pregunta «el modelo tiene 98 % de acierto: ¿es bueno?».
- `balanced_accuracy` «avoids inflated performance estimates on imbalanced datasets. It is the macro-average of recall scores per class» ([sklearn](https://scikit-learn.org/stable/modules/model_evaluation.html), lit).
- AUC ROC mide orden, no probabilidad. AUROC, AUPRC y pAUROC «are invariant to monotonic transformations of probability estimates»: dividir todas las probabilidades por 100 no las cambia ([Van Calster 2025](https://arxiv.org/pdf/2412.10288), lit la frase citada).
- Línea de base de cada curva: en ROC un clasificador al azar da AUC 0,5 siempre. En PR, «the baseline of PRC is determined by the ratio of positives (P) and negatives (N) as y = P / (P + N)»; con 1:10, 0,09 ([Saito](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432), lit). Consecuencia: un AUPRC no se compara entre poblaciones con distinta prevalencia.
- *Average precision*: «AP = Σ (Rn − Rn−1) Pn»; «With random predictions, the AP is the fraction of positive samples»; sklearn no interpola porque interpolar linealmente en PR da una medida demasiado optimista ([sklearn](https://scikit-learn.org/stable/modules/model_evaluation.html), lit).

## ROC frente a PR: la discusión (dar las dos)

**Posición tradicional.**
- Davis y Goadrich: «when dealing with highly skewed datasets, Precision-Recall (PR) curves give a more informative picture»; además «a curve dominates in ROC space if and only if it dominates in PR space», «in PR space it is incorrect to linearly interpolate between points» y optimizar AUC ROC no garantiza optimizar AUC PR ([abstract](https://pages.cs.wisc.edu/~shavlik/abstracts/davis.icml06.abstract.html), lit).
- Saito y Rehmsmeier: las ROC en datos desbalanceados pueden engañar «owing to an intuitive but wrong interpretation of specificity»; «The results of our study strongly recommend PRC plots as the most informative visual analysis tool» ([PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0118432), lit).

**Revisión reciente.**
- McDermott y otros: «This paper refutes this notion» y «AUPRC is not generally superior in cases of class imbalance». AUROC pesa igual todos los falsos positivos; AUPRC favorece mejoras en la zona de puntajes altos, y por eso puede favorecer al subgrupo de mayor prevalencia. «the key factor differentiating the utility of AUROC or AUPRC [...] is not class imbalance at all, but [...] the target use case» ([arXiv](https://arxiv.org/pdf/2401.06091), lit).
- Su guía (§4): sin contexto de despliegue, AUROC; si el falso negativo es muy caro (cribado), AUROC; reparto de recursos entre poblaciones con equidad, AUROC; priorizar pocos candidatos con falsos positivos caros y un solo grupo (top-k, recuperación), AUPRC. Recomiendan informar las dos igual.
- Rastrearon la creencia: 424 publicaciones la afirman, 167 sin cita (lit, §5).
- Van Calster y otros (medicina) coinciden: AUPRC «has no clear interpretation and depends on the prevalence»; da valores menores que AUROC «not because AUROC overestimates performance but because AUPRC and AUROC look at different things»; recomiendan como esenciales «AUROC, calibration plot, a clinical utility measure such as net benefit with decision curve analysis» y la distribución de probabilidades por clase. F1 es la única medida de las 32 que no cumple ninguna de sus dos propiedades. Aclaran que no opinan sobre casos sin verdaderos negativos bien definidos ([arXiv](https://arxiv.org/pdf/2412.10288), lit).

Lectura para la base: ROC no «miente» con desbalance; contesta otra pregunta. Si lo que importa es cuántas de las alertas son verdaderas, mirar precisión y exhaustividad **en el umbral de operación**, con la prevalencia de producción. La frase «con desbalance usá PR» no debe escribirse como regla. No encontré réplica publicada contra McDermott (ver huecos).

## Regresión y pronóstico

- MAE = media de |error|; RMSE = raíz de la media del error². «A forecast method that minimises the MAE will lead to forecasts of the median, while minimising the RMSE will lead to forecasts of the mean» ([FPP3](https://otexts.com/fpp3/accuracy.html), lit). Es la forma de elegir: ¿se quiere la mediana o la media (la que se puede sumar)? «medians do not add up, whereas means do» (misma página, lit).
- RMSE y MSE «are more sensitive to outliers than MAE or MdAE» ([Hyndman y Koehler](https://robjhyndman.com/papers/mase.pdf), lit). Dependen de la escala: no comparar entre series.
- MAPE: infinito o indefinido si algún valor real es 0, extremo si está cerca de 0, y supone que la escala tiene un cero con sentido (no sirve para °C) ([FPP3](https://otexts.com/fpp3/accuracy.html)). Con demanda intermitente «it is impossible to use these measures» ([paper](https://robjhyndman.com/papers/mase.pdf), lit).
- **Discrepancia a resolver:** FPP3 dice que el MAPE penaliza más los errores **negativos** (e = real − pronóstico, o sea pronóstico alto); el preprint 2005 de los mismos autores principales dice «a heavier penalty on positive errors than on negative errors». Con real 100 y pronóstico 150 el error porcentual es 50 %; con real 150 y pronóstico 100 es 33 % (cálculo propio): favorece a FPP3. Además, para un real fijo, quedarse corto nunca supera 100 % y pasarse no tiene techo. Escribir el ejemplo, no la etiqueta.
- sMAPE puede dar negativo y sigue dividiendo por casi cero; «Hyndman & Koehler (2006) recommend that the sMAPE not be used» ([FPP3](https://otexts.com/fpp3/accuracy.html), lit).
- MASE: el error absoluto dividido por el MAE en entrenamiento del pronóstico ingenuo (o ingenuo estacional). Menor que 1, mejor que el ingenuo promedio de un paso; mayor que 1, peor. Trae la línea de base incorporada.
- sklearn define MAPE con `max(ε, |y|)` en el denominador: con un cero no falla, devuelve un número enorme ([sklearn](https://scikit-learn.org/stable/modules/model_evaluation.html)). Es la trampa operativa a mencionar.

## Incertidumbre de una métrica

- Bouthillier y otros: el ruido por qué datos caen en el test se modela razonablemente con una binomial; coincide con *bootstrap* en sus casos. «If errors are correlated, not i.i.d., the degrees of freedom are smaller and the distribution is wider» ([MLSys 2021](https://arxiv.org/pdf/2103.03098), lit). La varianza no viene solo del test: también partición, semillas e hiperparámetros; comparar una sola corrida contra otra tiene falsos positivos cerca de 10 % en su simulación, y recomiendan randomizar la mayor cantidad posible de fuentes de variación y medir la probabilidad de que A le gane a B.
- Ejemplo (cálculo propio, aproximación normal, casos independientes): 98 % de acierto en 1.000 casos tiene intervalo del 95 % de ±0,9 puntos. Exhaustividad 80 % medida sobre 50 positivos: ±11 puntos. **El tamaño que importa es el de la clase rara**, no el de la tabla.
- Si hay varias filas por cliente, remuestrear por cliente (inferencia mía a partir de la cita de errores correlacionados; sin fuente específica).
- El intervalo de confianza ya está explicado en `Datos/Estadistica/muestreo-e-inferencia.md`: enlazar.

## Cómo falla y con qué se confunde

- Métrica calculada con una prevalencia distinta de la de producción (test rebalanceado): la precisión queda inflada.
- Test de otra población o con la etiqueta definida distinto. Caso: Epic Sepsis Model, validación externa en Michigan: AUC 0,63 frente a 0,76–0,83 informado por el proveedor; la diferencia se atribuyó sobre todo a cómo se definió el inicio de la sepsis, y Epic objetó esa definición [S: [nota de la universidad](https://ihpi.umich.edu/news/popular-sepsis-prediction-tool-less-accurate-claimed) y [editorial](https://pubmed.ncbi.nlm.nih.gov/34152360/)]. Verificar en el paper (Wong y otros, JAMA Intern Med 2021;181:1065) antes de usar las cifras.
- Se confunde: AUC con «porcentaje de acierto»; AUC con calibración; precisión (clasificación) con precisión (exactitud en castellano coloquial). Conviene fijar en el glosario: acierto = *accuracy*, precisión = *precision*, exhaustividad = *recall*.

## Recurso canónico

FPP3 §5.8 para regresión y pronóstico (mirar MAE contra RMSE y errores escalados). Para clasificación, Van Calster 2025: fijarse en la distinción discriminación / calibración / utilidad; está escrito para medicina pero se traslada.

---

# 2. Umbral de decisión

## Fuentes

| Fuente | Tipo | Marca | A P E U |
|---|---|---|---|
| [Elkan, IJCAI 2001](https://cseweb.ucsd.edu/~elkan/rescale.pdf) | primaria | [L] §1, §2, cierre | 3 3 2 3 |
| [scikit-learn, Tuning the decision threshold](https://scikit-learn.org/stable/modules/classification_threshold.html) | doc. oficial | [L] comienzo | 3 2 3 1 |
| [van den Goorbergh y otros](https://arxiv.org/pdf/2202.09101) (luego JAMIA 2022) | primaria, simulación | [L] abstract e intro | 2 2 2 3 |
| [Van Calster 2025](https://arxiv.org/pdf/2412.10288) | guía | [L] parcial | 3 3 3 2 |

## Mecanismo

- sklearn separa dos problemas: «the statistical problem of learning a model to predict, ideally, class probabilities; the decision problem to take concrete action based on those probability predictions» (lit). Ejemplo suyo: probabilidad de lluvia contra llevar paraguas.
- `predict` corta en 0,5 de forma fija; esas reglas «are most certainly not ideal for most use cases» ([sklearn](https://scikit-learn.org/stable/modules/classification_threshold.html), lit).
- Elkan: decidir la clase con menor costo esperado. «it can be rational not to approve a large credit card transaction even if the transaction is most likely legitimate» (lit).
- Fórmula (Ec. 2; transcripta por mí de la matriz c(predicho, real)): p* = (c10 − c00) / (c10 − c00 + c01 − c11). Si acertar no cuesta: p* = C_FP / (C_FP + C_FN).
- Ejemplo (cálculo propio): revisar una alerta falsa cuesta 10, dejar pasar un fraude 500; p* = 10/510 ≈ 0,02. Conviene actuar desde 2 %.
- El costo puede depender del caso (el monto de la transacción): Elkan lo trata con la tabla de fraude ($20 por rechazar una legítima, costo de aprobar fraude = monto x). Entonces el umbral varía por fila.
- «Costs are not necessarily monetary» y advertencia de medir todo contra la misma línea de base; muestra que la matriz publicada del dataset German credit es incoherente (lit la primera).

## Desbalance: no rebalancear por reflejo

- Elkan: «changing the balance of negative and positive training examples has little effect on the classifiers produced by standard Bayesian and decision tree learning methods»; recomienda entrenar con los datos como vienen y decidir con las probabilidades (lit). Teorema 2: cómo corregir probabilidades cuando cambia la tasa base.
- van den Goorbergh: submuestreo, sobremuestreo y SMOTE en regresión logística «led to poor calibration (strong overestimation of the probability to belong to the minority class), but not to better discrimination»; lo mismo se lograba moviendo el umbral; «outcome imbalance is not a problem in itself» (lit). **Límite:** solo regresión logística (con y sin penalización); no generalizar sin decirlo.

## Cómo falla y cómo se decide

- La fórmula exige probabilidades **calibradas**; si no, calibrar o ajustar el umbral empíricamente (Elkan: «adjusting the threshold of Equation (2) empirically if necessary», lit).
- Elegir el umbral sobre el test y después informar la métrica en el mismo test es fuga. `TunedThresholdClassifierCV` lo ajusta con validación cruzada interna y no cambia las curvas ROC ni PR, solo las etiquetas ([sklearn](https://scikit-learn.org/stable/modules/classification_threshold.html)).
- Si cambia la prevalencia o los costos, el umbral viejo deja de ser el óptimo.
- Cuando el límite es la capacidad (revisar 200 casos por día), el umbral lo fija el cupo y la métrica es precisión en los primeros k (inferencia mía, coherente con el caso top-k de McDermott).
- Sin costos conocidos: curvas de beneficio neto (*decision curve analysis*), recomendadas por Van Calster 2025.

Recurso canónico: Elkan §1 (seis páginas en total); fijarse en la línea de base de la matriz y en §2.

---

# 3. Calibración

## Fuentes

| Fuente | Tipo | Marca | A P E U |
|---|---|---|---|
| [Niculescu-Mizil y Caruana, ICML 2005](https://www.cs.cornell.edu/~alexn/papers/calibration.icml05.crc.rev3.pdf) | primaria | [L] abstract, métodos, tamaño | 3 3 3 3 |
| [Guo y otros, ICML 2017](https://arxiv.org/pdf/1706.04599) | primaria | [L] abstract, definiciones, resultados | 3 3 3 3 |
| [scikit-learn, Probability calibration](https://scikit-learn.org/stable/modules/calibration.html) | doc. oficial | [L] secciones citadas | 3 3 3 1 |
| [Van Calster y otros, BMC Medicine 2019, «the Achilles heel»](https://pubmed.ncbi.nlm.nih.gov/31842878/) | primaria/posición | [M] | 3 2 2 2 |
| [Van Calster 2025](https://arxiv.org/pdf/2412.10288) | guía | [L] §calibración parcial | 3 3 3 2 |

## Qué es y mecanismo

- Calibrado: de los casos a los que se asigna 0,7, ocurre el 70 %. «In many applications it is important to predict well calibrated probabilities; good accuracy or area under the ROC curve are not sufficient» ([Niculescu-Mizil](https://www.cs.cornell.edu/~alexn/papers/calibration.icml05.crc.rev3.pdf), lit).
- Diagnóstico: diagrama de fiabilidad (agrupar por probabilidad predicha y comparar con la frecuencia observada).
- Deformaciones por algoritmo (mismo paper): *boosting* y SVM empujan lejos de 0 y 1 (forma de S); Naive Bayes empuja hacia 0 y 1; redes (las de 2005) y *bagged trees* salían bien calibradas; tras calibrar, los mejores fueron *boosted trees*, *random forests* y SVM.
- Platt: pasar la salida por una sigmoide 1/(1+exp(A·f+B)), dos parámetros. Isotónica: función escalonada no decreciente, más flexible. Ambas se ajustan con datos **que el modelo no vio**.
- Tamaño: con un conjunto de calibración chico «(less than about 200-1000 cases), Platt Scaling outperforms Isotonic Regression»; desde unos 1.000 son casi indistinguibles o gana isotónica según el método (lit). sklearn: isotónica «will perform as well as or better than 'sigmoid' when there is enough data (greater than ~ 1000 samples) to avoid overfitting» (lit).
- Isotónica produce empates y puede alterar el orden fino (y el AUC); la sigmoide es estrictamente monótona y lo conserva ([sklearn](https://scikit-learn.org/stable/modules/calibration.html)).
- Guo y otros: «modern neural networks, unlike those from a decade ago, are poorly calibrated»; profundidad, ancho, *weight decay* y *batch normalization* influyen; *temperature scaling* (un solo parámetro, variante de Platt) «is surprisingly effective» y no cambia la clase predicha (lit). Es la «posición que no se sostuvo»: la conclusión de 2005 de que las redes calibran bien no vale para las de 2017. El resultado es sobre imágenes y texto, no tabulares.

## Cómo se mide y cómo falla

- *Brier score* = error cuadrático medio de la probabilidad. **No mide solo calibración:** «A lower Brier loss, for instance, does not necessarily mean a better calibrated model, it could also mean a worse calibrated model with much more discriminatory power» ([sklearn](https://scikit-learn.org/stable/modules/calibration.html), lit).
- ECE (error de calibración esperado, promedio ponderado por cubeta de |acierto − confianza|) es la métrica de Guo; «depends on the grouping approach» ([Van Calster 2025](https://arxiv.org/pdf/2412.10288), lit). La prueba de Hosmer-Lemeshow la llaman anticuada: un p no significativo se lee mal como «está calibrado».
- Calibrado en promedio no implica calibrado por segmento (conecta con §4).
- Calibrado no implica útil: predecir la prevalencia para todos está perfectamente calibrado (cálculo propio; Kleinberg usa el mismo argumento del puntaje constante).
- La calibración se pierde cuando cambia la tasa base o se rebalancea (§2); en validación externa hay que actualizar el modelo ([Van Calster 2019](https://pubmed.ncbi.nlm.nih.gov/31842878/), abstract: «Algorithm updating should be considered», lit). Las curvas requieren muestras grandes.

Recurso canónico: Niculescu-Mizil y Caruana, figuras de fiabilidad y la curva de aprendizaje Platt/isotónica; sklearn 1.16 para hacerlo.

---

# 4. Medición por segmentos

## Fuentes

| Fuente | Tipo | Marca | A P E U |
|---|---|---|---|
| [ProPublica, How We Analyzed the COMPAS Recidivism Algorithm (2016)](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm) | periodismo de datos, primaria del análisis | [L] resumen y cifras | 2 2 3 3 |
| [Kleinberg, Mullainathan y Raghavan](https://arxiv.org/pdf/1609.05807) (ITCS 2017) | primaria | [L] intro y teoremas | 3 3 2 3 |
| [Chouldechova](https://arxiv.org/pdf/1703.00056) (Big Data 2017) | primaria | [L] abstract, intro, §2 | 3 3 3 3 |
| [Corbett-Davies y otros, KDD 2017](https://arxiv.org/pdf/1701.08230) | primaria | [L] abstract | 3 3 2 2 |
| [Pleiss y otros, NeurIPS 2017](https://arxiv.org/pdf/1709.02012) | primaria | [L] abstract | 3 2 2 2 |
| [Hardt, Price y Srebro, 2016](https://arxiv.org/pdf/1610.02413) | primaria | [M] | 3 3 2 2 |
| [Buolamwini y Gebru, Gender Shades, FAT* 2018](http://proceedings.mlr.press/v81/buolamwini18a/buolamwini18a.pdf) | primaria | [L] abstract y tablas | 3 2 3 3 |
| [Raji y Buolamwini, Actionable Auditing, AIES 2019](https://www.media.mit.edu/projects/actionable-auditing-coordinated-bias-disclosure-study/overview) | primaria | [S] | 2 2 2 2 |

## Qué problema resuelve

El promedio esconde a quién le falla. Gender Shades: los clasificadores de género comerciales tenían acierto total de 87,9 % a 93,7 %; el error en mujeres de piel oscura llegaba a 34,7 % contra un máximo de 0,8 % en varones de piel clara. «All classifiers have the highest error rates for darker-skinned females (ranging from 20.8% for Microsoft to 34.7% for IBM)» (lit). Los dos conjuntos de referencia usados en el área eran 79,6 % y 86,2 % de piel clara: el test tampoco los mostraba. La intersección importa: medir solo por género o solo por tono de piel no alcanza.

Seguimiento: en 2018 las tres empresas auditadas habían publicado versiones nuevas con brechas mucho menores (mejora de 17,7 a 30,4 puntos en mujeres de piel oscura); otras no auditadas (Amazon, Kairos) seguían mal [S].

## COMPAS e imposibilidad

- ProPublica: acusados negros que no reincidieron, marcados de alto riesgo casi el doble que blancos («45 percent vs. 23 percent»); blancos que sí reincidieron, marcados de bajo riesgo («48 percent vs. 28 percent») (lit). El puntaje acertaba 61 % de las reincidencias.
- La respuesta (Northpointe y otros): el puntaje está calibrado igual en los dos grupos y cumple paridad predictiva ([Chouldechova](https://arxiv.org/pdf/1703.00056), intro).
- **Las dos cosas son ciertas.** Chouldechova: «the criteria cannot all be simultaneously satisfied when recidivism prevalence differs across groups»; «any instrument that satisfies predictive parity at a given threshold sHR must have imbalanced false positive or false negative errors rates» (lit). La causa es algebraica (Ec. 2.6): FPR = p/(1−p) · (1−VPP)/VPP · (1−FNR); si VPP es igual y la prevalencia p difiere, las tasas de error no pueden ser iguales. En sus datos la reincidencia es 51 % en acusados negros y 39 % en blancos.
- Kleinberg: calibración dentro de grupos más equilibrio para positivos y negativos solo es posible con «perfect prediction [...] or [...] equal base rates» (Teorema 1.1, lit); vale también aproximadamente (1.2) y para cualquier método, humano o algorítmico.
- Pleiss: la calibración solo es compatible con **una** restricción de error, y el algoritmo que lo logra no es mejor que aleatorizar una parte de las predicciones (lit: «no better than randomizing a percentage of predictions»).
- Corbett-Davies: las definiciones de equidad que estudian exigen umbrales distintos por grupo; el umbral único maximiza el objetivo (seguridad pública) pero deja las disparidades. Hay un costo y es una decisión, no un ajuste técnico.
- Hardt y otros proponen *equalized odds* / *equality of opportunity* como criterio y un ajuste posterior [M].

## Cómo se hace, cómo falla, cómo se decide

- Procedimiento (síntesis mía): fijar segmentos antes de mirar; por cada uno informar tamaño, prevalencia, precisión, exhaustividad, tasa de falsos positivos y calibración, con intervalo.
- Falla: segmentos chicos dan métricas ruidosas (§1), y con muchos segmentos alguno sale mal por azar (enlazar significancia / comparaciones múltiples en Datos/Estadistica).
- AUPRC y prevalencia distinta por grupo: no comparar (§1).
- La etiqueta puede estar sesgada: COMPAS predice **arresto**, no delito (Kleinberg define recidivism como «future arrest»).
- Qué criterio igualar es una decisión de negocio, ética y legal; la nota debe decir que no hay métrica neutral. La parte normativa no la investigué.

Recurso canónico: Chouldechova (corto, con la figura de calibración contra tasas de error) y la introducción de Kleinberg.

---

# 5. Posición contraria: cuándo no hace falta machine learning

## Fuentes

| Fuente | Tipo | Marca | A P E U |
|---|---|---|---|
| [Zinkevich, Rules of ML (Google)](https://developers.google.com/machine-learning/guides/rules-of-ml) | practicante; Google es parte interesada | [L] reglas 1–4 | 3 2 3 3 |
| [Hand, Classifier Technology and the Illusion of Progress, 2006](https://arxiv.org/pdf/math/0606441) | primaria | [L] abstract, partes de §2, conclusión | 3 3 2 3 |
| [Christodoulou y otros, J Clin Epidemiol 2019](https://pubmed.ncbi.nlm.nih.gov/30763612/) | revisión sistemática | [M] abstract completo | 3 2 1 3 |
| [Kapoor y Narayanan 2022](https://arxiv.org/pdf/2207.07048) | primaria | [L] abstract y caso | 3 3 3 3 |
| [Dressel y Farid, Sci Adv 2018](https://pubmed.ncbi.nlm.nih.gov/29376122/) | primaria | [M] | 2 2 2 2 |
| [Lin y otros, Sci Adv 2020](https://pubmed.ncbi.nlm.nih.gov/32110737/) | réplica | [M] | 3 2 2 3 |
| [Makridakis y otros, PLOS ONE 2018](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0194889) | primaria | [M] | 3 3 2 2 |
| [M5 Accuracy, resultados](https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf) | primaria (preprint) | [L] partes | 3 3 3 3 |
| [Grinsztajn y otros 2022](https://arxiv.org/pdf/2207.08815) (NeurIPS datasets) | primaria | [L] abstract e intro | 3 3 2 2 |
| [Hollmann y otros, Nature 2025 (TabPFN)](https://doi.org/10.1038/s41586-024-08328-6) | primaria, autores con interés en el producto | [L] abstract y alcance | 3 3 2 2 |
| [Rudin, Stop explaining black box models](https://arxiv.org/pdf/1811.10154) (Nat. Mach. Intell. 2019) | posición | [L] abstract y §2 parcial | 3 2 2 2 |
| [RAND RRA2680-1, 2024](https://www.rand.org/t/RRA2680-1) | informe cualitativo | [L] vía resumidor | 3 2 2 2 |
| [VentureBeat 2019](https://venturebeat.com/ai/why-do-87-of-data-science-projects-never-make-it-into-production) | prensa | [L] vía resumidor | 1 1 1 3 |
| [CIO Dive 2017](https://www.ciodive.com/news/4-reasons-why-most-data-science-projects-fail/439637/) | columna de proveedor | [L] vía resumidor | 1 1 1 3 |
| [Gartner 2022](https://gcom.pdo.aws.gartner.com/en/newsroom/press-releases/2022-08-22-gartner-survey-reveals-80-percent-of-executives-think-automation-can-be-applied-to-any-business-decision) | encuesta de consultora | [L] vía resumidor | 2 1 1 2 |
| [Paleyes y otros, encuesta de casos de despliegue](https://arxiv.org/pdf/2011.09926) | revisión | [M] | 3 2 3 2 |

## El origen de las cifras de fracaso

**«87 % nunca llega a producción».**
1. VentureBeat, 19-07-2019, firmado *VB Staff*: el titular pregunta «Why do 87% of data science projects never make it into production?» y el texto habla de «only 13%» (lit-r). **No enlaza ningún estudio.**
2. El 13 % aparece antes en una columna de CIO Dive (02-05-2017) de James Roberts, de la consultora Quisitive: «a mere 13% of data and analytics projects reach completion» (lit-r). **Sin fuente**, y habla de proyectos de datos y analítica que «se completan», no de modelos en producción.
3. El puente entre ambos (una panelista de Transform 2019 dijo creer que CIO Dive lo había informado) sale de una [crítica en Medium](https://user5724987.medium.com/why-do-87-of-data-science-projects-fail-and-are-we-sure-that-it-is-true-fe8b5ba1404c) que no pude abrir (403) [S]. Presentarlo como probable, no probado.

Conclusión: la cifra no tiene estudio detrás.

**«Más del 80 % de los proyectos de IA fracasa, el doble que los de TI».**
- RAND lo dice con reserva: «By some estimates, more than 80 percent of AI projects fail» (lit-r). **RAND no lo midió**; su trabajo son 65 entrevistas sobre causas.
- Su nota al pie remite a un artículo de Fortune (J. Kahn, 26-07-2022), que dice que «business leaders have put the failure rate of A.I. projects at between 83% and 92%» citando «recent surveys» sin nombrarlas ([Fortune](https://fortune.com/2022/07/26/a-i-success-business-sense-aible-sengupta/), lit-r; es una nota sobre el CEO de un proveedor). La comparación «el doble que TI» no la vi respaldada en ningún lado.
- Lo que sí aporta RAND: cinco causas (problema mal entendido o mal comunicado; faltan datos; interés en la tecnología antes que en el problema; infraestructura insuficiente; problema demasiado difícil) [S para la redacción de cada causa]. Muestra por conveniencia; no estima frecuencias.

**«El 85 % falla» (Gartner).** La predicción de 2018 era que hasta 2022 el 85 % de los proyectos de IA daría *resultados erróneos* por sesgo en datos, algoritmos o equipos; no que fracasaría ([comunicado del 13-02-2018](https://www.gartner.com/en/newsroom/press-releases/2018-02-13-gartner-says-nearly-half-of-cios-are-planning-to-deploy-artificial-intelligence), no abrió: 403) [S]. Era un pronóstico, no una medición.

**Lo más parecido a un dato.** Gartner, encuesta online oct–dic 2021, 699 personas en EE. UU., Alemania y Reino Unido, en organizaciones que usan o piensan usar IA: «on average, 54% of AI projects make it from pilot to production» (lit-r). En 2019 daba 53 %; un comunicado de 2024 da 48 % [S]. Es autoinforme, y «no pasar de piloto» no es lo mismo que fracasar (un piloto puede servir para descartar).

**Qué escribir:** no hay una tasa de fracaso confiable. Las definiciones (completarse, llegar a producción, dar valor, dar resultados correctos) no son intercambiables. No usar 80, 85 ni 87.

## Reglas primero

- Regla 1 de Zinkevich: «Don't be afraid to launch a product without machine learning.» «If you think that machine learning will give you a 100% boost, then a heuristic will get you 50% of the way there.» «If machine learning is not absolutely required for your product, don't use it until you have data» (lit). Ejemplos: ordenar apps por instalaciones; filtrar remitentes que ya mandaron spam. Regla 2: medir antes de formalizar el modelo.
- **La otra mitad, que no hay que recortar:** regla 3, «Choose machine learning over a complex heuristic. [...] A complex heuristic is unmaintainable» (lit). El 50 %/100 % es una figura retórica, no una medición.
- FPP3: cuatro métodos de referencia (media, ingenuo, ingenuo estacional, deriva); «Sometimes one of these simple methods will be the best forecasting method available» y si un método nuevo no les gana, «the new method is not worth considering» ([FPP3 §5.2](https://otexts.com/fpp3/simple-methods.html), lit).

## Cuando lo simple alcanza (evidencia a favor)

- Hand: «simple methods typically yield performance almost as good as more sophisticated methods», y la diferencia puede quedar tapada por fuentes de incertidumbre que el paradigma ignora: cambio de la población (*population drift*), sesgo de selección, definición del problema (lit). En sus ejemplos, un discriminante lineal logra la mayor parte (en sus palabras, «over 90%») de la mejora alcanzable sobre la línea de base. Es de 2006.
- Christodoulou: 71 estudios clínicos, 282 comparaciones logística contra ML. En las 145 con bajo riesgo de sesgo, diferencia de logit(AUC) 0,00 (IC 95 % −0,18 a 0,18); en las 137 con alto riesgo, ML «ganaba» por 0,34 (lit). El 68 % tenía validación potencialmente sesgada y el 79 % no miraba calibración. **Límite:** muestras chicas (mediana 1.250, 19 predictores).
- Kapoor y Narayanan: fuga de datos en 17 campos, 329 papers. En predicción de guerras civiles, corregida la fuga, «complex ML models don't perform substantively better than decades-old LR models» (lit). La cifra de 329 es de la versión de arXiv que leí (v1, 2022); verificar si la versión publicada la cambió.
- Rudin: «It is a myth that there is necessarily a trade-off between accuracy and interpretability [...] particularly when the data are structured» (lit). En decisiones de alto impacto, preferir un modelo interpretable a explicar una caja negra. Es una posición, no un experimento.
- Dressel y Farid: un predictor lineal con 2 variables es casi equivalente a COMPAS con 137; y COMPAS no supera a gente sin experiencia (abstract, [M]).
  - **Matiz de la réplica:** Lin y otros reproducen el resultado en las condiciones originales, pero en otros tres conjuntos los algoritmos les ganan a las personas, sobre todo sin *feedback* inmediato y con más factores. La mitad «humanos = algoritmo» no generaliza; la mitad «dos variables alcanzan en COMPAS» no fue lo que se revisó en ese abstract.

## Cuando no alcanza (la contra de la contra)

- Series de tiempo. Makridakis 2018: sobre 1.045 series mensuales, los métodos de ML eran «dominated» por ocho estadísticos en todos los horizontes y costaban más ([abstract](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0194889), lit la palabra). **No sobrevivió como regla general:** en M5 (ventas de Walmart, 42.840 series) los mejores fueron métodos de ML basados en árboles (LightGBM); el ganador mejoró 22,4 % sobre el mejor método de referencia ([M5](https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf)).
  - Y el matiz del matiz, en el mismo paper: solo 415 equipos (7,5 %) le ganaron al mejor suavizado exponencial de referencia; 35,8 % le ganaron al ingenuo estacional. **Hacer ML no garantiza ganarle a lo simple.**
- Tabulares: en 45 conjuntos, «tree-based models remain state-of-the-art on medium-sized data (∼10K samples)» frente a redes ([Grinsztajn](https://arxiv.org/pdf/2207.08815), lit). Desde 2025, TabPFN (modelo preentrenado) declara superar «all previous methods on datasets with up to 10,000 samples by a wide margin» (lit, hasta 500 variables) ([Nature](https://doi.org/10.1038/s41586-024-08328-6)). Es resultado de sus autores; no encontré réplica independiente amplia. Interesa sobre todo a `familias-de-modelos`.

## Criterio de decisión propuesto (síntesis mía, no de una fuente)

No hace falta ML si: la regla se conoce y se puede escribir (impuestos, validaciones); no hay historia con la etiqueta; no cambia ninguna acción según la predicción; una consulta de agregación o una estadística simple responde la pregunta (eso vive en Datos/Estadistica); el error no se puede medir; o una línea de base ya cumple y la mejora no paga operar un modelo. Conviene ML cuando la heurística se volvió una maraña, hay datos, hay métrica y una línea de base medida para superar. La pregunta «¿a qué le gano y por cuánto, con qué intervalo?» va antes del algoritmo.

---

## Volátil (para la ficha) — 2026-12-26

- scikit-learn: la documentación `stable` muestra la versión 1.10.0.
- `predict` corta en 0,5 (probabilidad) o 0 (`decision_function`).
- Herramientas: `TunedThresholdClassifierCV`, `FixedThresholdClassifier` (este último no lo leí), `CalibratedClassifierCV` con `method` = `"sigmoid"`, `"isotonic"` o `"temperature"`, `brier_score_loss`, `average_precision_score`, `roc_auc_score`, `balanced_accuracy_score`, `mean_absolute_percentage_error`. No verifiqué desde qué versión existe cada una.
- MAPE en sklearn: denominador `max(ε, |y|)`; devuelve proporción y no porcentaje (esto último, de memoria: verificar).
- TabPFN: Nature, enero 2025; hay versiones posteriores del mismo equipo (2.5, noviembre 2025) [S].
- Gartner: 54 % (2022), 48 % (2024) de piloto a producción.

## Huecos

1. No encontré respuesta publicada que refute a McDermott; tampoco busqué sistemáticamente entre quienes lo citan.
2. El comunicado de Gartner 2018, la crítica de Medium sobre el 87 % y el artículo de HDSR con la encuesta Rexer/Alteryx (otro «13 %», sobre modelos que siempre se despliegan) no abrieron. El video o nota de Transform 2019 no se revisó.
3. El paper de Wong (Epic Sepsis) no lo leí; solo resúmenes.
4. No cité ISLP ni ESL: las definiciones de matriz de confusión y curvas quedan apoyadas en sklearn y en Saito. Quien escriba puede sumar ISLP §4.4 como lectura (no verificado).
5. Intervalos para AUC (DeLong, Hanley y McNeil) y *bootstrap* agrupado: sin fuente.
6. Métricas multiclase, de *ranking* y pronóstico por cuantiles (*pinball*, CRPS): no cubiertas.
7. Calibración en modelos tabulares modernos (LightGBM y similares): la evidencia es de 2005, con *boosting* de entonces y pérdida distinta. No asumir que un *gradient boosting* con log-loss hoy se deforma igual; decir «medilo».
8. Normas y leyes sobre equidad: no investigadas (IA/Fundamentos/regulacion-de-ia).
9. Frecuencia con que una regla alcanza en proyectos de empresa (no académicos): no hay dato.
