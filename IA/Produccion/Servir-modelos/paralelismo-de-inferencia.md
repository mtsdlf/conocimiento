---
resumen: >-
  El paralelismo de inferencia es usar varias GPU para atender un mismo modelo: repetirlo entero,
  partirlo para que entre o responda antes, o darle a cada fase de la respuesta sus propias GPU.
estado: vigente
estabilidad: semi
fuentes:
  - "vLLM, Parallelism and Scaling: https://docs.vllm.ai/en/latest/serving/parallelism_scaling/"
  - "vLLM, Data Parallel Deployment: https://docs.vllm.ai/en/latest/serving/data_parallel_deployment/"
  - "vLLM, Expert Parallel Deployment, pasajes: https://docs.vllm.ai/en/latest/serving/expert_parallel_deployment/"
  - "vLLM, Disaggregated Prefilling, pasajes: https://docs.vllm.ai/en/latest/features/disagg_prefill/"
  - "Shoeybi y otros, Megatron-LM, pasajes; trata de entrenamiento: https://arxiv.org/abs/1909.08053"
  - "Huang y otros, GPipe, pasajes; trata de entrenamiento: https://arxiv.org/abs/1811.06965"
  - "Korthikanti y otros, Reducing Activation Recomputation, introducción; trata de entrenamiento: https://arxiv.org/abs/2205.05198"
  - "Zhong y otros, DistServe (OSDI 2024), secciones 1 y 2, pasajes: https://arxiv.org/abs/2401.09670"
  - "Patel y otros, Splitwise (ISCA 2024), pasajes; autores de Microsoft: https://arxiv.org/abs/2311.18677"
  - "Li y otros, Revisiting Disaggregated Serving, abstract y conclusiones; preprint: https://arxiv.org/abs/2601.08833"
  - "Qin y otros, Mooncake, abstract; autores del servicio medido: https://arxiv.org/abs/2407.00079"
  - "Austin y otros, How to Scale Your Model, capítulo de inferencia, pasajes: https://jax-ml.github.io/scaling-book/inference/"
  - "IA/.investigacion/servir-modelos-e-indice-vectorial.md (sección 2)"
aliases: [tensor parallelism, pipeline parallelism, data parallelism, expert parallelism, paralelismo por tensor, paralelismo por etapas, prefill y decode separados, disaggregated serving, inferencia distribuida]
creado: 2026-12-26
revisado: 2026-12-27
---

# Paralelismo de inferencia

El paralelismo de inferencia es usar varias GPU para atender un mismo modelo: repetirlo entero,
partirlo para que entre o responda antes, o darle a cada fase de la respuesta sus propias GPU.

Hay dos motivos para sumar GPU, y cada uno pide un arreglo distinto. Si el modelo no entra en una, hay que
partirlo. Si entra pero no da abasto, alcanza con repetirlo. Es la diferencia entre
[particionar](../../../Arquitectura/Sistemas-distribuidos/particionado.md) una base y
[replicarla](../../../Arquitectura/Sistemas-distribuidos/replicacion.md).

## Cuatro formas de repartir el trabajo

| Forma | Qué tiene cada GPU | Qué viaja entre GPU | Para qué sirve |
|---|---|---|---|
| **Réplicas** (paralelismo de datos) | el modelo entero | nada, en un modelo denso | más pedidos a la vez |
| **Por tensor** | un pedazo de cada capa | resultados parciales, en cada capa | que entre, y responder antes |
| **Por etapas** (*pipeline*) | algunas capas completas | la salida de una etapa a la siguiente | que entre cuando un servidor no alcanza |
| **De expertos** | algunos expertos de un modelo MoE | tokens hacia el experto que les toca | servir modelos MoE grandes |

**Por tensor.** Las matrices de cada capa se cortan y cada GPU calcula su parte. Después juntan los
resultados, y recién entonces sigue la próxima capa. Todas trabajan para el mismo token, así que el token
sale antes. El precio es sincronizar muchas veces por token. Korthikanti y otros explican por qué no
escala sin fin: más partes piden más comunicación y dejan matrices chicas, menos eficientes. Por eso suele
limitarse a un grupo chico de GPU con conexión rápida.

**Por etapas.** La primera GPU corre las primeras capas y le pasa el resultado a la segunda. Se comunica poco,
así que tolera una red más lenta. Un token sigue recorriendo todas las capas en fila, y entonces no llega antes.
Mientras una etapa trabaja para un pedido, las otras esperan o atienden a otro. Con pocos pedidos, casi todo es
espera. En GPipe, que es de entrenamiento, con un solo lote chico en curso «there is effectively no pipeline
parallelism».

**De expertos.** En un modelo de [mezcla de expertos](../../Modelos/transformer.md) (MoE) cada token usa unos
pocos expertos, y se los puede poner en GPU distintas. La atención suele replicarse. Pero esas réplicas ya no son
independientes: según la documentación de vLLM, un motor de código abierto, todas tienen que sincronizar
cada pasada, aun si alguna no tiene pedidos. Si un experto recibe más tokens que otros, su GPU
atrasa al resto (lectura de la base).

## Dos GPU: partir o replicar, con números

Se toma Llama-3.1-8B a 16 bits, con 14,96 GiB de pesos, 1 GiB de [caché KV](memoria-y-concurrencia.md) (*KV
cache*) por pedido de 8.192 tokens y 2 GiB supuestos de sobrecosto por GPU.

| Dos GPU de… | Dos réplicas | Una copia partida por tensor | Ventaja de partir |
|---|---|---|---|
| 24 GiB | 7 + 7 = 14 pedidos | 29 pedidos | 2,1 veces |
| 80 GiB | 63 + 63 = 126 pedidos | 141 pedidos | 1,1 veces |

