---
resumen: >-
  Hay fuga de datos cuando el modelo se entrena o se evalúa con información que no va a tener al
  predecir; los resultados de prueba salen inflados y en producción se caen.
estado: vigente
estabilidad: estable
fuentes:
  - "Kapoor y Narayanan, Leakage and the reproducibility crisis in ML-based science, preprint v1 (2022), taxonomía y caso: https://arxiv.org/abs/2207.07048"
  - "Kapoor y Narayanan, versión publicada (Patterns 4(9), 2023), abstract: https://doi.org/10.1016/j.patter.2023.100804"
  - "Kapoor y Narayanan, tabla de trabajos con fuga, actualizada a mayo de 2024, introducción: https://reproducible.cs.princeton.edu/"
  - "Kaufman, Rosset y Perlich, Leakage in Data Mining (KDD 2011), secciones 1 a 3, parciales, en una copia alojada por un curso: https://www.cs.umb.edu/~ding/history/470_670_fall_2011/papers/cs670_Tran_PreferredPaper_LeakingInDataMining.pdf"
  - "scikit-learn, Common pitfalls and recommended practices: https://scikit-learn.org/stable/common_pitfalls.html"
  - "Kamran y otros, Evaluation of Sepsis Prediction Models before Onset of Treatment (NEJM AI 2024), abstract: https://doi.org/10.1056/AIoa2300032"
  - "Vandewiele y otros, sobremuestreo antes de partir en parto prematuro (2020), abstract: https://arxiv.org/abs/2001.06296"
  - "Prokhorenkova y otros, CatBoost (2017), abstract e introducción; autores de Yandex, su proveedor: https://arxiv.org/abs/1706.09516"
  - "Machine-learning/.investigacion/aprendizaje.md (sección 3)"
  - "Machine-learning/.investigacion/simulaciones.md (fuga.py y pruebas_fuga.py)"
aliases: [fuga, data leakage, leakage, fuga del objetivo, target leakage, fuga temporal, contaminación entre entrenamiento y prueba, train-test contamination]
creado: 2026-12-26
revisado: 2026-12-27
---

# Fuga de datos

Hay fuga de datos cuando el modelo se entrena o se evalúa con información que no va a tener al
predecir; los resultados de prueba salen inflados y en producción se caen.

Kaufman y otros (2011) dan el ejemplo trivial: un modelo que usa la respuesta como entrada y
concluye que llueve en los días lluviosos. Los casos reales se ven menos y, según los autores,
suelen ser involuntarios: nacen al recolectar, agregar y preparar los datos. El término no se
refiere a una filtración de seguridad.

## Ruido puro con 84 % de acierto

El siguiente programa inventa 200 filas con 10.000 columnas al azar y una etiqueta sorteada. No hay
nada que aprender, así que un resultado honesto ronda el 50 %.

```python
import numpy as np
from sklearn.feature_selection import SelectKBest
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import make_pipeline

mal, bien = [], []
for semilla in range(10):
    azar = np.random.default_rng(semilla)
    X = azar.normal(size=(200, 10_000))   # columnas de ruido
    y = azar.integers(0, 2, 200)          # moneda al aire

    elegidas = SelectKBest(k=25).fit_transform(X, y)   # mira las 200 filas
    mal.append(cross_val_score(LogisticRegression(), elegidas, y).mean())

    cadena = make_pipeline(SelectKBest(k=25), LogisticRegression())
    bien.append(cross_val_score(cadena, X, y).mean())  # elige en cada pliegue

print(np.mean(mal), np.mean(bien))
```

Dio **84 %** eligiendo antes de partir y **50 %** eligiendo adentro de cada pliegue (ejecutado con
scikit-learn 1.10 y numpy 2.5; adapta el ejemplo de la documentación de scikit-learn, que informa
0,76 y 0,5 con otro modelo).

Entre 10.000 columnas de ruido siempre hay 25 que coinciden con la etiqueta de casualidad. Al
elegirlas mirando todas las filas, la coincidencia incluye a las de prueba.

