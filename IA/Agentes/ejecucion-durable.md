---
resumen: >-
  La ejecución durable guarda en un historial persistente cada paso que un flujo termina, para que otro
  proceso pueda seguir después de una caída sin volver a ejecutar los pasos anotados; hacia un servicio externo,
  no repetir el efecto depende además de que ese servicio descarte duplicados.
estado: vigente
estabilidad: semi
fuentes:
  - "Temporal, Workflow Definition, sección de determinismo: https://docs.temporal.io/workflow-definition"
  - "Temporal, Activity Definition, pasajes sobre idempotencia: https://docs.temporal.io/activity-definition"
  - "Temporal, Versioning en Python, pasajes: https://docs.temporal.io/develop/python/workflows/versioning"
  - "Temporal, límites del historial: https://docs.temporal.io/workflow-execution/limits"
  - "Microsoft, Durable Task, restricciones de código y eventos externos, pasajes: https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-code-constraints"
  - "AWS Step Functions, tipos de flujo y espera con token de tarea, pasajes: https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html y https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html"
  - "LangGraph, Interrupts, pasajes: https://docs.langchain.com/oss/python/langgraph/interrupts"
  - "Burckhardt y otros, Durable Functions: Semantics for Stateful Serverless (OOPSLA 2021), pasajes; hay autores de Microsoft: https://arxiv.org/abs/2103.00033"
  - "Zhang y otros, Beldi (OSDI 2020), pasajes: https://www.usenix.org/system/files/osdi20-zhang_haoran.pdf"
  - "Vanlightly, The Durable Function Tree, parte 2 (2025), pasajes: https://jack-vanlightly.com/blog/2025/12/4/the-durable-function-tree-part-2"
  - "Anthropic, modo automático por defecto (parte interesada), pasajes: https://claude.com/blog/auto-mode-default-in-claude-code"
  - "Anthropic, Claude Code auto mode (parte interesada), pasajes: https://www.anthropic.com/engineering/claude-code-auto-mode"
  - "Stripe, Idempotent requests, pasaje: https://docs.stripe.com/api/idempotent_requests"
  - "IA/.investigacion/simulaciones.md (reembolsos)"
  - "IA/.investigacion/agentes-identidad-y-regulacion.md (sección 1)"
aliases: [durable execution, workflow durable, flujo durable, replay, repetición determinista, reanudar un agente, aprobación humana, human-in-the-loop]
creado: 2026-12-26
revisado: 2026-12-27
---

# Ejecución durable

La ejecución durable guarda en un historial persistente cada paso que un flujo termina, para que otro
proceso pueda seguir después de una caída sin volver a ejecutar los pasos anotados; hacia un servicio externo,
no repetir el efecto depende además de que ese servicio descarte duplicados.

Un [agente](agente.md) de varios pasos vive en un proceso, y el proceso puede morir a la mitad, por ejemplo en
un despliegue. Si el estado estaba solo en memoria, hay que empezar de cero y quizá repetir un cobro.

## El historial reemplaza a la memoria del proceso

Se parece al registro de escritura anticipada (WAL) de una base de datos (comparación de la base). El código
se separa en dos partes:

- **El flujo** decide el orden de los pasos. No toca el mundo exterior.
- **Los pasos** hacen lo que puede fallar o variar: llamar al modelo, consultar una base, cobrar.

En los motores que repiten el historial, la recuperación es así:

1. Cada vez que un paso termina, el motor graba su resultado.
2. El proceso muere. Otro toma el flujo y ejecuta su código **desde el principio**.
3. Al llegar a un paso ya grabado, no lo ejecuta: devuelve el resultado guardado.
4. En el primer paso sin resultado, vuelve a trabajar de verdad.

Para que funcione, el código del flujo tiene que tomar el mismo camino en cada repetición. Temporal, uno
de estos motores, manda poner en los pasos las llamadas a modelos y a APIs. La hora actual y los números al
azar tampoco se leen directo en el flujo.

Un modelo no responde igual dos veces, pero eso no rompe la repetición. Su respuesta queda grabada como
resultado de un paso, y las ramas que dependieron de ella se reproducen iguales (lectura de la base).

