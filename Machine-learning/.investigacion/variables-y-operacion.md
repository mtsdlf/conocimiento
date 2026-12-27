# Informe: Variables, Operación de modelos y ficha de herramientas

Fecha de consulta: 2026-12-26. Todo lo que va entre «» está **copiado literal** de la página o PDF (solo se unieron
palabras cortadas por guion). Lo demás es paráfrasis. «(cálculo propio)» marca lo que no sale de una fuente.

Marcas: **[L]** texto completo o la sección citada entera; **[M]** abstract, metadatos o pasajes sueltos;
**[S]** resumen secundario. Puntaje: autoridad / profundidad / ejemplos / unicidad (1 a 3).

## 0. Fuentes transversales (sirven a varios componentes)

| Id | Fuente | Tipo | Marca | Puntaje |
|---|---|---|---|---|
| SC | Sculley et al., *Hidden Technical Debt in ML Systems*, NeurIPS 2015: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf | primaria, experiencia de Google | [L] | 3/2/2/3 |
| BR | Breck et al., *The ML Test Score*, IEEE Big Data 2017: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf | primaria, experiencia de Google | [L] §II–VII | 3/3/2/3 |
| RU | Zinkevich, *Rules of ML*: https://developers.google.com/machine-learning/guides/rules-of-ml | practicante reconocido (proveedor) | [L] reglas citadas | 3/2/3/3 |
| PO | Polyzotis et al., *Data Validation for ML*, MLSys 2019: https://proceedings.mlsys.org/paper_files/paper/2019/file/928f1160e52192e3e0017fb63ab65391-Paper.pdf | primaria | [L] sesgo y distancias | 3/3/3/3 |
| SH | Shankar et al., *Operationalizing ML: An Interview Study*, 2022: https://arxiv.org/pdf/2209.09125 | primaria (entrevistas, preprint) | [L] §4.4–4.5 y 5.1 en parte | 2/3/3/3 |

Marco para la entrada de la vertical (SC): «it is common to incur massive ongoing maintenance costs in real-world ML
systems». Principio CACE: «Changing Anything Changes Everything»: ninguna entrada es independiente, así que quitar,
agregar o cambiar una variable mueve el uso de las demás. Proporción citada a menudo: «a mature system might end up
being (at most) 5% machine learning code and (at least) 95% glue code». Es una observación, no una medición: decirlo.

BR da 28 pruebas en cuatro grupos de siete (datos, desarrollo del modelo, infraestructura, monitoreo). Puntaje: medio
punto por prueba manual documentada, uno por automatizada; el total es «the minimum of the scores aggregated for each
of the 4 sections». Sirve como lista de control de toda la vertical. Lo encontrado en 36 equipos: un equipo tenía «a
thousand-line code file, completely untested, that created their input features»; la prueba de integración de punta
a punta tenía mucha menor adopción. No encontré evidencia independiente de que subir el puntaje reduzca incidentes (hueco).

## 1. construccion-de-variables

| Fuente | Tipo | Marca | Puntaje |
|---|---|---|---|
| scikit-learn, Preprocessing (Target Encoder, categorías raras): https://scikit-learn.org/stable/modules/preprocessing.html | doc oficial | [L] secciones | 3/2/3/2 |
| scikit-learn, Imputation: https://scikit-learn.org/stable/modules/impute.html | doc oficial | [L] pasajes | 3/2/3/2 |
| scikit-learn, Cyclical feature engineering: https://scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html | doc oficial, ejemplo | [M] | 3/2/3/2 |
| scikit-learn, Common pitfalls: https://scikit-learn.org/stable/common_pitfalls.html | doc oficial | [L] §12.1–12.3 | 3/2/3/2 |
| Kuhn y Johnson, *Feature Engineering and Selection*: https://feat.engineering/ | libro abierto | [M] solo prefacio | 3/3/3/2 |

**Qué es.** Kuhn y Johnson: «Adjusting and reworking the predictors to enable models to better uncover
predictor-response relationships has been termed feature engineering». Problema que resuelve: los datos relevantes
existen pero representados de una forma que el modelo no aprovecha (transformación, interacción, razón, otra
representación). Y la contracara: «we often do not know the best re-representation», y probar muchas «can lead to
overfitting».

**Mecanismo y ejemplos.**
- *Categorías*: una columna por valor (one-hot). Hay que decidir qué pasa con un valor nunca visto:
  `handle_unknown` (`ignore`, `infrequent_if_exist`, o error). `min_frequency` agrupa las raras.
- *Alta cardinalidad*: *target encoding*, reemplazar la categoría por el promedio de la etiqueta en esa categoría,
  encogido hacia el promedio global: S_i = λ_i·(n_iY/n_i) + (1−λ_i)·(n_Y/n), con λ_i = n_i/(m+n_i). Trampa central:
  «fit(X, y).transform(X) does not equal fit_transform(X, y)»; `fit_transform` usa *cross fitting* «to prevent target
  information from leaking into the train-time representation». Las categorías no vistas reciben la media global, y
  los faltantes cuentan como una categoría más. (Enlazar con fuga-de-datos.)
- *Faltantes*: la doc recomienda marcar el faltante con un indicador: «adding a missingness indicator […] tends to
  help prediction, even when values are missing completely at random». `add_indicator` está en `False` por defecto.
  Algunos modelos de árboles aceptan faltantes sin imputar (HistGradientBoosting reserva un bin).
- *Fechas*: día de semana, mes, hora; son cíclicas (el 23 h está al lado de las 0 h). El ejemplo oficial compara
  ordinal, one-hot, seno/coseno y splines periódicos (`SplineTransformer(extrapolation="periodic")`).