## Tres lugares por donde entra

Kapoor y Narayanan (2022) ordenan ocho tipos en tres familias.

**1. Entrenamiento y prueba no están separados.** Pasa si no hay conjunto de prueba, si se rellenan
faltantes, se sobremuestrea o se eligen variables con todas las filas, o si hay duplicados
repartidos en los dos lados.

**2. Una variable no es legítima.** Es un reflejo de la respuesta. Su ejemplo es predecir
hipertensión usando si la persona toma medicación para la hipertensión. En un negocio sería predecir
la baja de un cliente con la columna `motivo_de_baja`, o la mora con una marca que cobranzas pone
después del atraso (ejemplos de la base).

**3. La prueba no se parece a lo que se quiere predecir.** Se entrena con datos posteriores a los de
prueba, la misma persona está en los dos lados, o la muestra deja afuera a parte de la población. Se
previene con las particiones temporal y por grupo que define [Generalización](generalizacion.md).

La segunda familia es la más difícil, porque ninguna partición la detecta. Los autores escriben que
juzgar si una variable es legítima «requires domain knowledge»: hay que preguntarle a quien conoce
el proceso cuándo y por qué se llena esa columna.

## Casos con resultados que se cayeron

- **Guerras civiles.** Varios trabajos afirmaban que modelos complejos superaban por mucho a la regresión logística al predecir conflictos. Tenían fuga: faltantes imputados con entrenamiento y prueba juntos, variables que reflejaban la respuesta, validación que ignoraba el tiempo. Corregidos los errores, los modelos complejos no rinden sustancialmente mejor. Ninguno de esos errores se podía detectar leyendo los trabajos (Kapoor y Narayanan, 2022).
- **Sepsis.** Kamran y otros (2024) evaluaron un modelo comercial en 77.582 internaciones de un solo centro. El [área ROC](../Medicion-de-modelos/metricas-de-clasificacion.md) (0,5 equivale al azar) era 0,62 contando las predicciones hechas antes de que se cumplieran los criterios de sepsis, algunas posteriores a que el equipo médico ya la hubiera reconocido. Al excluir esas últimas, «the AUROC dropped to 0.47». Puede que el modelo aprovechara señales de que el equipo médico ya estaba actuando (lectura de la base).
- **Parto prematuro.** Vandewiele y otros (2020) atribuyen resultados casi perfectos sobre una base pública a sobremuestrear antes de partir: había copias o derivados de una misma fila en los dos lados.
- **El identificador que predecía.** En una competencia de 2008 sobre mamografías, el número de paciente tenía un poder predictivo «tremendous and unexpected». La hipótesis de los analistas es que los datos venían de fuentes distintas, con distinta proporción de enfermos.

La tabla de Kapoor y Narayanan, actualizada a mayo de 2024, reúne 30 campos y 648 trabajos afectados
(17 y 294 en la versión de 2023). No es una muestra al azar: el problema es extendido, pero no se
sabe en qué proporción de los trabajos aparece.

## Preguntas que la delatan

Señales para sospechar (síntesis de la base):

- El resultado es demasiado bueno para el problema, o mejora de golpe al sumar una tabla.
- Una sola variable concentra casi toda la importancia. Una [explicación del modelo](explicabilidad-de-modelos.md) sirve para verlo.
- El rendimiento se derrumba al pasar de partición al azar a temporal o por grupo.
- En producción, una variable llega vacía mucho más seguido que en el entrenamiento.

Después se revisa cada variable importante con tres preguntas:

1. **¿Existía ese valor, con ese contenido, en el momento de predecir?** Una fila corregida un mes después muestra hoy algo que entonces no se sabía.
2. **¿Cambia como consecuencia de lo que quiero predecir?** Si la baja del cliente cierra sus tickets, «tickets abiertos» delata la baja.
3. **¿Quién la escribe y cuándo?** La fecha de carga importa tanto como la del hecho.

## Dos pruebas, y la fuga que ve cada una