## Un reembolso que se cae en el peor momento

El historial, en una tabla. Si la inserción no se confirma, la caída se lleva también lo anotado:

```python
import json, sqlite3
# isolation_level=None: cada INSERT se confirma solo
db = sqlite3.connect("historial.db", isolation_level=None)
db.execute("""CREATE TABLE IF NOT EXISTS historial
  (flujo, paso, resultado, PRIMARY KEY (flujo, paso))""")

def paso(flujo, nombre, accion):
    fila = db.execute("SELECT resultado FROM historial WHERE flujo=? AND paso=?",
                      (flujo, nombre)).fetchone()
    if fila:
        return json.loads(fila[0])            # ya se hizo: devuelve lo grabado
    resultado = accion(f"{flujo}/{nombre}")   # la clave es igual en cada reintento
    # si el proceso muere acá, el efecto ocurrió y nadie lo anotó
    db.execute("INSERT INTO historial VALUES (?,?,?)",
               (flujo, nombre, json.dumps(resultado)))
    return resultado
```

El flujo tiene dos pasos: el modelo decide un monto y el sistema lo reembolsa. Se corrió con Python y SQLite,
matando el flujo en la línea comentada y retomándolo:

| Variante | Llamadas al modelo | Reembolsos hechos |
|---|---|---|
| El servicio de pagos no mira la clave | 1 | 100 y 100: duplicado |
| El servicio descarta claves repetidas | 1 | uno solo, de 80 |
| No se graba la respuesta del modelo y la clave incluye el monto | 2 | 100 y 80: dos distintos |

Es una simulación propia, con montos al azar y pagos de mentira. En las dos primeras
filas, el historial evitó volver a llamar al modelo. No evitó el reembolso doble de la primera: la caída fue
entre el efecto y la anotación.

## «Exactamente una vez» vale adentro del motor

La tercera fila muestra una trampa propia de los modelos. Burckhardt y otros (2021) advierten que la
idempotencia no alcanza cuando hay no determinismo: si el reintento produce efectos distintos, «the
effects of both executions remain, instead of being deduplicated». De ahí sale una regla (lectura de la
base): grabar la decisión del modelo **antes** de actuar, y armar la clave con el flujo, el paso y el
número de vuelta si el paso se repite, nunca con el contenido que generó el modelo.

> [!IMPORTANT]
> **Los proveedores no usan igual «exactamente una vez».**
> - AWS dice que en sus flujos estándar los pasos «are never run more than once, unless you have specified Retry behavior», y los recomienda para procesar pagos.
> - Temporal promete que el paso «will be observed as completed exactly once», y aclara que puede ejecutarse varias veces.
> - Burckhardt y otros sostienen que en general no se puede garantizar, porque la recuperación puede repetir «an irrevocable effect on an external service».
> - Beldi (Zhang y otros, 2020) la promete, registrando y ejecutando de forma atómica sobre su propio almacenamiento.
>
> Lectura de la base: son compatibles si se pregunta dónde. Vale para lo que el motor registra en una misma
> operación atómica. Hacia un correo, un cobro o una API ajena se tiene «al menos una vez», más la
> deduplicación que haga el destino.

Esa deduplicación la da una [clave de idempotencia](../../Arquitectura/Sistemas-distribuidos/clave-de-idempotencia.md),
y la hace cumplir el servicio llamado mientras conserve la clave: Stripe, por ejemplo, puede borrarla a partir de las 24
horas. Si el reintento puede llegar después, o el destino no acepta claves, se le consulta antes si la operación ya
existe. Si tampoco se puede, queda arriesgar un duplicado o una omisión, o preguntarle a una persona.

## Esperar una aprobación sin ocupar un proceso

Una aprobación humana puede tardar tres días. Un motor durable guarda el estado, libera el proceso y sigue
cuando llega la respuesta. Cuatro cuidados (lectura de la base):

- **Ponerle vencimiento**, con rechazar como resultado por defecto. Sin él, un aviso perdido deja el flujo esperando para siempre.
- **Ejecutar lo que se aprobó.** Se guardan la acción y sus argumentos, y se ejecutan esos. Si el modelo los vuelve a generar, la persona aprobó otra cosa.
- **Volver a comprobar permisos y estado al reanudar.** El pedido pudo cancelarse, y el token de acceso del usuario venció. Se consigue otro, nunca con la cuenta del agente ([identidad delegada](identidad-delegada.md)).
- **Pedir pocas.** Una persona que aprueba en serie deja de mirar.

