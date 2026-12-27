---
resumen: >-
  El registro de modelos guarda cada versión entrenada con su origen, y la promoción es el camino con
  compuertas por el que una versión pasa a responder pedidos reales y puede volver atrás.
estado: vigente
estabilidad: semi
fuentes:
  - "Breck y otros, The ML Test Score (2017), pruebas Model 6 e Infra 4 a 7: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "MLflow, Model Registry, páginas index y workflow, pasajes: https://github.com/mlflow/mlflow/tree/master/docs/docs/classic-ml/model-registry"
  - "Sato, Wider y Windheuser, Continuous Delivery for Machine Learning (consultora), pasajes: https://martinfowler.com/articles/cd4ml.html"
  - "Shankar y otros, Operationalizing Machine Learning (2022), preprint de entrevistas, secciones 4.4, 4.5 y parte de 5.1: https://arxiv.org/pdf/2209.09125"
  - "Zinkevich, Rules of ML, reglas 9 y 24: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015): https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Python, módulo pickle, aviso de seguridad: https://docs.python.org/3/library/pickle.html"
  - "scikit-learn, Model persistence: https://scikit-learn.org/stable/model_persistence.html"
  - "PyTorch, torch.load, aviso: https://docs.pytorch.org/docs/2.16/generated/torch.load.html"
  - "GitHub Advisory, CVE-2025-32434: https://github.com/advisories/GHSA-53q9-r3pm-6pq6"
  - "ReversingLabs, nullifAI (proveedor de seguridad, parte interesada): https://www.reversinglabs.com/blog/rl-identifies-malware-ml-model-hosted-on-hugging-face"
  - "skops, Secure persistence: https://skops.readthedocs.io/en/stable/persistence.html"
  - "Hugging Face, Pickle scanning y safetensors: https://huggingface.co/docs/hub/security-pickle y https://huggingface.co/docs/safetensors/index"
  - "Machine-learning/.investigacion/variables-y-operacion.md (sección 4)"
aliases: [model registry, registro de modelos, promoción de modelos, champion challenger, despliegue de modelos, shadow deployment, sombra, rollback de un modelo, pickle, safetensors, deserialización insegura]
creado: 2026-12-26
revisado: 2026-12-27
---

# Registro y promoción

El registro de modelos guarda cada versión entrenada con su origen, y la promoción es el camino con
compuertas por el que una versión pasa a responder pedidos reales y puede volver atrás.

Sin registro, producción carga `modelo_final_v2.bin` de una carpeta y nadie sabe qué hay adentro. Con registro, carga
«la versión 12 de abandono», y de ahí se llega al commit, a los datos y a las métricas que lista
[reproducibilidad de modelos](reproducibilidad-de-modelos.md).

## Un puntero que se mueve sobre versiones que no cambian

Funciona como un registro de imágenes de contenedor. Cada versión es inmutable y tiene un número. Encima hay nombres
que se pueden mover. MLflow, un registro abierto, llama *alias* a ese nombre y lo define como «a mutable, named
reference to a particular version». Producción pide el alias `champion`; promover la versión 13 es moverlo de la 12 a
la 13, y volver es moverlo de nuevo.

El puntero móvil trae los riesgos de una etiqueta de imagen. Un proceso que ya cargó la 12 sigue con ella hasta que
recargue, así que durante un rato conviven dos versiones. Por eso cada predicción registra el **número** de versión y no
el alias (lectura de la base).

La versión tiene que incluir todo lo que cambia el resultado: el modelo, sus transformaciones y el **umbral**. Si la
13 da puntajes más altos que la 12, el corte de 0,32 que mandaba a revisión al 3 % de los casos puede mandar al 9 %.
Sculley y otros avisan que un umbral fijado a mano puede dejar de valer cuando el modelo se actualiza. Cómo se elige
está en [umbral de decisión](../Medicion-de-modelos/umbral-de-decision.md).

