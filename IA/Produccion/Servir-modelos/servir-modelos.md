---
resumen: >-
  Servir modelos es operar un modelo de lenguaje en hardware propio o alquilado: decidir cuántos
  pedidos entran a la vez, cómo se reparte el modelo entre GPU y a qué réplica va cada pedido.
estado: vigente
estabilidad: estable
fuentes:
  - "Austin y otros, How to Scale Your Model, capítulo de inferencia, pasajes: https://jax-ml.github.io/scaling-book/inference/"
  - "Kwon y otros, PagedAttention (SOSP 2023), sección 4, pasajes: https://arxiv.org/abs/2309.06180"
  - "vLLM, Parallelism and Scaling: https://docs.vllm.ai/en/latest/serving/parallelism_scaling/"
  - "vLLM, Security, pasajes: https://docs.vllm.ai/en/latest/usage/security/"
  - "Srivatsa y otros, Preble, sección 1 y algoritmo E2: https://arxiv.org/abs/2407.00023"
  - "IA/.investigacion/servir-modelos-e-indice-vectorial.md"
aliases: [model serving, LLM serving autoalojado, autoalojar un modelo, self-hosted LLM, servidor de modelos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Servir modelos

Servir modelos es operar un modelo de lenguaje en hardware propio o alquilado: decidir cuántos
pedidos entran a la vez, cómo se reparte el modelo entre GPU y a qué réplica va cada pedido.

Quien usa un modelo por API compra estas decisiones ya tomadas. Quien baja un modelo de pesos
abiertos las toma, y las paga en GPU ociosas o en usuarios que esperan. Las métricas (tiempo hasta el
primer token, tiempo por token) y las dos fases de una respuesta, leer el prompt (*prefill*) y
escribir la salida (*decode*), están en [Inferencia](../inferencia.md). Acá empieza lo que viene
después: el servidor que atiende a muchos.

## Un servidor de modelos guarda estado en cada pedido

Un servicio web común atiende un pedido en milisegundos y se olvida. Un modelo de lenguaje tarda
segundos, y durante todo ese tiempo guarda en la memoria de la GPU lo que ya leyó y escribió: la
[caché KV](../../Modelos/transformer.md) (*KV cache*). Esa caché crece con cada token.

De ahí salen tres diferencias con un servicio sin estado (lectura de la base):

- **El límite suele ser la memoria.** La GPU puede tener cálculo de sobra y no poder aceptar un pedido más. Cuántos entran se calcula en [memoria y concurrencia](memoria-y-concurrencia.md).
- **Un pedido no equivale a otro.** Uno de 100 tokens y uno de 30.000 valen lo mismo en un contador de pedidos, pero el segundo ocupa cientos de veces más memoria. Los límites y el escalado se piensan en tokens y en cola.
- **Las réplicas dejan de ser intercambiables.** La que ya leyó un prompt puede reutilizar ese trabajo; las demás lo rehacen. Un balanceador que reparte parejo lo desperdicia.

## El camino de un pedido, y dónde se decide cada cosa

```mermaid
flowchart LR
  U[Pedido] -->|llega a| G[Gateway: identidad y límite de tokens]
  G -->|lo pasa a| R[Router: elige réplica]
  R -->|según prefijo y carga, a| P
  R -->|o a| B[Réplica B]
  subgraph SA[Réplica A]
    P[Planificador] -->|arma el lote de cada paso en| T[GPU 1 y 2, con partes del modelo]
  end
```

1. El [gateway](../router-y-gateway-de-modelos.md) sabe quién pide y cuánto puede gastar. Si no hay lugar, conviene rechazar acá.
2. El router elige la réplica. Pesa cuánto del prompt tiene ya leído cada una y cuánta cola arrastra: es el [ruteo por caché de prefijo](ruteo-por-cache-de-prefijo.md).
3. El planificador de la réplica decide, en cada paso, qué pedidos avanzan. Si se queda sin memoria, desaloja alguno. Lo cuenta [memoria y concurrencia](memoria-y-concurrencia.md).
4. Dentro de la réplica, el modelo ocupa una GPU o se reparte entre varias, según el [paralelismo de inferencia](paralelismo-de-inferencia.md).

## El orden para dimensionar

Las decisiones dependen unas de otras, y conviene tomarlas así (criterio de la base):

1. **Medí tu tráfico.** Hacen falta los percentiles de tokens de entrada y de salida, los pedidos por segundo en el pico y qué parte del prompt se repite.
2. **Calculá la memoria.** Pesos, más caché KV por pedido, más un margen. Eso dice si el modelo entra en una GPU y con cuántos pedidos.
3. **Elegí el menor reparto que alcance.** Si el modelo entra con la concurrencia buscada, no lo partas. La guía de vLLM, un motor de código abierto, dice que en ese caso repartirlo «is probably unnecessary».
4. **Sumá réplicas hasta cubrir el pico**, con una de más para poder perder una.
5. **Recién con varias réplicas, mirá el ruteo.** Con una sola no hay nada que elegir.
6. **Poné los límites antes de abrir el servicio.** Un cliente con prompts enormes puede vaciarle la memoria a los demás.

Una cuenta rápida muestra por qué importa el orden. Llama-3.1-8B a 16 bits ocupa 15 GiB. En una GPU de 24 GiB,
suponiendo 2 GiB para el motor, deja lugar para unos 7 pedidos de 8.192 tokens. Partido entre dos de esas GPU
atiende 29; en dos réplicas separadas, 14. Con GPU de 80 GiB la ventaja de partirlo casi desaparece. Otro modelo
del mismo tamaño puede dar otra cifra, porque la caché por token depende de su arquitectura. Las cuentas están
en [paralelismo de inferencia](paralelismo-de-inferencia.md).

## Síntomas y por dónde empezar

| Lo que se ve | Lo más probable | Dónde seguir |
|---|---|---|
| El modelo carga, pero con pocos usuarios ya hay cola | poca memoria libre para la caché KV | [memoria y concurrencia](memoria-y-concurrencia.md) |
| La latencia se dispara en el pico, sin errores | pedidos desalojados que se recalculan | [memoria y concurrencia](memoria-y-concurrencia.md) |
| El texto se traba cada tanto a mitad de la respuesta | prompts largos que frenan a los que están escribiendo | [memoria y concurrencia](memoria-y-concurrencia.md) |
| Se agregó una GPU y la respuesta de cada usuario no mejoró | se sumó una réplica o una etapa, que dan capacidad y no velocidad | [paralelismo de inferencia](paralelismo-de-inferencia.md) |
| Se agregaron réplicas y el primer token tarda más | bajó el acierto de la caché de prefijo | [ruteo por caché de prefijo](ruteo-por-cache-de-prefijo.md) |
| Una réplica saturada y las otras libres | todos los pedidos de un prefijo popular van a la misma | [ruteo por caché de prefijo](ruteo-por-cache-de-prefijo.md) |

La tabla es lectura de la base.

## Lo que el motor no protege

Un motor de inferencia es un proceso interno, no un servicio para exponer. En vLLM la clave de acceso
cubre solo algunos prefijos de ruta, y su documentación avisa: «Do not rely exclusively on --api-key
for securing access to vLLM». Conviene dejarlo en una red privada, detrás de un gateway que autentique y
publique solo las rutas necesarias (lectura de la base). La caché compartida abre además un canal
entre clientes, que se explica en [ruteo por caché de prefijo](ruteo-por-cache-de-prefijo.md).

> [!NOTE]
> Sin fuente todavía: una comparación de costo entre API y modelo propio. Sin ella, la elección se hace
> con el tráfico medido y los precios del día.

## Las notas de Servir modelos

- [Memoria y concurrencia](memoria-y-concurrencia.md): qué ocupa la GPU, cuántos pedidos entran, y qué hacer cuando no alcanza: agrupar, desalojar, partir el prefill, limitar y escalar.
- [Paralelismo de inferencia](paralelismo-de-inferencia.md): réplicas, reparto por tensor, por etapas o de expertos, y cuándo separar la lectura de la escritura.
- [Ruteo por caché de prefijo](ruteo-por-cache-de-prefijo.md): mandar cada pedido a la réplica que ya leyó su comienzo, sin saturarla ni filtrar datos.
- [Reparto de GPU](reparto-de-gpu.md): cuotas, préstamo y devolución de placas entre equipos, y cuándo partir una.
- Los valores por defecto y las versiones están en la ficha [APIs de batch y motores de inferencia](../apis-de-batch-y-motores-de-inferencia.md).

Para estudiar la vertical con números, el capítulo de inferencia de [*How to Scale Your
Model*](https://jax-ml.github.io/scaling-book/inference/) hace las cuentas de memoria y ancho de banda paso a
paso; usa TPU, pero las fórmulas valen igual para GPU.
