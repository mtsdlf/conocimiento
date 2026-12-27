---
resumen: >-
  Un modelo generaliza cuando acierta en casos que no vio; para saberlo hay que probarlo con datos
  apartados de una manera que imite cómo se va a usar.
estado: vigente
estabilidad: estable
fuentes:
  - "James y otros, ISLP, secciones 2.2, 5.1, 6.2 y 10.8: https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html"
  - "Goodfellow, Bengio y Courville, Deep Learning, secciones 5.2 y 5.3, pasajes: https://www.deeplearningbook.org/contents/ml.html"
  - "scikit-learn, Cross-validation, pasajes: https://scikit-learn.org/stable/modules/cross_validation.html"
  - "scikit-learn, Nested versus non-nested cross-validation: https://scikit-learn.org/stable/auto_examples/model_selection/plot_nested_cross_validation_iris.html"
  - "Cawley y Talbot, On Over-fitting in Model Selection (JMLR 2010), abstract y conclusiones: https://jmlr.org/papers/volume11/cawley10a/cawley10a.pdf"
  - "Bates, Hastie y Tibshirani, Cross-validation: what does it estimate (2021), abstract: https://arxiv.org/abs/2104.00673"
  - "Bergstra y Bengio, Random Search for Hyper-Parameter Optimization (JMLR 2012), abstract: https://jmlr.org/papers/v13/bergstra12a.html"
  - "Purucker y otros, Beyond IID (BeyondArena, 2026), introducción y sección 2; con autores de Prior Labs: https://arxiv.org/abs/2606.30410"
  - "Rubachev y otros, TabReD (2024), abstract; autores de Yandex: https://arxiv.org/abs/2406.19380"
  - "Belkin y otros, Reconciling modern machine learning practice and the bias-variance trade-off (2019), introducción y conclusión: https://arxiv.org/abs/1812.11118"
  - "Nakkiran y otros, Deep Double Descent (2019), introducción: https://arxiv.org/abs/1912.02292"
  - "Curth y otros, A U-turn on Double Descent (NeurIPS 2023), abstract: https://arxiv.org/abs/2310.18988"
  - "Nakkiran y otros, Optimal Regularization Can Mitigate Double Descent (2020), abstract: https://arxiv.org/abs/2003.01897"
  - "Machine-learning/.investigacion/aprendizaje.md (sección 2)"
aliases: [sobreajuste, overfitting, subajuste, underfitting, validación cruzada, cross-validation, partición temporal, partición por grupo, regularización, sesgo y varianza, doble descenso, double descent, train test split]
creado: 2026-12-26
revisado: 2026-12-27
---

# Generalización

Un modelo generaliza cuando acierta en casos que no vio; para saberlo hay que probarlo con datos
apartados de una manera que imite cómo se va a usar.

El error sobre los ejemplos de entrenamiento no contesta esa pregunta. Un modelo con libertad
suficiente puede copiar cada fila, ruido incluido, y llegar a cero error sin haber aprendido nada
útil.

## Más libertad ayuda hasta que empieza a copiar el ruido

Un árbol de decisión parte los datos con preguntas sucesivas; cuanto más profundo, más detalle
capta. Se entrenaron árboles con 200 puntos de una curva conocida más ruido, y se probaron con
10.000 puntos nuevos:

| Profundidad máxima | Hojas | Error en entrenamiento | Error en datos nuevos |
|---|---|---|---|
| 1 | 2 | 0,405 | 0,418 |
| 3 | 8 | 0,301 | 0,331 |
| 4 | 16 | 0,284 | **0,320** |
| 6 | 52 | 0,227 | 0,358 |
| sin límite | 200 | 0,000 | 0,432 |

El árbol sin límite tiene una hoja por punto: memorizó, y resulta el peor en lo nuevo. Ningún modelo
podía bajar mucho de 0,300, que es el ruido puesto a propósito. (Simulación propia con scikit-learn
1.10: `sin(x)` con `x` entre 0 y 6, ruido normal de desvío 0,3, semilla 0, raíz del error cuadrático
medio.)

La teoría clásica le pone nombre a los dos extremos:

- **Sesgo alto (subajuste):** el modelo es demasiado rígido y se equivoca igual con cualquier muestra. Los dos errores son altos.
- **Varianza alta (sobreajuste):** el modelo depende demasiado de la muestra que le tocó. ISLP la define como cuánto cambiaría la función «if we estimated it using a different training data set». La señal es la brecha entre los dos errores.

Este sesgo no tiene que ver con discriminar a un grupo, que se busca con [medición por
segmentos](../Medicion-de-modelos/medicion-por-segmentos.md).

## Regularizar es pagar un poco de ajuste para ganar estabilidad

*Deep Learning* llama regularización a todo cambio en el algoritmo que busca «to reduce its
generalization error but not its training error». Las formas más comunes:

- **Penalizar coeficientes grandes.** *Ridge* los achica hacia cero; *lasso* deja algunos exactamente en cero y así descarta variables.
- **Limitar la forma.** Menos profundidad, más filas por hoja.
- **Aprender despacio.** En *boosting*, cada árbol aporta solo una fracción de su corrección.
- **Cortar a tiempo** (*early stopping*). Se deja de entrenar cuando el error de validación deja de bajar.

Cuánto regularizar es un hiperparámetro, y se elige con datos que no se usaron para ajustar.

## Tres conjuntos, porque elegir también es ajustarse

- **Entrenamiento:** ajusta los parámetros.
- **Validación:** compara opciones y elige hiperparámetros.
- **Prueba:** mide al elegido, una vez, al final.