Si cambia solo el umbral, también se publica una versión nueva: los mismos pesos, otro corte y las mismas compuertas,
sin reentrenar. El área ROC da igual. Lo que puede vetarla es la proporción de casos por encima del umbral o el error de
un segmento; si el cambio busca mover esa proporción, el límite nuevo se acuerda antes (lectura de la base).

## Compuertas antes de recibir tráfico

Breck y otros piden que un proceso automático apruebe o vete cada versión antes de que toque tráfico real. Distinguen
dos formas de empeorar, que necesitan controles distintos:

- **De golpe.** Se compara con la versión anterior, con un límite estricto.
- **De a poco, a lo largo de muchas versiones.** Cada una pierde 0,2 puntos y pasa el control anterior. Hace falta también
  un piso fijo contra un conjunto de validación.

Un ejemplo con límites inventados para el modelo de abandono. El [área
ROC](../Medicion-de-modelos/metricas-de-clasificacion.md) mide qué tan bien ordena los casos:

| Compuerta | Versión 12 | Versión 13 | Límite | Resultado |
|---|---|---|---|---|
| Área ROC contra la anterior | 0,810 | 0,816 | no bajar más de 0,005 | pasa |
| Área ROC absoluta | 0,810 | 0,816 | al menos 0,780 | pasa |
| Error en clientes nuevos | 6,1 % | 7,9 % | no subir 1 punto | **veta** |
| Casos por encima del umbral | 3,0 % | 3,2 % | entre 2 % y 4 % | pasa |
| Carga en el servidor real y responde un caso conocido | sí | sí | obligatorio | pasa |

El promedio mejoró y el modelo no sale, porque les falla más a los clientes nuevos. La [medición por
segmentos](../Medicion-de-modelos/medicion-por-segmentos.md) explica cómo elegir los grupos. Los límites tienen que ser
mayores que el [ruido de la métrica](../Medicion-de-modelos/incertidumbre-de-una-metrica.md); si no, la compuerta sortea.
Acá se supone que ese ruido ya se midió y es menor que 0,005; con pocos meses de prueba puede no serlo.

## Lo que la sombra y el canario muestran de un modelo

El reparto gradual de tráfico está explicado en [estrategias de
despliegue](../../DevOps/Despliegue/estrategias-de-despliegue.md). Con un modelo cambia qué se puede concluir.

**Sombra**: la versión nueva recibe una copia de los pedidos reales, calcula y su respuesta no se usa. Muestra latencia,
errores, variables faltantes y en cuántos casos las dos versiones decidirían distinto. No muestra el efecto de las
decisiones nuevas, porque nadie las vio. Shankar y otros lo señalan para productos con realimentación, como los
recomendadores: ahí es imposible evaluar así.

**Canario**: una parte chica de los pedidos usa la respuesta nueva. Breck y otros destacan una falla que atrapa: un
servidor viejo que no puede cargar un modelo hecho con código más nuevo.

El límite es el plazo de la etiqueta. Si madura a los 60 días, un canario de una hora no dice nada de la calidad. En
esa hora valida que el modelo carga, responde y reparte puntajes parecidos a los esperados. Para la calidad hay que
dejar un grupo con cada versión hasta que lleguen las etiquetas, y analizarlo como un
[experimento](../../Datos/Estadistica/significancia.md) (lectura de la base).

Las etapas también cuestan. Entre los entrevistados de Shankar y otros aparece la queja de que el proceso parece no
terminar nunca. Y Breck y otros advierten que el canario avisa mucho después de tomada la decisión que causó el problema: lo
que puede atrapar una prueba unitaria o de integración conviene atraparlo ahí.

## Volver atrás, y cuándo no alcanza con mover el puntero

Volver a la versión anterior corta el daño mientras se busca la causa. Breck y otros recomiendan practicarlo cuando no
hay emergencia. Antes de contar con eso, comprobá cinco condiciones (lectura de la base):

