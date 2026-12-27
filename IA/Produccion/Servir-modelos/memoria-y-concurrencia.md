---
resumen: >-
  Cuántos pedidos atiende a la vez un modelo propio depende de la memoria que queda libre después de
  cargar los pesos, porque cada pedido en curso guarda ahí una caché que crece con cada token.
estado: vigente
estabilidad: semi
fuentes:
  - "Austin y otros, How to Scale Your Model, capítulo de inferencia, pasajes: https://jax-ml.github.io/scaling-book/inference/"
  - "Kwon y otros, PagedAttention (SOSP 2023), secciones 1 y 4, pasajes: https://arxiv.org/abs/2309.06180"
  - "Yu y otros, Orca (OSDI 2022), pasajes: https://www.usenix.org/system/files/osdi22-yu.pdf"
  - "Agrawal y otros, Sarathi-Serve (OSDI 2024), abstract y sección 4, pasajes: https://arxiv.org/abs/2403.02310"
  - "Ainslie y otros, GQA, abstract e introducción: https://arxiv.org/abs/2305.13245"
  - "Configuración de Llama-3.1-8B-Instruct, copia de Unsloth (el repositorio de Meta pide aceptar la licencia): https://huggingface.co/unsloth/Meta-Llama-3.1-8B-Instruct/raw/main/config.json"
  - "vLLM, Optimization and Tuning, secciones de memoria, desalojo y prefill por partes: https://docs.vllm.ai/en/latest/configuration/optimization/"
  - "vLLM, Data Parallel Deployment: https://docs.vllm.ai/en/latest/serving/data_parallel_deployment/"
  - "Google Kubernetes Engine, autoescalado de inferencia, pasajes; parte interesada: https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/machine-learning/inference/autoscaling"
  - "Qin y otros, Mooncake, abstract: https://arxiv.org/abs/2407.00079"
  - "IA/.investigacion/servir-modelos-e-indice-vectorial.md (sección 1)"
aliases: [continuous batching, agrupamiento continuo, chunked prefill, prefill por partes, preemption, desalojo de pedidos, autoescalado de inferencia, límites por tokens, dimensionar GPU, KV cache sizing]
creado: 2026-12-26
revisado: 2026-12-27
---

# Memoria y concurrencia

Cuántos pedidos atiende a la vez un modelo propio depende de la memoria que queda libre después de
cargar los pesos, porque cada pedido en curso guarda ahí una caché que crece con cada token.

Se parece a una base de datos donde cada conexión reserva memoria: el límite no aparece en el
procesador, sino cuando la próxima conexión no entra.

## Los pesos se pagan una vez y la caché KV, por pedido

La memoria de la GPU se reparte entre los pesos, la [caché KV](../../Modelos/transformer.md) (*KV cache*) de los
pedidos en curso, los buffers de trabajo y lo que usa el motor. Las dos primeras se calculan a mano; las
otras se miden al arrancar.

La caché guarda dos vectores, clave y valor, por cada token, en cada capa. Según la fórmula de Austin y otros:

`bytes por token = 2 × capas × cabezas KV × dimensión de cada cabeza × bytes por número`

Las cabezas KV pueden ser menos que las de consulta. Ainslie y otros propusieron que varias cabezas de
consulta compartan una de clave y valor, y la caché se achica en esa proporción.

Con la configuración publicada de Llama-3.1-8B-Instruct: 32 capas, 8 cabezas KV, dimensión 128 y números de
2 bytes. Cada token ocupa 2 × 32 × 8 × 128 × 2 = 131.072 bytes, o 128 KiB. Un pedido de 8.192 tokens,
sumando prompt y respuesta, ocupa 1 GiB.

Los pesos son 8.030 millones de números, 14,96 GiB a 2 bytes. Falta el resto del motor; acá se
suponen 2 GiB por GPU, que no es un dato medido.

| Configuración | Libre para caché KV | Tokens | Pedidos de 8.192 | Pedidos de 2.048 |
|---|---|---|---|---|
| Una GPU de 24 GiB, pesos de 16 bits | 7,04 GiB | 57.700 | 7 | 28 |
| La misma, pesos de 8 bits | 14,52 GiB | 119.000 | 14 | 58 |
| Dos de 24 GiB con el modelo repartido | 29,04 GiB | 238.000 | 29 | 116 |

Es una cuenta de esta base. [Cuantizar](../inferencia.md) los pesos duplicó la concurrencia sin tocar la
caché, que sigue en 16 bits. Repartir el modelo la cuadruplicó, porque los pesos se pagan una vez
([paralelismo de inferencia](paralelismo-de-inferencia.md)).

Son pedidos llenos. Si casi ninguno llega al largo máximo entran más, a cambio del riesgo de
quedarse sin lugar a mitad de camino.

## Decidir en cada token quién entra al lote

El **agrupamiento continuo** (*continuous batching*) arma el lote de nuevo en cada paso del modelo, que produce
un token por pedido. El que terminó sale y otro ocupa su lugar. Lo introdujo Orca y se resume en
[Inferencia](../inferencia.md).

Orca reservaba memoria por adelantado: si el pedido declaraba un máximo de 2.000 tokens en total, entre prompt y
salida, apartaba los 2.000 lugares desde el comienzo, aunque terminara usando muchos menos. Kwon y otros
midieron en sistemas anteriores que solo entre el 20,4 % y el 38,2 % de la memoria de la caché guardaba datos
reales.

Su solución, PagedAttention, copia la memoria virtual. La caché se corta en bloques de tamaño fijo, por
ejemplo de 16 tokens, que se entregan a medida que hacen falta. Una tabla dice dónde está cada bloque. Se
desperdicia, a lo sumo, parte del último bloque de cada pedido.

