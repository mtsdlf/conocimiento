---
resumen: >-
  Explicar un modelo es decir cuánto pesó cada variable en sus predicciones; describe cómo responde
  el modelo, y no prueba qué causa el resultado ni que la decisión sea justa.
estado: vigente
estabilidad: semi
fuentes:
  - "Lundberg y Lee, A Unified Approach to Interpreting Model Predictions (SHAP, 2017), abstract: https://arxiv.org/abs/1705.07874"
  - "Lundberg y otros, Consistent Individualized Feature Attribution for Tree Ensembles (2018), abstract: https://arxiv.org/abs/1802.03888"
  - "Documentación de SHAP, Be careful when interpreting predictive models in search of causal insights, pasajes: https://shap.readthedocs.io/en/latest/example_notebooks/overviews/Be%20careful%20when%20interpreting%20predictive%20models%20in%20search%20of%20causal%20insights.html"
  - "Kumar y otros, Problems with Shapley-value-based explanations as feature importance measures (ICML 2020), abstract: https://arxiv.org/abs/2002.11097"
  - "Chen y otros, True to the Model or True to the Data? (2020), abstract; con autores de SHAP: https://arxiv.org/abs/2006.16234"
  - "Slack y otros, Fooling LIME and SHAP (AIES 2020), abstract y resultados: https://arxiv.org/abs/1911.02508"
  - "Huang y Marques-Silva, The Inadequacy of Shapley Values for Explainability (2023), abstract: https://arxiv.org/abs/2302.08160"
  - "Rudin, Stop Explaining Black Box Machine Learning Models for High Stakes Decisions (2018), introducción: https://arxiv.org/abs/1811.10154"
  - "scikit-learn, Permutation feature importance, pasajes: https://scikit-learn.org/stable/modules/permutation_importance.html"
  - "Machine-learning/.investigacion/aprendizaje.md (sección 6)"
aliases: [explicabilidad, interpretabilidad, explainability, XAI, SHAP, valores de Shapley, importancia de variables, feature importance, importancia por permutación]
creado: 2026-12-26
revisado: 2026-12-27
---

# Explicabilidad de modelos

Explicar un modelo es decir cuánto pesó cada variable en sus predicciones; describe cómo responde el
modelo, y no prueba qué causa el resultado ni que la decisión sea justa.

Un conjunto de cientos de árboles no se puede leer. Aun así, alguien pregunta por qué este cliente
dio 30 % de riesgo, o por qué el modelo cambió desde la versión anterior. Son dos preguntas: la
**local**, por un caso, y la **global**, por el modelo entero.

## Repartir una predicción entre sus variables

El método más difundido para la pregunta local es **SHAP**. Usa los valores de Shapley, una idea de
la teoría de juegos para repartir un resultado entre quienes colaboraron. Las variables son los
jugadores y la predicción, lo que se reparte:

1. Se parte de un valor base, por ejemplo el riesgo promedio.
2. Se agregan las variables de a una y se anota cuánto mueve cada una la predicción.
3. Como el resultado depende del orden, se promedia sobre todos los órdenes posibles.

Un caso con riesgo base de 8 % y predicción de 30 %. En este modelo, el atraso previo suma 12 puntos
y la antigüedad corta, 6. Si aparecen juntos, suman 6 más. El ingreso alto resta 2.

| Orden en que entran | Atraso | Antigüedad corta | Ingreso alto |
|---|---|---|---|
| El atraso antes que la antigüedad (3 de 6 órdenes) | +12 | +12 | −2 |
| La antigüedad antes que el atraso (3 de 6) | +18 | +6 | −2 |
| **Promedio: valor de Shapley** | **+15** | **+9** | **−2** |

El reparto cierra: 8 + 15 + 9 − 2 = 30. Los 6 puntos que nacen de la combinación se dividen en
partes iguales. Ese detalle se pierde al leer solo la última fila: el atraso «vale» 15 en este caso,
y en un cliente antiguo valdría 12. (Ejemplo propio, con los seis órdenes calculados en Python.)

Con muchas variables, los órdenes son demasiados y se aproxima. Para árboles hay un algoritmo exacto
y rápido, TreeSHAP. Sus autores muestran además que otras importancias populares de árboles son
«inconsistent»: pueden bajar la importancia de una variable cuando su efecto real en el modelo sube.

## Medir cuánto empeora el modelo si se le mezcla una columna

Para la pregunta global alcanza muchas veces con la **importancia por permutación**. Se mezclan al
azar los valores de una columna y se mide cuánto cae la métrica. Si no cae, el modelo no dependía de
ella.

La documentación de scikit-learn marca dos cuidados:

- **Primero hay que ver si el modelo sirve.** Una variable poco importante para un modelo malo puede ser muy importante para uno bueno. Calculada sobre datos apartados, la importancia muestra qué ayuda a generalizar.
- **Las variables correlacionadas se tapan.** Si se mezcla una, el modelo saca la información de la otra, y las dos parecen prescindibles.