1. **La versión anterior todavía se puede alimentar.** Si se quitó una columna que la 12 usa, la 12 vuelve y recibe
   vacíos. No borres una variable hasta que ninguna versión a la que podrías volver la necesite.
2. **El umbral y las transformaciones vuelven con ella.** Si viven en otra configuración, quedan cruzados.
3. **La causa está en el modelo.** Si lo que se rompió es una tabla, la 12 recibe los mismos datos malos.
4. **Lo ya decidido se trata aparte.** Los puntajes de anoche siguen publicados hasta que se recalculen, y los
   créditos rechazados no se deshacen solos.
5. **La versión no se retiró por un pedido de borrado.** Volver a ella trae de vuelta a la persona que se sacó del
   entrenamiento ([retención y borrado](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/retencion-y-borrado.md)).

Si ninguna versión sirve, queda la respuesta de reserva que se define en [modos de predicción](modos-de-prediccion.md).

## Cargar un modelo ajeno puede ejecutar código ajeno

Muchos modelos de Python se guardan con `pickle`, un formato que describe cómo reconstruir objetos. Esa descripción
puede incluir la llamada a cualquier función:

```python
import pickle

class Modelo:
    def __reduce__(self):
        return (print, ("esto se ejecutó al cargar",))

pickle.loads(pickle.dumps(Modelo()))
```

Corrido con Python 3.13, imprime la frase. Nadie llamó a `predict`: alcanzó con cargar. La documentación de Python lo
advierte: «The pickle module is not secure. Only unpickle data you trust». Los formatos `joblib` y `cloudpickle` se
basan en él y tienen el mismo riesgo.

Hay casos reales. ReversingLabs, que vende seguridad, encontró en Hugging Face, un repositorio público de modelos, dos que
abrían una conexión de control remoto. El escáner del sitio no los había marcado. El propio sitio dice que su lista «is not
100% foolproof».

Qué hacer, en orden de protección (la síntesis es de la base):

1. **Preferí formatos que no guardan código.** `safetensors` guarda solo números. ONNX guarda el grafo de operaciones,
   y scikit-learn lo cuenta entre las opciones más seguras; no todos los modelos se convierten, y para servirlos
   recomienda igual un entorno aislado.
2. **Si no hay otra, usá un cargador que restrinja.** `skops`, para modelos de scikit-learn, lista los tipos que no conoce
   para que los revises. Su documentación aclara que igual hay que cargar solo archivos de origen confiable.
3. **Convertí en un entorno descartable.** Sin credenciales, sin red y sin datos: se carga ahí, se exporta a un formato
   seguro y solo eso pasa al registro.
4. **Fijá la huella del archivo** que revisaste, porque el autor puede cambiarlo.

> [!WARNING]
> Un modo restringido reduce el riesgo y también puede fallar. PyTorch ofrece `weights_only=True` para cargar solo datos.
> Las versiones anteriores a 2.6.0 permitían ejecutar código igual (CVE-2025-32434). Hay que tener la versión corregida
> y además confiar en el origen.

Una firma tampoco lo resuelve: prueba quién publicó, no qué hace el archivo. Es el mismo límite que en la [cadena de
suministro de software](../../DevOps/DevSecOps/cadena-de-suministro-de-software.md).

El registro propio entra en el perímetro. Quien puede escribir ahí un modelo con `pickle` ejecuta código en el servidor de
predicción. El permiso de escritura merece el mismo cuidado que el de desplegar (lectura de la base).

## Registro, seguimiento de experimentos y promoción entre entornos

El *seguimiento de experimentos* guarda todas las corridas, incluidas las que se descartan. El registro guarda las
candidatas a producción. La [promoción entre entornos](../../DevOps/Despliegue/promocion-entre-entornos.md) mueve
configuración de prueba a producción. Un modelo necesita además datos reales para juzgarse, por eso buena parte de su
promoción ocurre dentro de producción (lectura de la base).
