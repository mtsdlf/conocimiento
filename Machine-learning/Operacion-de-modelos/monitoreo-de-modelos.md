---
resumen: >-
  Monitorear un modelo es comprobar que recibe datos sanos, que calcula lo mismo que al entrenar y que
  sigue acertando, con señales indirectas mientras la respuesta verdadera no llega.
estado: vigente
estabilidad: semi
fuentes:
  - "Breck y otros, The ML Test Score (2017), sección V; autores de Google: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "Polyzotis y otros, Data Validation for Machine Learning (MLSys 2019), sección 4 y distancias; autores de Google: https://proceedings.mlsys.org/paper_files/paper/2019/file/928f1160e52192e3e0017fb63ab65391-Paper.pdf"
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015), sección de monitoreo: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Shankar y otros, Operationalizing Machine Learning (2022), preprint de entrevistas, partes de 4.5 y 5.1: https://arxiv.org/pdf/2209.09125"
  - "Kabakci-Zorlu y otros (IBM, 2022), preprint sobre deriva en tres conjuntos de cadena de suministro, abstract y pasajes: https://arxiv.org/pdf/2211.06239"
  - "Viquez (NannyML, vende estimación de rendimiento), 580 experimentos sobre deriva: https://huggingface.co/blog/santiviquez/data-drift-estimate-model-performance"
  - "NannyML, Performance estimation, pasajes: https://nannyml.readthedocs.io/en/stable/how_it_works/performance_estimation.html"
  - "Singh, When Drift Detectors Cry Wolf (2026), preprint con un solo conjunto de datos, pasajes: https://arxiv.org/pdf/2607.17336"
  - "Yurdakul y Naranjo, Statistical properties of the population stability index, solo abstract: https://www.risk.net/journal-of-risk-model-validation/7725371/statistical-properties-of-the-population-stability-index"
  - "Machine-learning/.investigacion/variables-y-operacion.md (secciones 6.1 a 6.3)"
aliases: [model monitoring, monitoreo de ML, deriva, drift, data drift, concept drift, deriva de concepto, deriva de datos, PSI, population stability index, sesgo de predicción]
creado: 2026-12-26
revisado: 2026-12-27
---

# Monitoreo de modelos

Monitorear un modelo es comprobar que recibe datos sanos, que calcula lo mismo que al entrenar y que
sigue acertando, con señales indirectas mientras la respuesta verdadera no llega.

La latencia y los errores se miran como en cualquier servicio, con la
[observabilidad](../../DevOps/Operacion/observabilidad.md) de siempre. Acá va lo que esas medidas no ven: un modelo
que contesta a tiempo y contesta mal.

## Primero lo roto, después lo que cambió

El orden es síntesis de la base, de lo más rápido y seguro a lo más lento:

| Pregunta | Cómo se mide | Cuándo se sabe | Qué hace la alerta |
|---|---|---|---|
| ¿Llegan bien los datos? | faltantes, valores fuera de rango, tablas sin actualizar | en minutos | despierta a alguien si afecta decisiones |
| ¿Se calcula igual que al entrenar? | comparar lo servido con lo recalculado | en horas | abre un incidente |
| ¿Los puntajes tienen sentido? | promedio, proporción sobre el umbral | en horas | pide revisión |
| ¿Acierta? | métricas con la etiqueta | cuando la etiqueta madura | decide volver, corregir o reentrenar |
| ¿Cambiaron los clientes? | deriva de las variables | en días | se mira para explicar lo anterior |

Shankar y otros encontraron la misma prioridad en sus entrevistas. Los datos faltantes o corruptos causaban caídas
bruscas; los cambios lentos preocupaban menos, porque el reentrenamiento frecuente los cubría.

Las primeras dos filas necesitan que cada predicción guarde sus variables, la versión y qué se rellenó, como pide
[modos de predicción](modos-de-prediccion.md). La regla para la primera puede salir del mismo [contrato de
datos](../../Ingenieria-de-datos/Pipelines/contrato-de-datos.md) de la tabla de origen.

## La deriva dice que algo cambió, no que el modelo empeoró

**Deriva** es un cambio en los datos respecto de los del entrenamiento. Hay tres clases:

- Cambian **las entradas**: llegan clientes más jóvenes.
- Cambia **la proporción de respuestas**: abandona el 8 % en lugar del 5 %.
- Cambia **la relación** entre entradas y respuesta: dos cuotas atrasadas ya no anticipan lo mismo. Es la *deriva de
  concepto*.

> [!NOTE]
> Sin fuente todavía: un libro de texto abierto con las definiciones formales; la clasificación es la de uso corriente.

Medir las entradas no detecta la tercera. Lo muestra una simulación con un modelo de una sola variable que al entrenar
era correcto. Se compara la variable nueva contra la original con el PSI, un índice que vale 0 si las dos
distribuciones coinciden:

| Escenario | PSI de la variable | Abandono predicho | Abandono real |
|---|---|---|---|
| Sin cambios | 0,000 | 30,5 % | 30,5 % |
| Llegan otros clientes, misma relación | 0,465 | 43,9 % | 44,2 % |
| Mismos clientes, otra relación | 0,001 | 30,6 % | 49,7 % |

