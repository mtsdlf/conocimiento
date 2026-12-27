---
resumen: >-
  Los modos de predicción son las formas de poner a responder un modelo: por lote, calculando antes y
  guardando; en línea, al recibir el pedido; o sobre eventos, a medida que llegan.
estado: vigente
estabilidad: estable
fuentes:
  - "Google, Machine Learning Crash Course, Static versus dynamic inference (proveedor): https://developers.google.com/machine-learning/crash-course/production-ml-systems/static-vs-dynamic-inference"
  - "Shankar y otros, Operationalizing Machine Learning (2022), preprint de entrevistas, sección 4.5: https://arxiv.org/pdf/2209.09125"
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015), límites de acción: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Zinkevich, Rules of ML, reglas 4 y 10: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Machine-learning/.investigacion/variables-y-operacion.md (sección 5)"
aliases: [batch inference, online inference, inferencia por lote, inferencia en línea, static inference, dynamic inference, streaming inference, servir un modelo, model serving, respuesta de reserva, fallback]
creado: 2026-12-26
revisado: 2026-12-27
---

# Modos de predicción

Los modos de predicción son las formas de poner a responder un modelo: por lote, calculando antes y
guardando; en línea, al recibir el pedido; o sobre eventos, a medida que llegan.

El mismo modelo de abandono puede calcular dos millones de puntajes cada noche o contestar de a uno cuando el cliente
llama. El modo decide qué variables se pueden usar, qué infraestructura hace falta y qué pasa cuando algo falla.

## Tres modos, según cuándo se conoce la entrada

| | Por lote | En línea | Sobre eventos |
|---|---|---|---|
| Cuándo calcula | antes, con horario | al llegar el pedido | al llegar un evento, sin nadie esperando |
| Dónde queda | en una tabla que se consulta | en la respuesta | en otro flujo o en una tabla |
| Ejemplo | a quién llamar esta semana | autorizar un pago | alertar por un sensor |
| Límite | edad de la respuesta | plazo por pedido | atraso acumulado |
| Si se cae | se sigue con lo de ayer | nadie contesta | los eventos esperan en el log |

La tabla es lectura de la base. Google llama *estática* a la primera forma y *dinámica* a la segunda.

> [!NOTE]
> Sin fuente todavía: una fuente de peso que trate la predicción sobre eventos como un tercer modo.

**Por lote** se gana algo que los otros no tienen: se pueden revisar las predicciones antes de publicarlas. Si anoche
el 40 % de los clientes salió en riesgo y lo normal es 5 %, la tabla no se publica. Según Google, los costos son la
demora de actualización, de horas o días, y los casos no calculados: el cliente que se registró hace diez minutos no
tiene puntaje.

**En línea** contesta por cualquier caso nuevo. A cambio, cada pedido paga la espera, el modelo quizás tiene que ser más
simple y el monitoreo es más exigente, según la misma fuente.

**Sobre eventos** separa a quien produce de quien calcula. Hereda lo que explica
[Eventos](../../Ingenieria-de-datos/Eventos/eventos.md): un reintento puede puntuar dos veces el mismo evento. Se
resuelve guardando el resultado con la clave del evento y la versión del modelo, para que repetir pise en lugar de
duplicar (lectura de la base).

## El plazo se gasta en buscar variables

Un pago tiene que autorizarse en 150 milisegundos. Las cifras son inventadas y muestran cómo se reparte:

| Paso | Tiempo |
|---|---|
| Red y validación | 25 ms |
| Leer 12 variables de historia | 60 ms |
| Calcular el puntaje | 10 ms |
| Aplicar umbral y reglas, registrar | 15 ms |
| Margen | 40 ms |

El modelo usa 10 de los 150. Lo que aprieta es conseguir la historia: «compras de los últimos 30 días» no se puede
sumar en el momento sobre la tabla de ventas. Hay que tenerla calculada y al día, y ahí aparece el desvío que trata
[variables correctas en el tiempo](../Variables/variables-correctas-en-el-tiempo.md).

