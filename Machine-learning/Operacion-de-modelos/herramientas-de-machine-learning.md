---
resumen: >-
  Versiones, licencias y valores por defecto de las herramientas para entrenar, registrar, servir y
  monitorear modelos, consultados el 2026-12-26.
estado: vigente
estabilidad: volatil
fuentes:
  - "GitHub, último release y licencia de cada repositorio enlazado en las tablas (API, 2026-12-26)"
  - "PyPI, versión y fecha de los paquetes de modelos tabulares, Chronon y el cliente de Hopsworks, y licencias de los pesos en la página de tabpfn (2026-12-26): https://pypi.org/"
  - "scikit-learn, documentación estable (1.10.0): https://scikit-learn.org/stable/"
  - "XGBoost, Parameters: https://xgboost.readthedocs.io/en/stable/parameter.html"
  - "LightGBM, Parameters: https://lightgbm.readthedocs.io/en/stable/Parameters.html"
  - "Evidently, Data drift: https://docs.evidentlyai.com/metrics/explainer_drift"
  - "MLflow 3.19.0, código del módulo sklearn: https://github.com/mlflow/mlflow/blob/v3.19.0/mlflow/sklearn/__init__.py"
  - "MLflow, SECURITY.md de la rama master, leído el 2026-12-26: https://github.com/mlflow/mlflow/blob/master/SECURITY.md"
  - "MLflow, Model Registry, páginas index y workflow, pasajes: https://github.com/mlflow/mlflow/tree/master/docs/docs/classic-ml/model-registry"
  - "PyTorch 2.16, torch.load: https://docs.pytorch.org/docs/2.16/generated/torch.load.html"
  - "GitHub Advisory, CVE-2025-32434: https://github.com/advisories/GHSA-53q9-r3pm-6pq6"
  - "Feast, Point-in-time joins: https://docs.feast.dev/getting-started/concepts/point-in-time-joins"
  - "Prior Labs, TabPFN-3.5: Technical Report (2026), sección 4: https://arxiv.org/abs/2609.17895"
  - "iTnews, compra de Tecton por Databricks, según resumen secundario: https://www.itnews.com.au/news/databricks-to-buy-tecton-in-ai-agent-push-619817"
  - "Machine-learning/.investigacion/variables-y-operacion.md (sección 8)"
  - "Machine-learning/.investigacion/aprendizaje.md (sección Volátil)"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección Volátil)"
aliases: [herramientas de ML, herramientas de MLOps, MLOps tools, scikit-learn, XGBoost, LightGBM, CatBoost, MLflow, Feast, KServe, BentoML, Evidently, TabPFN]
creado: 2026-12-26
revisado: 2026-12-27
---

# Herramientas de machine learning

Versiones, licencias y valores por defecto de las herramientas para entrenar, registrar, servir y
monitorear modelos, consultados el 2026-12-26.

Las versiones salen del último release en GitHub o de PyPI. No se probó cada herramienta ni se verificó su soporte
comercial. La fecha puede diferir en un día entre los dos sitios. Aparecer en la tabla no es una recomendación.

## Entrenar con tablas

Implementan las [familias de modelos](../Aprendizaje/familias-de-modelos.md).