**Mezclar las etiquetas** entre las filas y correr todo el proceso, incluida la preparación. Si da
más que el azar (0,5 de área ROC), la preparación dejó pasar las respuestas de prueba: con la
selección del primer ejemplo da 84 %. Que dé azar **no prueba que no haya fuga**. Al mezclar también
se rompe la relación que la fuga aprovechaba, así que esta prueba no ve:

- una variable ilegítima;
- filas de un mismo cliente, o duplicados que ya venían en los datos, en los dos lados;
- entrenamiento con datos posteriores a los de prueba;
- una preparación que usa todas las filas sin mirar la etiqueta, como rellenar con la media.

**Partir por grupo y comparar** sirve para las filas de un mismo cliente. Se mide el mismo modelo,
con su preparación adentro, de las dos maneras:

```python
from sklearn.model_selection import GroupKFold, KFold, cross_val_score

por_fila = cross_val_score(modelo, X, y, cv=KFold(5, shuffle=True, random_state=0))
por_cliente = cross_val_score(modelo, X, y, cv=GroupKFold(5), groups=cliente)
print(por_fila.mean(), por_cliente.mean())
```

| Datos simulados | Por fila | Por cliente | Por fila, etiquetas mezcladas |
|---|---|---|---|
| 5 filas por cliente, nada que aprender | 82 % | 47 % | 51 % |
| 5 filas por cliente, algo que aprender | 85 % | 69 % | 50 % |
| 1 fila por cliente, algo que aprender | 73 % | 73 % | 51 % |

(Acierto medio de un bosque de 30 árboles en 1.000 filas, semillas 0 a 9, scikit-learn 1.10.) Una caída
mayor que la variación entre semillas dice que el modelo reconocía clientes. Para clientes nuevos
vale el número por cliente. Si va a predecir sobre clientes ya conocidos, la caída sola no prueba
fuga: se compara contra una partición por fecha. Con duplicados, el grupo es la fila original; si una
persona tiene dos identificadores, la prueba no la ve (lectura de la base).

## Cerrar cada camino

- **Partí primero.** scikit-learn lo recomienda así: «Always split the data into train and test subsets first». Toda transformación que aprende algo de los datos (una media, una selección, una codificación) se ajusta solo con entrenamiento.
- **Poné la preparación adentro del modelo.** Una cadena como la del ejemplo se reajusta en cada pliegue, y nadie tiene que acordarse.
- **Reconstruí cada variable a la fecha del ejemplo.** Kaufman y otros lo llaman requisito *no-time-machine*. Cómo se hace el cruce, en [Variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md).
- **Cuidado con codificar categorías usando la etiqueta.** Reemplazar cada ciudad por su tasa de mora mete la respuesta de la propia fila en la variable. Los autores de CatBoost lo describen como un tipo especial de fuga; se evita calculándola con otras filas ([Construcción de variables](../Variables/construccion-de-variables.md)).
- **Escribí por qué cada variable es legítima.** Kapoor y Narayanan proponen fichas (*model info sheets*) que obligan a justificar la ausencia de cada tipo de fuga.

## Cuando la caída tiene otra causa

- **Sobreajuste:** el modelo copió el ruido. Una prueba bien separada lo muestra; la fuga la engaña.
- **Desvío entre entrenar y servir** (*training-serving skew*): la variable es legítima, pero se calcula distinto en los dos lados.
- **[Deriva](../Operacion-de-modelos/monitoreo-de-modelos.md):** el modelo era bueno y el mundo cambió. La caída suele ser posterior al despliegue; la fuga se nota desde el primer día (lectura de la base).
- **Correlación sin causa:** es legítima para predecir si está disponible a tiempo. No alcanza para decidir una intervención ([Correlación y causalidad](../../Datos/Estadistica/correlacion-y-causalidad.md)).

La sección 2.4 del preprint de Kapoor y Narayanan es la mejor lista de control: conviene recorrer
los ocho tipos con un modelo propio a la vista.
