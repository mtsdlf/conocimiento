---
resumen: >-
  Reentrenar es volver a ajustar el modelo con datos más nuevos; conviene cuando se midió que envejece, con
  etiquetas ya maduras y con las mismas compuertas que cualquier versión nueva.
estado: vigente
estabilidad: semi
fuentes:
  - "Breck y otros, The ML Test Score (2017), pruebas Model 4 y Monitor 4: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "Zinkevich, Rules of ML, reglas 8 y 34: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "He y otros, Practical Lessons from Predicting Clicks on Ads at Facebook (ADKDD 2014), sección 3.2: https://research.facebook.com/file/273183074306353/practical-lessons-from-predicting-clicks-on-ads-at-facebook.pdf"
  - "Vela y otros, Temporal quality degradation in AI models (Scientific Reports, 2022), pasajes largos: https://pmc.ncbi.nlm.nih.gov/articles/PMC9270447/"
  - "Dasari, When to Retrain (2026), preprint de autor individual, abstract y pasajes: https://arxiv.org/pdf/2608.19488"
  - "Shankar y otros, Operationalizing Machine Learning (2022), preprint de entrevistas: https://arxiv.org/pdf/2209.09125"
  - "Chapelle, Modeling Delayed Feedback in Display Advertising (KDD 2014), sección 2, copia de un tercero: https://wnzhang.net/share/rtb-papers/delayed-feedback.pdf"
  - "Lakkaraju y otros, The Selective Labels Problem (KDD 2017), abstract: https://www.cs.cornell.edu/home/kleinber/kdd17-selective.pdf"
  - "Ensign y otros, Runaway Feedback Loops in Predictive Policing (FAT* 2018), abstract e introducción: https://arxiv.org/abs/1706.09847"
  - "Perdomo y otros, Performative Prediction (ICML 2020), abstract e introducción: https://arxiv.org/abs/2002.06673"
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015), bucles de realimentación: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Unity, transcripción de la llamada de resultados del primer trimestre de 2022, pasaje: https://roic.ai/quote/U/transcripts/2022-year/1-quarter"
  - "Machine-learning/.investigacion/variables-y-operacion.md (secciones 6.3 a 6.5 y 7)"
aliases: [retraining, reentrenar, model staleness, envejecimiento del modelo, delayed feedback, etiqueta demorada, etiquetas selectivas, selective labels, bucle de realimentación, feedback loop, performative prediction]
creado: 2026-12-26
revisado: 2026-12-27
---

# Reentrenamiento

Reentrenar es volver a ajustar el modelo con datos más nuevos; conviene cuando se midió que envejece, con
etiquetas ya maduras y con las mismas compuertas que cualquier versión nueva.

La pregunta «¿cada cuánto?» se suele contestar por costumbre. Shankar y otros encontraron cadencias de una hora a varios
meses, y ninguno de sus entrevistados contó un procedimiento científico para elegirla. Uno reentrenaba cada tres o cuatro
horas porque eso tardaba el proceso.

## La curva de edad contra calidad

La cadencia se puede medir con historia que ya existe. Se entrena con datos hasta un mes y se evalúa en los meses
siguientes, sin tocar el modelo:

1. Elegí varios meses de corte, no uno, para no medir un mes raro.
2. En cada corte, entrená con lo anterior y medí a 1, 2, 3… meses.
3. Promediá por edad.
4. Marcá el piso: la calidad por debajo de la cual la decisión deja de servir.

Una simulación con una relación que gira de a poco, siempre a la misma velocidad:

| Edad del modelo (meses) | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Área ROC media | 0,814 | 0,805 | 0,790 | 0,768 | 0,741 | 0,710 | 0,675 |

La edad cuenta los meses entre el último dato de entrenamiento y el mes de uso. Si la etiqueta tarda un mes en
madurar, el mes que acaba de cerrar no sirve para entrenar, y el modelo más fresco empieza con edad 2. Reentrenando
cada tres meses se lo usa con edades 2, 3 y 4, y su calidad media es el promedio de esas tres columnas:

| Cadencia | Edades en uso | Calidad media | Peor mes |
|---|---|---|---|
| Cada mes | 2 | 0,805 | 0,805 |
| Cada 2 meses | 2 y 3 | 0,798 | 0,790 |
| Cada 3 meses | 2 a 4 | 0,788 | 0,768 |
| Cada 6 meses | 2 a 7 | 0,748 | 0,675 |

Con un piso de 0,78 alcanza con reentrenar cada dos meses. Hacerlo todos los meses suma 0,007 y duplica las
promociones por revisar.

La simulación es propia, corrida con scikit-learn 1.10.0 y numpy (`default_rng(7)`). Son 14 meses de 20.000 casos, con dos
variables normales y logit = −1,5 + 1,5·(cos θ·x₁ + sen θ·x₂), donde θ crece 8 grados por mes. Es una regresión logística
entrenada con un solo mes, promediada en los siete primeros cortes. En datos reales la curva puede ser irregular: por eso se
mide.

## Lo que dicen los estudios, con su alcance

- **Facebook, clics en anuncios (2014).** Pasar de entrenar por semana a por día redujo el error alrededor de 1 %,
  medido con entropía normalizada: la pérdida logarítmica dividida por la de predecir siempre la tasa media de clics.
  Es un dominio donde aparecen avisos nuevos todos los días.