El resultado vale para este modelo y no mide el valor de la variable en sí.

## Qué no prueba una explicación

**No dice qué pasaría si se cambia algo.** La documentación de SHAP lo advierte: «But making
correlations transparent does not make them causal!». Si los clientes que llaman a soporte renuevan
más, el modelo suma puntos por cada llamada, pero hacerlos llamar no los va a retener (ejemplo de la
base). Para decidir una intervención hace falta un experimento o un diseño causal ([Correlación y
causalidad](../../Datos/Estadistica/correlacion-y-causalidad.md)).

**No es única.** Supongamos un modelo que solo mira la variable A, y una variable B que es copia
exacta de A. Un caso está 10 puntos por encima de la base. ¿Cuánto le toca a B?

| Variante | A | B | Qué contesta |
|---|---|---|---|
| Intervencional: B se cambia sola | +10 | 0 | qué usa el modelo |
| Observacional: conocer B informa sobre A | +5 | +5 | qué variables traen la información |

Las dos cuentas son válidas (ejemplo propio). Chen y otros (2020), entre ellos autores de SHAP,
sostienen que la elección «is application dependent». Un informe que no dice cuál usó deja la
lectura a medias.

**No certifica que el modelo sea justo.** Slack y otros (2020) construyeron clasificadores sesgados
a propósito que detectan cuándo los están examinando y, ahí, responden como uno neutro. Con una sola
variable señuelo, SHAP dejó de señalar la variable sensible como la principal en el 100 %, el 84 % y
el 85 % de los casos de sus tres conjuntos (delito por comunidad, reincidencia y crédito). Con dos
señuelos, probados en los dos primeros, el engaño bajó al 71 % y al 67 %. Fue un ataque deliberado,
y muestra que la explicación no reemplaza a una auditoría. Para saber a quién le falla el modelo se
mide el error de cada grupo ([Medición por
segmentos](../Medicion-de-modelos/medicion-por-segmentos.md)).

> [!IMPORTANT]
> **¿Sirven los valores de Shapley para explicar?**
>
> - **A favor.** Lundberg y otros (2018) los presentan como el único reparto consistente que además suma la predicción.
> - **En contra, por el concepto.** Kumar y otros (2020) sostienen que usarlos como importancia trae problemas matemáticos y que mitigarlos exige sumar complejidad, como razonar sobre causas. Huang y Marques-Silva (2023) demuestran que existen clasificadores donde una variable irrelevante recibe más importancia que una relevante. Prueban que ocurre, sin medir cada cuánto.
> - **En contra de explicar cajas negras.** Rudin (2018) propone usar modelos legibles desde el principio cuando la decisión es de alto impacto. Discute que haya que resignar exactitud, sobre todo con datos estructurados y variables con sentido.

## Para qué usarla y para qué no

Es un criterio de la base, a partir de lo anterior:

- **Para depurar, sí.** Una variable que concentra todo el peso es una pista de [fuga de datos](fuga-de-datos.md). Un código postal muy arriba invita a preguntar qué está reemplazando.
- **Para comparar versiones, sí.** Si el modelo nuevo acierta parecido pero se apoya en otras variables, conviene saberlo antes de [promoverlo](../Operacion-de-modelos/registro-y-promocion.md).
- **Para decidir qué cambiar en el negocio, no.** Sirve como hipótesis para un experimento.
- **Para justificar una decisión sobre una persona, no alcanza sola.** Qué motivos hay que dar y con qué detalle depende de la norma que aplique. El derecho a una explicación del reglamento europeo está en [Regulación de IA](../../IA/Fundamentos/regulacion-de-ia.md).

> [!NOTE]
> Sin fuente todavía: si un reparto de SHAP cumple la obligación legal de dar los motivos de una decisión.

Se parece a una traza de un sistema distribuido (analogía de la base): muestra por dónde pasó el
resultado y cuánto aportó cada tramo, sin decir si el diseño era correcto.

## Cómo se lee mal

- **Dos corridas dan repartos distintos.** Puede ser la aproximación, el conjunto de referencia o variables correlacionadas. Fijá la referencia y agrupá las variables parecidas.
- **El valor base no se informa.** «+15» no significa nada sin saber contra qué. Un caso puede tener aportes grandes contra un grupo y chicos contra otro.
- **La escala no es la que se cree.** En un clasificador, el reparto puede estar en una escala previa a la probabilidad. Ahí los aportes no son puntos porcentuales.

Los tres puntos son lectura de la base.

**Interpretable** y **explicable** se usan como sinónimos, pero Rudin los separa. Un modelo
interpretable se entiende leyéndolo, como un árbol corto o una suma con pocos términos. A uno
explicable se le agrega otra herramienta que lo describe desde afuera.

Para ver el error causal en detalle, la página de SHAP citada desarrolla un caso de renovación de
clientes de punta a punta.