- *Historia*: agregados por ventana («compras en los últimos 30 días»). Cada agregado necesita decir *respecto de qué
  instante* (ver §2).
- *Transformaciones aprendidas* (medias, escalas, vocabularios) son parte del modelo: «If these data transforms are
  used when training a model, they also must be used on subsequent datasets». Ejemplo oficial: entrenar escalando y
  no escalar la prueba da MSE 62.80 contra 0.90. La salida recomendada es un `Pipeline` (un solo objeto que se ajusta,
  se guarda y se sirve).

**Qué se gana y se paga.** SC, dependencias de datos: cuestan más que las de código porque no hay compilador que las
liste. Entradas inestables («even “improvements” to input signals may have arbitrary detrimental effects»): copia
versionada de la señal. Entradas de poco aporte (heredadas, en paquete, correlacionadas, ε): detectarlas con
evaluaciones *leave-one-feature-out*. BR Data 2 y 3 piden lo mismo. RU #22: limpiar variables que no se usan; #11:
cada columna con dueño y descripción.

**Cómo falla y se diagnostica.** BR Data 7: «Bugs in features may be almost impossible to detect once they have
entered the data generation process, especially if they are represented in both training and test data» → pruebas
unitarias del código de variables. BR Data 1: esquema con expectativas. RU #10: cobertura que cae de 90 % a 60 %.

**Cómo se decide.** RU #17: empezar por variables observadas y reportadas antes que aprendidas; #7: convertir las
heurísticas existentes en variables. SC: «Research solutions that provide a tiny accuracy benefit at the cost of
massive increases in system complexity are rarely wise practice».

**Con qué se confunde.** Con limpieza o ETL (acá la salida es la entrada del modelo y debe poder recalcularse al
servir) y con selección de variables.

**Recurso canónico:** scikit-learn, «Common pitfalls» + «Preprocessing» (fijarse en `Pipeline`, desconocidos y cross
fitting); para profundidad, feat.engineering (no leí los capítulos; usa R).

## 2. variables-correctas-en-el-tiempo

| Fuente | Tipo | Marca | Puntaje |
|---|---|---|---|
| Feast, Point-in-time joins: https://docs.feast.dev/getting-started/concepts/point-in-time-joins | doc oficial | [L] | 3/2/3/2 |
| Feast, Overview: https://docs.feast.dev/getting-started/concepts/overview | doc oficial | [L] | 3/1/1/1 |
| PO, RU, BR (§0) | — | [L] | — |
| Xebia, *You still don't need a feature store*: https://xebia.com/blog/you-still-don-t-need-a-feature-store/ | consultora, practicante | [M] introducción | 1/2/2/2 |

**Qué es y qué problema resuelve.** Dos problemas distintos que conviene separar: (a) al entrenar, cada ejemplo ve
solo lo que se sabía en el instante de la predicción; (b) al servir, la variable se calcula igual que al entrenar.

**Viaje en el tiempo (PO).** «time travel»: la variable se consulta a una fuente que cambia; si el conteo de clics se
consulta al armar el entrenamiento, «it includes all the clicks that happened between when the data was served and
when the training data was generated». RU #31: «if you join data from a table at training and serving time, the data
in the table may change».

**Unión por instante (mecanismo).** Para cada fila (entidad, instante), tomar el último valor de la variable con
marca ≤ instante, sin mirar más atrás que un plazo (TTL). Feast: «Feast will scan backward in time from the entity
dataframe timestamp up to a maximum of the TTL time specified», y «TTL is not relative to the current point in time».
Si no hay valor dentro del TTL, la fila queda sin dato.

**La sutileza que más se omite: dos relojes.** Feast, literal: «By default, point-in-time joins only constrain the
feature's event timestamp. […] This means a value that was backfilled or corrected *after* an entity dataframe
timestamp can still be returned for it.» Para evitarlo, `filter_by_created_timestamp=True` agrega
`created_timestamp <= entity_timestamp`; no todos los almacenes lo soportan. O sea: «unión por instante» por hora del
hecho **no** garantiza que el dato estuviera disponible. Enlazar con
`Ingenieria-de-datos/Eventos/tiempo-de-evento.md` y `Pipelines/reproceso-de-datos.md`.

**Ejemplo verificado (cálculo propio, corrido en SQLite).** Predicción para `ana` el 2026-03-10. Tabla de atrasos:

| hecho | disponible | atrasos |
|---|---|---|
| 02-28 | 03-01 | 0 |
| 03-09 | 03-12 | 2 |
| 03-20 | 03-21 | 3 |

Tomar el último valor → **3** (futuro). Filtrar `t_hecho <= t_pred` → **2** (todavía no había llegado). Filtrar
`t_disponible <= t_pred` → **0** (lo que el sistema sabía). Consulta del caso correcto:

```sql
select p.cliente,
  (select s.atrasos from saldo s
    where s.cliente = p.cliente and s.t_disponible <= p.t_pred
    order by s.t_hecho desc limit 1)
from pred p
```

**Desvío entre entrenar y servir.** RU: «Training-serving skew is a difference between performance during training
and performance during serving», por tres causas: distinto manejo en las dos rutas, cambio de los datos entre ambos
momentos y bucle de realimentación. PO lo parte en: *de variable* (mismo ejemplo, distinto valor), *de distribución*
(por ejemplo, muestreo mal hecho) y *de puntuación/servido* (solo lo mostrado recibe etiqueta). Las definiciones no
coinciden: RU habla de diferencia de **rendimiento**, PO y BR de diferencia de **datos**. Dar ambas.

**Caso público.** PO: Google Play «discovered a few features that were always missing from the logs, but always present
in training»; quitar el desvío «improved the app install rate on the main landing page of the app store by 2%».
RU #10: una tabla desactualizada 6 meses; refrescarla dio 2 % en instalaciones (mismo equipo; no contarlo como dos
casos independientes sin aclararlo).

