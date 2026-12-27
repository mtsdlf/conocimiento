---
resumen: >-
  El error de predicción es la distancia entre la cantidad que un modelo anunció y la que ocurrió;
  según cómo se promedien esas distancias, se premia a un modelo distinto.
estado: vigente
estabilidad: estable
fuentes:
  - "Hyndman y Athanasopoulos, Forecasting: Principles and Practice (3.ª ed.), sección 5.8 y pasaje sobre medianas: https://otexts.com/fpp3/accuracy.html"
  - "Hyndman y Koehler, Another look at measures of forecast accuracy (2006), preprint de 2005: https://robjhyndman.com/papers/mase.pdf"
  - "scikit-learn, Metrics and scoring, secciones citadas: https://scikit-learn.org/stable/modules/model_evaluation.html"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección 1)"
aliases: [error de regresión, regression error, MAE, RMSE, MSE, MAPE, sMAPE, MASE, error absoluto medio, raíz del error cuadrático medio, métricas de regresión]
creado: 2026-12-26
revisado: 2026-12-27
---

# Error de predicción

El error de predicción es la distancia entre la cantidad que un modelo anunció y la que ocurrió;
según cómo se promedien esas distancias, se premia a un modelo distinto.

Un modelo que predice demora, ventas o precio casi nunca acierta justo. La pregunta es cuánto se aleja y qué
alejamientos duelen, y cada medida la contesta de una manera.

Estas medidas valen para cualquier modelo que predice cantidades. Cómo se vigila el error de un pronóstico período a
período, con su sesgo y su uso en el stock, está en [error de
pronóstico](../../Cadena-de-suministro-y-logistica/Planificacion/error-de-pronostico.md).

## Cinco entregas y dos respuestas correctas

Cinco entregas tardaron 2, 2, 3, 3 y 20 días. Un modelo muy simple tiene que anunciar el mismo número para todas.
¿Cuál conviene? Se comparan 3, que es la mediana (el valor del medio), y 6, que es el promedio:

| Anuncia | Errores en días | MAE | RMSE |
|---|---|---|---|
| 3 | 1, 1, 0, 0, 17 | **3,8** | 7,63 |
| 6 | 4, 4, 3, 3, 14 | 5,6 | **7,01** |

- El **MAE** (error absoluto medio) promedia los errores sin signo. Un error de 14 pesa como catorce errores de 1.
- El **RMSE** (raíz del error cuadrático medio) eleva cada error al cuadrado, promedia y saca la raíz. Un error de 14 pesa como 196 errores de 1.

El MAE elige 3 y el RMSE elige 6. No es casualidad de estos números. Según Hyndman y Athanasopoulos, «A
forecast method that minimises the MAE will lead to forecasts of the median, while minimising the RMSE
will lead to forecasts of the mean».

La diferencia se nota al sumar. Si las cinco entregas ocupan un camión, el total real fue 30 días-camión. Anunciando 3 se
planifican 15; anunciando 6, 30. El mismo libro lo dice así: «medians do not add up, whereas means do». Entonces:

- **Si el número se va a sumar** (presupuesto, capacidad, ventas por región), conviene acercarse a la media: RMSE.
- **Si importa el caso típico** y un valor extremo no debe arrastrar al resto, conviene la mediana: MAE.
- **Si quedarse corto cuesta distinto que pasarse**, no alcanza ninguna de las dos. Se predice un cuantil, por ejemplo la demora que solo se supera una de cada diez veces.

Lo que el modelo minimiza al entrenar es otra elección, la [función de
pérdida](../Aprendizaje/perdida-y-optimizacion.md). Si se entrena con error cuadrático y se evalúa con MAE, se
le pide la media y se lo juzga por la mediana (lectura de la base).

## El porcentaje no trata igual a los dos lados

El MAE y el RMSE están en la unidad de lo que se mide: días, pesos, unidades. No sirven para comparar un
producto que vende 10 con otro que vende 10.000. De ahí la tentación del **MAPE**, que divide cada error por el
valor real y promedia los porcentajes.

El problema se ve con dos casos que erran por 50:

| Real | Pronóstico | Error | Error porcentual |
|---|---|---|---|
| 100 | 150 | 50 | 50 % |
| 150 | 100 | 50 | 33 % |

La distancia es la misma y el castigo no. Además, si el pronóstico no es negativo, quedarse corto cuesta como mucho
100 %: es el caso de anunciar cero. Pasarse no tiene techo.

