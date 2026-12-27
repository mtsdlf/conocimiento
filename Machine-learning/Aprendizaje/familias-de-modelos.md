---
resumen: >-
  Una familia de modelos es la forma que puede tomar la función que se ajusta; para tablas se empieza
  por una línea base y un modelo lineal, y se pasa a conjuntos de árboles si la mejora lo justifica.
estado: vigente
estabilidad: semi
fuentes:
  - "James y otros, ISLP, secciones 6.2, 8.2 y 10.6: https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html"
  - "Chen y Guestrin, XGBoost (2016), abstract y sección 2.3: https://arxiv.org/abs/1603.02754"
  - "Christodoulou y otros, revisión sistemática (J Clin Epidemiol 2019), abstract: https://pubmed.ncbi.nlm.nih.gov/30763612/"
  - "Hand, Classifier Technology and the Illusion of Progress (2006), abstract: https://arxiv.org/abs/math/0606441"
  - "Shwartz-Ziv y Armon, Deep Learning Is Not All You Need (2021), introducción y conclusiones; autores de Intel: https://arxiv.org/abs/2106.03253"
  - "Kadra y otros, Well-tuned Simple Nets Excel on Tabular Datasets (2021), abstract: https://arxiv.org/abs/2106.11189"
  - "Grinsztajn y otros, Why do tree-based models still outperform deep learning on tabular data? (NeurIPS 2022), introducción y hallazgos: https://arxiv.org/abs/2207.08815"
  - "McElfresh y otros, When Do Neural Nets Outperform Boosted Trees on Tabular Data? (NeurIPS 2023), introducción: https://arxiv.org/abs/2305.02997"
  - "Rubachev y otros, TabReD (2024), abstract y conclusiones; autores de Yandex: https://arxiv.org/abs/2406.19380"
  - "Hollmann y otros, TabPFN (Nature 2025), abstract; autores de Prior Labs, su proveedor: https://doi.org/10.1038/s41586-024-08328-6"
  - "Erickson y otros, TabArena (2025), abstract y sección 2 parcial; autores de AWS y Prior Labs: https://arxiv.org/abs/2506.16791"
  - "Purucker y otros, Beyond IID (BeyondArena, 2026), introducción, sección 2 y declaración de intereses; con autores de Prior Labs: https://arxiv.org/abs/2606.30410"
  - "Prior Labs, TabPFN-3.5: Technical Report (2026), abstract y pasajes de resultados y licencia; proveedor: https://arxiv.org/abs/2609.17895"
  - "Oh, estudio de diez tablas de posiciones (ICML 2026), abstract: https://arxiv.org/abs/2605.17273"
  - "Zinkevich, Rules of ML, reglas 1 y 4; práctica de Google: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Machine-learning/.investigacion/aprendizaje.md (sección 4)"
aliases: [algoritmos de machine learning, línea base, baseline, regresión logística, árbol de decisión, bosque aleatorio, random forest, gradient boosting, boosting, GBDT, modelo fundacional tabular, tabular foundation model]
creado: 2026-12-26
revisado: 2026-12-27
---

# Familias de modelos

Una familia de modelos es la forma que puede tomar la función que se ajusta; para tablas se empieza
por una línea base y un modelo lineal, y se pasa a conjuntos de árboles si la mejora lo justifica.

La familia decide qué patrones se pueden representar. Una suma ponderada no ve que el atraso pesa distinto
en un cliente nuevo, salvo que alguien le arme esa columna. Un árbol sí lo ve, pero no sabe seguir una recta
más allá de los datos que tuvo.

## De la regla a los árboles en serie

**Línea base.** Predecir siempre el promedio, la clase más común o lo que ya dice la regla del
negocio. No aprende casi nada y fija el piso: sin ella, un error de 254 no dice si el modelo sirve.

**Lineales.** La respuesta es una suma de variables multiplicadas por un peso. La regresión
logística hace lo mismo y convierte la suma en una probabilidad. Se leen fácil y se regularizan con
*ridge* o *lasso* ([Generalización](generalizacion.md)).

**Árbol de decisión.** Una serie de preguntas del tipo «¿atraso > 10 días?». Cada hoja responde con
el promedio, o la proporción, de los ejemplos de entrenamiento que cayeron ahí. Solo, suele
sobreajustar.