En el segundo caso la alarma suena fuerte y el modelo sigue prediciendo bien el total. En el tercero no suena nada y
el modelo se equivoca por 19 puntos. Es una simulación propia en Python, con semilla 7 y 20.000 casos por escenario;
la variable es normal, la probabilidad es la logística de *x* − 1, en el segundo la media pasa de 0 a 0,7 y en el
tercero la constante pasa de −1 a 0. El PSI usa diez grupos de igual tamaño. El segundo caso sale bien porque el
modelo tenía la relación correcta también para esos clientes; uno real puede fallar donde vio pocos ejemplos.

> [!IMPORTANT]
> **Cuánto pesa la deriva se discute.** Breck y otros llaman a comparar los datos de entrada «the first line of
> defense» para detectar que el mundo cambió. Un estudio de IBM sobre tres conjuntos de cadena de suministro encontró
> derivas estadísticamente significativas que «were not linked to changes in model performance during the time of our
> study». La ventana era corta. Viquez concluye, tras 580 experimentos con datos del censo de Estados Unidos, que es
> casi imposible saber si un modelo empeora mirando solo la deriva; trabaja en una empresa que vende la alternativa.
>
> La lectura de la base: alertar por datos rotos y por calidad, y usar la deriva para buscar la causa.

## Por qué las alarmas de deriva suenan de más

**Muchas comparaciones.** Con 100 variables, un nivel de 5 % y nada cambiado, se esperan 5 alarmas por control. La
probabilidad de al menos una es 1 − 0,95¹⁰⁰ = 0,994, si fueran independientes. Es el problema de las [comparaciones
múltiples](../../Datos/Estadistica/significancia.md#comparaciones-múltiples). Corregirlo baja las falsas alarmas y
también la sensibilidad.

**Muchos datos.** Una prueba estadística contesta si hay diferencia, no si importa. Polyzotis y otros alteraron 10.000 de
100 millones de valores, el 0,01 %. La prueba habría disparado «an alert 7 out of 10 times». Proponen una distancia con
umbral en unidades que se entienden: la mayor diferencia de proporción en un mismo valor. «Ningún plan cambia más de 3
puntos» se puede discutir con el negocio; un valor *p*, no.

**Pocos datos.** Singh observó falsas alarmas frecuentes del PSI por debajo de unas 200 filas, en un solo conjunto.

El PSI tiene además cortes de oficio: menos de 0,10, poco cambio; más de 0,25, actuar. Yurdakul y Naranjo advierten que
esos límites se usan «without reference to statistical type I or type II error rates». Sirven para ordenar qué mirar, no
para disparar un reentrenamiento.

## Mientras la etiqueta no llega

Si el abandono se confirma a los 60 días, la calidad de hoy se conoce en dos meses. En el medio:

1. **Comparar lo predicho con lo observado en lo que ya maduró**, por segmento. Si el modelo dice 5 % y ocurrió 8 %, algo
   pasó. Breck y otros y Sculley y otros recomiendan este *sesgo de predicción*. Los segundos avisan que un modelo
   que siempre contesta el promedio también lo pasa.
2. **Etiquetar una muestra a mano**, cuando una persona puede juzgar el caso.
3. **Usar una señal temprana**, como un reclamo o una baja de uso, si antes se comprobó que anticipa la etiqueta (lectura
   de la base).
4. **Estimar la calidad desde los puntajes.** Si el modelo está [calibrado](../Medicion-de-modelos/calibracion.md), de cien
   casos con 0,9 deberían acertar noventa. NannyML, que ofrece ese método, declara su límite: no
   funciona si cambió la relación, y sin etiquetas eso casi nunca se puede saber.

No mezcles etiquetas maduras con inmaduras. Los clientes de la semana pasada todavía figuran como «no abandonó», y el
modelo parece predecir de más. Cada métrica lleva la fecha de la predicción y espera el plazo completo. Lo desarrolla
[reentrenamiento](reentrenamiento.md).

## Cuando suena una alerta

1. **¿Cambió algo nuestro?** Un despliegue, una tabla, un proveedor. Es lo más rápido de descartar.
2. **¿Es un dato roto?** Mirá faltantes y frescura antes que distribuciones. Si lo es, pasá a una respuesta de reserva
   que no use ese dato y arreglá el origen. No reentrenes con ese período: el modelo aprendería la falla.
3. **¿Coincide lo servido con lo recalculado?** Si no, es un [desvío entre entrenar y
   servir](../Variables/variables-correctas-en-el-tiempo.md).
4. **¿Empezó con una versión nueva?** Volvé a la anterior si se cumplen las condiciones de [registro y
   promoción](registro-y-promocion.md).
5. **¿El mundo cambió?** Compará la calidad por segmento con las etiquetas que haya. Ahí la deriva ayuda: dice qué
   variable y qué grupo.
6. **Si nada de eso afecta decisiones, bajá la alerta.** Un entrevistado de Shankar y otros calcula, a ojo, que el 90
   % de las suyas no era urgente. Una alarma que siempre se ignora tapa a la que importa.

Para un primer modelo alcanzan cinco medidas (criterio de la base): faltantes por variable, edad de cada tabla, proporción
de casos sobre el umbral, proporción de respuestas de reserva y predicho contra observado con la etiqueta madura.

El monitoreo de aplicaciones con modelos de lenguaje registra otra cosa, pedidos y respuestas en texto, y está en
[observabilidad de modelos](../../IA/Produccion/observabilidad-de-modelos.md).