**Cómo se evita.** RU #29: «save the set of features used at serving time, and then pipe those features to a log to
use them at training time», aunque sea para una fracción. RU #32: reutilizar el código; «try not to use two different
programming languages between training and serving». RU #5: el mismo ejemplo debe dar exactamente el mismo resultado
en ambos lados.

**Cómo se diagnostica.** BR Monitor 3: registrar una muestra del tráfico real con identificadores y comparar valor
por valor; contar variables con desvío y ejemplos afectados; o comparar mínimo, máximo, media y fracción de faltantes.
RU #37 separa tres brechas: entrenamiento↔reserva (normal), reserva↔«día siguiente» (variables sensibles al tiempo),
día siguiente↔en vivo (error de ingeniería). RU #33: entrenar hasta el 5 de enero y probar del 6 en adelante.

**Almacén de variables (feature store).** Qué es (Feast): definiciones como código en un repositorio, un registro,
recuperación histórica para entrenar (`get_historical_features`) y en línea para servir (`get_online_features`), con
materialización de lote a almacén en línea. **Se gana:** una sola definición, unión por instante hecha, reutilización.
**Se paga:** otro sistema con dos almacenes que mantener. **Contraria:** Xebia sostiene que sus problemas (recálculo,
reutilización, variables que el consumidor no envía, desvío) admiten soluciones sin almacén, según cómo se sirva; el
autor cuenta 6 meses rehaciendo una implementación sobredimensionada. No apareció estudio comparativo (hueco).
**Regla razonable (juicio propio):** con predicción por lote, una tabla con historia y dos marcas de tiempo más el
registro de lo servido alcanzan; el almacén se justifica con predicción en línea, variables con historia y varios
modelos que las comparten.

**Con qué se confunde.** Unión por instante vs. viaje en el tiempo de la tabla (snapshot): el snapshot reproduce la
tabla a una fecha; la unión toma, para *cada fila*, un instante distinto.

**Recurso canónico:** página de Feast (fijarse en el TTL y en el párrafo del created timestamp) + RU #29–#37.

## 3. reproducibilidad-de-modelos

| Fuente | Tipo | Marca | Puntaje |
|---|---|---|---|
| PyTorch, Reproducibility (2.16): https://docs.pytorch.org/docs/2.16/notes/randomness.html | doc oficial | [L] inicio | 3/2/2/2 |
| scikit-learn, Controlling randomness: https://scikit-learn.org/stable/common_pitfalls.html#randomness | doc oficial | [L] resumen | 3/3/3/2 |
| scikit-learn, Model persistence: https://scikit-learn.org/stable/model_persistence.html | doc oficial | [L] | 3/2/2/2 |
| Iceberg, Maintenance: https://iceberg.apache.org/docs/latest/maintenance/ | doc oficial | [L] expiración | 3/1/2/2 |
| SC, BR | — | [L] | — |

**Qué es.** Poder volver a obtener el modelo (o explicar por qué no sale igual) a partir de código, datos,
parámetros, semillas y entorno. Sirve para depurar un incidente, auditar y probar refactors.

**Niveles (distinguirlos es útil; la clasificación es propia):** idéntico bit a bit; métricas equivalentes;
trazabilidad (saber con qué se hizo aunque no se pueda repetir).

**Por qué no sale igual.** SC: «randomized algorithms, non-determinism inherent in parallel learning, reliance on
initial conditions, and interactions with the external world». BR Infra 1: la meta es que dos entrenamientos den
modelos idénticos, pero «model training is often not reproducible in practice, especially when working with
non-convex methods such as deep learning or even random forests»; aun con semillas quedan el orden de inicialización
y los hilos. PyTorch: «Completely reproducible results are not guaranteed across PyTorch releases, individual commits,
or different platforms», ni entre CPU y GPU con la misma semilla; el modo determinista suele ser más lento.
scikit-learn: `random_state` es `None` por defecto; «For reproducible results across executions, remove any use of
random_state=None». Matiz contrario de la misma página: para validación cruzada robusta recomienda pasar instancias
o `None` a los estimadores y enteros a los particionadores: fijar todas las semillas puede ocultar la variabilidad.

**Datos.** Guardar la consulta no alcanza si la tabla cambia. Un formato de tabla permite volver a una versión, pero
las versiones se vencen: Iceberg: «Regularly expiring snapshots is recommended». Para reproducir hay que materializar
el conjunto de entrenamiento o proteger esa versión (enlazar `Tablas-abiertas/mantenimiento-de-tablas.md`).

**Entorno.** Cargar un modelo con otra versión de scikit-learn es «entirely unsupported and inadvisable» (puede
cargar y dar resultados distintos o romper); emite `InconsistentVersionWarning`. Guardar lock de dependencias o imagen.

**Lista mínima (juicio propio):** commit, identificador de los datos y corte temporal, partición, hiperparámetros,
semillas, imagen/lock, métricas, y el umbral. SC (deuda de configuración): la configuración debe revisarse y vivir en
repositorio, y debe ser fácil ver la diferencia entre dos modelos.

**Recurso canónico:** BR Infra 1 + la página de PyTorch (la lista de lo que no se garantiza).

## 4. registro-y-promocion