**Bosque aleatorio.** Muchos árboles independientes, cada uno con una remuestra de las filas, que en
cada corte ven solo algunas variables. Se promedian. Como se equivocan distinto, el promedio varía
menos.

**Boosting.** Árboles chicos en serie, cada uno ajustado a lo que le faltó al conjunto anterior.
ISLP dice que «learns slowly», porque cada árbol corrige solo una fracción.

Un ejemplo de boosting a mano. Cuatro envíos de 1, 2, 8 y 9 km tardan 10, 12, 30 y 32 minutos. La
fracción por árbol es 0,5:

| Paso | Envíos cercanos | Envíos lejanos | Qué se hizo |
|---|---|---|---|
| Inicio | 21 | 21 | el promedio de los cuatro |
| Árbol 1 | 16 | 26 | faltaban −10 y +10 en promedio; se corrige la mitad |
| Árbol 2 | 13,5 | 28,5 | faltaban −5 y +5; se corrige la mitad |

Con más árboles se llega a 11 y 31, los promedios de cada grupo; con cortes más finos, a cada envío.
Por eso demasiados árboles sobreajustan, y se frena cuando la validación deja de mejorar.

**Redes neuronales.** Capas de sumas ponderadas con una función no lineal en el medio ([Redes
neuronales](redes-neuronales.md)).

**Modelos fundacionales para tablas.** Un [transformer](../../IA/Modelos/transformer.md) ya entrenado con
millones de tablas sintéticas. Recibe las filas de entrenamiento como contexto y predice las nuevas sin
ajustar sus pesos. Comparte la arquitectura con los modelos de lenguaje, pero no es uno.

## Un árbol no sigue la tendencia

Se entrenaron tres modelos con mil propiedades de 30 a 150 m², cuyo precio es el doble de la
superficie más ruido:

| Superficie | Valor sin ruido | Lineal | Bosque | Boosting |
|---|---|---|---|---|
| 100 m² (dentro del rango) | 200 | 199,9 | 199,5 | 205,6 |
| 200 m² (fuera) | 400 | 399,7 | 304,0 | 298,3 |
| 300 m² (fuera) | 600 | 599,5 | 304,0 | 298,3 |

(Simulación propia con scikit-learn 1.10: superficie uniforme, ruido normal de desvío 10, semilla 0, bosque
de 50 árboles, boosting con valores por defecto.) Un árbol promedia ejemplos vistos, así que fuera del rango
repite la última hoja. Importa con precios que suben por inflación o con una demanda que crece. Se puede
predecir la variación en vez del nivel. El lineal acertó porque la relación era una recta; si se curva fuera
del rango, también falla.

## Lo simple empata más seguido de lo que parece

- **Medicina.** Christodoulou y otros (2019) revisaron 71 estudios clínicos. En las 145 comparaciones con bajo riesgo de sesgo, la diferencia entre regresión logística y machine learning, en la escala logit del área ROC (0 es empate), fue 0,00 (intervalo de 95 %: −0,18 a 0,18). En las 137 de alto riesgo, machine learning ganaba por 0,34. La ventaja aparecía donde la validación era más débil.
- **Una tabla chica.** En un ejemplo de ISLP con 263 jugadores de béisbol, el error absoluto medio en prueba fue 254,7 para la regresión lineal, 252,3 para *lasso* y 257,4 para una red de 1.345 parámetros. Su consejo ante rendimientos parecidos: «pick the simplest».
- **El límite del laboratorio.** Hand (2006) sostiene que la ventaja de los métodos sofisticados «may be swamped by other sources of uncertainty», como que la población cambie después de entrenar.

Son ámbitos puntuales. No prueban que lo simple siempre alcance, pero justifican medirlo primero.