Sobre lo último hay una medición de parte interesada: Anthropic, que ofrece un clasificador para reemplazar esas
aprobaciones. En su experimento con 1.053 evaluadores pagos, la revisión humana frenó 13,6 % de los comandos
peligrosos y el clasificador, 89 %. Tras 50 pedidos o más, el freno humano bajó de cerca de 17 % a cerca de 5 %.
Los evaluadores no trabajaban en proyectos propios, y no se encontró una réplica independiente. Un texto
anterior de la empresa reconoce que el clasificador dejó pasar 17 % de 52 acciones reales que excedían lo
pedido.

## Repetir el flujo entero o solo una parte

| Diseño | Qué se vuelve a ejecutar | Qué le pide al código |
|---|---|---|
| Repetición del historial | el código del flujo, con los pasos grabados | que sea determinista |
| Reinicio del nodo | el nodo interrumpido, desde su primera línea | que lo anterior a la pausa se pueda repetir |

LangGraph es del segundo tipo: al reanudar, «restarts the entire node from the beginning». Un correo enviado
antes de la pausa, en el mismo nodo, sale otra vez. Se evita poniendo el efecto en un nodo propio, aunque
un reintento de ese nodo todavía puede repetirlo.

## Desplegar con flujos en vuelo

Si la versión nueva agrega, quita o reordena pasos, la repetición no coincide con el historial y el motor corta
con un error de no determinismo. Hay dos salidas:

- **Fijar la versión**: cada flujo termina con el código con que empezó. Las versiones viejas siguen vivas hasta vaciarse.
- **Parchear**: el código pregunta si el flujo es anterior al cambio y toma la rama vieja o la nueva. La rama vieja se borra solo cuando no quedan flujos abiertos que la usen; si se borra antes, esos flujos fallan al repetirse.

Cambiar el texto del prompt es distinto. En Temporal, los argumentos de un paso no se comparan al repetir, así
que no hay error; el prompt nuevo afecta solo a lo que todavía no corrió (lectura de la base). Antes de
desplegar conviene repetir historiales reales.

## Qué mirar cuando algo sale mal

| Síntoma | Causa probable | Qué revisar |
|---|---|---|
| Error de no determinismo tras un despliegue | cambió el orden de los pasos | el historial contra el código nuevo |
| Una acción ocurrió dos veces | caída entre el efecto y su registro | si el destino recibió y respetó la clave |
| El flujo no avanza | se perdió el aviso que esperaba | si hay vencimiento y quién debía avisar |
| El historial llega a su tope | contextos completos en entradas y salidas | guardar una referencia al texto, no el texto |

Es lectura de la base, salvo el primer renglón.

## Cuándo alcanza con reintentar

Conviene un motor durable si la tarea dura de minutos a días, produce efectos o espera a personas. Cuesta
restricciones en el código, versiones simultáneas y un servicio más. Si los pasos solo leen y rehacerlos es
barato, alcanza con reintentar (lectura de la base). Vanlightly llama «curse of determinism» a las restricciones
en el código, pero concede que sin resultados guardados toda la secuencia de efectos tendría que ser
idempotente.

La [memoria](../Contexto/memoria.md) guarda lo que vuelve a la ventana del modelo; el historial es para el
motor. La [saga](../../Arquitectura/Sistemas-distribuidos/saga.md) define cómo compensar lo hecho si un paso
posterior falla, y un motor durable puede ejecutarla. El
[outbox](../../Arquitectura/Sistemas-distribuidos/outbox.md) publica un evento junto con una escritura local.

> [!NOTE]
> Sin fuente todavía: un estudio independiente sobre fallas de motores durables en producción o sobre su uso con agentes.

Para seguir, la documentación de Temporal: [determinismo](https://docs.temporal.io/workflow-definition) e
[idempotencia](https://docs.temporal.io/activity-definition), donde la garantía habla de lo que se observa.
