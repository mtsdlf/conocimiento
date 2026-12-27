---
resumen: >-
  Construir variables es convertir los datos de un caso en columnas que un modelo pueda aprovechar:
  categorías, fechas, historia y faltantes pasan a números con reglas que después se repiten igual al predecir.
estado: vigente
estabilidad: estable
fuentes:
  - "scikit-learn, Preprocessing data, secciones de categorías y Target Encoder: https://scikit-learn.org/stable/modules/preprocessing.html"
  - "scikit-learn, Imputation of missing values, pasajes: https://scikit-learn.org/stable/modules/impute.html"
  - "scikit-learn, Time-related feature engineering, consultado en parte: https://scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html"
  - "scikit-learn, Common pitfalls, secciones 12.1 a 12.3: https://scikit-learn.org/stable/common_pitfalls.html"
  - "Kuhn y Johnson, Feature Engineering and Selection, solo el prefacio: https://feat.engineering/"
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015): https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Breck y otros, The ML Test Score (2017), sección II: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "Zinkevich, Rules of ML, reglas 7, 10, 11, 17 y 22: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Machine-learning/.investigacion/variables-y-operacion.md (sección 1)"
aliases: [feature engineering, ingeniería de variables, ingeniería de características, one-hot, target encoding, codificación por la etiqueta, imputación, valores faltantes]
creado: 2026-12-26
revisado: 2026-12-27
---

# Construcción de variables

Construir variables es convertir los datos de un caso en columnas que un modelo pueda aprovechar:
categorías, fechas, historia y faltantes pasan a números con reglas que después se repiten igual al predecir.

El dato puede estar y no servir. Una tabla de pagos tiene la fecha de cada pago; ninguna fila dice «este
cliente viene pagando cada vez más tarde». Kuhn y Johnson llaman *feature engineering* a reelaborar los datos
para que el modelo descubra mejor la relación con la respuesta. Avisan también del costo: la mejor
representación no se conoce de antemano, y probar muchas puede llevar al
[sobreajuste](../Aprendizaje/generalizacion.md).

## De tres tablas a una fila

Ana se evalúa el 10 de marzo de 2026. Lo que hay en las tablas y lo que recibe el modelo:

| Dato | Variable | Valor |
|---|---|---|
| alta el 10-01-2025 | meses de antigüedad | 14 |
| compras el 02-02, 15-02 y 01-03 | compras en los últimos 30 días | 2 |
| la última, el 01-03 | días desde la última compra | 9 |
| plan «básico» | `plan_basico`, `plan_pro` | 1, 0 |
| ingreso declarado: vacío | ingreso imputado, `ingreso_falta` | 850, 1 |

La ventana de 30 días va del 8 de febrero al 10 de marzo, así que la compra del 2 de febrero queda afuera. El
ingreso 850 es la mediana de los clientes de entrenamiento, un número inventado para el ejemplo.

Cada agregado lleva un instante de referencia. «Compras en los últimos 30 días» sin decir respecto de cuándo
termina calculándose con la fecha de hoy. Cómo se fija ese instante es el tema de [variables correctas en el
tiempo](variables-correctas-en-el-tiempo.md).

## Categorías: una columna por valor, salvo que haya miles

Con pocos valores, cada uno pasa a ser una columna de ceros y unos (*one-hot*). Hay que decidir antes dos
cosas:

- **Qué pasa con un valor nunca visto.** El día que aparece el plan «familiar», el codificador puede fallar,
  poner todo en cero o mandarlo a un grupo de «otros». Fallar es correcto en una prueba y malo a las tres de
  la mañana.
- **Qué hacer con los raros.** Un plan con cuatro clientes no enseña nada. Agruparlos por debajo de una
  frecuencia mínima evita columnas casi vacías.

Con miles de valores (comercios, códigos postales), una columna por cada uno deja una tabla enorme. Una
salida es reemplazar la categoría por el promedio de la etiqueta en esa categoría: si abandonó el 30 % de los
clientes de un comercio, el comercio pasa a ser 0,30. Se llama codificación por la etiqueta (*target
encoding*).

Con pocos casos ese promedio miente, así que se lo acerca al promedio general:

> valor = λ · promedio de la categoría + (1 − λ) · promedio general, con λ = n / (n + m)

`n` son los casos de la categoría y `m` dice cuánto pesa el promedio general. Un comercio con 3 clientes y 2
abandonos tiene un promedio de 0,67. Con promedio general 0,10 y `m` = 10, λ es 3/13 y el valor queda en 0,23.

## La codificación por la etiqueta puede filtrar la respuesta

El promedio de un comercio incluye la etiqueta de la misma fila que se está codificando. El modelo recibe un
pedazo de la respuesta. Para verlo alcanza con datos sin nada que aprender: 1.000 comercios con 2 filas cada
uno y etiquetas tiradas a cara o cruz. Se mide con el área bajo la curva ROC, donde 0,5 es azar y 1 es ordenar
perfecto, como explican las [métricas de clasificación](../Medicion-de-modelos/metricas-de-clasificacion.md).