## Sin bloques libres, el motor desaloja

Entregar memoria a medida que se usa es prometer más de la que hay. Si todos los pedidos crecen a la vez,
el motor saca alguno. En el diseño de Kwon y otros se desaloja el pedido entero, y primero el que llegó
último. Para retomarlo hay dos caminos:

- **Copiar** su caché a la memoria del servidor y traerla después.
- **Recalcularla**: se pasa por el modelo el prompt junto con lo ya generado, en una sola lectura.

El usuario no ve un error; ve que el texto se detiene. Por eso la falla se confunde con lentitud general. Para
confirmarla (lectura de la base):

1. Mirá el contador de desalojos. En vLLM, un motor de código abierto, es `vllm:num_preemptions`, y el log avisa «not enough KV cache space».
2. Mirá el uso de la caché KV y los pedidos en espera. Caché cerca del 100 % con desalojos es falta de memoria. Cola con caché libre apunta a otro tope, como el máximo de pedidos por lote.
3. Compará el percentil 99 con la mediana del tiempo entre tokens: el desalojo castiga a algunos.

Los remedios son bajar el máximo de pedidos simultáneos o de tokens por lote, cuantizar los pesos o repartir
el modelo entre más GPU. Bajar el máximo cambia desalojos por cola: se pierde concurrencia para tener menos cortes. Solo
desaparecen si ese máximo, multiplicado por el largo máximo de un pedido, entra en la caché (cuenta de la base).

## Un prompt largo frena a los que ya escriben

Leer un prompt de 30.000 tokens ocupa la GPU durante un paso largo, y los que están escribiendo esperan.
El **prefill por partes** corta esa lectura. Cada paso tiene un presupuesto de tokens:
primero avanza un token cada pedido que escribe, y lo que sobra se gasta en un trozo de los
prompts pendientes.

Con un presupuesto de 2.048 y 48 pedidos escribiendo, quedan 2.000 por paso. El prompt de 30.000 entra en 15
pasos, y en cada uno los 48 reciben su token (cuenta de esta base).

El presupuesto es la perilla. Según la documentación de vLLM, uno chico mejora el tiempo entre tokens y uno
grande mejora el tiempo hasta el primero. Demasiado chico desaprovecha la GPU. Agrawal y otros, que lo propusieron en
Sarathi-Serve, reportan 2,6 veces más capacidad con Mistral-7B en una GPU, contra un vLLM de 2024. Como
ese motor hoy ya lo trae, la cifra no sirve para compararlo.

## Límites en tokens, y rechazar temprano

Un tope de pedidos por minuto deja pasar a quien manda diez prompts de 100.000 tokens. Las APIs
comerciales limitan pedidos y tokens a la vez. Cada proveedor cuenta distinto los tokens leídos de caché, el
máximo de salida pedido y los intentos fallidos ([ficha](../plataformas-de-ia.md)).

Para un modelo propio, el mismo esquema va en el [gateway](../router-y-gateway-de-modelos.md) (lectura de la
base): un balde por cliente de tokens de entrada no cacheados, otro de salida y un tope de cola para todo el
servicio. Pasado el tope se rechaza con un 429 o un 503. Aceptar un pedido que va a vencer en la cola gasta GPU
en una respuesta que nadie espera. Es [degradación
controlada](../../../Arquitectura/Sistemas-distribuidos/degradacion-controlada.md).

El cliente reintenta con espera creciente y algo de azar.

## Escalar por cola, no por uso de GPU

El indicador de uso de GPU mide qué parte del tiempo estuvo activa. Con un solo pedido puede marcar casi 100 %
y todavía tener lugar para veinte (ejemplo de la base). La memoria usada tampoco alcanza en los motores que la reservan al
arrancar o no la devuelven: según Google sirve para agregar réplicas, pero no baja cuando baja el tráfico.

La guía de Google para Kubernetes recomienda dos señales: el largo de la cola, si se busca aprovechar la
GPU dentro de una latencia aceptable, y el tamaño del lote, si la latencia tiene que ser más estricta. Para la cola
sugiere empezar con un umbral de 3 a 5 e ir subiendo. Es la guía de un proveedor; no se encontró
una comparación independiente.

Una réplica nueva baja los pesos, los carga y arranca sin nada en caché. Si eso tarda más que el pico, el
autoescalado llega tarde: hace falta margen permanente, y la cola con rechazo cubre el resto (lectura de la base).

## Qué tocar primero

| Síntoma | Primer cambio | Lo que se resigna |
|---|---|---|
| Desalojos frecuentes | menos pedidos simultáneos, o pesos cuantizados | concurrencia, o algo de calidad que hay que medir |
| Cola con caché KV libre | subir el máximo de pedidos por lote | tiempo entre tokens |
| Pausas cuando entran prompts largos | bajar el presupuesto de tokens por paso | tiempo hasta el primer token |
| Cola y caché llena, sostenidas | más réplicas, o el modelo entre más GPU | dinero |

La tabla es lectura de la base. Desalojar un pedido en curso no es lo mismo que descartar un bloque
de una caché de prefijo: lo segundo solo pierde un ahorro, como se ve en [ruteo por caché de
prefijo](ruteo-por-cache-de-prefijo.md).

La guía [Optimization and Tuning](https://docs.vllm.ai/en/latest/configuration/optimization/) de vLLM
muestra estas perillas en un motor real; sus valores por defecto están en la
[ficha](../apis-de-batch-y-motores-de-inferencia.md).