| Herramienta | Para qué | Versión (fecha) | Python | Licencia |
|---|---|---|---|---|
| [scikit-learn](https://github.com/scikit-learn/scikit-learn) | biblioteca general, transformaciones y métricas | 1.10.0 (2026-12-10) | ≥3.12 | BSD-3 |
| [XGBoost](https://github.com/dmlc/xgboost) | *boosting* | 3.5.0 (2026-12-21) | ≥3.12 | Apache-2.0 |
| [LightGBM](https://github.com/lightgbm-org/LightGBM) | *boosting* | 4.7.0 (2026-07-18) | ≥3.10 | MIT |
| [CatBoost](https://github.com/catboost/catboost) | *boosting* con categorías | 1.2.10 (2026-02-19) | no declara | Apache-2.0 |
| [shap](https://pypi.org/project/shap/) | [explicaciones](../Aprendizaje/explicabilidad-de-modelos.md) | 0.54.1 (2026-10-16) | ≥3.12 | sin consultar |
| [autogluon.tabular](https://pypi.org/project/autogluon.tabular/) | prueba y combina varios modelos | 1.6.4 (2026-12-16) | 3.10 a 3.13 | sin consultar |
| [tabpfn](https://pypi.org/project/tabpfn/) | red ya entrenada para tablas | 10.5.0 (2026-12-16) | ≥3.10 | código Apache-2.0; pesos aparte |
| [tabicl](https://pypi.org/project/tabicl/) | red ya entrenada para tablas | 2.2.1 (2026-12-04) | ≥3.10 | sin consultar |

LightGBM está ahora en la organización `lightgbm-org`. La versión del paquete `tabpfn` no es la del modelo.

> [!WARNING]
> Los pesos de TabPFN-3.5 **no se pueden usar en producción** sin una licencia comercial. La suya permite evaluar y comparar
> puertas adentro, y prohíbe el uso comercial, incluido usar sus resultados como insumo de decisiones comerciales
> internas. Los de 2.5, 2.6 y 3 también son no comerciales. Los de la 2 usan Apache 2.0 con un requisito extra de
> atribución. Revisá la licencia de la versión exacta.

## Registrar, versionar y guardar variables

Implementan [registro y promoción](registro-y-promocion.md), [reproducibilidad](reproducibilidad-de-modelos.md) y el
almacén de [variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md).

| Herramienta | Para qué | Versión (fecha) | Licencia | Atención |
|---|---|---|---|---|
| [MLflow](https://github.com/mlflow/mlflow) | seguimiento y registro | 3.19.0 (2026-12-21) | Apache-2.0 | etapas obsoletas desde 2.9.0: usar alias |
| [DVC](https://github.com/treeverse/dvc) | versionado de datos | 3.68.0 (2026-12-25) | Apache-2.0 | repositorio bajo `treeverse` |
| [Feast](https://github.com/feast-dev/feast) | almacén de variables | 0.69.0 (2026-12-04) | Apache-2.0 | por defecto mira un solo reloj |
| [Hopsworks](https://github.com/logicalclocks/hopsworks) | almacén de variables | servidor 3.7.0 (2024-03); [cliente](https://pypi.org/project/hopsworks/) 5.3.1 (2026-12-17) | servidor AGPL-3.0; cliente Apache-2.0 | el repositorio del servidor no cambia desde 2025-02; el cliente sigue publicando |
| [Chronon](https://github.com/airbnb/chronon) | cálculo de variables | 0.0.115 (2026-09-23, tag y [PyPI](https://pypi.org/project/chronon-ai/)) | Apache-2.0 | GitHub muestra como último release el 0.0.101 (2025-07) |
| Tecton | almacén de variables | servicio comercial | comercial | comprado por Databricks en 2025, según resumen secundario |

Para encadenar pasos de entrenamiento también hay orquestadores propios del área, todos Apache-2.0, con releases de
noviembre y diciembre de 2026: Metaflow 2.19.41, Kubeflow Pipelines 2.18.3, Flyte 2.0.60 y ZenML 0.100.0. Si ya hay
uno general, conviene empezar por ese (lectura de la base); están en [herramientas de
pipeline](../../Datos/Ingesta-y-transformacion/herramientas-de-pipeline.md).

## Servir predicciones en línea

Implementan [modos de predicción](modos-de-prediccion.md). Por lote no hace falta ninguna.

| Herramienta | Versión (fecha) | Licencia | Atención |
|---|---|---|---|
| [KServe](https://github.com/kserve/kserve) | 0.21.0 (2026-09-25) | Apache-2.0 | corre en Kubernetes |
| [BentoML](https://github.com/bentoml/BentoML) | 1.4.40 (2026-10-23) | Apache-2.0 | |
| [Ray Serve](https://github.com/ray-project/ray) | Ray 2.61.0 (2026-12-05) | Apache-2.0 | |
| [Triton](https://github.com/triton-inference-server/server) | 2.76.0 (2026-12-22) | BSD-3 | proveedor: NVIDIA |
| [Seldon Core](https://github.com/SeldonIO/seldon-core) | 2.10.2 (2025-12-19); línea 1.x, 1.19.0 (2026-01-23) | BSL | no es abierta: producción pide licencia, salvo educación sin fines de lucro |
| [TorchServe](https://github.com/pytorch/serve) | 0.12.0 (2024-09) | Apache-2.0 | **archivado**, «no longer actively maintained» |

Los servidores para modelos de lenguaje están en [APIs de batch y motores de
inferencia](../../IA/Produccion/apis-de-batch-y-motores-de-inferencia.md).

## Monitorear

Implementan [monitoreo de modelos](monitoreo-de-modelos.md).

| Herramienta | Versión (fecha) | Licencia | Atención |
|---|---|---|---|
| [Evidently](https://github.com/evidentlyai/evidently) | 0.7.23 (2026-09-11) | Apache-2.0 | no avisa si suben los vacíos |
| [NannyML](https://github.com/NannyML/nannyml) | 0.13.1 (2025-07) | Apache-2.0 | sin releases desde entonces; estima calidad sin etiquetas |
| [whylogs](https://github.com/whylabs/whylogs) | 1.6.4 (2024-12) | Apache-2.0 | sin cambios desde 2025-01 |
| [Alibi Detect](https://github.com/SeldonIO/alibi-detect) | 0.13.0 (2025-12-11) | BSL | misma restricción a revisar que Seldon Core |

## Guardar el modelo en un archivo

| Formato | Versión | Licencia | Qué guarda |
|---|---|---|---|
| [safetensors](https://github.com/safetensors/safetensors) | 0.8.0 | Apache-2.0 | solo tensores |
| [ONNX](https://github.com/onnx/onnx) | 1.24.0 | Apache-2.0 | grafo de operaciones, sin objetos de Python |
| [skops](https://github.com/skops-dev/skops) | 0.16.0 | MIT | modelos de scikit-learn, con lista de tipos confiables |
| `pickle`, `joblib`, `cloudpickle` | — | — | objetos de Python; cargarlos puede ejecutar código |

## Valores por defecto que sorprenden

**scikit-learn 1.10.0** (los valores por defecto se leyeron ejecutándolo, salvo el corte de `predict`, que sale de su
documentación)

- `random_state=None`: dos corridas dan distinto.
- `SimpleImputer(add_indicator=False)`: rellena sin dejar marca.
- `OneHotEncoder(handle_unknown="error")`: una categoría nueva corta la predicción.
- `predict` corta en 0,5 de probabilidad, o en 0 si el modelo usa `decision_function`. El
  [umbral](../Medicion-de-modelos/umbral-de-decision.md) propio se fija con `TunedThresholdClassifierCV` o
  `FixedThresholdClassifier`.
- `CalibratedClassifierCV` usa `method="sigmoid"`; también acepta `isotonic` y `temperature`.
- `mean_absolute_percentage_error` devuelve proporción: 0,1 es 10 %. Con un valor real igual a cero da un número enorme.
- `HistGradientBoostingClassifier`: `learning_rate` 0,1, `max_iter` 100 y `early_stopping="auto"`, que depende del tamaño de
  la muestra.

**XGBoost**: `eta` 0,3, `max_depth` 6, `lambda` 1. **LightGBM**: `learning_rate` 0,1, `num_leaves` 31, `num_iterations` 100.
El mismo nombre de parámetro no trae el mismo valor: no los copies de una a otra.

**Feast**: la unión por instante filtra por la hora del hecho. Para exigir que el dato ya estuviera disponible hay que pasar
`filter_by_created_timestamp=True`. Los almacenes de respaldo que no lo admiten dan error, y las filas con fecha de creación
nula quedan afuera.

**Evidently**: según las filas de la referencia,

| Referencia | Numéricas | Categóricas | Avisa si |
|---|---|---|---|
| hasta 1.000 | Kolmogorov-Smirnov | chi-cuadrado, o prueba Z si son dos valores | *p* ≤ 0,05 |
| más de 1.000 | distancia de Wasserstein | divergencia de Jensen-Shannon | distancia ≥ 0,1 |

Una columna numérica con cinco valores distintos o menos se trata como categórica. El cambio de prueba a los 1.000 hace que
las mismas columnas puedan avisar distinto con otra referencia (lectura de la base).

**MLflow 3.19.0**: guarda los modelos de scikit-learn en `skops`, y en `cloudpickle` si corre en Databricks.

**PyTorch 2.16**: `torch.load` usa `weights_only=True`. La falla que lo salteaba (CVE-2025-32434) se corrigió en 2.6.0.

> [!WARNING]
> MLflow no considera vulnerabilidad la «code execution from loading an untrusted model or artifact with the default
> settings», y `mlflow server` no pide autenticación por defecto. Quien llega por red puede leer, cambiar o borrar lo
> que administra. Antes de compartirlo hay que activar la autenticación y restringir la red.

## Antes de elegir una

El orden es lectura de la base:

1. Mirá la fecha del último release y si el repositorio está archivado. Al 2026-12-26, TorchServe, NannyML, whylogs,
   Alibi Detect y el servidor de Hopsworks llevan más de un año sin un release público; Alibi Detect, por dos semanas.
   Seldon Core no publica en la línea 2.x desde el 2025-12-19, pero sacó una 1.x el 2026-01-23. Mirá también los tags
   y el índice de paquetes: Chronon publica ahí y no en los releases de GitHub.
2. Leé la licencia del código **y** la de los pesos.
3. Preguntá qué reemplaza de lo que ya hay. Un registro puede empezar siendo una tabla con versión, huella y métricas.

> [!NOTE]
> Sin fuente todavía: precios y límites de los servicios administrados, y comparaciones independientes entre estas
> herramientas.