Si se prueban cien configuraciones y se informa la mejor en validación, parte de esa ventaja es
suerte. Lo dice *Deep Learning*: «the validation set error will underestimate the generalization
error». Lo mismo pasa con el conjunto de prueba si se lo consulta en cada iteración. Queda como un
entorno de staging que se corrige a mano hasta que pasa: deja de predecir producción (analogía de la
base).

Con pocos datos, apartar un pedazo fijo desperdicia filas. La **validación cruzada** las parte en
*k* pliegues, entrena *k* veces dejando uno distinto afuera y promedia. ISLP recomienda 5 o 10
pliegues por su equilibrio empírico entre sesgo y varianza. Tres cuidados:

- **Aun así hace falta un conjunto de prueba** si se usó para elegir. La alternativa es la validación cruzada anidada: un bucle interno elige y uno externo mide.
- **La selección se repite en cada pliegue.** Cawley y Talbot (2010) piden que sea «performed afresh every time a model is fitted to a new sample of data».
- **El promedio no es el error de tu modelo.** Bates y otros (2021) prueban, para mínimos cuadrados, que estima el error promedio de modelos entrenados con otras muestras de la misma población. También advierten que los intervalos habituales pueden quedar cortos ([Incertidumbre de una métrica](../Medicion-de-modelos/incertidumbre-de-una-metrica.md)).

Para buscar hiperparámetros, Bergstra y Bengio (2012) encontraron que probar combinaciones al azar
rinde más que recorrer una grilla.

## La partición tiene que imitar el uso

Mezclar las filas y repartirlas al azar supone que son independientes. En datos de negocio eso suele
ser falso, por dos motivos.

**Partición por grupo.** Todas las filas de una misma entidad (cliente, paciente, máquina) van
juntas a un solo lado. Se usa cuando el modelo va a ver entidades nuevas. Sin eso, puede reconocer a
la entidad en lugar de aprender el patrón. Una simulación lo muestra: 200 clientes con cinco filas
cada uno, cinco variables que identifican al cliente y una etiqueta sorteada con una moneda. No hay
nada que aprender.

| Partición | Acierto medio |
|---|---|
| Al azar por fila | 82 % |
| Por cliente | 51 % |

El 82 % es memoria: el cliente ya estaba en entrenamiento. (Simulación propia, scikit-learn 1.10:
bosque de 30 árboles, cinco pliegues, semillas 0 a 2, perfil normal estándar más ruido de desvío
0,2.)

**Partición temporal.** Se entrena con lo anterior a una fecha y se prueba con lo posterior. Se usa
cuando el modelo va a predecir casos futuros, lo habitual en un negocio (lectura de la base). Para
tener varias medidas, se corre la fecha hacia adelante:

| Vuelta | Entrena con | Prueba con |
|---|---|---|
| 1 | enero a junio | julio |
| 2 | enero a julio | agosto |
| 3 | enero a agosto | septiembre |

Si la etiqueta tarda en conocerse, hay que dejar un hueco. Para predecir si un cliente deja de pagar
en 60 días, el 1 de julio todavía no se sabe qué pasó con los casos de mayo y junio. Entrenar con
esas etiquetas usa el futuro (lectura de la base). Que cada variable respete también esa fecha es
tema de [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md).

Los autores de BeyondArena (2026) muestran que la partición depende del uso y no solo de la tabla.
Para auditar fraudes de un conjunto ya cerrado, la partición al azar es válida; para frenar los
próximos hace falta la temporal. Y una no reemplaza a la otra: «Using a temporal split does not
remove group structures, and using a grouped split does not make the task time-invariant». Si el
modelo va a ver clientes nuevos en el futuro, se combinan las dos (lectura de la base).

La elección cambia hasta el ganador. En los ocho conjuntos industriales de TabReD (2024, autores de
Yandex), partir por tiempo «leads to different methods ranking» que partir al azar.

## Qué hacer con cada síntoma

- **Entrenamiento bien, validación mal:** más datos, más regularización o menos variables.
- **Los dos mal:** más capacidad o mejores variables. Más filas de lo mismo no ayudan.
- **Validación bien, producción mal:** la partición no imitó el uso, hay [fuga de datos](fuga-de-datos.md) o cambió el mundo ([Monitoreo de modelos](../Operacion-de-modelos/monitoreo-de-modelos.md)).
- **Resultados muy distintos entre pliegues:** pocos datos o grupos muy diferentes. El promedio solo no alcanza para decidir.

El sobreajuste empeora el error en datos nuevos y una buena partición lo delata. La fuga lo mejora
de mentira, también en el conjunto de prueba.

> [!IMPORTANT]
> **¿Más capacidad siempre termina empeorando?** La curva clásica tiene forma de U: el error en
> datos nuevos baja y después sube.
>
> - **Hay un segundo descenso.** Belkin y otros (2019) muestran que, pasado el punto en que el modelo copia los datos, el error puede volver a bajar. Nakkiran y otros (2019) lo ven en redes: al agrandarlas, «performance first gets worse and then gets better».
> - **No contradice la teoría.** ISLP responde que el eje de esos gráficos, la cantidad de parámetros, no mide la flexibilidad real, y aconseja no apoyarse en ese comportamiento. Curth y otros (2023) llegan a algo parecido para regresión lineal, árboles y *boosting*; su resumen no extiende la conclusión a redes profundas.
> - **Regularizar lo atenúa.** Nakkiran y otros (2020) lo prueban para ciertos modelos lineales y lo observan en redes.
>
> Para tablas y modelos corrientes, la práctica no cambia: elegir la capacidad con validación (lectura de la base).

La página de validación cruzada de scikit-learn tiene un dibujo de cada forma de partir; conviene
buscar ahí la que imita tu caso.