| Fuente | Tipo | Marca | Puntaje |
|---|---|---|---|
| MLflow Model Registry (fuente de la doc): https://raw.githubusercontent.com/mlflow/mlflow/master/docs/docs/classic-ml/model-registry/index.mdx y …/workflow.mdx | doc oficial | [L] pasajes | 3/2/3/2 |
| Sato, Wider, Windheuser, CD4ML: https://martinfowler.com/articles/cd4ml.html | practicantes (consultora) | [M] | 2/2/2/2 |
| BR, RU, SH | — | [L] | — |
| Python `pickle`: https://docs.python.org/3/library/pickle.html | doc oficial | [L] aviso | 3/2/2/2 |
| scikit-learn persistence (arriba) | doc oficial | [L] | 3/2/3/2 |
| skops: https://skops.readthedocs.io/en/stable/persistence.html | doc oficial | [L] | 3/2/2/2 |
| torch.load: https://docs.pytorch.org/docs/2.16/generated/torch.load.html | doc oficial | [L] aviso | 3/2/1/1 |
| CVE-2025-32434: https://github.com/advisories/GHSA-53q9-r3pm-6pq6 | aviso de seguridad | [L] | 3/2/2/3 |
| ReversingLabs, nullifAI: https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face | proveedor de seguridad (parte interesada) | [L] | 2/2/3/3 |
| Hugging Face, Pickle scanning: https://huggingface.co/docs/hub/security-pickle ; safetensors: https://huggingface.co/docs/safetensors/index | proveedor | [L] | 2/2/2/2 |

**Registro.** MLflow: «a centralized model store, set of APIs and a UI», con linaje (qué corrida produjo cada
versión), versiones, alias y etiquetas. Un alias es «a mutable, named reference to a particular version»: se apunta
producción a `champion` y promover o volver atrás es reasignarlo:
`client.set_registered_model_alias("example-model", "champion", 2)`. Las etapas quedaron obsoletas: «As of MLflow
2.9.0, Model Stages have been deprecated and will be removed in a future major release» (la página de resumen todavía
menciona «stages such as Staging and Production»: discrepancia dentro de la misma doc).

**Compuertas.** BR Infra 4: un proceso automático debe aprobar o vetar antes del tráfico; umbrales flojos contra un
conjunto fijo (degradación lenta) y estrictos contra la versión anterior (caída brusca). BR Model 6: por segmentos,
absolutos e incrementales (ej. del paper: cambio de error en el segmento < 1 % contra la versión publicada). RU #9:
«Do sanity checks right before you export the model». RU #24: medir la diferencia entre modelos. SC: los umbrales
de decisión fijos a mano pueden quedar inválidos al reentrenar → el umbral viaja versionado con el modelo.

**Sombra y canario.** Sombra: la versión nueva predice con tráfico real sin que su salida se use; CD4ML: «deploy the
new model side-by-side with the current one, as a shadow model, and send the same production traffic to gather data».
Canario: fracción creciente de tráfico real (BR Infra 6); atrapa además incompatibilidad artefacto↔servidor (el
servidor viejo no puede cargar un modelo hecho con código nuevo).
- Límite de la sombra (SH): «in products that have a feedback loop (e.g., recommender systems), it is impossible to
  evaluate the model in shadow mode because users do not interact with shadow predictions»; y sola no reemplaza a las
  demás etapas.
- Límite del canario (BR): los equipos que lo usan detectan tarde lo que una prueba unitaria o de integración habría
  visto antes. SH además reporta que el despliegue por etapas «seemingly takes forever» (título de §5.1.4).
- El mecanismo de canario ya está en `DevOps/Despliegue/estrategias-de-despliegue.md` (no explica sombra, según
  búsqueda por palabra); enlazar y contar solo lo propio de modelos: la etiqueta tarda, así que el canario de un
  modelo valida primero operación y distribución de predicciones, no calidad.

**Vuelta atrás.** BR Infra 7: es un procedimiento de emergencia y hay que practicarlo sin emergencia. SH: modelo
viejo o simple como respaldo. (Juicio propio: volver el modelo no alcanza si cambió el esquema de variables; versionar
juntos modelo, transformaciones y umbral.)

**Deserializar un modelo ajeno es ejecutar código ajeno.**
- Python: «The pickle module is not secure. Only unpickle data you trust.» scikit-learn: pickle, joblib y cloudpickle
  «Loading can execute arbitrary code».
- `torch.load`: «uses an unpickler under the hood. Never load data from an untrusted source»; hoy `weights_only=True`
  es el valor por defecto. Y aun eso falló: CVE-2025-32434, ejecución remota con `weights_only=True` en versiones
  `< 2.6.0`.
- Caso: nullifAI, dos modelos en Hugging Face con *reverse shell* no marcados como inseguros; el escáner Picklescan
  usa lista negra y falla con archivos pickle rotos, pero la carga ejecuta las instrucciones a medida que las lee.
- Alternativas: **safetensors** (solo tensores), **ONNX** (grafo sin objetos Python; scikit-learn lo lista como
  opción más segura; no todos los modelos se convierten), **skops** (solo construye tipos confiables;
  `get_untrusted_types` antes de cargar). Pero skops: «you should only load skops files from sources you trust».
  Hugging Face sobre sus listas: «this is not 100% foolproof»; la firma del commit garantiza origen, no seguridad.
- El registro propio es parte del perímetro: quien pueda escribir un artefacto ejecuta código en el servidor de
  inferencia (consecuencia, juicio propio).

**Recurso canónico:** BR Infra 4–7; para seguridad, la tabla de persistencia de scikit-learn.

## 5. modos-de-prediccion

| Fuente | Tipo | Marca | Puntaje |
|---|---|---|---|
| Google, ML Crash Course, Static vs dynamic inference: https://developers.google.com/machine-learning/crash-course/production-ml-systems/static-vs-dynamic-inference | doc de proveedor | [L] | 2/1/2/1 |
| SH, SC, RU | — | [L] | — |

