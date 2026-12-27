---
resumen: >-
  El ruteo por caché de prefijo manda cada pedido a la réplica que ya leyó el comienzo de su prompt,
  para no pagar esa lectura otra vez, y lo desvía cuando esa réplica está demasiado cargada.
estado: vigente
estabilidad: semi
fuentes:
  - "vLLM, diseño de Automatic Prefix Caching: https://docs.vllm.ai/en/latest/design/prefix_caching/"
  - "vLLM, Data Parallel Deployment: https://docs.vllm.ai/en/latest/serving/data_parallel_deployment/"
  - "vLLM, Metrics, pasajes: https://docs.vllm.ai/en/latest/usage/metrics/"
  - "Zheng y otros, SGLang, pasajes: https://arxiv.org/abs/2312.07104"
  - "Srivatsa y otros, Preble (ICLR, según el propio paper), sección 1 y algoritmo E2: https://arxiv.org/abs/2407.00023"
  - "llm-d, planificador del router, pasajes: https://github.com/llm-d/llm-d/blob/main/docs/architecture/router/scheduling.md"
  - "Gu y otros, Auditing Prompt Caching (ICML 2025), secciones 1 a 3: https://arxiv.org/abs/2502.07776"
  - "Song y otros, The Early Bird Catches the Leak, abstract y sección V: https://arxiv.org/abs/2409.20002"
  - "Wu y otros, PromptPeek (NDSS 2025), abstract, secciones II y V, y mitigaciones: https://www.ndss-symposium.org/wp-content/uploads/2025-1772-paper.pdf"
  - "Anthropic, Prompt caching, sección de aislamiento: https://platform.claude.com/docs/en/build-with-claude/prompt-caching"
  - "OpenAI, Prompt caching, pasajes: https://developers.openai.com/api/docs/guides/prompt-caching"
  - "IA/.investigacion/servir-modelos-e-indice-vectorial.md (sección 3)"
aliases: [prefix-aware routing, prefix caching, caché de prefijo, KV-aware routing, cache-aware routing, RadixAttention, cache salt, sal de caché]
creado: 2026-12-26
revisado: 2026-12-27
---

# Ruteo por caché de prefijo

El ruteo por caché de prefijo manda cada pedido a la réplica que ya leyó el comienzo de su prompt,
para no pagar esa lectura otra vez, y lo desvía cuando esa réplica está demasiado cargada.

Muchos pedidos empiezan igual: las mismas instrucciones, las mismas herramientas, la conversación
hasta acá. El ahorro se cuenta desde quien llama a una API en [Cache de modelos](../cache-de-modelos.md).
Acá se ve desde el servidor, donde hay varias réplicas y cada una recuerda cosas distintas.

## Los bloques se encadenan, como las capas de una imagen

Al leer un prompt, el motor deja en memoria su [caché KV](memoria-y-concurrencia.md) (*KV cache*), cortada en bloques de
tamaño fijo. Para encontrarla después, le pone a cada bloque un identificador: el hash de sus tokens junto con el
identificador del bloque anterior. Dos bloques con el mismo texto y distinto comienzo tienen
identificadores distintos.

Pasa lo mismo al construir una imagen de contenedor: si cambia una capa, se rehacen todas las que
siguen. El mecanismo entra en pocas líneas:

```python
from hashlib import sha256

def bloques(tokens, sal="", n=4):
    padre, ids = sal, []
    for i in range(0, len(tokens) - n + 1, n):  # solo bloques completos
        dato = repr((padre, tokens[i:i+n])).encode()
        padre = sha256(dato).hexdigest()
        ids.append(padre)
    return ids

def reutiliza(a, b, n=4):
    k = 0
    while k < min(len(a), len(b)) and a[k] == b[k]:
        k += 1
    return k * n

comun = list(range(10))
a, b = comun + [91, 92, 93], comun + [81, 82, 83]
reutiliza(bloques(a), bloques(b))                # 8
reutiliza(bloques([1] + a), bloques([2] + b))    # 0
reutiliza(bloques(a, "ana"), bloques(a, "beto")) # 0
```

Ejecutado en Python 3, sin bibliotecas; es un modelo del mecanismo, no el código de un motor. Muestra tres cosas:

- De diez tokens iguales se reutilizan ocho, porque solo cuentan los bloques completos.
- Un token distinto al comienzo anula todo lo que sigue. Una fecha con segundos en la primera línea del prompt alcanza.
- La sal es un texto que se mezcla en el primer hash. Con otra sal, la caché es otra aunque el texto sea el mismo. Sirve para aislar clientes.

La caché ocupa memoria que ningún pedido en curso está usando. Cuando hace falta, el motor descarta primero lo
que hace más que no se usa. La respuesta no cambia: se guarda la lectura, y el modelo escribe igual.

## Repartir parejo tira la caché y concentrar satura

Cada réplica tiene su propia caché. Un balanceador que reparte por turnos hace que todas lean todos los
prefijos. Mandar siempre el mismo prefijo a la misma réplica tiene el problema opuesto: el prefijo popular la
satura mientras las otras esperan. Es una [clave
caliente](../../../Arquitectura/Sistemas-distribuidos/particionado.md).

Una simulación propia lo pone en números. Hay 4 réplicas y 32 clientes, cada uno con un comienzo de 6.000 tokens y
500 propios por pedido. En cada réplica entran 8 comienzos. Se cuentan los tokens leídos en 40.000 pedidos:

| Tráfico | Reparto | Aciertos | Tokens leídos | Trabajo de la más cargada |
|---|---|---|---|---|
| Parejo entre clientes | por turnos | 25 % | 200 millones | 25 % |
| | fijo por cliente | 99,9 % | 20 millones | 25 % |
| | prefijo, con desvío por carga | 99,2 % | 22 millones | 25 % |
| Un cliente tiene el 40 % | por turnos | 53 % | 132 millones | 25 % |
| | fijo por cliente | 99,9 % | 20 millones | 53 % |
| | prefijo, con desvío por carga | 96 % | 29 millones | 25 % |

El desvío lee un poco más que el reparto fijo y evita que una réplica cargue con la mitad del trabajo. La
simulación (Python, semilla 7) cuenta tokens de entrada; no mide latencia ni la memoria de los pedidos en
curso. Desvía cuando la réplica con el prefijo lleva 20.000 tokens más de trabajo acumulado que la más
libre.

## Cómo elige un router que conoce las cachés

1. **Descarta** las réplicas caídas o sin lugar.
2. **Puntúa** las que quedan: cuánto del prompt tiene cada una, cuánta cola y cuántos tokens pendientes.
3. **Elige** la de mejor puntaje combinado. Si nadie tiene el prefijo, va a la menos cargada.
4. **Desvía** el pedido si la réplica con el prefijo está mucho más lenta que el resto. El prefijo popular termina copiado en varias.

Preble, un sistema de investigación, usa una regla simple para el paso 3: si los tokens ya leídos son más que los que
faltan, va a la réplica que los tiene; si no, a la de menos carga. Srivatsa y otros reportan una latencia media entre
1,5 y 14,5 veces menor que repartir por turnos sobre motores con caché propia. Sus cinco cargas
comparten entre 85 % y 97 % del prompt. Con poco texto compartido no habría casi nada que ganar
(inferencia de la base).

El router puede saber qué tiene cada réplica de dos maneras. En el modo **aproximado** recuerda qué le mandó a
cada una y supone que sigue ahí. En el **preciso**, el motor le avisa qué guarda y qué descarta. El primero es
más simple y se equivoca cuando la réplica ya descartó el bloque (lectura de la base). llm-d, un router para
Kubernetes, ofrece los dos.

## Una caché compartida delata qué escribió otro

Un acierto deja señales que se ven desde afuera. Si dos clientes comparten caché, uno puede probar un comienzo
de prompt y ver si otro ya lo mandó. Song y otros mostraron que, midiendo el tiempo hasta el primer token, se
puede reconstruir un prompt ajeno de a un token. Wu y otros lo lograron con otra señal: el orden en que llegan
las respuestas cuando el planificador atiende primero al prefijo más largo, como el de SGLang, otro motor
abierto. Disimular la latencia no alcanza (lectura de la base).

Gu y otros auditaron APIs comerciales en 2024 y detectaron caché compartida entre todos los usuarios en
siete proveedores. Les avisaron, y al menos cinco hicieron cambios. En la documentación leída el 2026-12-26,
Anthropic y OpenAI dicen que no comparten caché entre organizaciones.

Eso no separa a los usuarios de **tu** aplicación: todos entran con tu misma organización (lectura de la base).

| Defensa | Qué logra | Qué cuesta |
|---|---|---|
| Una sal por cliente en el hash | solo reutiliza quien tiene la misma sal | cada cliente paga su primera lectura, aun de lo común |
| Compartir solo de a varios tokens | en la simulación de Song y otros, exigir 4 bajó la recuperación de 91,5 % a 49,0 % | el canal sigue abierto |
| No compartir nada | cierra el canal | se pierde todo el ahorro |

La sal la pone el gateway a partir de la identidad autenticada, nunca el cliente, y un pedido sin sal se
rechaza (criterio de la base). Si no, el caso olvidado vuelve a compartir. Cuánto aislar es la misma decisión
que en cualquier sistema [multi-tenant](../../../Arquitectura/Sistemas-distribuidos/multi-tenancy.md).

## Si el acierto es bajo

Se mide en tokens y por réplica: los reutilizados sobre los consultados. En vLLM son
`vllm:prefix_cache_hits` y `vllm:prefix_cache_queries`. Después (lectura de la base):

- **Bajo en todas, aun con una sola réplica.** Algo cambia al comienzo del prompt: una fecha, un identificador, herramientas en otro orden. Mové lo variable al final.
- **Alto con una réplica y bajo con varias.** El balanceador no mira prefijos.
- **Cae cuando sube el tráfico.** Los pedidos en curso ocupan la memoria y desalojan prefijos. Es falta de [memoria](memoria-y-concurrencia.md); el ruteo no lo arregla.
- **Cae unos minutos después de escalar o desplegar.** Las réplicas nuevas arrancan vacías. Conviene renovarlas de a una. Antes de apagar una, sacala del router y esperá a que termine sus respuestas, con un tope de tiempo.
- **Alto, pero el primer token tarda.** Mirá la cola por réplica: si una tiene mucha más que las otras, falta el desvío por carga.

## Cuándo alcanza con menos

Con una sola réplica no hay ruteo que hacer. Si lo único común es un texto corto, igual para todos, cada
réplica lo lee una vez y repartir parejo funciona. Si lo que se repite es la conversación de cada usuario,
fijar la sesión a una réplica captura casi todo el ahorro; pierde cuando varios usuarios comparten
documentos o cuando una sesión pesa mucho (lectura de la base).

El [router de modelos](../router-y-gateway-de-modelos.md) decide otra cosa: qué modelo contesta. Y la caché
semántica devuelve una respuesta guardada; la de prefijo solo ahorra la lectura.

El [documento de diseño](https://docs.vllm.ai/en/latest/design/prefix_caching/) de vLLM sigue el mecanismo con un
ejemplo bloque por bloque. Para el modelo de amenaza, la sección 3 de [Gu y otros](https://arxiv.org/abs/2502.07776).