> [!IMPORTANT]
> **Árboles o redes para tablas.** La respuesta cambió con los años y con lo que se mide.
>
> - **Ganan los árboles.** Shwartz-Ziv y Armon (2021), con 11 conjuntos, encontraron que XGBoost superaba a cuatro modelos profundos y pedía menos ajuste; lo mejor fue combinarlos. Grinsztajn y otros (2022), con 45 conjuntos, los ven como «state-of-the-art on medium-sized data (∼10K samples)». Proponen tres causas: las redes prefieren funciones suaves, sufren más las variables que no informan y no aprovechan que cada columna tenga sentido propio.
> - **Una red simple bien regularizada también gana.** Kadra y otros (2021) lo reportan en 40 conjuntos, tras buscar la mejor combinación de 13 técnicas para cada uno.
> - **La pelea está sobredimensionada.** McElfresh y otros (2023), con 19 algoritmos y 176 conjuntos: en muchos, la diferencia es despreciable o ajustar un poco los árboles importa más que cambiar de familia.
> - **Depende del tamaño y de la partición.** En BeyondArena (2026), con 142 conjuntos, los modelos fundacionales abiertos «are competitive or excel on datasets up to 100k rows», y los árboles y redes tradicionales «still dominate on grouped or large data». En TabReD (2024), con ocho conjuntos industriales partidos por tiempo, rinden mejor los árboles y las redes simples.

## Quién mide a los modelos fundacionales

El trabajo de TabPFN en *Nature* (2025) informa que supera a los métodos anteriores «on datasets
with up to 10,000 samples by a wide margin». El informe de 2026 de su proveedor declara el primer
lugar en TabArena.

> [!WARNING]
> **Los dos bancos de prueba de referencia tienen autores de la empresa que vende TabPFN.** TabArena (2025) y
> BeyondArena (2026) incluyen autores afiliados a Prior Labs. BeyondArena lo declara en su sección de
> intereses. Son abiertos y reproducibles, pero no independientes. Esta base no encontró una réplica ajena de
> lo que declara el proveedor sobre sus versiones de 2025 y 2026.

Otros límites:

- **Alcance.** TabArena, en su primera versión, solo cubre filas independientes y hasta 250.000 ejemplos de entrenamiento. Deja afuera lo temporal y lo agrupado, que es lo común en un negocio.
- **Costo al predecir.** Las filas de entrenamiento viajan con cada predicción. En el TabPFN original, tiempo y memoria crecían con el cuadrado de las filas (McElfresh y otros).
- **Licencia.** Los pesos de la versión de TabPFN publicada en septiembre de 2026 piden otra licencia para usarlos en producción. Las versiones van en la [ficha de herramientas](../Operacion-de-modelos/herramientas-de-machine-learning.md).
- **El puesto en una tabla de posiciones.** Oh (2026) revisó diez. En más de la mitad de las comparaciones entre los primeros falta alguna propiedad que se da por supuesta, como una diferencia de tamaño relevante.

## Con cuál empezar

Es una recomendación de la base, apoyada en lo anterior:

1. **La regla actual y una línea base trivial.** La primera de las *Rules of ML* de Google es no tener miedo de lanzar sin machine learning.
2. **Un lineal regularizado.** Si alcanza, terminaste. Además deja probado el camino completo; la regla 4 pide «Keep the first model simple and get the infrastructure right».
3. **Boosting con valores por defecto,** y después un ajuste ligero.
4. **Un modelo fundacional,** como comparación, si hay pocas filas y la licencia y la latencia lo permiten.
5. **Una red,** si hay texto o imágenes junto a la tabla, o si tiene que entrenarse unida a otro sistema.

Todos se miden con la misma partición, que imite producción, con la misma
[métrica](../Medicion-de-modelos/medicion-de-modelos.md) y con un esfuerzo de ajuste parecido. Si la mejora
cabe en la variación entre pliegues, quedate con el simple ([cómo
compararlos](../Medicion-de-modelos/incertidumbre-de-una-metrica.md)).

## Señales de que la familia no es la correcta

- **El lineal queda lejos del boosting:** hay interacciones o curvas que no ve. Agregá esas variables o cambiá de familia.
- **El boosting predice siempre un máximo parecido:** llegó al borde de su rango.
- **Todas las familias empatan:** el límite está en los datos. Buscá mejores [variables](../Variables/construccion-de-variables.md).
- **Una familia compleja gana por muchísimo:** buscá una [fuga de datos](fuga-de-datos.md).

Bosque y boosting juntan árboles, pero el primero los entrena por separado para bajar la varianza y
el segundo los encadena para corregir errores. XGBoost es una implementación de boosting, no la
familia.

El capítulo 8 de ISLP explica árboles, bosques y boosting con dibujos; la sección 5 de Grinsztajn y
otros, por qué a las redes les cuestan las tablas.
