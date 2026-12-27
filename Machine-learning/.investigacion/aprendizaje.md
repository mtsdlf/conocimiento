# Investigación: vertical Aprendizaje

Fecha: 2026-12-26. Cubre `perdida-y-optimizacion`, `generalizacion`, `fuga-de-datos`, `familias-de-modelos`,
`redes-neuronales` y explicabilidad (que el árbol no ubica).

## Cómo leer esto

- **Marcas:** [L] leí la sección citada; [M] abstract o metadatos; [S] resumen secundario.
- **Tipo:** P primaria, S secundaria. **Puntaje:** autoridad/profundidad/ejemplos/unicidad, de 1 a 3.
- **Citas:** lo que va «entre comillas» es literal, en inglés, copiado del texto extraído del PDF o del HTML (solo junté cortes de línea y ligaduras). Las marcadas **(vía WebFetch)** pasaron por un modelo intermedio: verificarlas antes de publicarlas como textuales.
- **Ejemplo propio** = cuenta o ilustración mía, sin fuente.
- Las notas existentes de `Machine-learning/` son solo `ALCANCE.md`; no hay nada que repetir. `IA/Modelos/` ya cubre transformer y preentrenamiento.

---

## 1. `perdida-y-optimizacion`

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| James et al., *ISLP*, §10.7. Entrada oficial https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html | S (libro) | 3/2/3/2 | [L] |
| Goodfellow et al., *Deep Learning*, caps. 5, 8: https://www.deeplearningbook.org/contents/ml.html , …/optimization.html | S (libro) | 3/3/2/2 | [L] pasajes |
| Bottou, Curtis, Nocedal, *Optimization Methods for Large-Scale ML*: https://arxiv.org/abs/1606.04838 | S (revisión) | 3/3/2/2 | [M] |
| Wilson et al., *Marginal Value of Adaptive Gradient Methods*: https://arxiv.org/abs/1705.08292 | P | 3/2/2/3 | [M] |
| Choi et al., *On Empirical Comparisons of Optimizers*: https://arxiv.org/abs/1910.05446 | P | 3/2/2/3 | [M] |

### Qué resuelve y mecanismo

Entrenar es elegir parámetros que hagan chico un número (la pérdida) sobre los ejemplos. El descenso por gradiente, en ISLP §10.7: «The idea of gradient descent is to move θ a little in the opposite direction (since we wish to go downhill)», θ_{m+1} ← θ_m − ρ∇R(θ_m), con ρ la tasa de aprendizaje (ISLP, URL arriba). «For a small enough value of the learning rate ρ, this step will decrease the objective».