**Tres modos.** *Por lote* (static/offline): «the model makes predictions on a bunch of common unlabeled examples and
then caches those predictions somewhere». *En línea*: «only makes predictions on demand». *Sobre eventos*: consumir
de un log y escribir el puntaje (no encontré fuente con peso que lo trate como tercer modo; enlazar
`Ingenieria-de-datos/Eventos/`; hueco).

**Se gana y se paga.** Lote: sin presión de costo ni latencia y «Can do post-verification of predictions before
pushing», pero «Update latency is likely measured in hours or days» y no cubre casos no precalculados. En línea: cubre
la cola larga, con cómputo sensible a la latencia, modelo quizás más simple y «Monitoring needs are more intensive».

**Ejemplo (propio):** abandono mensual → tabla nocturna de puntajes; fraude en la autorización de un pago → en línea
con plazo; alerta sobre un flujo de sensores → consumidor de eventos.

**Cómo se decide (juicio propio):** ¿cuándo se conoce la entrada?, ¿cuánto puede envejecer la respuesta?, ¿el
conjunto de casos es enumerable? Empezar por lote si alcanza.

**Si falla.** Definir la respuesta por defecto antes de desplegar: puntaje precalculado, versión anterior, regla
simple o no actuar. SH: modelos de respaldo, «switched to a less economic model», capas de reglas sobre el modelo;
un ejemplo es no mostrar sugerencia cuando la confianza es baja. SC: poner límites de acción y alertar al tocarlos.
La falla típica no es que caiga el servidor sino que responde mal en silencio (variable faltante imputada): contar
predicciones hechas con valores por defecto.

**Recurso canónico:** la página de Google (corta); RU #1 y #4 para «empezar simple».

## 6. deriva-y-reentrenamiento

| Fuente | Tipo | Marca | Puntaje |
|---|---|---|---|
| Rabanser, Günnemann, Lipton, *Failing Loudly*, NeurIPS 2019: https://arxiv.org/pdf/1810.11953 | primaria (imágenes, no tabular) | [M] intro y pasajes de resultados | 3/3/2/2 |
| PO (§0) | primaria | [L] | — |
| Singh, *When Drift Detectors Cry Wolf*, 2026: https://arxiv.org/pdf/2607.17336 | preprint/workshop, un solo dataset | [M] | 1/1/2/2 |
| Kabakci-Zorlu et al. (IBM), 2022: https://arxiv.org/pdf/2211.06239 | preprint | [M] | 2/1/2/2 |
| Viquez, 580 experimentos: https://huggingface.co/blog/santiviquez/data-drift-estimate-model-performance | proveedor (NannyML), blog | [L] | 1/2/2/2 |
| NannyML, estimación de rendimiento: https://nannyml.readthedocs.io/en/stable/how_it_works/performance_estimation.html | doc de proveedor | [M] | 2/2/2/3 |
| Evidently, Data drift: https://docs.evidentlyai.com/metrics/explainer_drift | doc de proveedor | [L] | 2/1/2/1 |
| Yurdakul y Naranjo, *Statistical properties of the PSI*: https://www.risk.net/journal-of-risk-model-validation/7725371/statistical-properties-of-the-population-stability-index | revista, abstract | [M] | 2/2/1/3 |
| Du Pisanie et al. (PSI y alternativa): https://arxiv.org/pdf/2307.11878 | preprint | [M] | 2/2/1/2 |
| Chapelle, *Modeling Delayed Feedback in Display Advertising*, KDD 2014: https://wnzhang.net/share/rtb-papers/delayed-feedback.pdf | primaria (copia en sitio de un tercero) | [L] §2 | 3/3/3/3 |
| Lakkaraju et al., *Selective Labels Problem*, KDD 2017: https://www.cs.cornell.edu/home/kleinber/kdd17-selective.pdf | primaria | [M] abstract | 3/3/2/3 |
| He et al. (Facebook), ADKDD 2014: https://research.facebook.com/file/273183074306353/practical-lessons-from-predicting-clicks-on-ads-at-facebook.pdf | primaria | [L] §3.2 | 3/2/3/3 |
| Vela et al., *Temporal quality degradation in AI models*, Sci. Reports 2022: https://pmc.ncbi.nlm.nih.gov/articles/PMC9270447/ | primaria | [M] pasajes largos | 3/3/3/3 |
| Dasari, *When to Retrain*, 2026: https://arxiv.org/pdf/2608.19488 | preprint de autor individual | [M] | 1/2/2/2 |
| Perdomo et al., *Performative Prediction*, ICML 2020: https://arxiv.org/pdf/2002.06673 | primaria (teoría) | [M] abstract e intro | 3/3/2/3 |
| Ensign et al., *Runaway Feedback Loops in Predictive Policing*, FAT* 2018: https://arxiv.org/pdf/1706.09847 | primaria | [M] abstract e intro | 3/2/2/3 |

### 6.1 Qué cambió y si importa
Distinguir (vocabulario estándar; la tabla es redacción propia): cambia la distribución de las entradas; cambia la
proporción de etiquetas; cambia la relación entrada→etiqueta (deriva de concepto). Y la que no es deriva: se rompió
el pipeline. SH separa deriva «natural» de «unnatural» (faltantes, datos corruptos); los entrevistados temían más la
segunda, porque la lenta la cubrían reentrenando seguido. No leí una fuente de libro abierto para las definiciones
formales (hueco; candidato: Murphy, *Probabilistic ML*, capítulo de distribution shift, no abierto).

### 6.2 Pruebas de deriva y sus falsas alarmas
Mecanismo: comparar una ventana de referencia contra la actual, por columna (Kolmogorov-Smirnov, chi-cuadrado) o
por distancia (PSI, Jensen-Shannon, Wasserstein), o sobre las salidas del modelo. Rabanser: para alta dimensión, una
prueba de dos muestras sobre las salidas de un clasificador (BBSDs) funcionó mejor; muchas pruebas univariadas con
corrección de Bonferroni rindieron comparable a las multivariadas.

