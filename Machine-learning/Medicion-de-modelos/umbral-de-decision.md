---
resumen: >-
  El umbral de decisión es el puntaje desde el que se actúa; lo fijan los costos de equivocarse o la
  capacidad para atender casos, y se puede cambiar sin volver a entrenar el modelo.
estado: vigente
estabilidad: estable
fuentes:
  - "Elkan, The Foundations of Cost-Sensitive Learning (IJCAI 2001), secciones 1 y 2 y cierre: https://cseweb.ucsd.edu/~elkan/rescale.pdf"
  - "scikit-learn, Tuning the decision threshold, pasajes: https://scikit-learn.org/stable/modules/classification_threshold.html"
  - "van den Goorbergh y otros, The harm of class imbalance corrections for risk prediction models (2022), abstract e introducción: https://arxiv.org/pdf/2202.09101"
  - "Van Calster y otros, guía del grupo STRATOS sobre medidas de desempeño para IA predictiva en medicina (preprint, primera versión de diciembre de 2024), abstract y pasajes: https://arxiv.org/pdf/2412.10288"
  - "McDermott y otros, A Closer Look at AUROC and AUPRC under Class Imbalance (NeurIPS 2024), introducción, secciones 4 y 5 y parte de la 3: https://arxiv.org/pdf/2401.06091"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección 2)"
aliases: [umbral, threshold, decision threshold, punto de corte, cutoff, cost-sensitive learning, matriz de costos, beneficio neto, net benefit, decision curve analysis, rebalanceo de clases, SMOTE]
creado: 2026-12-26
revisado: 2026-12-27
---

# Umbral de decisión

El umbral de decisión es el puntaje desde el que se actúa; lo fijan los costos de equivocarse o la
capacidad para atender casos, y se puede cambiar sin volver a entrenar el modelo.

Un modelo dice que una operación tiene 5 % de probabilidad de ser fraude. Lo más probable es que sea
legítima, y aun así puede convenir revisarla. La documentación de scikit-learn, una biblioteca de Python, separa los dos
problemas: estimar la probabilidad es estadística; qué hacer con ella es una decisión. Muchas
herramientas los juntan y cortan en 0,5, un valor que supone que los dos errores cuestan lo mismo.

## El corte sale de comparar dos costos esperados

Para una operación con probabilidad de fraude *p*:

- Si se **avisa** y era legítima, se paga el costo de una alerta falsa, C_FP. Eso pasa con probabilidad 1 − p.
- Si **no se avisa** y era fraude, se paga el costo del fraude, C_FN. Eso pasa con probabilidad p.

Conviene avisar cuando (1 − p) × C_FP es menor o igual que p × C_FN. Despejando:

p* = C_FP / (C_FP + C_FN)

Es el caso simple de la fórmula de Elkan (2001), con costo cero para los aciertos. Si revisar una alerta falsa cuesta
10 y un fraude perdido 500, p* = 10/510, cerca de 0,02. **Conviene avisar desde 2 %**, no desde 50 %. Si los dos
errores costaran igual, daría 0,5.

Solo importa la relación entre costos. Con 20 y 1.000 el umbral es el mismo, así que alcanza con una
estimación gruesa: «perder uno cuesta como cincuenta revisiones».

## La cuenta sobre las 10.000 operaciones

Con las franjas del [ejemplo de la vertical](medicion-de-modelos.md), que tienen 200 fraudes:

| Avisa desde | Alertas falsas | Fraudes perdidos | Costo total |
|---|---|---|---|
| nunca | 0 | 200 | 100.000 |
| 0,80 | 20 | 120 | 60.200 |
| 0,30 | 160 | 60 | 31.600 |
| **0,05** | 920 | 20 | **19.200** |
| 0,01 | 1.910 | 10 | 24.100 |
| siempre | 9.800 | 0 | 98.000 |

(Cuentas propias, verificadas con un script en Python.) El mínimo coincide con la fórmula: el corte de 0,02 deja
adentro la franja de 0,05 y afuera la de 0,01. El umbral más barato tiene 90,6 % de acierto y el de 0,80 tiene 98,6 %.
Quien elija por acierto paga el triple.

## Escribir los costos sin contradecirse

Elkan advierte un error común: medir cada costo contra una referencia distinta. Muestra que la matriz publicada con
un conjunto de datos de créditos muy usado es incoherente por eso. Aconseja anotar **qué cambia en la caja en cada
uno de los cuatro casos**, partiendo siempre del estado anterior a la decisión.

Tres detalles cambian la cuenta:

- **Acertar también puede costar.** Si revisar cuesta 10 aunque sea fraude, la fórmula completa resta ese costo: p* = (C_FP − C_VN) / (C_FP − C_VN + C_FN − C_VP). Con 10, 0, 500 y 10, da 10/500 = 0,02. Acá casi no cambia; si la revisión fuera cara respecto del fraude, sí.
- **El costo puede depender del caso.** Un fraude de 50 no vale una revisión que vale uno de 5.000. Entonces el umbral se calcula por operación, con su monto. Elkan usa justamente ese ejemplo: «it can be rational not to approve a large credit card transaction even if the transaction is most likely legitimate».
- **No todo costo es dinero.** Puede ser tiempo, un cliente que se va o un daño a una persona. Ponerlo en números obliga a discutirlo; no lo vuelve objetivo.

## Cuando manda el cupo

Si el equipo revisa 300 operaciones por tanda, el umbral lo pone la capacidad: se ordena por puntaje
y se toman las primeras 300. En el ejemplo se encuentran 140 fraudes, con 46,7 % de precisión.
La medida que sirve es la precisión en los primeros k casos.

La tabla además dice cuánto vale ampliar el cupo. Pasar de 300 a 1.100 revisiones baja el costo de 31.600 a
19.200, con las alertas falsas ya contadas. Esos 12.400 son el tope de lo que conviene pagar por sumar la
capacidad (lectura de la base).

Un cupo por orden y un umbral fijo se comportan distinto cuando algo cambia. En un ataque de fraude, el
umbral fijo dispara más alertas y puede tapar al equipo; el cupo mantiene la carga y deja pasar casos. Es la misma
elección que en una cola con límite. Conviene decidir antes qué se descarta y avisar cuando eso pasa.

Entre actuar y no actuar puede haber una zona intermedia: bloquear desde un puntaje alto, pedir
verificación en el medio y dejar pasar abajo. Son dos umbrales, cada uno con sus costos.

## Sin costos acordados, probar un rango

La medicina usa el **beneficio neto**. Da un punto por cada positivo encontrado y resta los falsos positivos con un peso que
sale del umbral. Si alguien acepta actuar desde 10 %, está diciendo que tolera hasta nueve acciones
innecesarias por cada acertada. Van Calster y otros recomiendan graficarlo para un rango de umbrales razonables y
compararlo con «actuar sobre todos» y «sobre nadie».

Si el modelo no supera a esas dos opciones en el rango que interesa, no ayuda a decidir, aunque su
área ROC sea buena.

## Rebalancear los datos no reemplaza al umbral

Ante pocos positivos, es común duplicarlos o descartar negativos hasta emparejar las clases.
En regresión logística, van den Goorbergh y otros (2022) encontraron que esas correcciones llevaron a sobreestimar mucho la
probabilidad de la clase rara, «but not to better discrimination»: no ordenaron mejor los casos. El
efecto buscado se conseguía moviendo el umbral.

El estudio simula solo regresión logística, con y sin penalización. Para otros modelos hay que medirlo. Descartar
negativos también se hace para entrenar más rápido; en ese caso hay que [corregir las probabilidades](calibracion.md)
antes de aplicar la fórmula.

## Cómo se arruina un umbral bien elegido

- **El puntaje no es una probabilidad.** Si el modelo dice 0,72 donde el fraude es 5 %, cortar en 0,02 avisa por todo. Se comprueba con la [calibración](calibracion.md). La alternativa es buscar el corte más barato directamente sobre datos de validación.
- **Se eligió mirando la prueba.** El umbral se ajustó a esos casos y el costo informado queda optimista. Se elige con validación o validación cruzada, y se mide después en la [prueba](../Aprendizaje/generalizacion.md).
- **Hay muy pocos positivos para elegirlo.** El mínimo salta de un corte a otro al cambiar la muestra. Se repite la elección con [*bootstrap*](incertidumbre-de-una-metrica.md); si baila mucho, es preferible el umbral de la fórmula con probabilidades calibradas.
- **Cambió la proporción de positivos.** Las probabilidades quedan corridas y hay que recalibrar. El corte de la fórmula, en cambio, depende solo de los costos.
- **Cambiaron los costos.** Subió el monto medio del fraude o se abarató revisar: se recalcula p*, sin reentrenar. Se publica como versión nueva, con los mismos pesos y otro umbral, y pasa por las compuertas de [registro y promoción](../Operacion-de-modelos/registro-y-promocion.md).
- **Se cambió el modelo y se dejó el umbral.** Dos versiones pueden ordenar igual y usar escalas distintas. El umbral es parte de la versión, igual que los pesos.

La lista mezcla advertencias de Elkan y de scikit-learn con lectura de la base.

Elkan (2001) tiene seis páginas. La sección 1 alcanza para armar la matriz de costos: conviene fijarse en
la crítica a la matriz de créditos.
