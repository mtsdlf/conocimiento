---
resumen: >-
  La bibliografía de machine learning ordenada por lo que se necesita resolver: qué parte leer de cada
  fuente, en qué fijarse y cuánto de ella se leyó para escribir este tema.
estado: vigente
estabilidad: semi
fuentes:
  - "Cada fuente está enlazada en el cuerpo, con lo que se leyó de ella"
  - "Machine-learning/.investigacion/ (tres informes del 2026-12-26)"
aliases: [bibliografía de machine learning, qué leer de machine learning, libros de machine learning, papers de machine learning, machine learning reading list]
creado: 2026-12-26
revisado: 2026-12-27
---

# Fuentes de machine learning

La bibliografía de machine learning ordenada por lo que se necesita resolver: qué parte leer de cada
fuente, en qué fijarse y cuánto de ella se leyó para escribir este tema.

Todo lo de las tablas se puede leer sin pagar, salvo donde se avisa. «Por pasajes» quiere decir que
se buscó y se leyó lo citado con su contexto, y no la fuente entera.

## Si vas a leer una sola cosa por tema

| Para | Qué leer | Por qué esa |
|---|---|---|
| El campo entero | [ISLP](https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html), de James y otros, caps. 2, 5, 6 y 8 | Libro de texto con poca fórmula y ejemplos en Python. Se leyeron las secciones citadas abajo |
| No engañarse | [Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html), de scikit-learn | Corto y ejecutable: la fuga y las transformaciones inconsistentes |
| Armar los datos | [Point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins), de Feast | Una página. Fijarse en el párrafo sobre la fecha de creación |
| Medir | [Van Calster y otros](https://arxiv.org/pdf/2412.10288), guía STRATOS | Separa ordenar, calibrar y servir para decidir. Está escrita para medicina |
| Decidir | [Elkan (2001)](https://cseweb.ucsd.edu/~elkan/rescale.pdf), sección 1 | Seis páginas; el umbral sale de los costos |
| Operar | [The ML Test Score](https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf), de Breck y otros | Una lista de 28 pruebas que se usa como control |
| Dudar | [Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml), de Zinkevich, reglas 1 a 4 | Cuándo no usarlo y cuándo sí. Es la experiencia de Google |

La elección es de esta base.

## Cómo pesar una fuente de este campo

| Tipo | Sirve para | Peso y cuidado |
|---|---|---|
| Libro de texto | Definiciones y mecanismo | Alto; envejece en qué método gana |
| Documentación de una biblioteca | Qué hace esa pieza y sus trampas | Alto para esa pieza; no compara |
| Paper que compara modelos | Saber qué ganó en esos datos | Medio: mirar quién firma, cómo se partió y cuánto se ajustó cada uno |
| Paper con experiencia de una empresa | Qué se rompe al operar | Alto para ese caso. Varios son de Google |
| Preprint | Lo más nuevo | Bajo hasta que lo revisen; se avisa en cada fila |
| Blog o documentación de un proveedor | Entender una técnica que ofrece | Bajo para decidir si hace falta |

Los pesos son de esta base. Los dos bancos de prueba para tablas más citados, TabArena y
BeyondArena, tienen autores de la empresa que vende uno de los modelos medidos.

## Para entender cómo aprende un modelo

| Fuente | Qué parte y en qué fijarse | Leído |
|---|---|---|
| [ISLP](https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html) | 2.2 (sesgo y varianza), 5.1 (validación cruzada), 6.2 (regularización), 8.2 (árboles) y 10.6 a 10.8 (redes) | Esas secciones |
| [*Deep Learning*](https://www.deeplearningbook.org/), de Goodfellow, Bengio y Courville | Cap. 5 para generalizar, 6 para redes y 8 para optimizar | Por pasajes |
| [Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html), de scikit-learn | Los dibujos de cada forma de partir: buscar la que imita tu uso | Por pasajes |
| [Cawley y Talbot (2010)](https://jmlr.org/papers/volume11/cawley10a/cawley10a.pdf) | Por qué elegir el mejor también sobreajusta | Abstract y parte de las conclusiones |
| [Kapoor y Narayanan (2022)](https://arxiv.org/abs/2207.07048) | 2.4, los ocho tipos de fuga, como lista de control | La taxonomía y el caso, en el preprint; de la [versión publicada](https://doi.org/10.1016/j.patter.2023.100804), el abstract |
| [Kaufman y otros (2011)](https://www.cs.umb.edu/~ding/history/470_670_fall_2011/papers/cs670_Tran_PreferredPaper_LeakingInDataMining.pdf) | Sección 3: separar lo que se aprende de lo que se predice. Es una copia alojada por un curso | Secciones 1 a 3, en parte |
| [Belkin y otros (2019)](https://arxiv.org/abs/1812.11118) y [Curth y otros (2023)](https://arxiv.org/abs/2310.18988) | Juntos: el doble descenso y su relectura | Introducción y conclusión; abstract |

## Para elegir con qué modelo empezar

| Fuente | Qué parte y en qué fijarse | Leído |
|---|---|---|
| [Hand (2006)](https://arxiv.org/pdf/math/0606441) | El argumento de que el laboratorio exagera las diferencias | Abstract, partes de la sección 2 y conclusión |
| [Christodoulou y otros (2019)](https://pubmed.ncbi.nlm.nih.gov/30763612/) | La diferencia entre comparaciones con alto y bajo riesgo de sesgo | Abstract |
| [Grinsztajn y otros (2022)](https://arxiv.org/abs/2207.08815) | Sección 5: por qué a las redes les cuestan las tablas | Introducción y hallazgos |
| [McElfresh y otros (2023)](https://arxiv.org/abs/2305.02997) | Introducción: cuándo da igual | Introducción |
| [TabReD (2024)](https://arxiv.org/abs/2406.19380) y [BeyondArena (2026)](https://arxiv.org/abs/2606.30410) | Qué cambia al partir por tiempo o por grupo. Autores de Yandex y de Prior Labs | Abstract y conclusiones; introducción y sección 2 |
| [M5, resultados](https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf) | Cuánto ganaron los mejores y cuántos no le ganaron a lo simple | Partes |

## Para armar variables sin traer el futuro

| Fuente | Qué parte y en qué fijarse | Leído |
|---|---|---|
| [Preprocessing data](https://scikit-learn.org/stable/modules/preprocessing.html), de scikit-learn | Valores desconocidos y codificación por la etiqueta | Esas secciones |
| [Imputation](https://scikit-learn.org/stable/modules/impute.html), de scikit-learn | Por qué marcar los faltantes | Por pasajes |
| [Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml), reglas 29 a 37 | Registrar lo servido y ubicar dónde aparece una caída | Las reglas citadas |
| [Polyzotis y otros (2019)](https://proceedings.mlsys.org/paper_files/paper/2019/file/928f1160e52192e3e0017fb63ab65391-Paper.pdf) | Las clases de desvío y por qué una prueba estadística avisa de más | Esas secciones |
| [Feature Engineering and Selection](https://feat.engineering/), de Kuhn y Johnson | El libro sobre el tema, con ejemplos en R | Solo el prefacio |
| [You still don't need a feature store](https://xebia.com/blog/you-still-don-t-need-a-feature-store/), de una consultora | La posición en contra | La introducción |

## Para medir y decidir

| Fuente | Qué parte y en qué fijarse | Leído |
|---|---|---|
| [Metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html), de scikit-learn | La definición exacta de cada métrica y sus casos raros | Las secciones citadas |
| [McDermott y otros (2024)](https://arxiv.org/pdf/2401.06091) | Sección 4: qué curva según el uso | Introducción, secciones 4 y 5, parte de la 3 |
| [FPP3, sección 5.8](https://otexts.com/fpp3/accuracy.html), de Hyndman y Athanasopoulos | MAE contra RMSE, y los errores escalados | La sección |
| [Bouthillier y otros (2021)](https://arxiv.org/pdf/2103.03098) | Cuánto ruido hay en una comparación de una sola corrida | Muestreo de la prueba, resultados y recomendaciones |
| [Niculescu-Mizil y Caruana (2005)](https://www.cs.cornell.edu/~alexn/papers/calibration.icml05.crc.rev3.pdf) | Los diagramas de fiabilidad y cuántos datos pide cada método | Abstract, métodos y tamaño de muestra |
| [van den Goorbergh y otros (2022)](https://arxiv.org/pdf/2202.09101) | Qué hace rebalancear; solo regresión logística | Abstract e introducción |
| [Chouldechova (2017)](https://arxiv.org/pdf/1703.00056) | Sección 2: la igualdad que explica COMPAS | Abstract, introducción y sección 2 |
| [ProPublica, análisis de COMPAS (2016)](https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm) | Cómo se arma una medición por grupo | Resumen y cifras |

## Para explicar una predicción

| Fuente | Qué parte y en qué fijarse | Leído |
|---|---|---|
| [Be careful when interpreting predictive models](https://shap.readthedocs.io/en/latest/example_notebooks/overviews/Be%20careful%20when%20interpreting%20predictive%20models%20in%20search%20of%20causal%20insights.html), documentación de SHAP | Un caso completo de confundir explicación con causa | Por pasajes |
| [Rudin (2018)](https://arxiv.org/abs/1811.10154) | El argumento contra explicar cajas negras | Introducción |
| [Kumar y otros (2020)](https://arxiv.org/abs/2002.11097) y [Slack y otros (2020)](https://arxiv.org/abs/1911.02508) | Los límites de SHAP y cómo se lo engaña | Abstract; abstract y resultados |

## Para operar un modelo

| Fuente | Qué parte y en qué fijarse | Leído |
|---|---|---|
| [Hidden Technical Debt (2015)](https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf), de Sculley y otros | Dependencias de datos y bucles. El 5 % de código es una observación, no una medición | Entero |
| [Operationalizing ML (2022)](https://arxiv.org/pdf/2209.09125), de Shankar y otros | Qué hacen de verdad los equipos. Preprint de entrevistas | 4.4, 4.5 y parte de 5.1 |
| [Model persistence](https://scikit-learn.org/stable/model_persistence.html), de scikit-learn | La tabla de formatos y qué riesgo tiene cada uno | Entera |
| [Static vs. dynamic inference](https://developers.google.com/machine-learning/crash-course/production-ml-systems/static-vs-dynamic-inference), de Google | Por lote o en línea, en una pantalla | Entera |
| [Chapelle (2014)](https://wnzhang.net/share/rtb-papers/delayed-feedback.pdf) | Sección 2: cuánto tarda una etiqueta. Copia alojada por un tercero | La sección |
| [Vela y otros (2022)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9270447/) | Las formas en que un modelo envejece; de ahí sale el 91 % | Pasajes largos |
| [Lazer y otros (2014)](https://gking.harvard.edu/files/gking/files/0314policyforumff.pdf) | El caso Google Flu Trends | En parte |
| [Wong y otros (2021)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8218233/) | Un modelo comprado, medido en otra población | Resumen y resultados |

## Para practicar

- **[Ruta de machine learning](ruta-de-machine-learning.md).** Los ejercicios de esta base, con datos generados.
- **[Ejemplo de variables temporales](https://scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html) de scikit-learn.** Compara varias formas de representar la hora sobre un caso de demanda. Se consultó en parte.

## Lo que se buscó y no se pudo leer

- ***The Elements of Statistical Learning*.** El sitio respondió que los archivos no estaban. Interesaba su sección 7.10.2, sobre la forma equivocada de hacer validación cruzada.
- **Los originales de la retropropagación y del *boosting* por gradiente.** Rumelhart y otros (1986) y Friedman (2001) no se abrieron.
- **El relato de Uber sobre Michelangelo**, un antecedente de los almacenes de variables. La página no respondió.
- **La revisión de casos de despliegue de Paleyes y otros**, <https://arxiv.org/pdf/2011.09926>. Se bajó y no se leyó.
- **Los originales de las cifras de fracaso.** Cuáles faltan está en [fundamentos](fundamentos-de-machine-learning.md).

> [!NOTE]
> Sin fuente todavía: una definición formal de la deriva en un libro abierto; una réplica
> independiente de los modelos fundacionales para tablas; una comparación revisada entre reentrenar
> por calendario y por disparador, y un estudio sobre si conviene un almacén de variables.