Tres motivos de falsa alarma:
1. **Muestra grande:** la significancia no mide tamaño. PO: 100 millones de puntos N(0,1), reemplazando 10 mil (0,01 %)
   por N(0,2); la prueba chi-cuadrado al 1 % «would needlessly fire an alert 7 out of 10 times». Usan distancia
   L∞ = max |p_i − q_i|, con umbral interpretable y que señala el valor «culpable».
2. **Muchas columnas y ventanas** (cálculo propio): 100 variables a α = 0,05 sin deriva y suponiendo independencia
   → 5 alertas esperadas por control y P(al menos una) = 1 − 0,95¹⁰⁰ ≈ 0,99. Bonferroni baja falsos positivos a
   costa de sensibilidad (Singh).
3. **Muestra chica:** Singh: PSI da falsas alarmas frecuentes con menos de ~200 muestras.

**PSI.** Regla difundida: <0,10 poco cambio; 0,10–0,25 moderado; >0,25 actuar («Lewis constants», Lewis 1994).
Yurdakul y Naranjo: «These benchmarks are used without reference to statistical type I or type II error rates», y los
valores críticos dependen del tamaño de muestra y del número de bins.

**Deriva no es pérdida de calidad.** IBM, tres conjuntos de cadena de suministro: las derivas eran estadísticamente
significativas pero «were not linked to changes in model performance during the time of our study» (ventana corta,
lo aclaran). Viquez: «it is almost impossible to know that a model is degrading just by looking at data drift
results»; propone estimar rendimiento primero y usar la deriva para explicar. Es un proveedor de la alternativa.
En sentido contrario, BR Monitor 2 llama a comparar datos de entrada «the first line of defense».
**Síntesis (propia):** alertar sobre datos rotos y rendimiento; usar la deriva como diagnóstico. SH: alertas
ignoradas; un entrevistado, «guess on record I’d say 90% of them aren’t immediate».

**Estimar sin etiquetas (CBPE).** Con probabilidades bien calibradas se estima la matriz de confusión esperada.
Supuestos declarados: calibración y que no haya deriva de concepto («CBPE does not cope with»); «there is no way to
identify concept drift without any ground truth data», salvo casos muy específicos.

### 6.3 Etiqueta demorada y etiqueta que nunca llega
Chapelle: en sus datos 35 % de las conversiones ocurren dentro de una hora, «about 50% of the conversions occur after
24 hours and 13% after 2 weeks», con ventana de atribución de 30 días. Una ventana corta rotula como negativos casos
que van a ser positivos; esperar 30 días deja al modelo sin las campañas nuevas (11,3 % del tráfico a los 26 días).
Solución del paper: modelar además la demora. SH: etiquetas con al menos 2 semanas de atraso en una organización;
el reentrenamiento diario puede fallar por falta de etiquetas. BR Monitor 7: mientras tanto, sesgo de predicción
(predicho medio vs. observado, por segmento), etiquetado humano de una muestra. SC propone el mismo control y avisa
que un modelo nulo también lo pasa.

**Etiquetas selectivas** (Lakkaraju): el resultado se observa solo si la decisión lo permitió (solo se ve si
incumple a quien se le dio el préstamo o la libertad bajo fianza): los observados «do not represent a random sample of
the population».

### 6.4 Bucles de realimentación
SC: *directos* (el modelo elige sus datos futuros; mitigación: aleatorización o aislar una porción) y *ocultos* (dos
sistemas se influyen a través del mundo). RU #34: retener 1 % del tráfico sin filtrar para tener datos limpios;
advierte que pierde viabilidad si se bloquea ≥95 %. RU #36: variables de posición separadas. Ensign: patrullar según
detenciones descubiertas manda policías una y otra vez al mismo barrio «regardless of the true crime rate»; corregir
la entrada evita el bucle en su modelo; las denuncias atenúan pero no eliminan. Perdomo: la predicción influye sobre
lo que predice (riesgo de crédito → tasa más alta → más incumplimiento); reentrenar puede verse como búsqueda de un
equilibrio, y dan condiciones necesarias y suficientes para que converja: **reentrenar no garantiza estabilizar**.
El coste de la porción aleatoria es real (se toman malas decisiones a propósito); en crédito o salud puede no ser
admisible (juicio propio).

### 6.5 Cada cuánto reentrenar: la evidencia
| Evidencia | Qué encontró | Límite |
|---|---|---|
| He (Facebook) | error (NE) «can be reduced by approximately 1% by going from training weekly to training daily» | clics en anuncios |
| RU #8 | medir cuánto se degrada con un día, una semana, un trimestre; Play: impacto en menos de un mes | anecdótico |
| Vela | degradación temporal en 91 % de 128 pares (4 modelos × 32 datos); patrones gradual, explosivo y de variabilidad creciente; «neither the data nor the model alone can be used to guarantee a consistent predictive quality» | regresión; el 91 % no dice cuánto duele al negocio |
| Dasari 2026 | con aprendizaje incremental y etiquetas inmediatas ninguna política superó a no reentrenar; sin incremental, el periódico superó a los reactivos en deriva abrupta y gradual | preprint, simulador, modelo lineal |
| SH | cadencias de cada hora a cada varios meses; «None of the participants interviewed reported any scientific procedure for determining the cadence» | entrevistas |

Contraria al «reentrenar más»: Vela recuerda que automatizarlo tiene riesgos (no convergencia, cambios subóptimos,
dependencia de la semilla) y que sectores de alto riesgo lo evitan; también que más historia puede meter datos
viejos. No encontré un estudio revisado, tabular y amplio que compare calendario vs. disparador (hueco). El «91 %»
circula citado por proveedores: es **una** fuente.