Es una cuenta de esta base sobre la memoria; no mide velocidad. Partir ahorra una copia de los pesos. Cuando
los pesos se comen casi toda la GPU, ese ahorro duplica la concurrencia. Cuando sobra lugar, casi no se nota, y
las réplicas dan algo que la copia partida no da: si una GPU se cae, la otra sigue atendiendo.

## El menor reparto que alcance, y el resto en réplicas

La guía de vLLM ordena la decisión así:

1. Si el modelo entra en una GPU, repartirlo «is probably unnecessary».
2. Si no entra en una pero sí en un servidor, se parte por tensor entre sus GPU.
3. Si no entra en un servidor, se combina: por tensor adentro de cada uno y por etapas entre servidores.

A eso esta base le suma una condición: que entre el modelo **y** la caché de la concurrencia buscada, como
muestra la primera fila de la tabla. Con el menor grado que cumpla, lo que falte de capacidad se cubre con réplicas. Al
sumarlas, cada una tiene su propia caché de prefijo, y aparece el problema del [ruteo](ruteo-por-cache-de-prefijo.md).

Dos restricciones suelen aparecer tarde:

- La cantidad de cabezas de atención tiene que ser divisible por la cantidad de partes. Un modelo de 32 cabezas no se parte por tensor entre tres GPU.
- Sin una conexión rápida entre GPU, el reparto por tensor puede salir caro. La guía sugiere compararlo con el de etapas bajo la concurrencia real.

## Separar la lectura de la escritura

Leer el prompt (*prefill*) aprovecha el cálculo; escribir la respuesta (*decode*) está limitado por la memoria. En la
misma GPU se estorban, como explica [Inferencia](../inferencia.md). Separarlas quiere decir que un grupo de GPU
lee, le pasa la caché KV por la red a otro grupo, y ese escribe.

El costo es la transferencia. Un prompt de 8.192 tokens en el ejemplo es 1 GiB; por un enlace de 200 Gb/s, que
mueve 25 GB por segundo, tarda unos 43 milisegundos (cuenta de esta base, sin sobrecostos). Patel y otros
midieron en su sistema, Splitwise, con dos máquinas, sin lotes y sobre InfiniBand: si se transfiere capa por
capa mientras se lee, la demora queda en 0,8 % del total del pedido y suma 16,5 % a la espera del segundo token.

> [!IMPORTANT]
> **Si conviene separar está en discusión, en parte porque se mide distinto.**
>
> - **A favor.** DistServe reporta hasta 7,4 veces más pedidos dentro de los objetivos de latencia. Splitwise reporta, en clústeres simulados y dimensionados por fase, hasta 1,4 veces más throughput con 20 % menos costo. Mooncake, el servicio de Moonshot descrito por sus propios autores, reporta 75 % más pedidos con cargas reales.
> - **En contra.** La documentación de vLLM, donde la función es experimental, dice «Disaggregated prefill DOES NOT improve throughput»: la recomienda para ajustar cada latencia por separado y controlar los peores casos.
> - **Depende.** Li y otros (preprint) concluyen que los beneficios «are not universal and depend on the request load and KV transfer medium». Sin una conexión rápida, separar empeora el tiempo hasta el primer token. Con lotes grandes, no separar empeora el tiempo entre tokens, porque hay desalojos.
>
> Las cifras no se contradicen del todo: DistServe cuenta pedidos que cumplen un objetivo y vLLM habla de
> throughput bruto (lectura de la base).

El paso previo más barato es el [prefill por partes](memoria-y-concurrencia.md), que ataca la misma interferencia sin
mover nada por la red. La separación se justifica si, ya ajustado eso, los dos objetivos de latencia
siguen sin cumplirse a la vez, y hay red rápida y tráfico para llenar los dos grupos (criterio de la base).

## Cuando sumar GPU no mejora nada

- **La latencia de un usuario no baja.** Se sumaron réplicas o etapas, que dan capacidad. Para responder antes hace falta partir por tensor o achicar el modelo.
- **Con más partes por tensor va más lento.** La sincronización ya pesa más que el cálculo ahorrado. Compará el tiempo entre tokens con la mitad de las partes, con el mismo tráfico.
- **Las etapas están ociosas.** Hay menos pedidos simultáneos que los necesarios para tenerlas ocupadas.
- **Las GPU de lectura están llenas y las de escritura vacías, o al revés.** La proporción quedó fija y cambió el largo de los prompts o de las respuestas.
- **Se cae una GPU y se pierde toda la copia.** Un modelo partido entre ocho deja de atender si falla una. La disponibilidad la dan las réplicas.

Son lecturas de la base a partir de los mecanismos de arriba.

El agrupamiento también se llama a veces «paralelo», pero es otra cosa: junta varios pedidos en una misma GPU. Y que un
modelo sea MoE describe su arquitectura; repartir sus expertos es una decisión de quien lo sirve.

> [!NOTE]
> Sin fuente todavía: las fuentes primarias leídas sobre reparto por tensor y por etapas son de
> entrenamiento, y no hay medición independiente del desbalance de expertos al servir. Falta leer Pope y
> otros, «Efficiently Scaling Transformer Inference».

Para decidir, alcanza con la guía [Parallelism and
Scaling](https://docs.vllm.ai/en/latest/serving/parallelism_scaling/) de vLLM. Para entender por qué las fases
se estorban, la sección 2 de [DistServe](https://arxiv.org/abs/2401.09670), leída junto a la advertencia de vLLM
y a [Li y otros](https://arxiv.org/abs/2601.08833).