Por eso hay un punto medio frecuente: la historia se calcula por lote cada noche y el pedido agrega lo que se sabe recién
ahora, como el monto. Es más barato que mantener todo al día. Se pierde lo que pasó desde anoche, y el entrenamiento
tiene que usar también la historia de la noche anterior (lectura de la base).

## Tres preguntas para elegir

El orden es criterio de la base:

1. **¿La entrada existe antes del pedido?** Si la decisión depende de algo que recién aparece, como el monto o el texto de
   un reclamo, por lote no alcanza.
2. **¿Cuánto puede envejecer la respuesta?** Si un puntaje de ayer lleva a la misma acción, no hace falta calcularlo hoy.
3. **¿Se pueden listar los casos?** Dos millones de clientes, sí. Todas las combinaciones de cliente, producto y precio,
   no.

Si las tres lo permiten, empezá por lote. Es una tabla más, se opera con lo que ya hay para
[pipelines](../../Ingenieria-de-datos/Pipelines/pipelines.md) y se inspecciona con SQL. Zinkevich aconseja algo parecido
para el comienzo: un primer modelo simple y la infraestructura bien hecha.

Para el que está entre lote y flujo por la frescura de los datos, la discusión de costos está en [lote o
flujo](../../Ingenieria-de-datos/Procesamiento/lote-o-flujo.md).

## La respuesta de reserva se decide antes de desplegar

Cuando el modelo no contesta a tiempo, el sistema igual hace algo. Si nadie lo eligió, lo elige una excepción. Las
opciones:

- **Un puntaje guardado**, el del último lote.
- **Una versión anterior o un modelo más simple.** Los entrevistados de Shankar y otros mantienen versiones viejas
  para eso; uno contó que pasaron a un modelo menos rentable y asumieron la pérdida. No sirve si falló una tabla que
  también usa; ahí va el puntaje guardado, una regla o no actuar.
- **Una regla.** «Montos de menos de 20 se aprueban; los demás van a revisión.»
- **No actuar.** No mostrar la sugerencia. Sirve cuando equivocarse molesta más que callar.

La elección depende de qué error cuesta más, que es la misma cuenta del [umbral de
decisión](../Medicion-de-modelos/umbral-de-decision.md). Aprobar todo durante una caída deja pasar el fraude; rechazar todo
frena las ventas. Conviene acordarlo con quien paga ese costo (lectura de la base).

Sculley y otros suman un freno para sistemas que actúan solos: un límite a la cantidad de acciones, con una alerta al
tocarlo. Un modelo que bloquea 50 cuentas por día no debería poder bloquear 5.000 sin que alguien lo vea. El límite
tiene que ser holgado para no saltar seguido.

## La caída que no se ve

Un servidor caído se nota enseguida. Una columna que no llegó y se rellenó con la mediana, no: el servicio contesta
con código 200 y a tiempo.

Un tablero con números inventados: 10.000 pedidos en una hora, 99,9 % sin error, latencia normal. En 1.800 faltó la
historia y se usó el valor de relleno. El 18 % de las decisiones salió de un cliente promedio que no existe, y ninguna
medida del servicio lo mostró.

Por eso cada respuesta registra tres cosas además del puntaje: la versión del modelo, qué variables se rellenaron y si se
usó la reserva. Con eso se arma una alerta por proporción de rellenos, que es de lo primero que mira el [monitoreo de
modelos](monitoreo-de-modelos.md).

Antes de desplegar, probá la reserva a propósito: cortá el acceso a las variables en un entorno de prueba y mirá qué
contesta el servicio. Una reserva que nunca se ejecutó puede fallar el día que hace falta (lectura de la base).

Servir un modelo de lenguaje tiene otra economía, dominada por la memoria de la GPU, y se trata en
[inferencia](../../IA/Produccion/inferencia.md).