**Cómo se decide (procedimiento, apoyado en BR Model 4 y RU #8).** Entrenar con datos hasta t, medir en t+1, t+2, …
(curva edad-calidad); elegir la cadencia donde la caída supera lo tolerable, acotada por cuándo maduran las etiquetas
y por el costo. BR Monitor 4: alertar por edad del modelo y de cada tabla derivada; un modelo reentrenado a mano una
vez al año tiene otro riesgo: que nadie sepa repetirlo. Reentrenar no arregla un pipeline roto: lo aprende.

**Recurso canónico:** PO §4 (alertas útiles), Chapelle §2 (demora), BR §V (qué monitorear).

## 7. Casos públicos de falla en producción

| Caso | Qué pasó (literal o paráfrasis fiel) | Enseña | Fuente y marca |
|---|---|---|---|
| Google Flu Trends | «GFT reported overly high flu prevalence 100 out of 108 weeks»; los autores señalan sobreajuste inicial (50 millones de términos para 1152 puntos) y cambios del buscador («algorithm dynamics»); datos CDC rezagados lo superaban | la fuente de la variable la cambia otro; comparar con línea base | Lazer et al., *Science* 343, 2014: https://gking.harvard.edu/files/gking/files/0314policyforumff.pdf [L] parcial |
| Epic Sepsis Model | validación externa: AUC 0,63 «substantially worse than the performance reported by its developer»; no identificó 67 % de las sepsis y alertó en 18 % de las internaciones | validar en la población propia; fatiga de alertas | Wong et al., *JAMA Intern. Med.* 2021: https://pmc.ncbi.nlm.nih.gov/articles/PMC8218233/ [L] resumen y resultados |
| Unity 2022 | falla que redujo la precisión de Audience Pinpointer y «we lost the value of a portion of our data, training data due in part to us ingesting bad data from a large customer»; ~110 M USD en 2022 | validar datos antes de que entren al entrenamiento | transcripción de la llamada (tercero): https://roic.ai/quote/U/transcripts/2022-year/1-quarter [L] pasaje |
| Zillow Offers 2021 | «the unpredictability in forecasting home prices far exceeds what we anticipated»; baja de inventario ~304 M USD; cierre del negocio | decidir con plata sobre un pronóstico sin margen para el error | comunicado: https://prnewswire.com/news-releases/zillow-group-reports-third-quarter-2021-financial-results--shares-plan-to-wind-down-zillow-offers-operations-301414460.html [L] pasajes |
| Google Play (skew) y tabla vieja | §2 | desvío silencioso | PO, RU |

Cautelas: el comunicado de Zillow **no** atribuye la falla a un modelo de ML ni a deriva: no contarlo como «falló el
algoritmo». Epic disputó el estudio (dijo que no se ajustó el modelo como antes de un despliegue real) según prensa
universitaria [S], https://www.michiganmedicine.org/health-lab/popular-sepsis-prediction-tool-less-accurate-claimed ;
no verifiqué el resultado de la versión 2.

## 8. Volátil (para la ficha) — 2026-12-26

Versiones y licencias por la API de GitHub (`repos/<r>` y `releases/latest`). No verifica soporte comercial.

| Para qué | Herramienta | Última versión (fecha) | Licencia | Nota |
|---|---|---|---|---|
| Biblioteca tabular | [scikit-learn](https://github.com/scikit-learn/scikit-learn) | 1.10.0 (2026-12-10) | BSD-3 | |
| Boosting | [XGBoost](https://github.com/dmlc/xgboost) | 3.5.0 (2026-12-21) | Apache-2.0 | |
| Boosting | [LightGBM](https://github.com/lightgbm-org/LightGBM) | 4.7.0 (2026-07-18) | MIT | ahora en la organización `lightgbm-org` |
| Boosting | [CatBoost](https://github.com/catboost/catboost) | 1.2.10 (2026-02-19) | Apache-2.0 | |
| Registro y seguimiento | [MLflow](https://github.com/mlflow/mlflow) | 3.19.0 (2026-12-21) | Apache-2.0 | |
| Versionado de datos | [DVC](https://github.com/treeverse/dvc) | 3.68.0 (2026-12-25) | Apache-2.0 | repo bajo `treeverse` |
| Orquestación ML | Metaflow 2.19.41; Kubeflow Pipelines 2.18.3; Flyte 2.0.60; ZenML 0.100.0 | 2026-11/12 | Apache-2.0 | solo nombrar; el orquestador general es de Ingeniería de datos |
| Almacén de variables | [Feast](https://github.com/feast-dev/feast) | 0.69.0 (2026-12-04) | Apache-2.0 | |
| Almacén de variables | [Hopsworks](https://github.com/logicalclocks/hopsworks) | release público 3.7.0 (2024-03) | AGPL-3.0 | repo público sin cambios desde 2025-02; el producto puede publicarse en otro lado |
| Almacén de variables | Tecton | — | comercial | comprado por Databricks en 2025 [S] https://www.itnews.com.au/news/databricks-to-buy-tecton-in-ai-agent-push-619817 |
| Variables | [Chronon](https://github.com/airbnb/chronon) | 0.0.101 (2025-07) | Apache-2.0 | |
| Servidor | [KServe](https://github.com/kserve/kserve) | 0.21.0 (2026-09-25) | Apache-2.0 | en Kubernetes |
| Servidor | [BentoML](https://github.com/bentoml/BentoML) | 1.4.40 (2026-10-23) | Apache-2.0 | |
| Servidor | [Ray Serve](https://github.com/ray-project/ray) | Ray 2.61.0 (2026-12-05) | Apache-2.0 | |
| Servidor | [Triton](https://github.com/triton-inference-server/server) | 2.76.0 (2026-12-22) | BSD-3 | proveedor: NVIDIA |
| Servidor | [TorchServe](https://github.com/pytorch/serve) | 0.12.0 (2024-09) | Apache-2.0 | **archivado**: «no longer actively maintained» |
| Servidor | [Seldon Core](https://github.com/SeldonIO/seldon-core) | 2.10.2 (2025-12) | **BSL** (no abierta; producción requiere licencia, salvo educación sin fines de lucro) | |
| Monitoreo | [Evidently](https://github.com/evidentlyai/evidently) | 0.7.23 (2026-09-11) | Apache-2.0 | |
| Monitoreo | [NannyML](https://github.com/NannyML/nannyml) | 0.13.1 (2025-07) | Apache-2.0 | sin releases desde entonces |
| Monitoreo | [whylogs](https://github.com/whylabs/whylogs) | 1.6.4 (2024-12) | Apache-2.0 | sin cambios desde 2025-01 |
| Deriva | [Alibi Detect](https://github.com/SeldonIO/alibi-detect) | 0.13.0 (2025-12) | **BSL** | |
| Formatos | [skops](https://github.com/skops-dev/skops) 0.16.0; [safetensors](https://github.com/safetensors/safetensors) 0.8.0; [ONNX](https://github.com/onnx/onnx) 1.24.0 | 2026 | MIT / Apache-2.0 / Apache-2.0 | |

**Valores por defecto**
- Evidently (deriva): referencia ≤1000 filas → KS / chi-cuadrado / z, confianza 0.95; >1000 → Wasserstein o
  Jensen-Shannon con umbral 0.1. Y «drift tests do **not** react to changes or increases in the number of empty
  values»: controlar nulos aparte. https://docs.evidentlyai.com/metrics/explainer_drift
- MLflow 3.19.0, sklearn: formato por defecto `skops`; `cloudpickle` en Databricks.
  https://github.com/mlflow/mlflow/blob/v3.19.0/mlflow/sklearn/__init__.py (función `_get_default_serialization_format`).
  Su `SECURITY.md` excluye como vulnerabilidad pasar entradas no confiables a APIs documentadas para cargar modelos,
  pero incluye la ejecución al cargar un artefacto no confiable **con la configuración por defecto**:
  https://github.com/mlflow/mlflow/blob/master/SECURITY.md [M]. MLflow: etapas obsoletas desde 2.9.0.
- PyTorch 2.16 `torch.load`: `weights_only=True`; corregido CVE en 2.6.0.
- scikit-learn: `random_state=None`; `add_indicator=False`.
- Feast: la unión por instante **no** filtra por `created_timestamp` salvo `filter_by_created_timestamp=True`.

## 9. Desvíos del árbol (propuestas)

1. Despliegue (canario, azul/verde) está en `DevOps/Despliegue/`, no en `Desarrollo/`: enlazar ahí.
2. «deriva-y-reentrenamiento» carga cinco asuntos: monitoreo, pruebas de deriva, etiqueta demorada, bucles y cadencia.
   El campo suele separar *monitoreo* de *reentrenamiento* (BR tiene un grupo entero de monitoreo). Sugiero
   `monitoreo-de-modelos` (qué se vigila, deriva, falsas alarmas, sin etiquetas) y `reentrenamiento` (etiquetas,
   bucles, cadencia).
3. El almacén de variables no tiene nota: ponerlo como sección de `variables-correctas-en-el-tiempo`.
4. La carga segura de modelos cae en `registro-y-promocion`; merece sección propia y entrada en el glosario.
5. «variables-correctas-en-el-tiempo» linda con `fuga-de-datos` (Aprendizaje): dejar el mecanismo temporal acá y la
   taxonomía de fugas allá.

## 10. Huecos

- Ningún libro de texto abierto leído para definiciones de deriva (Murphy) ni para variables (ISLP, ESL, capítulos de
  feat.engineering).
- Sin fuente con peso para «predicción sobre eventos» como modo, ni para la elección lote/en línea más allá de Google.
- Sin comparación revisada por pares de calendario vs. disparador en datos tabulares; la de 2026 es preprint.
- Sin estimación independiente de falsas alarmas de deriva en producción real tabular; Singh usa un solo dataset.
- Sin estudio que mida el beneficio de un almacén de variables o de adoptar el ML Test Score.
- Uber Michelangelo (canónico histórico de almacén de variables): el blog respondió 406/404; no usado.
- Perdomo, Ensign, Rabanser, Lakkaraju y Vela: no leídos enteros; releer antes de afirmar condiciones formales.
- Paleyes et al. (https://arxiv.org/pdf/2011.09926, casos de despliegue) se descargó pero no se leyó.
- Yurdakul: solo abstract. Chapelle: copia alojada por un tercero.

## Corrección posterior (2026-12-26)

- **Sección 8, MLflow.** Su `SECURITY.md` **no** considera vulnerabilidad la ejecución de código al cargar un modelo o artefacto no confiable con la configuración por defecto; figura bajo «Not Vulnerabilities». https://github.com/mlflow/mlflow/blob/master/SECURITY.md
- **Sección 8, Chronon.** La última versión es 0.0.115 (2026-09-23), en tags de GitHub y en PyPI; 0.0.101 es solo el último *release* de GitHub. https://pypi.org/project/chronon-ai/
- **Sección 8, Hopsworks.** 3.7.0 (2024-03) es el servidor. El cliente sigue publicando: 5.3.1 (2026-12-17), Apache-2.0. https://pypi.org/project/hopsworks/