- **Vela y otros (2022).** En 128 pares de modelo y conjunto de datos, vieron degradación con el tiempo en el 91 %. Algunos
  empeoran de a poco y otros de golpe. El 91 % circula mucho y es **un** estudio, de regresión; no dice cuánto le duele a un
  negocio.
- **Dasari (2026).** Con un modelo que no se actualiza entre versiones, el calendario fijo superó a los disparadores por
  deriva o por error cuando el cambio era abrupto o gradual. Los disparadores ganaron solo cuando el cambio era
  recurrente. Si el modelo aprendía de cada caso, daba lo mismo reentrenar o no. Es un preprint de un autor, con modelo
  lineal y etiquetas inmediatas.

> [!NOTE]
> Sin fuente todavía: una comparación revisada por pares entre calendario y disparador, con datos tabulares y etiquetas que
> tardan.

> [!IMPORTANT]
> **Reentrenar más seguido no es gratis.** Vela y otros recuerdan que automatizarlo trae sus propios problemas, y que
> falta saber qué debería dispararlo. Breck y otros señalan el riesgo opuesto: un modelo que alguien reentrena a mano
> una vez por año puede quedar sin nadie que sepa repetirlo.

La combinación que propone la base es un calendario salido de la curva, más una revisión humana cuando el
[monitoreo](monitoreo-de-modelos.md) muestra pérdida de calidad. La deriva sola no alcanza para disparar.

## Una etiqueta que todavía no llegó parece un «no»

Un clic de hoy puede convertirse en compra dentro de tres semanas. Si se entrena mañana, ese ejemplo entra como «no
compró». Chapelle lo midió en publicidad: el 35 % de las conversiones ocurre en la primera hora, cerca del 50 %
después de 24 horas y el 13 % después de dos semanas. Un corte a las 24 horas anota mal cerca de la mitad de las
compras.

Esperar tampoco es gratis. En los mismos datos, las campañas nuevas sumaban el 11,3 % del tráfico a los 26 días, y un
modelo que espera 30 no las conoce. Las salidas:

- **Esperar el plazo completo** y aceptar un modelo más viejo. Es lo más simple y sirve si el mundo cambia lento.
- **Acortar la ventana y cambiar la pregunta**: «compra en 7 días». La etiqueta es correcta para esa pregunta, que debe
  seguir sirviendo a la decisión (lectura de la base).
- **Modelar la demora**, como propone Chapelle. Es más complejo.

El error a evitar es mezclar ejemplos maduros e inmaduros con la misma etiqueta.

## El modelo elige de qué va a aprender

Un banco solo sabe si paga quien recibió el crédito. De los rechazados no hay respuesta. Son las *etiquetas
selectivas*: Lakkaraju y otros muestran que lo observado no es una muestra al azar de la población. Si se reentrena
solo con aprobados, el modelo sabe cada vez menos de los que rechaza (lectura de la base).

Cuando sus decisiones cambian los datos con los que aprende, hay un **bucle de realimentación**. Ensign y otros
analizan el patrullaje policial: se mandan patrullas donde hubo detenciones, ahí se producen más detenciones y el
modelo confirma el barrio, «regardless of the true crime rate». Perdomo y otros estudian el caso general, en que la
predicción influye en lo que predice, y muestran que reentrenar converge solo bajo ciertas condiciones.

Se corta reservando casos que el modelo no decide. Sculley y otros mencionan dos maneras: algo de azar en las
decisiones, o aislar una parte de los datos de la influencia del modelo. Zinkevich propone, para un filtro, dejar
pasar un 1 % del tráfico y aprender de ahí. Avisa que se vuelve menos viable si el filtro bloquea el 95 % o más de lo
malo. Tiene un costo directo: se dejan pasar casos malos a propósito. En un filtro de correo es aceptable; en salud o
en crédito puede no serlo, y esa decisión no es solo técnica (lectura de la base).

## Qué comprobar antes de reentrenar

1. **¿Bajó la calidad o solo sonó la deriva?** Si es lo segundo, primero medí.
2. **¿Los datos nuevos están sanos?** Unity contó a sus inversores en 2022 que perdió valor de parte de sus datos de
   entrenamiento por haber incorporado datos malos de un cliente grande. Un modelo entrenado con eso aprende el error.
   Excluí ese período o [reprocesalo](../../Ingenieria-de-datos/Pipelines/reproceso-de-datos.md) antes.
3. **¿Las etiquetas maduraron?**
4. **¿Cuánta historia usar?** Más ejemplos ayudan hasta que los viejos describen otro mundo. Probá dos o tres ventanas
   con la misma prueba.
5. **¿Le gana al actual en datos recientes que ninguno de los dos vio?** Si el actual entrenó con parte de esa prueba, la
   comparación lo favorece.
6. **¿El umbral sigue valiendo?** Se recalcula y viaja con la versión.

Después sigue el camino de [registro y promoción](registro-y-promocion.md): compuertas, sombra o canario, y vuelta
atrás. Que el proceso sea automático no lo exime de poder ser vetado.

Reentrenar repite la receta con datos nuevos. Si la calidad no se recupera, hay que cambiar la receta: faltan
[variables](../Variables/variables.md) o cambió el problema.