La consecuencia es que elegir por MAPE empuja hacia abajo. Con las cinco entregas, anunciar 2 da un
MAPE de 31 %; anunciar 3, 37 %; anunciar 6, 134 %. Gana el número más bajo de los tres, que no es la mediana ni el promedio
(cuentas de la base).

Tiene otros dos límites, según el mismo libro:

- **Valores reales en cero o cerca.** Con un cero el MAPE no está definido, y con valores chicos explota. Un producto que no vende todos los días lo vuelve inútil.
- **Escalas sin un cero con sentido.** Un error del 10 % en grados Celsius no quiere decir nada.

> [!WARNING]
> Una biblioteca puede no avisar. scikit-learn reemplaza un real igual a cero por un número minúsculo. Con
> reales 0 y 100, y pronósticos 1 y 100, devuelve 2.251.799.813.685.248 (ejecutado en la versión 1.10.0). También
> devuelve una proporción: 0,31 quiere decir 31 %.

La variante «simétrica», sMAPE, no lo arregla: sigue dividiendo por números que pueden ser casi cero.
Hyndman y Koehler recomiendan no usarla.

## Comparar contra un pronóstico ingenuo

Un MAE de 2,2 unidades no dice si el modelo es bueno. Falta la línea base. El **MASE** la trae
incorporada: divide el error del modelo por el que habría tenido, en los datos de entrenamiento, un
pronóstico ingenuo que repite el último valor.

1. Las ventas de entrenamiento fueron 10, 12, 9, 13 y 11.
2. Repetir el valor anterior habría errado por 2, 3, 4 y 2. El promedio es 2,75.
3. El modelo tiene un MAE de 2,2 sobre los datos de prueba.
4. MASE = 2,2 / 2,75 = 0,8.

Menos de 1 quiere decir que el modelo erró menos que ese ingenuo; más de 1, que erró más. Como no tiene unidad, permite
comparar series de tamaños distintos. Si hay estación, el ingenuo repite el mismo período del ciclo
anterior: el lunes pasado para predecir este lunes.

El denominador sale del entrenamiento, no de la prueba, y eso pide cuidado. Si la prueba cayó en un mes más movido, el
modelo puede dar más de 1 y aun así ganarle al ingenuo en ese mes. Conviene calcular también el MAE del ingenuo sobre
la prueba (lectura de la base).

Para datos que no son una serie, la línea base equivalente es anunciar siempre la mediana o la media del
entrenamiento, según la medida elegida.

## Lo que el promedio de errores no muestra

- **Un sesgo parejo.** Un MAE de 3 puede venir de errores para los dos lados o de un modelo que siempre se queda corto por 3. El promedio de los errores con signo lo distingue.
- **Unos pocos casos enormes.** Si el RMSE es mucho mayor que el MAE, hay errores grandes. En el ejemplo, 7,63 contra 3,8 delata a la entrega de 20 días. Antes de cambiar el modelo, mirá si ese caso es real o un dato mal cargado.
- **Un tramo entero mal predicho.** El modelo puede acertar en los pedidos chicos y fallar en los grandes. Se separa por tramo, como en [medición por segmentos](medicion-por-segmentos.md).
- **Un ganador por azar.** Una diferencia chica entre dos modelos también necesita su [margen](incertidumbre-de-una-metrica.md). Con errores muy desparejos, un solo caso puede decidir la comparación.

La lista es lectura de la base.

## Qué medida pedir

| Situación | Medida principal |
|---|---|
| Un error grande duele mucho más que varios chicos, o el resultado se suma | RMSE |
| Importa el caso típico y hay valores extremos legítimos | MAE |
| Hay que comparar series de distinto tamaño | MASE |
| Alguien exige un porcentaje, y no hay valores reales cercanos a cero | MAPE, junto a otra medida y al error con signo |

Es criterio de la base. Sea cual sea, se informa junto a la misma medida para la línea base: «MAE de 3,8 días;
repetir el valor anterior da 5,1» se entiende sin saber estadística.

> [!NOTE] Sin fuente todavía: cómo evaluar un modelo que predice una distribución completa, y no un solo número, fuera del pronóstico.

La sección 5.8 de *Forecasting: Principles and Practice* es corta, abierta y tiene las fórmulas. Conviene
fijarse en la relación entre MAE y mediana, y en los errores escalados.
