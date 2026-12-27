---
resumen: >-
  La operación de modelos es lo que mantiene útil a un modelo después de entrenarlo: poder rehacerlo,
  publicarlo y volver atrás, hacerlo responder, vigilarlo y volver a entrenarlo cuando hay evidencia.
estado: vigente
estabilidad: semi
fuentes:
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015); experiencia de Google: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Breck y otros, The ML Test Score (IEEE Big Data 2017), secciones II a VII; autores de Google: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "Shankar y otros, Operationalizing Machine Learning: An Interview Study (2022), preprint, secciones 4.4, 4.5 y parte de 5.1: https://arxiv.org/pdf/2209.09125"
  - "Lazer y otros, The Parable of Google Flu (Science 343, 2014), en parte: https://gking.harvard.edu/files/gking/files/0314policyforumff.pdf"
  - "Wong y otros, validación externa del Epic Sepsis Model (JAMA Internal Medicine 2021), resumen y resultados: https://pmc.ncbi.nlm.nih.gov/articles/PMC8218233/"
  - "Machine-learning/.investigacion/variables-y-operacion.md (secciones 0 y 3 a 7)"
aliases: [MLOps, operación de ML, modelos en producción, ML Test Score, ciclo de vida del modelo]
creado: 2026-12-26
revisado: 2026-12-27
---

# Operación de modelos

La operación de modelos es lo que mantiene útil a un modelo después de entrenarlo: poder rehacerlo,
publicarlo y volver atrás, hacerlo responder, vigilarlo y volver a entrenarlo cuando hay evidencia.

Un modelo en producción es un servicio más: tiene versiones, despliegues, latencia y alertas. Casi todo lo
que ya se sabe de [DevOps](../../DevOps/devops.md) le sirve. Tres cosas cambian (lectura de la base):

- **El comportamiento sale de los datos.** El mismo código con otros datos es otro programa. Versionar el
  repositorio no alcanza.
- **Falla contestando.** Un servicio roto devuelve un error. Un modelo que dejó de recibir una columna puede
  devolver un puntaje igual, con código 200 y a tiempo.
- **La verdad llega tarde.** Si un crédito se paga o no se sabe meses después. Mientras tanto hay que decidir
  con señales indirectas.

Decidir si el modelo es bueno es de [Medición de modelos](../Medicion-de-modelos/medicion-de-modelos.md); acá se
usan sus métricas para frenar, avanzar o volver.

## El ciclo, y qué se guarda en cada paso

```mermaid
flowchart LR
  R[Entrenamiento reproducible] -->|deja una versión en| G[(Registro)]
  G -->|pasa compuertas y se publica en| P[Predicción]
  P -->|guarda variables y puntajes para| M[Monitoreo]
  M -->|si se rompió, vuelve a la versión anterior de| G
  M -->|si envejeció, justifica| T[Reentrenamiento]
  T -->|repite con datos nuevos el| R
```

Del monitoreo salen dos caminos distintos. Si algo se rompió ayer, se vuelve atrás o se arregla el dato. Si el
modelo envejeció, se entrena de nuevo. Mezclarlas es un error caro: reentrenar con una tabla rota produce un
modelo que aprendió la rotura.

## El modelo es la parte chica

Sculley y otros muestran que el código de aprendizaje es una fracción menor de lo que rodea a un sistema real:
recolección, verificación, variables, servicio, monitoreo. Dicen que un sistema maduro podría terminar con 5 % de
código de aprendizaje, como máximo, y al menos 95 % de código que pega partes. Es una observación de Google, no
una medición.

También explican por qué cuesta mantenerlo. No hay cambios aislados: tocar una variable, un umbral o la selección
de datos mueve todo el resto. Por eso cada cambio, por chico que parezca, pasa por las mismas compuertas que un
modelo nuevo. Cambiar solo el umbral también publica una versión nueva, con los mismos pesos y sin reentrenar
([registro y promoción](registro-y-promocion.md)).

