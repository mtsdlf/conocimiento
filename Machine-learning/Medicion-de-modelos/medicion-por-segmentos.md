---
resumen: >-
  Medir por segmentos es repetir las métricas de un modelo en cada grupo de casos, para ver a quién
  le falla lo que el promedio da por bueno.
estado: vigente
estabilidad: estable
fuentes:
  - "Buolamwini y Gebru, Gender Shades (FAT* 2018), abstract y tablas: http://proceedings.mlr.press/v81/buolamwini18a/buolamwini18a.pdf"
  - "Larson y otros, How We Analyzed the COMPAS Recidivism Algorithm (ProPublica, 2016), resumen y cifras: https://www.propublica.org/article/how-we-analyzed-the-compas-recidivism-algorithm"
  - "Chouldechova, Fair prediction with disparate impact (2017), abstract, introducción y sección 2: https://arxiv.org/pdf/1703.00056"
  - "Kleinberg, Mullainathan y Raghavan, Inherent Trade-Offs in the Fair Determination of Risk Scores (ITCS 2017), introducción y teoremas: https://arxiv.org/pdf/1609.05807"
  - "Corbett-Davies y otros, Algorithmic decision making and the cost of fairness (KDD 2017), abstract: https://arxiv.org/pdf/1701.08230"
  - "Pleiss y otros, On Fairness and Calibration (NeurIPS 2017), abstract: https://arxiv.org/pdf/1709.02012"
  - "Hardt, Price y Srebro, Equality of Opportunity in Supervised Learning (2016), abstract: https://arxiv.org/pdf/1610.02413"
  - "McDermott y otros, A Closer Look at AUROC and AUPRC under Class Imbalance (NeurIPS 2024), introducción, secciones 4 y 5 y parte de la 3: https://arxiv.org/pdf/2401.06091"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección 4)"
aliases: [evaluación por segmentos, sliced evaluation, disaggregated evaluation, equidad algorítmica, fairness, sesgo algorítmico, algorithmic bias, equalized odds, paridad predictiva, COMPAS]
creado: 2026-12-26
revisado: 2026-12-27
---

# Medición por segmentos

Medir por segmentos es repetir las métricas de un modelo en cada grupo de casos, para ver a quién
le falla lo que el promedio da por bueno.

Un promedio pesa a cada grupo según cuántos casos tiene. Si el modelo anda bien en el grupo grande, el chico puede
andar muy mal sin mover el número. El segmento puede ser un canal, un país o una versión de la aplicación. Cuando son
personas de grupos protegidos, el tema se llama equidad algorítmica (*fairness*). La medición es la misma, aunque
cambia lo que está en juego.

## El canal que el 90 % escondía

En el [ejemplo de la vertical](medicion-de-modelos.md), avisar desde 0,05 encuentra 180 de 200 fraudes.
Separado por canal, con datos inventados:

| | Web | Aplicación | Total |
|---|---|---|---|
| Operaciones | 9.000 | 1.000 | 10.000 |
| Fraudes | 150 (1,7 %) | 50 (5 %) | 200 (2 %) |
| Fraudes encontrados | 144 | 36 | 180 |
| Exhaustividad | 96 % ± 3 | 72 % ± 12 | 90 % |
| Alertas falsas | 870 | 50 | 920 |
| Precisión | 14,2 % | 41,9 % | 16,4 % |
| Falsos positivos | 9,8 % | 5,3 % | 9,4 % |

En la aplicación se escapa más de uno de cada cuatro fraudes. Quien mire solo la precisión creerá que es el canal
donde el modelo anda mejor. Los márgenes de la exhaustividad no se superponen, así que la diferencia difícilmente sea
ruido (cuentas propias, con la aproximación de [incertidumbre de una métrica](incertidumbre-de-una-metrica.md)).

## El caso que hizo visible el problema

Buolamwini y Gebru (2018) midieron tres clasificadores comerciales de género a partir de fotos. El acierto total iba de
87,9 % a 93,7 %. En mujeres de piel oscura, el error llegaba a 34,7 %; en varones de piel clara, el máximo
fue 0,8 %.

El estudio deja dos enseñanzas de método:

- **La prueba también puede esconderlo.** Dos conjuntos de referencia del área tenían 79,6 % y 86,2 % de personas de piel clara. El grupo con más error casi no aparecía.
- **Los cortes se cruzan.** Mirar solo género o solo tono de piel muestra una parte. El error más alto estaba en la intersección.

## Cómo se arma la medición

Es una síntesis de la base:

1. **Elegí los segmentos antes de mirar resultados.** Salen de quién puede salir perjudicado, de dónde cambia el dato (canal, país, cliente nuevo) y de lo que exige la norma.
2. **Contá positivos por segmento.** Con 12 fraudes no se estima una exhaustividad. Se juntan más casos, se agrupan segmentos por una razón previa o se escribe «no se sabe».
3. **Informá lo mismo en todos**: casos, proporción de positivos, exhaustividad, precisión, tasa de falsos positivos y [calibración](calibracion.md), con su margen.
4. **Mirá el umbral que se usa de verdad**, no solo el área bajo una curva. La precisión media, además, depende de la proporción de positivos, así que no se compara entre grupos que la tienen distinta.
5. **Confirmá lo que apareció** con datos nuevos. Con veinte segmentos, alguno sale mal por azar: son [comparaciones múltiples](../../Datos/Estadistica/significancia.md#comparaciones-múltiples).
6. **Buscá la causa** antes de corregir.

Para medir equidad hace falta conocer el grupo de cada persona, aunque el modelo no lo use. Sacar esa columna
del modelo no asegura un trato parejo, porque otras variables pueden decir casi lo mismo, y no tenerla impide
medirlo. Qué se puede guardar y con qué permiso es una pregunta legal (lectura de la base).

## De la brecha a la causa

| Lo que se ve | Posible causa | Qué probar |
|---|---|---|
| Pocos ejemplos del grupo al entrenar | el modelo aprendió al resto | juntar más casos de ese grupo |
| Una variable llega vacía o distinta en ese canal | dato, no modelo | [variables](../Variables/construccion-de-variables.md) por segmento |
| Ordena bien, pero los puntajes están corridos | calibración por grupo | recalibrar con sus casos |
| La etiqueta se registra distinto | se mide otra cosa | revisar cómo se anota la respuesta |

La tabla es lectura de la base. La última fila es la más difícil de ver desde las métricas. Un modelo de
reincidencia se entrena con **arrestos**, no con delitos. Si a un grupo lo detienen más por la misma
conducta, la etiqueta ya trae esa diferencia, y ninguna métrica calculada con ella la muestra.

## Dos mediciones correctas que se contradicen

COMPAS es un puntaje de riesgo de reincidencia usado en tribunales de Estados Unidos. En 2016 ProPublica
analizó sus resultados y encontró errores desparejos:

- De los acusados negros que **no** reincidieron, el 45 % había sido marcado de mayor riesgo; de los blancos, el 23 %.
- De los acusados blancos que **sí** reincidieron, el 48 % había sido marcado de bajo riesgo; de los negros, el 28 %.

La empresa respondió que el puntaje cumplía **paridad predictiva**: a igual marca, una proporción parecida de
reincidentes en los dos grupos. Las dos cosas pueden ser ciertas a la vez.

Chouldechova (2017) lo muestra con una igualdad que une las métricas de cada grupo:

FPR = p / (1 − p) × (1 − VPP) / VPP × (1 − FNR)

FPR es la tasa de falsos positivos; p, la proporción de positivos; VPP, la precisión, y FNR, la parte de
positivos que se escapa. Si dos grupos tienen igual precisión e igual FNR pero distinta p, la FPR tiene que ser distinta.

Con números de fraude: dos países con 20 % de precisión y 90 % de exhaustividad. Donde el fraude es 2 %, se molesta al
7,3 % de los clientes legítimos. Donde es 5 %, al 18,9 %. La diferencia sale de la cuenta, sin que nadie la haya
programado.

En los datos de COMPAS, la reincidencia registrada era 51 % en acusados negros y 39 % en blancos. Kleinberg y otros
llegan a un límite parecido: calibrar dentro de cada grupo y equilibrar a la vez los puntajes de positivos y negativos
solo es posible con predicción perfecta o con la misma proporción de positivos. El límite rige también si decide una
persona.

> [!IMPORTANT]
> **Qué igualar no lo contesta una métrica.**
> - **Igualar errores.** Hardt y otros (2016) proponen que las tasas de error, o al menos la exhaustividad, sean iguales entre grupos.
> - **Conservar la calibración.** Permite que el mismo puntaje signifique lo mismo para todos. Pleiss y otros (2017) muestran que solo es compatible con igualar **una** restricción de error, y que lograrlo no es mejor que reemplazar al azar una parte de las predicciones de un clasificador que ya existía.
> - **Un umbral único.** Corbett-Davies y otros (2017) muestran que maximiza el objetivo que estudian, la seguridad pública, y deja las disparidades. Cumplir las definiciones de equidad que analizan pide umbrales distintos por grupo.
>
> La elección pesa daños sobre personas. Es ética, legal y de negocio, y le toca a quien responde por la
> decisión, no solo a quien entrena el modelo.

## Qué hacer con una brecha confirmada

Sin personas protegidas de por medio, suele alcanzar con el costo. Si en la aplicación un fraude perdido cuesta lo
mismo y las probabilidades están calibradas, el [umbral](umbral-de-decision.md) no debería cambiar: hay que mejorar
los datos o el modelo para ese canal. Bajar el umbral ahí encuentra más fraudes y agrega alertas falsas; conviene como
parche si las probabilidades salen bajas en ese segmento.

Si el modelo decide sobre personas, un umbral por grupo puede estar prohibido o ser obligatorio según el lugar y el
uso. Se consulta antes de tocarlo. El reglamento europeo, en general, está en [regulación de
IA](../../IA/Fundamentos/regulacion-de-ia.md).

En los dos casos queda como opción no usar el modelo en ese segmento: mandar esos casos a revisión manual hasta tener
evidencia. Y las métricas por segmento pasan a ser una compuerta de
[promoción](../Operacion-de-modelos/registro-y-promocion.md), para que una mejora del promedio no empeore a un grupo
sin que nadie lo vea.

> [!NOTE] Sin fuente todavía: qué criterio de equidad exige cada norma.

Que el grupo mayoritario tape una diferencia, o que el total la invierta, es pariente de la [paradoja de
Simpson](../../Datos/Estadistica/sesgos.md#paradoja-de-simpson).

Chouldechova (2017) es corto y tiene la igualdad completa. Conviene leer la sección 2 y comparar su gráfico de calibración
con el de tasas de error.