Estocástico (minibatch): el gradiente se estima con un subconjunto. *Deep Learning* §5.9: «Nearly all of deep learning is powered by one very important algorithm: stochastic gradient descent (SGD)» (https://www.deeplearningbook.org/contents/ml.html). Sobre el tamaño de lote: «Larger batches provide a more accurate estimate of the gradient, but with less than linear returns» (…/optimization.html §8.1.3).

**La pérdida que se minimiza no es la métrica que importa.** *Deep Learning* §8.1.2: «Sometimes, the loss function we actually care about (say, classification error) is not one that can be optimized efficiently», por eso se minimiza una pérdida sustituta (*surrogate*) y se corta mirando la métrica real en validación (early stopping) (…/optimization.html).

### Ejemplo (propio)

Log-loss de un caso positivo: predecir 0,9 cuesta −ln 0,9 = 0,105; predecir 0,01 cuesta −ln 0,01 = 4,6. Castiga la seguridad equivocada. Un paso de descenso: pérdida (w−3)², w=0, ρ=0,1 → gradiente −6 → w=0,6. Con ρ=1,1 el paso se pasa y diverge.

### Qué se gana, qué se paga, cómo falla

- *Deep Learning* §8.2: en alta dimensión «local minima (and maxima) are in fact rare compared to another kind of point with zero gradient: a saddle point».
- Tasa mal elegida (§8.3): «If the learning rate is too low, learning proceeds slowly, and if the initial learning rate is too low, learning may become stuck with a high cost value». Demasiado alta: la curva de costo oscila violentamente o sube. **Diagnóstico:** graficar la pérdida por iteración.
- En lineales y logística el problema es convexo; en redes no: *Deep Learning* §6: «Stochastic gradient descent applied to nonconvex loss functions has no such convergence guarantee and is sensitive to the values of the initial parameters» (…/mlp.html).

### Discrepancia: ¿qué optimizador?

- Wilson et al.: «the solutions found by adaptive methods generalize worse (often significantly worse) than SGD, even when these solutions have better training performance» (https://arxiv.org/abs/1705.08292).
- Choi et al. lo relativizan: «the hyperparameter search space may be the single most important factor explaining the rankings obtained by recent empirical comparisons»; con suficiente ajuste Adam no debería rendir peor que momentum (https://arxiv.org/abs/1910.05446).

Lección para la base: una comparación de optimizadores (o de modelos) depende de cuánto se ajustó cada uno.

**Cómo se decide** (mi síntesis): con la biblioteca de árboles o lineales no se elige optimizador; en redes, Adam como punto de partida y ajustar tasa. **Se confunde con:** pérdida vs. métrica; parámetros (se aprenden) vs. hiperparámetros (se eligen por fuera); gradiente de parámetros vs. *gradient boosting* (descenso en el espacio de funciones, ver §4).

**Recurso canónico:** ISLP §10.7 (leer la regla de actualización y la figura de mínimos locales).

---

## 2. `generalizacion`

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| ISLP §2.2, §5.1, §6.2, §10.8 (URL en §1) | S | 3/2/3/2 | [L] |
| *Deep Learning* §5.2–5.3 https://www.deeplearningbook.org/contents/ml.html | S | 3/2/2/2 | [L] pasajes |
| scikit-learn, Cross-validation https://scikit-learn.org/stable/modules/cross_validation.html | P (doc) | 3/2/3/1 | [L] pasajes |
| scikit-learn, Nested CV https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html | P | 3/1/3/1 | [L] |
| Cawley y Talbot, JMLR 2010 https://jmlr.org/papers/volume11/cawley10a/cawley10a.pdf | P | 3/3/2/3 | [L] abstract y conclusiones parciales |
| Bates, Hastie, Tibshirani, *CV: what does it estimate* https://arxiv.org/abs/2104.00673 | P | 3/3/2/3 | [M] |
| Belkin et al., PNAS 2019 https://arxiv.org/abs/1812.11118 | P | 3/3/2/3 | [L] intro y conclusión |
| Nakkiran et al., *Deep Double Descent* https://arxiv.org/abs/1912.02292 | P | 3/3/3/3 | [L] intro |
| Curth et al., NeurIPS 2023 https://arxiv.org/abs/2310.18988 | P | 3/3/2/3 | [M] |
| Nakkiran et al., *Optimal Regularization* https://arxiv.org/abs/2003.01897 | P | 3/2/2/3 | [M]+discusión |
| Zhang et al., *Rethinking generalization* https://arxiv.org/abs/1611.03530 | P | 3/2/3/3 | [L] intro |
| Bergstra y Bengio, JMLR 2012 https://jmlr.org/papers/v13/bergstra12a.html | P | 3/2/2/2 | [M] |

### Qué resuelve

*Deep Learning* §5.2: «The central challenge in machine learning is that our algorithm must perform well on new, previously unseen inputs—not just those on which our model was trained. The ability to perform well on previously unobserved inputs is called generalization.»

### Sesgo y varianza

ISLP §2.2.2: el error esperado de test se descompone en varianza, sesgo² y varianza del error irreducible. «Variance refers to the amount by which f̂ would change if we estimated it using a different training data set.» Con más flexibilidad, el error de entrenamiento baja siempre y el de test dibuja una U.

### Regularización

*Deep Learning* §5.2.2: «Regularization is any modification we make to a learning algorithm that is intended to reduce its generalization error but not its training error.» Formas:
- Ridge (ISLP §6.2): penalización λΣβ², «has the effect of shrinking the estimates of βj towards zero».
- Lasso: la penalización ℓ1 fuerza coeficientes exactamente a cero; «yields sparse models» (ISLP §6.2).
- Early stopping (ISLP §10.8): «Early stopping during stochastic gradient descent can also serve as a form of regularization».
- En boosting: *shrinkage* y submuestreo de columnas (XGBoost §2.3, https://arxiv.org/abs/1603.02754). En redes: dropout, *weight decay*.

λ es un hiperparámetro: se elige por validación.

### Partición: entrenamiento, validación, test

*Deep Learning* §5.3: «The subset of data used to guide the selection of hyperparameters is called the validation set. Typically, one uses about 80 percent of the training data for training and 20 percent for validation. Since the validation set is used to “train” the hyperparameters, the validation set error will underestimate the generalization error».

scikit-learn: al ajustar hiperparámetros mirando el test, «knowledge about the test set can “leak” into the model and evaluation metrics no longer report on generalization performance».

### Validación cruzada

k pliegues: se entrena k veces, cada vez evaluando en el pliegue apartado, y se promedia. ISLP §5.1.4: «one performs k-fold cross-validation using k = 5 or k = 10, as these values have been shown empirically to yield test error rate estimates that suffer neither from excessively high bias nor from very high variance.» Aun con CV, scikit-learn pide guardar un test final.

**Matiz poco conocido (Bates et al.):** CV no estima el error del modelo que se acaba de ajustar. «We prove that this is not the case for the linear model fit by ordinary least squares; rather it estimates the average prediction error of models fit on other unseen training sets drawn from the same population», y lo mismo pasa con la mayoría de los estimadores. El mismo paper trata los intervalos de confianza ingenuos de CV (leer el resto del abstract antes de citarlo: solo usé ese resultado).

### Usar CV para elegir hiperparámetros

- Se prueba cada configuración con CV y se elige la mejor. Ese puntaje ganador está inflado: scikit-learn: «Choosing the parameters that maximize non-nested CV biases the model to the dataset, yielding an overly-optimistic score.» Solución: CV anidada (bucle interno elige, externo mide) o un test intacto.
- Cawley y Talbot: el sobreajuste al criterio de selección es «often of comparable magnitude to differences in performance between learning algorithms»; «model selection must be treated as an integral part of the model fitting process and performed afresh every time a model is fitted to a new sample of data», y hay que comparar *procedimientos* (algoritmo + selección), no algoritmos.
- Cómo buscar: Bergstra y Bengio: «randomly chosen trials are more efficient for hyper-parameter optimization than trials on a grid», porque pocos hiperparámetros importan en cada conjunto.

### Partición temporal y por grupo

- scikit-learn: «The i.i.d. assumption is broken if the underlying generative process yields groups of dependent samples.» Con varios registros por paciente/cliente, `GroupKFold` «ensures that the same group is not represented in both testing and training sets».
- Series temporales: KFold y ShuffleSplit «assume the samples are independent and identically distributed, and would result in unreasonable correlation between training and testing instances». `TimeSeriesSplit` entrena con los primeros k pliegues y prueba en el k+1; pensado para muestras a intervalos fijos.
- **La partición depende del uso, no del dato.** BeyondArena (https://arxiv.org/abs/2606.30410, §2 [L]) lo ilustra: auditar fraudes pasados admite partición aleatoria; prevenir fraudes nuevos exige temporal. «If Bob used a random split, it would overestimate the performance of models that exploit temporal leakage». Y: «Using a temporal split does not remove group structures, and using a grouped split does not make the task time-invariant.»
- La elección cambia el ganador: TabReD: «evaluation on time-based data splits leads to different methods ranking, compared to evaluation on random splits» (https://arxiv.org/abs/2406.19380 [M]; autores de Yandex).

### Doble descenso (presentar como desacuerdo)

- **A favor de revisar la U:** Belkin et al.: la curva «reconciles the U-shaped curve predicted by the bias-variance trade-off and the observed behavior of rich models», extendiendo la U más allá del punto de interpolación (error de entrenamiento cero). Nakkiran et al.: en redes, «as we increase model size, performance first gets worse and then gets better», también con las épocas; hay regímenes donde «increasing (even quadrupling) the number of train samples actually hurts test performance».
- **Lectura 1 (ISLP §10.8):** «The double-descent phenomenon does not contradict the bias-variance trade-off»: el eje x (número de funciones base) no mide la flexibilidad real. «Most of the statistical learning methods seen in this book do not exhibit double descent.» «we typically do not want to rely on this behavior».
- **Lectura 2 (Curth et al.):** para métodos clásicos (lineal, árboles, boosting) el segundo descenso aparece porque el conteo de parámetros mezcla varios ejes de complejidad; «its location is thus not inherently tied to the interpolation threshold p=n». **No afirman esto para redes profundas.**
- **Lectura 3:** con regularización bien ajustada se atenúa: en ciertos modelos lineales «optimally-tuned ℓ2 regularization achieves monotonic test performance», y empíricamente mitiga en redes (Nakkiran 2020).
- **Relacionado:** Zhang et al.: redes estándar «easily fit a random labeling of the training data», y «Explicit regularization may improve generalization performance, but is neither necessary nor» suficiente para explicarlo. La explicación teórica de por qué generalizan las redes sigue abierta.

### Cómo falla y se diagnostica (síntesis)

Brecha grande entre entrenamiento y validación → varianza: más datos, regularizar, simplificar. Ambos errores altos → sesgo: más capacidad o mejores variables. Validación buena y producción mala → partición que no imita el uso, fuga (§3) o deriva (Operación).

**Se confunde con:** validación vs. test; sobreajuste vs. fuga (la fuga mejora también el test); sesgo estadístico vs. sesgo como discriminación; «i.i.d.» vs. intercambiable.

**Recursos canónicos:** ISLP §2.2 y §5.1; scikit-learn, página de CV (figuras de cada partidor); Cawley y Talbot §5 para quien elija hiperparámetros.

---

## 3. `fuga-de-datos`

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Kapoor y Narayanan, *Patterns* 4(9), 2023, DOI https://doi.org/10.1016/j.patter.2023.100804 (abstract vía Europe PMC); preprint v1 https://arxiv.org/abs/2207.07048 | P | 3/3/3/3 | [L] v1 (taxonomía, caso); [M] versión publicada |
| Sitio de los autores, tabla actualizada a mayo 2024: https://reproducible.cs.princeton.edu/ | P | 3/2/3/3 | [L] introducción |
| Kaufman, Rosset, Perlich, *Leakage in Data Mining* (KDD 2011). Copia leída: https://www.cs.umb.edu/~ding/history/470_670_fall_2011/papers/cs670_Tran_PreferredPaper_LeakingInDataMining.pdf | P | 3/3/3/3 | [L] §1–3 parciales |
| scikit-learn, Common pitfalls https://scikit-learn.org/stable/common_pitfalls.html | P | 3/2/3/2 | [L] |
| Kamran et al., NEJM AI 2024, https://doi.org/10.1056/AIoa2300032 | P | 3/2/3/3 | [M] |
| Vandewiele et al. https://arxiv.org/abs/2001.06296 | P | 2/2/3/3 | [M] |
| Prokhorenkova et al., CatBoost https://arxiv.org/abs/1706.09516 | P (autores = proveedor, Yandex) | 3/3/2/3 | [M]+intro |

### Qué es

Kaufman et al.: «leakage is essentially the introduction of information about the data mining target, which should not be legitimately available to mine from.» Ejemplo trivial: un modelo que concluye que «it rains on rainy days». En la práctica es involuntario y nace al recolectar, agregar y preparar datos. Regla operativa, *no-time-machine*: «a legitimate model only build on features with information from a time earlier (or sometimes, no later) than that of the target.» scikit-learn: «Data leakage occurs when information that would not be available at prediction time is used when building the model.»

### Taxonomía (Kapoor y Narayanan, 8 tipos)

- L1 sin separación limpia: L1.1 sin test; L1.2 preprocesar sobre todo el conjunto (imputar, sobremuestrear); L1.3 selección de variables sobre todo; L1.4 duplicados.
- L2 variables ilegítimas (proxy del objetivo): usar la medicación antihipertensiva para predecir hipertensión.
- L3 test que no representa la población de interés: L3.1 temporal; L3.2 no independencia (mismo paciente en ambos lados); L3.3 sesgo de muestreo.

Sobre L2: «The judgement of whether the use of a given feature is legitimate for a modeling task requires domain knowledge». Ningún test automático la resuelve.

### Cifras: hay tres, según la versión

| Versión | Cifra |
|---|---|
| Preprint v1 (2022) | «17 fields … collectively affecting 329 papers» |
| Publicado (Patterns 2023) | «17 fields where leakage has been found, collectively affecting 294 papers» |
| Sitio de autores (may. 2024) | «41 papers from 30 fields … collectively affecting 648 papers» |

Para la nota: citar la publicada (294) y, aparte, la tabla viva (648). Es una compilación de revisiones ajenas, no una muestra aleatoria: no da una tasa de fuga.

### Caso guerra civil (del mismo estudio)

Los trabajos que afirmaban que modelos complejos superaban ampliamente a la regresión logística fallan por fuga: Muchlinski et al. imputaron entrenamiento y test juntos; Colaresi & Mahmood y Wang reutilizaron un conjunto imputado; Kaufman et al. (2019, otro Kaufman) usaron proxies del objetivo. Publicado: «When the errors are corrected, complex ML models do not perform substantively better than decades-old LR models.» Además, v1: «none of these errors could have been caught by reading the papers». Proponen *model info sheets* (justificar por escrito la ausencia de cada tipo).

### Otros casos documentados

- **Ejemplo ejecutable (mejor para enseñar):** scikit-learn: 200 filas, 10.000 variables al azar, etiqueta al azar. Elegir 25 variables antes de partir da accuracy 0.76 donde lo correcto es ~0.5. Remedio: `Pipeline`; «Always split the data into train and test subsets first»; nunca `fit` con datos de test.
- **KDD Cup 2008 (cáncer en mamografías):** el «Patient ID» tenía un poder predictivo «tremendous and unexpected», probablemente por IDs consecutivos según la fuente de origen (Kaufman et al.). Los autores lo plantean como hipótesis.
- **Sepsis (Epic Sepsis Model, U. Michigan):** AUROC 0,62 incluyendo predicciones hechas en algunos casos después del reconocimiento clínico; «When excluding predictions after clinical recognition, the AUROC dropped to 0.47» (Kamran et al.). El modelo «veía» que el médico ya estaba actuando. 77.582 internaciones, sepsis 4,9 %. Antecedente: Wong et al., JAMA IM 2021, validación externa AUC «0.63» frente a lo que se esperaba de un producto en «hundreds of US hospitals» (https://pubmed.ncbi.nlm.nih.gov/34152373/ [M]). Cuidado: Wong **no** lo presenta como fuga.
- **Parto prematuro:** muchos trabajos con resultados casi perfectos sobre una base pública por «applying over-sampling before partitioning the data» (Vandewiele et al.).
- **Fuga dentro del algoritmo:** codificar categorías con estadísticas del objetivo, y el boosting clásico, producen «a prediction shift caused by a special kind of target leakage»; CatBoost propone *ordered boosting* (https://arxiv.org/abs/1706.09516).
- **COVID e imágenes:** Roberts et al.: de 2.212 estudios, 61 incluidos en la revisión, «none of the models identified are of potential clinical use due to methodological flaws and/or underlying biases» (https://arxiv.org/abs/2008.06388 [M]). No es solo fuga.

### Cómo se diagnostica (síntesis, parte apoyada arriba)

Señales: métrica demasiado buena; una variable domina la importancia; caída fuerte al pasar a partición temporal o a producción. Preguntas por variable: ¿existía ese valor, con ese contenido, al momento de predecir? ¿cambia por efecto del resultado? Prueba: entrenar con etiquetas permutadas o variables de ruido debe dar azar (idea propia, coherente con el ejemplo de scikit-learn).

**Se confunde con:** sobreajuste; *training/serving skew* (cálculo distinto al servir); deriva; correlación no causal pero legítima.

**Borde de vertical:** `Variables/variables-correctas-en-el-tiempo` es la defensa de ingeniería contra L3.1/L2. Sugiero que `fuga-de-datos` sea el diagnóstico y la taxonomía, y enlace allí.

**Recursos canónicos:** Kapoor y Narayanan §2.4 (taxonomía) y el caso; scikit-learn Common pitfalls (correr el ejemplo); Kaufman et al. §3 (*learn-predict separation*).

---

## 4. `familias-de-modelos`

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca / recencia |
|---|---|---|---|
| ISLP §6.2, §8.2, §10.6 | S | 3/2/3/2 | [L] |
| Chen y Guestrin, XGBoost https://arxiv.org/abs/1603.02754 | P | 3/3/2/2 | [M]+§2.3 |
| Grinsztajn et al., NeurIPS 2022 https://arxiv.org/abs/2207.08815 | P | 3/3/3/3 | [L] intro y hallazgos; 2022 |
| Shwartz-Ziv y Armon https://arxiv.org/abs/2106.03253 | P (autores de Intel) | 2/2/2/2 | [L] intro y conclusiones; 2021 |
| Kadra et al. https://arxiv.org/abs/2106.11189 | P | 3/2/2/2 | [M]; 2021 |
| McElfresh et al., NeurIPS 2023 D&B https://arxiv.org/abs/2305.02997 | P | 3/3/2/3 | [L] intro; 2023–24 |
| Hollmann et al., TabPFN, *Nature* 2025 https://doi.org/10.1038/s41586-024-08328-6 | P (autores = Prior Labs) | 3/3/2/3 | [M]; ene. 2025 |
| Erickson et al., TabArena https://arxiv.org/abs/2506.16791 | P (afiliaciones AWS y Prior Labs) | 3/3/2/3 | [L] §2 parcial; 2025 |
| BeyondArena https://arxiv.org/abs/2606.30410 | P (coautores Prior Labs) | 3/3/2/3 | [L] intro y §2; jun. 2026 |
| Rubachev et al., TabReD https://arxiv.org/abs/2406.19380 | P (Yandex) | 3/3/2/3 | [M]+conclusiones |
| TabPFN-2.5 https://arxiv.org/abs/2511.08667 ; TabPFN-3.5 https://arxiv.org/abs/2609.17895 | P, **proveedor** | 2/2/2/2 | [M]; 2025–26 |
| Christodoulou et al., J Clin Epidemiol 2019 https://pubmed.ncbi.nlm.nih.gov/30763612/ | P (revisión sistemática) | 3/2/2/3 | [M] |
| Hand, *Illusion of Progress*, Stat. Sci. 2006 https://arxiv.org/abs/math/0606441 | P (ensayo) | 3/3/2/3 | [M] |
| Google, Rules of ML https://developers.google.com/machine-learning/guides/rules-of-ml | proveedor, práctica | 2/2/2/2 | [L] vía WebFetch |

### Las familias (mecanismo)

- **Línea base:** predecir la media o la clase mayoritaria, o la regla que el negocio ya usa.
- **Lineales/logística,** con ridge o lasso (§2).
- **Árbol:** cortes sucesivos por variable.
- **Bosque aleatorio:** muchos árboles en paralelo sobre remuestras, cada corte elige entre m de p variables; «decorrelating the trees, thereby making the average of the resulting trees less variable» (ISLP §8.2.2).
- **Boosting:** árboles en serie sobre los residuos; «the boosting approach instead learns slowly» (ISLP §8.2.3). Implementaciones: XGBoost, LightGBM, CatBoost, HistGradientBoosting.
- **Redes** (§5) y **modelos fundacionales tabulares** (TabPFN, TabICL): red transformer preentrenada en tablas sintéticas que recibe las filas de entrenamiento como contexto y predice sin entrenar pesos. *Nature*: «TabPFN is a learning algorithm that is itself learned across millions of synthetic datasets».

### Líneas base

- Google, Rule #1 **(vía WebFetch)**: «Don't be afraid to launch a product without machine learning.» Rule #4: «Keep the first model simple and get the infrastructure right.»
- Christodoulou: 71 estudios clínicos; en 145 comparaciones con bajo riesgo de sesgo, «the difference in logit(AUC) between LR and ML was 0.00 (95% confidence interval, -0.18 to 0.18)»; en 137 con alto riesgo, ML daba 0,34 más. La ventaja aparecía donde la validación era mala. Alcance: predicción clínica, muestras medianas de 1.250.
- Hand: «simple methods typically yield performance almost as good as more sophisticated methods, to the extent that the difference in performance may be swamped by other sources of uncertainty», entre ellas la deriva de la población.
- ISLP §10.6, ejemplo Hitters (263 jugadores): error absoluto medio lineal 254,7; lasso 252,3; red de 1.345 parámetros 257,4. «when faced with several methods that give roughly equivalent performance, pick the simplest.»
- McElfresh: en una fracción «surprisingly high» de conjuntos, una línea base muy simple empata con los mejores.

### Árboles potenciados frente a redes: la historia en orden

1. **Shwartz-Ziv y Armon (2021):** 11 conjuntos, 4 modelos profundos. «XGBoost outperforms these deep models across the datasets, including the datasets used in the papers that proposed the deep models» (XGBoost gana en 8 de 11), y requiere mucho menos ajuste. Cada modelo profundo rendía mejor en los conjuntos de su propio paper. Pero el ensamble profundos + XGBoost fue lo mejor.
2. **Contrapunto, Kadra et al. (2021):** MLP simples con un «cocktail» de 13 regularizadores ajustados por conjunto compiten y ganan según el título y abstract (no leí las tablas).
3. **Grinsztajn et al. (2022):** 45 conjuntos; «tree-based models remain state-of-the-art on medium-sized data (∼10K samples) even without accounting for their superior speed». Causas propuestas: las redes tienden a soluciones demasiado suaves para funciones irregulares, sufren más las variables no informativas y son invariantes a rotación cuando las columnas tienen significado propio.
4. **McElfresh et al. (2023):** 19 algoritmos, 176 conjuntos: «the ‘NN vs. GBDT’ debate is overemphasized»; en muchos casos la diferencia es despreciable o «light hyperparameter tuning on a GBDT is more important than choosing between NNs and GBDTs». GBDT manejan mejor distribuciones sesgadas, colas pesadas e irregularidades. Excepción: TabPFN, entonces limitado a 3.000 filas, el mejor en promedio junto con CatBoost.
5. **TabPFN en *Nature* (2025):** supera a los métodos previos «on datasets with up to 10,000 samples by a wide margin».
6. **TabArena (2025):** «gradient-boosted trees are still strong contenders», las redes «have caught up under larger time budgets with ensembling», los fundacionales «excel on smaller datasets». La v0.1 cubre solo datos IID, pequeños a medianos; excluye explícitamente dependencias temporales, grupos, deriva y más de 250.000 filas.
7. **TabReD (2024), lo que no se traslada:** 8 conjuntos industriales con partición temporal: «simple MLP-like architectures and GBDT show the best results», y técnicas profundas más complejas no transfieren su ventaja académica.
8. **BeyondArena (jun. 2026):** 142 conjuntos, IID/temporal/agrupado, 11 modelos: los fundacionales abiertos «are competitive or excel on datasets up to 100k rows, while traditional tree-based and deep learning models still dominate on grouped or large data».
9. **Proveedor:** TabPFN-2.5 (nov. 2025) declara ganar al XGBoost por defecto en 100 % de clasificación ≤10.000 filas y 87 % hasta 100.000. **TabPFN-3.5** (sept. 2026) declara primer puesto en TabArena y BeyondArena; reconoce que en BeyondArena el subconjunto temporal está confundido con el tamaño, y que hasta 100.000 filas empata con los mejores en agrupados y temporales. No encontré replicación independiente.

**Conflicto de interés a escribir en la nota:** los dos benchmarks de referencia (TabArena, BeyondArena) tienen autores de Prior Labs, que vende TabPFN. Son abiertos y reproducibles, pero no son evaluación independiente.

**Sobre los agregados:** un ranking Elo esconde en qué conjunto gana cada uno (Tschalzev et al., https://arxiv.org/abs/2608.18919 [M]; Oh, ICML 2026, https://arxiv.org/abs/2605.17273 [M]: en más de la mitad de las comparaciones entre primeros puestos falla alguna propiedad que «SOTA» da por supuesta).

### Con cuál empezar (recomendación mía, derivada de lo anterior)

1. Línea base trivial y la regla actual. 2. Logística/lineal regularizada. 3. Boosting con valores por defecto, y ajuste ligero. 4. Con pocas filas, probar un fundacional (revisar licencia y latencia) como comparación. Siempre con la misma partición, que imite producción. Si la mejora del complejo cabe en la variación entre pliegues, quedarse con el simple.

### Qué se paga y cómo falla

- Lineales: no capturan interacciones sin construirlas; legibles.
- Árboles (conocimiento general, sin fuente abierta aquí: **verificar**): no extrapolan fuera del rango de entrenamiento; necesitan poco preprocesamiento.
- Fundacionales: costo al predecir y en memoria crece con las filas (McElfresh: cuadrático en TabPFN original); TabPFN-2.5 ofrece destilar a MLP o árboles con un motor propietario; los pesos tienen licencia propia (ver Volátil).

**Se confunde con:** bosque vs. boosting (paralelo que baja varianza vs. serie que corrige residuos); «XGBoost» como sinónimo de la familia; AutoML/ensambles vs. un modelo; modelo fundacional tabular vs. LLM.

**Recursos canónicos:** ISLP cap. 8; Grinsztajn §5 (por qué); McElfresh §1 (cuándo da igual); https://tabarena.ai para el estado actual (no pude leer la tabla viva).

---

## 5. `redes-neuronales`

### Fuentes
*Deep Learning* cap. 6 https://www.deeplearningbook.org/contents/mlp.html [L pasajes, 3/3/2/2]; ISLP §10 [L, 3/2/3/2]; Zhang et al. y Nakkiran (§2). Rumelhart, Hinton, Williams 1986 (retropropagación): **no lo abrí**.

### Mecanismo
Capas que combinan linealmente las entradas y aplican una función no lineal (p. ej. ReLU). La retropropagación es la regla de la cadena para obtener el gradiente (ISLP §10.7.1, «a process known as backpropagation»); el descenso por gradiente es quien actualiza. **Se confunden siempre:** backprop calcula, SGD/Adam actualizan.

Ejemplo concreto: la red de Hitters de ISLP: una capa oculta de 64 ReLU, 1.345 parámetros, lote 32, 1.000 épocas, 10 % dropout, para 176 filas de entrenamiento; no superó al lineal (§4).

### Capacidad no es aprendizaje
*Deep Learning* §6.4.1, sobre el teorema de aproximación universal: «a large MLP will be able to represent this function. We are not guaranteed, however, that the training algorithm will be able to learn that function.» Puede fallar la optimización o sobreajustar; «there is no universally superior machine learning algorithm».

### Cuándo se justifican
- ISLP §10.6: imágenes, voz, traducción, texto; en tablas chicas, preferir lo simple a igual rendimiento. Reconocen que con más ajuste la red quizá igualaría.
- Tabular: ver §4. Argumentos a favor (síntesis): mezclar texto/imagen con tabla, muy muchos datos agrupados (BeyondArena), o integrarse con un sistema diferenciable (Grinsztajn menciona que los árboles no son diferenciables).

### Cómo falla
No converge o diverge (tasa), depende de la inicialización, sobreajusta, necesita escalar variables y ajustar muchos hiperparámetros. Diagnóstico: curvas de pérdida de entrenamiento y validación; probar que puede sobreajustar un lote chico (heurística de practicantes, **sin fuente abierta**).

**Recursos canónicos:** ISLP §10.1, §10.6, §10.7; *Deep Learning* cap. 6 para el detalle.

---

## 6. Explicabilidad (SHAP y sus críticas)

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Lundberg y Lee, NeurIPS 2017 https://arxiv.org/abs/1705.07874 | P | 3/3/2/3 | [M] |
| Lundberg et al., TreeSHAP https://arxiv.org/abs/1802.03888 | P | 3/3/2/3 | [M] |
| Documentación SHAP, causalidad https://shap.readthedocs.io/en/latest/example_notebooks/overviews/Be%20careful%20when%20interpreting%20predictive%20models%20in%20search%20of%20causal%20insights.html | P | 3/2/3/2 | [L] vía WebFetch |
| Kumar et al., ICML 2020 https://arxiv.org/abs/2002.11097 | P | 3/3/2/3 | [M] |
| Slack et al., AIES 2020 https://arxiv.org/abs/1911.02508 | P | 3/2/3/3 | [M]+resultados |
| Huang y Marques-Silva https://arxiv.org/abs/2302.08160 | P | 2/3/2/3 | [M] |
| Chen et al., *True to the Model or True to the Data?* https://arxiv.org/abs/2006.16234 | P (incluye autores de SHAP) | 3/2/2/3 | [M] |
| Rudin https://arxiv.org/abs/1811.10154 | P (posición) | 3/2/2/3 | [L] intro |
| scikit-learn, permutation importance https://scikit-learn.org/stable/modules/permutation_importance.html | P | 3/2/3/1 | [L] pasajes |

### Qué resuelve y mecanismo
Reparte la predicción de un caso entre sus variables usando valores de Shapley (teoría de juegos): contribución promedio de cada variable sobre las combinaciones posibles; sumadas, explican la diferencia contra un valor base. TreeSHAP lo calcula para árboles; el paper muestra que importancias populares de árboles son «inconsistent»: pueden bajar la de una variable cuando su impacto real sube.

Ejemplo (propio): riesgo base 8 %, caso 30 %: atraso previo +15, antigüedad corta +9, ingreso −2.

### Críticas
- **No es causal.** Doc de SHAP **(vía WebFetch)**: «But making correlations transparent does not make them causal!»
- **Problemas conceptuales.** Kumar et al.: «mathematical problems arise when Shapley values are used for feature importance, and that the solutions to mitigate these necessarily induce further complexity, such as the need for causal reasoning»; además, no responden bien a lo que las personas buscan en una explicación.
- **Puede asignar importancia a lo irrelevante.** Huang y Marques-Silva construyen clasificadores donde Shapley «will incorrectly assign more importance to features that are provably irrelevant» (existencia demostrada, no frecuencia).
- **Se puede engañar.** Slack et al.: un clasificador sesgado que detecta las perturbaciones de LIME/SHAP parece neutro; con SHAP el engaño logró 75 %, 80 % y 91 % según el conjunto (LIME 100 %). Es adversarial.
- **¿Fiel al modelo o a los datos?** Las variantes intervencional y observacional dan respuestas distintas con variables correlacionadas; Chen et al. sostienen que la elección «is application dependent», contra quienes dan una por preferible siempre.
- **Mejor no explicar cajas negras.** Rudin: es un mito que haya necesariamente un compromiso entre exactitud e interpretabilidad, sobre todo con datos estructurados y variables con sentido; para decisiones de alto impacto, usar modelos interpretables.

### Importancia por permutación (alternativa)
scikit-learn: variables poco importantes para un mal modelo pueden ser muy importantes para uno bueno; con variables correlacionadas, permutar una deja la información en la otra y ambas parecen menos importantes. Mide «cuánto depende este modelo», no el valor intrínseco.

**Se confunde con:** explicación local vs. importancia global; importancia vs. causa; explicación vs. interpretabilidad; SHAP vs. motivo legal de una decisión (no investigado).

**Uso defendible (síntesis):** depurar (detectar fuga o una variable absurda) y describir el modelo; no para decidir intervenciones ni certificar ausencia de sesgo.

---

## Desvíos respecto del árbol

1. **Explicabilidad no tiene nota.** Propongo una (`explicacion-de-predicciones`), en Medición o Aprendizaje.
2. **Partición temporal/grupo** toca `generalizacion`, `fuga-de-datos` y `variables-correctas-en-el-tiempo`: definirla en `generalizacion`, enlazar desde las otras.
3. **Modelos fundacionales tabulares** son una familia nueva que el alcance no preveía; van en `familias-de-modelos`, enlazando `IA/Modelos/transformer`.
4. **Regularización** no figura: ponerla en `generalizacion`; boosting y shrinkage se explican en `familias-de-modelos`.
5. La división del campo coincide en general (ISLP sigue casi el mismo orden).

## Volátil (para la ficha) — 2026-12-26

Versiones en PyPI (https://pypi.org/pypi/NOMBRE/json), fecha de subida:

| Paquete | Versión | Fecha | Python |
|---|---|---|---|
| scikit-learn | 1.10.0 | 2026-12-09 | ≥3.12 |
| xgboost | 3.5.0 | 2026-12-21 | ≥3.12 |
| lightgbm | 4.7.0 | 2026-07-18 | ≥3.10 |
| catboost | 1.2.10 | 2026-02-18 | no declara |
| shap | 0.54.1 | 2026-10-16 | ≥3.12 |
| tabpfn | 10.5.0 (versión del paquete, distinta de la del modelo) | 2026-12-16 | ≥3.10 |
| tabicl | 2.2.1 | 2026-12-04 | ≥3.10 |
| autogluon.tabular | 1.6.4 | 2026-12-16 | 3.10–3.13 |

Valores por defecto:
- XGBoost: `eta`/`learning_rate` 0.3, `max_depth` 6, `lambda` 1 (https://xgboost.readthedocs.io/en/stable/parameter.html).
- LightGBM: `learning_rate` 0.1, `num_leaves` 31, `num_iterations` 100 (https://lightgbm.readthedocs.io/en/stable/Parameters.html).
- HistGradientBoostingClassifier: `learning_rate` 0.1, `max_iter` 100, `early_stopping='auto'` (se activa según tamaño de muestra) (https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingClassifier.html).

Licencia TabPFN (informe 3.5, §4): código Apache 2.0; pesos bajo TABPFN-3.5 License v1.0, que permite evaluar y hacer benchmarks internos, pero **no uso comercial ni de producción** (incluye insumos a decisiones comerciales internas); producción requiere licencia comercial (https://arxiv.org/abs/2609.17895). Los pesos de otros modelos y versiones pueden diferir.

Estado de benchmarks: cambia cada pocos meses (https://tabarena.ai).

## Huecos

- **ESL** no se pudo bajar (el sitio respondió 404 a los PDF); falta su §7.10.2 («la forma incorrecta de hacer CV»). El ejemplo de scikit-learn lo cubre.
- Kaufman: leí una copia alojada en un curso; la versión ampliada de TKDD 2012 no.
- Kapoor y Narayanan: la versión publicada solo por abstract (PMC bloquea); taxonomía y caso salen del preprint v1.
- TabArena: no leí la tabla viva; no hay replicación independiente de TabPFN-2.5/3.5.
- TabICL, TabM, RealMLP: sin lectura propia.
- Rumelhart 1986 y Friedman 2001 (gradient boosting): no abiertos.
- Sin fuente abierta: árboles no extrapolan; heurísticas de depuración de redes; coste y latencia comparados al servir cada familia.
- Explicabilidad en normas (motivos de rechazo de crédito, AI Act): no investigado.
- Aumento de datos, desbalance y ensambles (stacking): apenas tocados.

## Corrección posterior (2026-12-26)

- **Sección 6, Slack y otros.** El 75 %, 80 % y 91 % no miden el engaño a SHAP: son la fidelidad, cuántas veces el modelo adversario predice igual que el clasificador sesgado original (Communities and Crime, German y COMPAS; con LIME, 100 %). El engaño, con una variable señuelo, sacó a la variable sensible del primer lugar en el 100 % (CC), 84 % (COMPAS) y 85 % (German) de los casos; con dos, 71 % (CC) y 67 % (COMPAS). https://arxiv.org/abs/1911.02508
- **Sección 3, prueba de etiquetas permutadas.** Que dé azar no descarta la fuga: no detecta variables ilegítimas, filas de un mismo cliente o duplicados previos en los dos lados, desorden temporal ni preparación que no usa la etiqueta. Para clientes se compara la partición por fila con la partición por grupo (`pruebas_fuga.py` en `simulaciones.md`).