| Codificación | Datos | Área ROC |
|---|---|---|
| Promedio con la propia fila adentro | entrenamiento | 0,87 |
| La misma | casos nuevos | 0,49 |
| Promedio calculado sin la propia fila | entrenamiento | 0,48 |

Es una simulación propia en Python sin bibliotecas, con semilla 7, `m` = 10 y cinco partes. El 0,87 es pura
fuga.

El remedio se llama *cross fitting*: se parten los datos en cinco, y cada parte se codifica con promedios
sacados de las otras cuatro. En scikit-learn, una biblioteca de Python, el codificador lo hace solo al llamar a
`fit_transform`. Su documentación advierte que «fit(X, y).transform(X) does not equal fit_transform(X, y)».
Quien separa los dos pasos sobre los datos de entrenamiento vuelve a la primera fila de la tabla. La familia
completa de estos errores está en [fuga de datos](../Aprendizaje/fuga-de-datos.md).

## Fechas: el 23 está al lado del 0

Una fecha se abre en partes que se repiten: hora, día de la semana, mes. Como número, la hora 23 queda lejos
de la hora 0, aunque estén pegadas. Hay varias salidas: una columna por hora, o dos columnas con el seno y el
coseno de la hora sobre 24, que la ponen en un círculo. La documentación de scikit-learn compara estas y
otras sobre un caso de demanda por hora.

Lo que más suele servir de una fecha es la distancia a otra: antigüedad, días desde el último pago, días
hasta el vencimiento (lectura de la base).

## Faltantes: el hueco también informa

Un ingreso vacío puede querer decir que la persona no quiso declararlo. Si se rellena con la mediana y nada
más, ese dato se pierde. La recomendación de scikit-learn es agregar una columna que marque el faltante: «adding a
missingness indicator […] tends to help prediction, even when values are missing completely at random».
Algunos modelos de árboles aceptan el hueco sin rellenar.

El relleno esconde fallas. Si una columna deja de llegar, todas las filas pasan a valer la mediana y nadie ve
un error. Por eso la proporción de faltantes se vigila por separado en el
[monitoreo](../Operacion-de-modelos/monitoreo-de-modelos.md).

## La mediana y los promedios son parte del modelo

El 850 de Ana, el 0,23 del comercio y la lista de planes conocidos se **aprenden** de los datos de
entrenamiento. Son parámetros, igual que los pesos del modelo. De ahí salen dos obligaciones:

1. Se calculan solo con la partición de entrenamiento, nunca con todo el conjunto.
2. Al predecir se usan los guardados. No se recalculan con los datos nuevos.

El ejemplo de la documentación de scikit-learn entrena con los datos escalados y se olvida de escalar los de
prueba. El error cuadrático medio da 62,80, contra 0,90 con la transformación aplicada en los dos lados.

La forma práctica es guardar transformaciones y modelo en un solo objeto, que se ajusta, se versiona y se
despliega junto. Es la misma razón por la que una imagen de contenedor lleva adentro sus bibliotecas. Qué más
va en ese paquete está en [reproducibilidad de modelos](../Operacion-de-modelos/reproducibilidad-de-modelos.md).

## Sacar columnas también es trabajo

Cada columna hay que calcularla, vigilarla y explicarla durante años. Sculley y otros proponen buscar las que
no pagan ese costo con evaluaciones que dejan afuera una por vez. Encuentran varias clases: las que quedaron
de una versión anterior, las que entraron en paquete y las que aportan casi nada. También las correlacionadas,
donde el modelo puede darle el crédito a la columna equivocada.

Un error de cálculo es más difícil de encontrar que una columna inútil. Breck y otros dicen que esos errores
«may be almost impossible to detect once they have entered the data generation process, especially if they are
represented in both training and test data». Si la ventana de 30 días cuenta 31 en los dos lados, la métrica
no lo muestra. Por eso conviene una prueba con valores calculados a mano, como la fila de Ana.

El orden para agregar es el de Zinkevich: primero las reglas que ya existen y las variables observadas, y
después las aprendidas por otro modelo. Si una mejora mínima exige mucha complejidad, Sculley y otros la
desaconsejan.

## La limpieza de datos termina antes

[Limpiar y transformar](../../Datos/Gobierno-y-calidad/calidad-de-datos.md) tablas deja un dato correcto que
sirve a muchos usos. Construir variables produce la entrada de **un** modelo, y tiene que poder repetirse en
el momento de responder, a veces en milisegundos. Una columna que tarda diez minutos en calcularse sirve para
un puntaje nocturno y no para autorizar un pago, según el [modo de
predicción](../Operacion-de-modelos/modos-de-prediccion.md).

El recorrido completo está en dos páginas de scikit-learn: «Common pitfalls», para la fuga y las
transformaciones inconsistentes, y «Preprocessing data», para los valores desconocidos.
