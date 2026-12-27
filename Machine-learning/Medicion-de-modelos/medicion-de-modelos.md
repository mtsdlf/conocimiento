---
resumen: >-
  Medir un modelo es estimar, con casos que no usó para aprender, cuánto se equivoca, a quién le
  falla y qué decisión conviene tomar con su respuesta.
estado: vigente
estabilidad: estable
fuentes:
  - "Van Calster y otros, guía del grupo STRATOS sobre medidas de desempeño para IA predictiva en medicina (preprint, primera versión de diciembre de 2024), abstract y pasajes: https://arxiv.org/pdf/2412.10288"
  - "Elkan, The Foundations of Cost-Sensitive Learning (IJCAI 2001), secciones 1 y 2 y cierre: https://cseweb.ucsd.edu/~elkan/rescale.pdf"
  - "scikit-learn, Tuning the decision threshold, pasajes: https://scikit-learn.org/stable/modules/classification_threshold.html"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (secciones 1 a 4)"
aliases: [evaluación de modelos, model evaluation, métricas de modelos, desempeño de un modelo]
creado: 2026-12-26
revisado: 2026-12-27
---

# Medición de modelos

Medir un modelo es estimar, con casos que no usó para aprender, cuánto se equivoca, a quién le
falla y qué decisión conviene tomar con su respuesta.

La vertical empieza con un modelo ya ajustado y un conjunto de prueba que no vio. Cómo se separa ese
conjunto es de [generalización](../Aprendizaje/generalizacion.md). Cómo se vigila el modelo después de
desplegarlo es de [monitoreo](../Operacion-de-modelos/monitoreo-de-modelos.md). Medir la salida de un modelo
de lenguaje, que es texto y no un puntaje, es de [Evaluación en IA](../../IA/Evaluacion/evaluacion.md).

## Un modelo con 98,6 % de acierto y tres preguntas pendientes

Un caso inventado recorre la vertical. Hay 10.000 operaciones con tarjeta y 200 son fraude, el 2 %. El
modelo le pone a cada una un puntaje entre 0 y 1. Se lo ordena de mayor a menor y se mira qué pasó en
cada franja:

| Puntaje | Operaciones | Fraudes reales |
|---|---|---|
| 0,80 | 100 | 80 |
| 0,30 | 200 | 60 |
| 0,05 | 800 | 40 |
| 0,01 | 1.000 | 10 |
| cerca de 0,001 | 7.900 | 10 |

Si se avisa desde 0,5, el modelo acierta el 98,6 % de las veces. Una regla que nunca avisa acierta el 98 %.
Ese número no contesta lo que hay que decidir:

- **¿Distingue los fraudes del resto?** Se mira cuántos encuentra y cuántas alertas son falsas. Es el trabajo de las [métricas de clasificación](metricas-de-clasificacion.md).
- **¿Desde qué puntaje conviene actuar?** Depende de lo que cuesta cada error. Con una alerta falsa a 10 y un fraude perdido a 500, avisar desde 0,05 cuesta 19.200; avisar desde 0,80, 60.200. Lo desarrolla el [umbral de decisión](umbral-de-decision.md).
- **¿El puntaje es una probabilidad?** Acá sí: de las operaciones con 0,30, el 30 % fue fraude. Muchos modelos no cumplen eso, y entonces la cuenta del umbral sale mal. Es la [calibración](calibracion.md).

Son propiedades separadas. Un modelo puede ordenar muy bien los casos y dar probabilidades falsas, o dar
probabilidades correctas y no distinguir a nadie. La guía de Van Calster y otros, escrita para medicina,
usa una división parecida: distingue discriminación (ordenar), calibración, desempeño general,
clasificación y utilidad.

```mermaid
flowchart LR
  P[Conjunto de prueba] -->|da casos con respuesta a| M[Métricas]
  M -->|muestran los errores que pesa el| U[Umbral]
  C[Calibración] -->|vuelve probabilidad el puntaje que usa el| U
  U -->|convierte el puntaje en| A[Acción]
  S[Segmentos] -->|repiten la medición por grupo en| M
  I[Incertidumbre] -->|dice cuánto creerles a| M
```

## Dos dudas que acompañan a cualquier número

**¿Es una mejora o es ruido?** El conjunto de prueba es una muestra. Con otra muestra el número habría sido
otro, y con pocos casos positivos la diferencia puede ser grande. La [incertidumbre de una
métrica](incertidumbre-de-una-metrica.md) se informa al lado del número.

**¿A quién describe el promedio?** El mismo modelo puede encontrar el 96 % de los fraudes en un canal y el 72 %
en otro. La [medición por segmentos](medicion-por-segmentos.md) busca esas diferencias y explica por qué no
siempre se pueden igualar todas las métricas a la vez.

## Cuando se predice una cantidad

Demora, ventas o precio no se aciertan ni se fallan: se erran por cierta distancia. Ahí no hay matriz de
confusión. Hay que elegir si duele igual un error grande que muchos chicos, y contra qué pronóstico
ingenuo se compara. Es el tema de [error de predicción](error-de-prediccion.md).

## El orden para medir un modelo nuevo

Es criterio de la base:

1. **Escribí la decisión y sus costos** antes de mirar métricas. Si no se sabe qué se va a hacer con el puntaje, no se sabe qué error importa.
2. **Medí la línea base** con los mismos casos: la regla actual, «nunca avisar» o «lo mismo que ayer».
3. **Comprobá que la prueba se parece a producción**: misma proporción de positivos, misma definición de la etiqueta y casos posteriores a los de entrenamiento si el modelo va a predecir el futuro. Si el resultado es demasiado bueno, buscá una [fuga](../Aprendizaje/fuga-de-datos.md).
4. **Revisá la calibración** y elegí el umbral con datos de validación, no con los de prueba.
5. **Medí en prueba una vez**, en ese umbral, con intervalo y por segmento.
6. **Dejá registrado** el conjunto, el umbral y los costos junto a la versión del modelo. Después los usan la [promoción](../Operacion-de-modelos/registro-y-promocion.md) y el monitoreo.

Para quien viene de infraestructura, el paralelo es un SLO: el indicador se elige por lo que le importa al
usuario, y un promedio global puede estar en verde mientras una región está caída. La diferencia es que acá
la respuesta correcta puede tardar semanas en conocerse.

## Una buena métrica no prueba que el modelo ayude

Todo lo anterior se mide sobre casos ya pasados. Que el modelo encuentre fraudes no prueba que el
negocio pierda menos: los analistas pueden ignorar la alerta o los defraudadores cambiar. Eso se
comprueba en uso, con un [experimento](../../Producto/Medicion/experimento-ab.md) cuando se puede
(lectura de la base).

## Qué nota leer según la pregunta

- [Métricas de clasificación](metricas-de-clasificacion.md): qué cuenta cada una, por qué el acierto engaña con clases raras y la discusión entre curvas.
- [Error de predicción](error-de-prediccion.md): cuánto se equivoca un modelo que predice cantidades y por qué el porcentaje confunde.
- [Incertidumbre de una métrica](incertidumbre-de-una-metrica.md): cuántos casos hacen falta para creer una mejora.
- [Umbral de decisión](umbral-de-decision.md): del puntaje a la acción, según costos o cupo.
- [Calibración](calibracion.md): cuándo un 0,7 quiere decir 70 % y cómo se corrige.
- [Medición por segmentos](medicion-por-segmentos.md): a quién le falla y qué criterios de equidad chocan.