## Dos casos en los que el modelo contestaba y estaba mal

**Google Flu Trends** estimaba la gripe a partir de búsquedas. Según Lazer y otros (2014), sobreestimó 100 de las
108 semanas contadas desde agosto de 2011. Señalan un ajuste inicial con demasiados términos para pocos datos, y
un buscador que cambiaba por su lado. Los datos oficiales con atraso predecían mejor. Faltaba comparar contra una
línea base.

**Un modelo de sepsis** instalado en cientos de hospitales se evaluó en un sistema de salud con sus propios
pacientes. Rindió peor que lo informado por el proveedor y no detectó al 67 % de los pacientes con sepsis ([el
caso](../Medicion-de-modelos/metricas-de-clasificacion.md)). El proveedor cuestionó el estudio, según prensa
universitaria. La lección que vale igual es medir en la población propia antes de confiar.

## Una lista de control con 28 pruebas

Breck y otros proponen 28 pruebas en cuatro grupos de siete: datos, desarrollo del modelo, infraestructura y
monitoreo. Cada prueba suma medio punto si se hace a mano y queda documentada, y uno si corre sola. El puntaje
final es el **mínimo** de los cuatro grupos, así que un monitoreo en cero deja todo en cero.

Sirve para encontrar el grupo descuidado. No se encontró evidencia independiente de que subir el puntaje reduzca
incidentes.

Para un primer modelo, el mínimo razonable es más corto (criterio de la base):

1. Alguien distinto del autor puede rehacer el modelo.
2. Una compuerta automática lo compara con el que está y con una línea base.
3. Volver a la versión anterior lleva minutos y ya se probó.
4. Hay una respuesta definida para cuando el modelo no contesta.
5. Se registran las variables usadas y el puntaje de cada predicción. Ese registro puede tener datos personales: definí quién accede, cuándo se borra y qué se omite ([retención y borrado](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/retencion-y-borrado.md), y la ley en [privacidad](../../Datos/Gobierno-y-calidad/privacidad-de-datos-personales.md)).
6. Está escrito cuándo llega la etiqueta y quién mira el resultado.

## Qué nota abrir según lo que pasó

| Situación | Nota |
|---|---|
| Hay que rehacer un modelo y no da igual | [Reproducibilidad de modelos](reproducibilidad-de-modelos.md) |
| Hay una versión nueva y hay que publicarla, o volver | [Registro y promoción](registro-y-promocion.md) |
| Se va a usar un modelo bajado de internet | [Registro y promoción](registro-y-promocion.md) |
| No está claro si calcular de noche o en el momento | [Modos de predicción](modos-de-prediccion.md) |
| Sonó una alerta de deriva | [Monitoreo de modelos](monitoreo-de-modelos.md) |
| Preguntan cada cuánto reentrenar | [Reentrenamiento](reentrenamiento.md) |

- [Reproducibilidad de modelos](reproducibilidad-de-modelos.md): código, datos, parámetros y entorno, y por qué fijar la semilla no alcanza.
- [Registro y promoción](registro-y-promocion.md): versiones, compuertas, sombra, canario, vuelta atrás y carga segura de un modelo ajeno.
- [Modos de predicción](modos-de-prediccion.md): por lote, en línea o sobre eventos, y la respuesta de reserva.
- [Monitoreo de modelos](monitoreo-de-modelos.md): qué mirar primero, qué dice la deriva y qué hacer mientras falta la etiqueta.
- [Reentrenamiento](reentrenamiento.md): la curva de edad contra calidad, las etiquetas que tardan y los bucles.
- [Herramientas de machine learning](herramientas-de-machine-learning.md): ficha con versiones, licencias y valores por defecto.

Shankar y otros entrevistaron a quienes hacen este trabajo y encontraron mucho de oficio: reglas agregadas
después de cada falla, versiones viejas guardadas por las dudas, alertas que se ignoran. Es un preprint con pocas
entrevistas; muestra prácticas, no cuáles funcionan mejor.
