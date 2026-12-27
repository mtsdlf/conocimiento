# Investigación: IA/Produccion/Servir-modelos e IA/Contexto/indice-vectorial

Fecha: 2026-12-26. Ángulo: memoria y concurrencia, paralelismo de inferencia, ruteo por caché de prefijo, índice vectorial.

**Marcas.** [L] sección citada entera. [F] fragmentos del texto completo (abstract + pasajes buscados en el PDF o la página); es lo más frecuente y no equivale a haber leído el paper. [M] abstract o metadatos. [S] resumen secundario o extracto de buscador. Las frases entre comillas se copiaron del texto descargado, salvo donde dice lo contrario; del PDF se unieron los cortes de línea y de palabra.
**Puntaje** A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1 a 3).

**Ya cubierto, no repetir** (`Produccion/inferencia.md`, `cache-de-modelos.md`, ficha de motores, `Contexto/recuperacion.md`, `Modelos/transformer.md`): prefill/decode y por qué decode está limitado por memoria, TTFT/TPOT/goodput/MBU, cuantización, especulativa, batching continuo (Orca, en un párrafo), PagedAttention (un párrafo), DistServe (un párrafo), prompt cache y orden del prompt, MoE como arquitectura, router entre modelos, BM25/denso/reranking/chunking. Lo de abajo es lo que falta. Las notas nuevas deberían enlazar y no redefinir.

---

## 0. Árbol y discrepancias (leer primero)

- **El árbol aguanta**, con dos ajustes. (1) "memoria-y-concurrencia" tiene que incluir la planificación (agrupamiento continuo, desalojo, prefill por partes): el número de pedidos que entran no sale solo de la memoria. (2) "Límites por tokens y escalado" no tiene casa clara; propongo que viva en memoria-y-concurrencia (es la respuesta a "¿qué hago cuando no alcanza?").
- **Separar fases**: DistServe y Splitwise reportan mejoras; la documentación de vLLM dice que "Disaggregated prefill DOES NOT improve throughput" y la marca experimental; Li et al. (preprint 2025) dicen que el beneficio "are not universal". Splitwise sí reporta más throughput, pero a nivel de clúster con hardware elegido por fase. Presentar las tres.
- **Jerarquía de HNSW**: el paper original la presenta como clave para el escalado; Munyampirwa et al. (preprint/2025) no encuentran beneficio en alta dimensión.
- **`max_tokens` y límites**: Anthropic dice que un `max_tokens` alto "has no rate limit downside"; OpenAI, que "An output limit that’s too high can cause rate limit errors". No generalizar entre proveedores.
- **Escalado**: GKE recomienda cola o tamaño de lote, no uso de GPU.

---

## 1. memoria-y-concurrencia

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Austin et al., "How to Scale Your Model", cap. inference — https://jax-ml.github.io/scaling-book/inference/ | secundaria, libro abierto de practicantes (Google DeepMind); usa TPU | 3/3/3/3 | [F] |
| Kwon et al., PagedAttention, SOSP 2023 — https://arxiv.org/abs/2309.06180 | primaria | 3/3/3/3 | [F] §4 |
| Yu et al., Orca, OSDI 2022 — https://www.usenix.org/system/files/osdi22-yu.pdf | primaria | 3/3/2/3 | [F] |
| Agrawal et al., Sarathi-Serve, OSDI 2024 — https://arxiv.org/abs/2403.02310 | primaria | 3/3/3/3 | [F] §4 |
| Ainslie et al., GQA — https://arxiv.org/abs/2305.13245 | primaria | 3/2/2/2 | [M] + intro |
| vLLM, Optimization and Tuning — https://docs.vllm.ai/en/latest/configuration/optimization/ | oficial | 3/2/2/2, reciente | [L] secciones de memoria, desalojo, chunked prefill |
| config de Llama-3.1-8B (espejo de Unsloth; el repo de Meta pide aceptar licencia) — https://huggingface.co/unsloth/Meta-Llama-3.1-8B-Instruct/raw/main/config.json | primaria indirecta | 2/1/3/1 | [L] |
| config de Qwen2.5-7B — https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/raw/main/config.json | primaria | 3/1/3/1 | [L] |
| GKE, autoscaling de inferencia — https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/machine-learning/inference/autoscaling | oficial de proveedor (parte interesada) | 2/2/2/2 | [F] |
| Anthropic, rate limits — https://platform.claude.com/docs/en/api/rate-limits | oficial | 3/2/2/2 | [F] |
| OpenAI, rate limits — https://developers.openai.com/api/docs/guides/rate-limits | oficial | 3/2/1/1 | [F] |

### 1.1 Qué ocupa la memoria

Cuatro cosas: pesos, caché KV, activaciones/buffers de trabajo y sobrecosto del motor. Las dos primeras se calculan a mano; las otras se miden (vLLM: "vLLM sizes the KV cache from the memory actually free after CUDA graph capture and warmup").

Fórmula del libro de escalado: "KV cache size=2⋅bytes per float⋅H⋅K⋅L⋅T", "where H is the dimension of each head, K is the number of KV heads, L is the number of layers, and the 2 comes from storing both the keys and values." (T = tokens). Su ejemplo: LLaMA-13B, una secuencia de 8192 en bf16: 8192 × 40 × 128 × 40 × 2 × 2 = 6,7 GB. "Just 4 of these exceed the memory usage of our parameters!" https://jax-ml.github.io/scaling-book/inference/

K no es el número de cabezas de consulta. GQA introduce "an intermediate (more than one, less than number of query heads) number of key-value heads" y sostiene que el decode está frenado por el ancho de banda de "loading decoder weights and all attention keys and values at every decoding step". https://arxiv.org/abs/2305.13245

### 1.2 Ejemplo para rehacer a mano (cuenta propia sobre el config)

Llama-3.1-8B-Instruct, del config: `num_hidden_layers` 32, `num_attention_heads` 32, `num_key_value_heads` 8, `head_dim` 128, `hidden_size` 4096, `intermediate_size` 14336, `vocab_size` 128256, `torch_dtype` bfloat16 (2 bytes).

**Parámetros** (contados desde la forma de las matrices; lectura de esta base):
- embeddings + capa de salida: 2 × 128256 × 4096 = 1.050.673.152
- por capa: atención 4096×4096 (Q) + 4096×1024 (K) + 4096×1024 (V) + 4096×4096 (O) = 41.943.040; feed-forward 3 × 4096 × 14336 = 176.160.768; dos normas 8.192 → 218.112.000
- 32 capas = 6.979.584.000; norma final 4.096
- total = **8.030.261.248** → × 2 bytes = 16,06 GB = **14,96 GiB**

**KV por token**: 2 × 32 capas × 8 cabezas KV × 128 × 2 bytes = **131.072 bytes = 128 KiB**.

| Contexto (prompt + salida) | KV de un pedido |
|---|---|
| 2.048 | 256 MiB |
| 8.192 | 1 GiB |
| 32.768 | 4 GiB |
| 131.072 (máximo del config) | 16 GiB |

**Cuántos entran** en 24 GiB. Supuesto explícito: 2 GiB de sobrecosto (no es un dato; se mide en el arranque del motor).
- KV disponible = 24 − 14,96 − 2 = 7,04 GiB → 7,04 GiB / 128 KiB ≈ 57.700 tokens → 7 pedidos de 8k llenos, o 28 de 2k.
- Pesos en 1 byte (FP8/INT8): 7,48 GiB → KV 14,52 GiB ≈ 119.000 tokens → 14 pedidos de 8k.
- Dos GPU de 24 GiB con paralelismo por tensor (se reparten pesos y cabezas KV): 48 − 14,96 − 4 = 29,04 GiB ≈ 238.000 tokens → 29 pedidos de 8k. El doble de hardware da cuatro veces la concurrencia, porque los pesos se pagan una vez.
- Contraste: si el modelo tuviera 32 cabezas KV en vez de 8, cada token costaría 512 KiB y todo se divide por 4.

Qwen2.5-7B para repetir: 28 capas, 4 cabezas KV, dim de cabeza 3584/28 = 128 → 2×28×4×128×2 = 57.344 bytes = 56 KiB por token.

El número "lleno" es el piso: con asignación por bloques se admiten más pedidos porque casi ninguno usa el máximo, a cambio de poder quedarse sin memoria (1.4). vLLM informa su propia versión de la cuenta al arrancar: "GPU KV cache size: 643,232 tokens, Maximum concurrency for 40,960 tokens per request: 15.70x". https://docs.vllm.ai/en/latest/serving/parallelism_scaling/

Tokens cacheados de un prefijo común se cuentan una vez (lectura de esta base a partir de 3).

### 1.3 Agrupamiento continuo (Orca): lo que falta en la nota actual

- Mecanismo: "iteration-level scheduling, a new scheduling mechanism that schedules execution at the granularity of iteration (instead of request)".
- El problema que resuelve además de la espera: los pedidos de un lote están en iteraciones y largos distintos, así que no se pueden meter en un solo tensor; "selective batching, which applies batching only to a selected set of operations".
- Cifra: "36.9× throughput improvement at the same level of latency" (GPT-3 175B, contra FasterTransformer). Confirma el "36:9×" dudoso de la nota actual: es 36,9×.
- Su límite de memoria: reserva por adelantado. El planificador "uses the request’s max_tokens attribute to reserve max_tokens slots of GPU memory for storing the keys and values in advance". Es exactamente lo que PagedAttention ataca.
https://www.usenix.org/system/files/osdi22-yu.pdf

### 1.4 PagedAttention y desalojo

- Desperdicio medido en sistemas anteriores: "only 20.4% - 38.2% of the KV cache memory is used to store the actual token states". Tres causas: reservado, fragmentación interna y externa.
- Mecanismo: "we organize the KV cache as fixed-size KV blocks, like pages in virtual memory"; una tabla de bloques mapea lógico a físico. El desperdicio queda en el último bloque de cada secuencia.
- Tamaño de bloque: "we find that the block size 16 is large enough to efficiently utilize the GPU and small enough to avoid significant internal fragmentation in most workloads".
- Cuándo rinde menos: con modelos que dejan mucha memoria libre y secuencias cortas, la ventaja es "less pronounced" (su Fig. 12f).
- Desalojo en el paper: "all-or-nothing eviction policy, i.e., either evict all or none of the blocks of a sequence"; orden: "the earliest arrived requests are served first and the latest requests are preempted first". Recuperación por **swap** a CPU o por **recomputación**; la recomputación cuesta menos que el prefill original porque se concatenan los tokens ya generados con el prompt.
https://arxiv.org/abs/2309.06180
- vLLM hoy: "In vLLM V1, the default preemption mode is RECOMPUTE rather than SWAP, as recomputation has lower overhead in the V1 architecture." Síntoma: advertencia en el log "Sequence group 0 is preempted by PreemptionMode.RECOMPUTE mode because there is not enough KV cache space" y la métrica `vllm:num_preemptions`. Remedios listados: subir `gpu_memory_utilization` (si se había bajado), bajar `max_num_seqs` o `max_num_batched_tokens`, subir `tensor_parallel_size` o `pipeline_parallel_size`. https://docs.vllm.ai/en/latest/configuration/optimization/
- **Cómo falla**: con la memoria justa, el servidor no se cae; la latencia de cola sube porque se recalcula. Diagnóstico: tasa de desalojos, uso de caché KV cerca de 1, pedidos en espera (las dos últimas métricas: lectura de esta base; verificar nombres en /metrics).
- No confundir: desalojar un **pedido en curso** (esto) con desalojar un **bloque de caché de prefijo** ya terminado (LRU, sección 3).
- Otras palancas de memoria (vLLM): limitar `max_model_len` y `max_num_seqs`; cuantizar. https://docs.vllm.ai/en/latest/configuration/conserving_memory/

### 1.5 Prefill por partes (Sarathi-Serve)

- Problema: un prefill largo en el mismo lote frena a todos los que están en decode ("generation stall").
- Mecanismo: "chunked-prefills which splits a prefill request into near equal sized chunks and creates stall-free schedules that adds new requests in a batch without pausing ongoing decodes". En cada iteración: primero los decode en curso, después prefills a medias, al final pedidos nuevos, hasta un presupuesto de tokens.
- El presupuesto es un compromiso: menos presupuesto, mejor latencia entre tokens; demasiado chico, "lower GPU utilization" y "repeated KV-cache access". Detalle: un trozo de 257 en lugar de 256 puede alargar el prefill 32 % (efecto de baldosas de la GPU).
- Cifras: "2.6× higher serving capacity" (Mistral-7B, una A100) y hasta 3,7× (Yi-34B, dos A100) contra vLLM **de 2024**, que no tenía esto. Hoy no comparar.
https://arxiv.org/abs/2403.02310
- vLLM: "In V1, chunked prefill is enabled by default whenever possible" y "the scheduling policy prioritizes decode requests". Perilla: `max_num_batched_tokens`; "Smaller values (e.g., 2048) achieve better ITL", valores altos mejoran TTFT; para throughput recomiendan > 8192. https://docs.vllm.ai/en/latest/configuration/optimization/

### 1.6 Qué hacer cuando no alcanza: límites por tokens

Contar pedidos no sirve porque el costo de un pedido varía en órdenes de magnitud (lectura de esta base). Las APIs comerciales limitan pedidos y tokens a la vez:
- Anthropic: RPM, ITPM y OTPM por clase de modelo, con "token bucket algorithm"; "your capacity is continuously replenished up to your maximum limit, rather than being reset at fixed intervals". "ITPM rate limits are estimated at the beginning of each request, and the estimate is adjusted during the request". Por defecto los tokens leídos de caché **no** cuentan para ITPM: con 2.000.000 ITPM y 80 % de acierto se procesan 10.000.000 de entrada por minuto. OTPM cuenta solo lo generado. Además hay "ramp limits": un salto brusco da 429 aun bajo el límite. https://platform.claude.com/docs/en/api/rate-limits
- OpenAI: "RPM (requests per minute), RPD, TPM (tokens per minute), TPD..."; recomienda espera exponencial con jitter y advierte "Each unsuccessful request can count toward your per-minute limit." https://developers.openai.com/api/docs/guides/rate-limits
- Modelo propio (lectura de esta base): el mismo patrón en el gateway, con un balde de tokens de entrada no cacheados y otro de salida por cliente, más un tope de cola que rechace temprano. vLLM tiene `--max-num-queued-reqs` y `--max-num-queued-tokens`, que valen para todo el servidor, mientras `--max-num-seqs` es por rango de datos paralelos. https://docs.vllm.ai/en/latest/serving/data_parallel_deployment/ . Mooncake, en sobrecarga, usa "a prediction-based early rejection policy" (https://arxiv.org/abs/2407.00079 [M]).

### 1.7 Escalado

- El uso de GPU engaña: `DCGM_FI_DEV_GPU_UTIL` "Measures the duty cycle" y "Does not measure how much work is being done while the GPU is active." La memoria usada tampoco: vLLM preasigna, así que "this metric only works for scaling up, and won't scale down".
- Señales: "Queue size: ... Use queue size to maximize throughput and minimize cost within a certain target latency threshold"; "Use batch size to reach lower target latency thresholds than queue size". Umbral de cola para empezar: "between 3-5", subiendo hasta la latencia deseada. Límite: la cola no controla la concurrencia, así que no garantiza más latencia baja que la del lote máximo.
https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/machine-learning/inference/autoscaling
- Lectura de esta base: una réplica nueva tarda (bajar y cargar pesos, compilar) y arranca con la caché de prefijo vacía; hace falta margen. vLLM documenta reutilizar la caché de compilación y fijar `--kv-cache-memory` para arrancar más rápido.
- No se buscó evidencia independiente que compare señales de escalado (hueco).

### Recurso canónico
Capítulo "inference" de *How to Scale Your Model* (cuenta de memoria y ancho de banda; fijarse en la fórmula de la caché KV y el paso de tiempo teórico), y §3 a §4 de PagedAttention. Práctica: guía "Optimization and Tuning" de vLLM.

---

## 2. paralelismo-de-inferencia

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Shoeybi et al., Megatron-LM — https://arxiv.org/abs/1909.08053 | primaria (sobre entrenamiento) | 3/3/1/2 | [F] |
| Huang et al., GPipe — https://arxiv.org/abs/1811.06965 | primaria (entrenamiento) | 3/3/1/2 | [F] |
| Korthikanti et al. — https://arxiv.org/abs/2205.05198 | primaria | 3/2/1/2 | [F] intro |
| Rajbhandari et al., DeepSpeed-MoE, ICML 2022 — https://arxiv.org/abs/2201.05596 | primaria | 3/3/2/2 | [F] |
| vLLM: parallelism, data parallel, expert parallel, disaggregated — https://docs.vllm.ai/en/latest/serving/parallelism_scaling/ (y /data_parallel_deployment/, /expert_parallel_deployment/, https://docs.vllm.ai/en/latest/features/disagg_prefill/) | oficial | 3/2/3/2, reciente | [L] parallelism, data parallel; [F] resto |
| DistServe, OSDI 2024 — https://arxiv.org/abs/2401.09670 | primaria | 3/3/2/3 | [F] §1-2 |
| Patel et al., Splitwise, ISCA 2024 — https://arxiv.org/abs/2311.18677 | primaria (Microsoft) | 3/3/2/3 | [F] |
| Li et al., Revisiting Disaggregated Serving — https://arxiv.org/abs/2601.08833 | preprint sin revisión | 2/2/2/3 | [F] abstract, takeaways |
| Scaling book, inference | secundaria | 3/3/2/2 | [F] |

### 2.1 Cuatro formas de repartir

| Forma | Qué se reparte | Se comunica | Cuándo | Qué se paga |
|---|---|---|---|---|
| Réplicas (datos) | pedidos; cada una con todos los pesos | nada entre réplicas (denso) | el modelo entra y falta throughput | pesos repetidos; cachés KV separadas → ruteo |
| Por tensor | cada capa (matrices y cabezas) entre GPU | en cada capa | no entra en una GPU, o falta lugar para KV | sincronización constante; pide interconexión rápida |
| Por etapas (pipeline) | capas completas | activaciones en los bordes | no entra en un nodo | burbujas; no acorta el recorrido de un token |
| De expertos | los expertos de un MoE | enrutar tokens al experto (todos con todos) | MoE grande | desbalance de expertos, sincronización |

- Guía de vLLM, literal: si entra en una GPU, "distributed inference is probably unnecessary"; si no, "start with tensor parallelism (TP)"; si no entra en un nodo, combinar con pipeline: TP = GPU por nodo, PP = nodos. "The number of attention heads must be divisible by the tensor parallel size." "On GPUs without NVLink, frequent tensor parallel collectives can be expensive."
- Tensor: Megatron lo define como "a simple, efficient intra-layer model parallel approach", ortogonal al pipeline. Korthikanti: subir el grado de tensor "increases communication requirements and introduces smaller and less performant matrix multiplications", por lo que "is typically limited to a relatively small group of GPUs that are connected with high speed bandwidth".
- Etapas: GPipe solo pasa "activation tensors at the partition boundaries", así que escala "even on accelerators without high-speed interconnects"; pero con un solo micro-lote "there is effectively no pipeline parallelism": solo un dispositivo trabaja a la vez. DistServe: el paralelismo inter-operador "moderately increases execution time due to inter-stage communication, but linearly scales the system’s rate capacity with each added GPU" y el intra-operador reduce el tiempo (y el TTFT) pero requiere NVLink. Lectura de esta base: en decode, el pipeline necesita muchos pedidos a la vez para llenar las etapas.
- Expertos: vLLM: EP permite "experts in Mixture-of-Experts (MoE) models to be deployed on separate GPUs, increasing locality, efficiency, and throughput", y suele combinarse con datos paralelos para la atención. En ese modo los rangos no son independientes: "Forward passes must be aligned, and expert layers across all ranks are required to synchronize during every forward pass, even when there are fewer requests to be processed than DP ranks" (hay pasadas "dummy"). DeepSpeed-MoE documenta que si el grado de paralelismo no divide bien a los expertos hay GPU con más trabajo (desbalance); su texto es sobre entrenamiento en ese pasaje.
- Se combinan: `--data-parallel-size=4 --tensor-parallel-size=2` = 8 GPU.
- **Con qué se confunde**: paralelismo de datos ≠ agrupamiento (lote en una GPU); MoE ≠ paralelismo de expertos (arquitectura contra reparto).
- **Cómo se decide** (lectura de esta base, coherente con la guía): el menor grado de TP que haga entrar pesos + KV objetivo, y el resto en réplicas.

### 2.2 Separar fases

- **DistServe**: asigna prefill y decode a GPU distintas "eliminating prefill-decoding interferences" y elige el paralelismo de cada fase; además ubica las fases según el ancho de banda para reducir la transferencia. "7.4× more requests or 12.6× tighter SLO ... for > 90% of requests". Sostiene también que agrupar ambas fases "is cost-effective for service providers" cuando no hay objetivos estrictos de latencia: la mejora es en goodput bajo SLO. https://arxiv.org/abs/2401.09670
- **Splitwise**: máquinas distintas para cada fase, incluso hardware distinto, porque la generación de tokens "does not need the compute capability of the latest GPUs". "up to 1.4× higher throughput at 20% lower cost. Alternatively, they can deliver 2.35× more throughput under the same power and cost budgets." Transferencia de la caché KV: serializada llega a 3 % del extremo a extremo con prompts grandes; con transferencia por capas 0,8 %, y suma 16,5 % a la latencia del segundo token (contra 64 % serializada). Medido sobre Infiniband. https://arxiv.org/abs/2311.18677
- **En contra o matizando**:
  - vLLM: la función es experimental; motivos para usarla: ajustar TTFT e ITL por separado y controlar la cola de ITL. "Chunked prefill with a proper chunk size also can achieve the same goal, but in practice it's hard to figure out the correct chunk size value." Y: "Disaggregated prefill DOES NOT improve throughput." https://docs.vllm.ai/en/latest/features/disagg_prefill/
  - Li et al.: las comparaciones previas usaban una línea base de una sola GPU. "The benefits of prefill–decode disaggregation are not universal and depend on the request load and KV transfer medium." Sin interconexión rápida empeora el TTFT; con lotes grandes, el colocado sufre desalojo y recomputación y empeora el TPOT. https://arxiv.org/abs/2601.08833
  - Scaling book (a favor): "for latency-sensitive, high-throughput serving, we typically have to separate prefill and generation"; costo: "the KV cache now needs to be shifted across the network".
- Cierra el hueco de la nota actual ("costo de mover la KV cache") solo en parte: cifras de los autores y un preprint. Evidencia de producción independiente: Mooncake (Moonshot, parte interesada) opera separado y reporta "75% more requests" con cargas reales [M]. https://arxiv.org/abs/2407.00079
- Cuenta para dimensionar la transferencia (lectura de esta base, con 1.2): un prompt de 8k en Llama-3.1-8B son 1 GiB de KV; a 200 Gb/s (25 GB/s) ≈ 43 ms.

### Recurso canónico
Guía "Parallelism and Scaling" de vLLM para decidir; DistServe §2 para entender la interferencia; leer junto a la advertencia de vLLM y Li et al.

---

## 3. ruteo-por-cache-de-prefijo

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Zheng et al., SGLang / RadixAttention — https://arxiv.org/abs/2312.07104 | primaria | 3/3/2/2 | [F] |
| Srivatsa et al., Preble (dice "Published as a conference paper at ICLR") — https://arxiv.org/abs/2407.00023 | primaria | 3/3/3/3 | [F] §1, E2 |
| vLLM, Automatic Prefix Caching (diseño) — https://docs.vllm.ai/en/latest/design/prefix_caching/ | oficial | 3/3/3/3 | [L] |
| llm-d Router, arquitectura y scheduler — https://github.com/llm-d/llm-d-router/blob/main/docs/architecture.md , https://github.com/llm-d/llm-d/blob/main/docs/architecture/router/scheduling.md | oficial del proyecto | 2/2/3/2, reciente | [F] |
| Gateway API Inference Extension — https://gateway-api-inference-extension.sigs.k8s.io/ | oficial (Kubernetes SIG) | 3/1/1/1 | [F] |
| Gu et al., Auditing Prompt Caching, ICML 2025 — https://arxiv.org/abs/2502.07776 | primaria | 3/3/3/3 | [F] §1-3, divulgación |
| Song et al., The Early Bird Catches the Leak — https://arxiv.org/abs/2409.20002 | primaria (preprint/revista) | 2/3/3/3 | [F] abstract, §V |
| Wu et al., PromptPeek, NDSS 2025 — https://www.ndss-symposium.org/wp-content/uploads/2025-1772-paper.pdf | primaria | 3/3/2/2 | [F] abstract, mitigaciones |
| Anthropic y OpenAI, prompt caching | oficial | 3/2/1/1 | [F] aislamiento |

### 3.1 La caché de prefijo por dentro

- Se reutilizan bloques **completos**, identificados por un hash encadenado: "we hash each kv-cache block by the tokens in the block and the tokens in the prefix before the block". Componentes: hash del padre, tokens del bloque, extras (LoRA, hash de imágenes, sal). "We only cache full blocks."
- Consecuencia: un token distinto al principio invalida todo lo que sigue. Ejemplo de la doc: con bloques de 4 y 10 tokens comunes, solo acierta 8 (dos bloques).
- Desalojo: LRU sobre los bloques libres; dentro de un pedido, el último bloque se desaloja primero porque "is less likely to be reused by other requests". La caché de prefijo usa memoria que de otro modo estaría libre.
- "won’t change model outputs" (así lo afirma la doc).
- Colisiones: sha256 por defecto desde v0.11; con xxhash, no criptográfico, la doc advierte riesgo de filtrar datos en multi-tenant.
https://docs.vllm.ai/en/latest/design/prefix_caching/
- SGLang hace lo mismo con un árbol radix (RadixAttention); reutilizar además reduce memoria y permite lotes mayores. https://arxiv.org/abs/2312.07104

### 3.2 Por qué hace falta rutear

- Cada réplica tiene su caché: "Each DP engine has an independent KV cache, and the benefit of prefix caching can be maximized by directing prompts intelligently." vLLM, con balanceo interno, hoy reparte según colas y aclara que la conciencia de KV es trabajo futuro. https://docs.vllm.ai/en/latest/serving/data_parallel_deployment/
- El dilema (Preble): repartir parejo recalcula el prefijo en todas las réplicas; mandar siempre a la misma "would result in imbalanced loads and low overall GPU utilization" porque la del prefijo popular acumula la carga. Su regla E2 (explotación o exploración): si los tokens compartidos superan a los restantes, va a la réplica con el prefijo más largo; si no, a la menos cargada; detecta cambios de carga y replica prefijos calientes. "outperforms the SOTA serving systems by 1.5× to 14.5× on average latency" (contra líneas base sin ruteo por prefijo). Sus cargas tienen 85 % a 97 % de tokens compartidos: con poco prefijo compartido la ganancia desaparece (inferencia de esta base). https://arxiv.org/abs/2407.00023
- llm-d: filtrar → puntuar → elegir, con puntajes ponderados. Plugins: `prefix-cache-scorer` ("Scores based on the length of the prefix cache match"), puntajes de cola y carga de tokens, `no-hit-lru-scorer` para repartir pedidos fríos, y un filtro de afinidad con compuerta de TTFT que rompe la pegajosidad si la réplica caliente está muy lenta. Dos modos: **aproximado** (el router recuerda qué mandó a quién; es el que se usa si no se configura otro) y **preciso** (`precise-prefix-cache-producer`, índice alimentado por eventos de caché del motor).
- El estándar en Kubernetes es la Gateway API Inference Extension: un "Endpoint Picker" sobre ext-proc; trae un selector de referencia solo para pruebas de conformidad y remite a implementaciones como llm-d.
- **Cómo falla / diagnóstico** (lectura de esta base): réplica caliente saturada; acierto bajo por un dato variable al comienzo del prompt (fecha, id); acierto que cae al escalar. Medir `vllm:prefix_cache_hits / vllm:prefix_cache_queries` (en tokens) por réplica y dispersión de cola entre réplicas. https://docs.vllm.ai/en/latest/usage/metrics/
- **Con qué se confunde**: ruteo por modelo (router-y-gateway), afinidad de sesión del balanceador (más burda), caché semántica.
- En APIs: OpenAI dice que los estados viven en máquinas individuales, "where traffic above 15 requests per minute can lead to overflow routing"; en modelos anteriores a GPT-5.6 `prompt_cache_key` orienta el ruteo y "do not pin requests to a machine or guarantee a cache hit". https://developers.openai.com/api/docs/guides/prompt-caching

### 3.3 Aislamiento entre clientes (canales laterales)

- Mecanismo: acierto = respuesta más rápida; si la caché se comparte, un atacante aprende si alguien mandó ese prefijo. Gu et al.: "We detect global cache sharing across users in seven API providers, including OpenAI" (auditoría de 2024; se divulgó y "at least five providers made changes to mitigate vulnerabilities, e.g., disabling global cache sharing across organizations"). Niveles de compartición: por usuario, por organización, global; por usuario no hay fuga. https://arxiv.org/abs/2502.07776
- Se puede recuperar el prompt token a token: Song et al. ("token-by-token search algorithm"); PromptPeek (NDSS 2025): "unauthorized reconstruction of user prompts". https://arxiv.org/abs/2409.20002 , https://www.ndss-symposium.org/wp-content/uploads/2025-1772-paper.pdf
- Mitigaciones y su costo:
  - Sal por inquilino (vLLM `cache_salt`): entra en el hash del primer bloque y "ensures that only requests with the same salt can reuse cached KV blocks. This prevents timing-based attacks". Se pierde reutilización entre inquilinos. Lectura de esta base: la sal la tiene que poner el gateway a partir de la identidad autenticada, nunca el cliente; si es opcional, el valor por omisión comparte.
  - Compartir solo de a K tokens (Song): recuperación baja de 91,5 % (K=1) a 81,0, 67,5 y 49,0 % (K=2,3,4), en simulación. No cierra el canal. PromptPeek propone algo parecido (exigir M tokens más) y lo deja para trabajo futuro.
  - No compartir: cierra el canal y "would negate the computational and cost savings".
- Hoy en proveedores: Anthropic: nunca entre organizaciones y, en algunas plataformas, aislada por workspace; OpenAI: "Caches are not shared across organizations". Esto no protege entre **los usuarios de tu propia aplicación**, que comparten tu organización (lectura de esta base). https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- El ruteo por prefijo no crea el canal, pero junta en una réplica a quienes comparten prefijo (lectura de esta base).

### Recurso canónico
Doc de diseño de vLLM (mecanismo), Preble §1 y E2 (el dilema), Gu et al. §3 (modelo de amenaza y niveles).

---

## 4. indice-vectorial

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Malkov y Yashunin, HNSW (TPAMI) — https://arxiv.org/abs/1603.09320 | primaria | 3/3/2/3 | [F] intro, parámetros, memoria |
| Jégou, Douze, Schmid, Product Quantization, TPAMI 2011 — https://inria.hal.science/inria-00514462v2/document | primaria | 3/3/2/3 | [F] |
| Douze et al., The Faiss library — https://arxiv.org/abs/2401.08281 | primaria | 3/3/2/2 | [F] |
| Wiki de Faiss, Guidelines to choose an index — https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index | oficial | 3/2/3/3 | [L] |
| pgvector README — https://github.com/pgvector/pgvector | oficial | 3/2/3/3, reciente | [F] indexado, filtros, cuantización |
| Qdrant, Indexing — https://qdrant.tech/documentation/manage-data/indexing/ | oficial de proveedor | 2/2/3/2 | [F] |
| Patel et al., ACORN (SIGMOD 2024, según se la cita; la versión leída es arXiv) — https://arxiv.org/abs/2403.04871 | primaria | 3/3/2/3 | [F] |
| Lin et al., "Lucene Is All You Need" — https://arxiv.org/abs/2308.14963 | preprint, posición | 2/2/2/2 | [F] |
| Indyk y Xu, peor caso (NeurIPS 2023) — https://arxiv.org/abs/2310.19126 | primaria | 3/3/1/3 | [M] |
| Elliott y Clark (Marqo, parte interesada) — https://arxiv.org/abs/2405.17813 | preprint | 2/2/2/3 | [M] |
| Munyampirwa et al., "H stands for Hubs" — https://arxiv.org/abs/2412.01940 | preprint | 2/3/2/3 | [F] abstract, conclusión |

### 4.1 El problema y la línea de base exacta

Comparar la consulta contra los n vectores cuesta O(nD) (Jégou). En baja dimensión hay métodos exactos que podan; "in large dimensions they provide no speedup over brute force search" (Faiss). De ahí la búsqueda aproximada (ANN). La métrica es el **recall**: "the ratio between the number of found true nearest neighbors and K" (HNSW). Es recall **contra la búsqueda exacta**, no relevancia: no confundir con el recall de la recuperación.

**Cuándo la exacta alcanza:**
- Faiss: con pocas búsquedas ("say 1000-10000") "the index building time will not be amortized by the search time. Then direct computation is the most efficient option"; y "The only index that can guarantee exact results is the IndexFlatL2 or IndexFlatIP."
- pgvector: "By default, pgvector performs exact nearest neighbor search, which provides perfect recall."; y para filtros que dejan pocas filas, un índice B-tree sobre la columna da búsqueda exacta rápida.
- **Medición propia** (no es benchmark): producto punto exhaustivo, 768 dimensiones float32, un solo hilo, C con `gcc -O3 -march=native -ffast-math`, AMD Ryzen 7 PRO 5850U, datos aleatorios en RAM, tres corridas de 20 consultas: 10.000 vectores (31 MB) ≈ 4–5 ms; 100.000 (307 MB) ≈ 25–36 ms; 500.000 (1,5 GB) ≈ 192–208 ms. Crece lineal; el equipo estaba cargado, la varianza es grande. Lectura de esta base: hasta cientos de miles de vectores, la exacta suele entrar en el presupuesto de un RAG cuya generación tarda segundos; el límite lo ponen las consultas por segundo (un núcleo ocupado 30 ms son ~33 consultas/s). Para rehacer: un bucle de dos niveles sobre `float x[N][768]` guardando el máximo.

### 4.2 HNSW

- "multi-layer structure consisting from hierarchical set of proximity graphs (layers) for nested subsets of the stored elements. The maximum layer in which an element is present is selected randomly with an exponentially decaying probability distribution." La búsqueda empieza arriba (saltos largos) y baja; analogía con skip list. Construcción incremental.
- Parámetros: **M** (vecinos por nodo; la capa 0 usa 2M como buena elección), **efConstruction**, **ef** de búsqueda. "A reasonable range of M is from 5 to 48." Más M ayuda con alto recall y alta dimensión y gasta memoria: "about 60-450 bytes per object" además de los vectores. efConstruction: que dé recall cercano a 1 durante la construcción.
- Memoria según Faiss: "(d * 4 + M * 2 * 4) bytes per vector". Ejemplo a mano: 1.000.000 × 1536 dim, M=32 → (6.144 + 256) B ≈ 6,4 GB.
- Límites: exige memoria; en Faiss "does not support removing vectors from the index". https://arxiv.org/abs/1603.09320 , wiki de Faiss.
- **Contra / fallas**:
  - Sin garantías: para HNSW, NSG y DiskANN rápido hay familias de instancias donde el tiempo para un recall "razonable" es "linear in instance size" (Indyk y Xu).
  - El recall depende de la dimensionalidad intrínseca y del **orden de inserción**: "can shift recall by up to 12 percentage points" (Marqo). Consecuencia: el recall medido en un benchmark público no es el de tus datos.
  - La jerarquía: "a flat navigable small world graph retains all of the benefits of HNSW on high-dimensional datasets ... but with less memory overhead" (Munyampirwa).
  - Con muchos borrados lógicos el grafo se puede desconectar (Qdrant, 4.5).

### 4.3 IVF

- k-means parte los vectores en listas; la consulta mira solo las más cercanas. pgvector: "divides vectors into lists, and then searches a subset of those lists"; contra HNSW: "faster build times and uses less memory ... but has lower query performance (in terms of speed-recall tradeoff)".
- Parámetros de arranque en pgvector: crear el índice **con datos ya cargados**; `lists` = filas/1000 hasta 1M, √filas arriba; `probes` = √lists. Con `probes` = `lists` es exacta.
- Faiss: por debajo de 1M, K entre "4*sqrt(N) to 16*sqrt(N)", con "between 30*K and 256*K vectors for training"; arriba, IVF con HNSW para asignar centroides.
- Falla (lectura de esta base): si la distribución de los datos cambia, los centroides quedan viejos y hay que reentrenar.

### 4.4 Cuantización de vectores

- **PQ** (Jégou): "decomposes the space into a Cartesian product of low dimensional subspaces and to quantize each subspace separately"; un vector queda como los índices de sus subcuantizadores y la distancia se estima desde el código; la versión asimétrica (consulta sin comprimir) es más precisa. Con índice invertido (IVFADC) evita recorrer todo.
- Escalera de tamaños (Faiss): entero 4d bytes; PQ de M códigos de 8 bits = M bytes; PQ 4 bits = M/2; RaBitQ "1 bit per dimension plus a small overhead, yielding (d/8 + 8) bytes per vector". Para 1536 dim: 6.144 B → 200 B con RaBitQ (≈ 1 M vectores: 6,1 GB → 0,2 GB, sin contar el índice).
- En pgvector: `halfvec` (2 bytes por dim) y cuantización binaria con **reordenamiento por el vector original**: traer 20 por Hamming y reordenar por coseno para quedarse con 5. Ese patrón (candidatos con el comprimido, re-puntaje con el entero) es la forma general de recuperar recall (lectura de esta base).
- No confundir: cuantizar vectores del índice ≠ cuantizar pesos del modelo ≠ reranking con cross-encoder.

### 4.5 Filtros

- Dos estrategias básicas (ACORN): **pre-filtrado** (filtra y hace exacta sobre lo que queda; "scales poorly" si pasan muchos) y **post-filtrado** (busca en el índice y descarta; hay que ampliar la búsqueda, caro "particularly for search predicates with low selectivity or low correlation to the query vector"). ACORN recorre el subgrafo de los nodos que cumplen el predicado, sobre un HNSW más denso. https://arxiv.org/abs/2403.04871
- Ojo con la palabra selectividad: ACORN la usa como fracción que pasa (selectividad baja = filtro estricto). Qdrant usa "high-selectivity (weak)" para el filtro débil, al revés. En la nota decir "filtro estricto" o "amplio".
- Qdrant: filtro amplio, HNSW tal cual; estricto, índice de payload y re-puntaje exacto; en el medio "the HNSW graph starts to fall apart when using filters that are too strict". Agrega aristas conscientes del filtro, que requieren crear los índices de payload **antes** de cargar; con varios filtros estrictos combinados aún puede desconectarse, y para eso ofrece ACORN (desde v1.16.0). Bajo `full_scan_threshold` usa recorrido completo. https://qdrant.tech/documentation/manage-data/indexing/
- pgvector: filtrar con índice aproximado puede devolver **menos resultados** que el `LIMIT`; desde 1.0 los "iterative index scans" siguen leyendo el índice, con tope `hnsw.max_scan_tuples` (20.000) y memoria. Alternativas: índice B-tree para filtros estrictos (exacto), índice parcial para pocos valores, particiones para muchos.
- **Inquilinos**: "sharing an approximate index between tenants means vectors from one tenant can affect recall (and speed) for other tenants"; para aislar, particiones o tablas separadas. Es un punto de aislamiento además de rendimiento (lectura de esta base: un filtro olvidado en el código es una fuga; OWASP 2026 lista "Vector and Embedding Weaknesses", ver `.investigacion/produccion-y-fundamentos.md`).

### 4.6 Exhaustividad: cómo se mide y diagnostica

- pgvector: "Monitor recall by comparing results from approximate search with exact search." (con `SET LOCAL enable_indexscan = off`). Perillas: `ef_search` (40 por defecto) para HNSW, `probes` para IVF.
- Procedimiento (lectura de esta base): muestra de consultas reales, top-k exacto como verdad, recall@k del índice; repetir por filtro y por inquilino, y tras cargas o borrados grandes. Separar tres fallas: el embedding no acerca lo relevante (la exacta también falla), el índice pierde vecinos (la exacta acierta), o el filtro deja sin candidatos.
- Síntomas: menos de k resultados; calidad que cae al crecer la colección sin cambiar parámetros; bien sin filtro y mal con filtro.
- Los benchmarks comparan sobre conjuntos públicos: Faiss nombra ANN-benchmarks (~50 implementaciones, escala de millones) y big-ANN; Marqo objeta que SIFT/MNIST no se parecen a embeddings reales.

### 4.7 ¿Hace falta una base vectorial?

- Lin et al. (2023): los índices HNSW de Lucene "are adequate"; "there does not appear to be a compelling reason to introduce a dedicated vector store"; pgvector en un Postgres existente es "basically a free lunch". Admiten que Lucene iba detrás en velocidad (~mitad del throughput de Faiss según un benchmark que citan) y es de 2023. Posición de académicos, sin conflicto comercial declarado que se haya verificado. https://arxiv.org/abs/2308.14963
- La otra posición es la de los proveedores de bases vectoriales (filtrado y escala propios). No se halló comparación independiente reciente (hueco).

### Recurso canónico
Wiki "Guidelines to choose an index" de Faiss (árbol de decisión y bytes por vector) + README de pgvector (filtros, monitoreo de recall). Para el mecanismo, HNSW §3-4 y PQ §II-IV.

---

## Volátil (para la ficha) — 2026-12-26

- **vLLM**: última versión en PyPI 0.36.0 (subida 2026-12-25). https://pypi.org/pypi/vllm/json
  - En CUDA/ROCm, `gpu_memory_utilization` por defecto 1.0 con "extensible KV cache" (mide memoria libre tras el calentamiento); en otras plataformas o en el camino por estimación, 0.92. Cambió respecto de lo que dicen muchos tutoriales.
  - Chunked prefill activado por defecto; desalojo por defecto RECOMPUTE.
  - Caché de prefijo: hash `sha256` por defecto; opciones `sha256_cbor`, `xxhash`, `xxhash_cbor`; `cache_salt` por pedido.
  - Disaggregated prefilling: experimental; conectores NIXL, Mooncake, LMCache, MoRIIO, FlexKV, entre otros.
  - Expert parallel: requiere DeepEP.
  - `--api-key` solo protege algunos prefijos de ruta; quedan endpoints sin autenticación (incluidos `/reset_prefix_cache`, `/sleep`, `/collective_rpc`). https://docs.vllm.ai/en/latest/usage/security/
  - La ficha `apis-de-batch-y-motores-de-inferencia` cita el pie de vLLM del 2026-11-06; las páginas leídas hoy llevan fechas de diciembre de 2026.
- **pgvector 1.0.0** (2026-12-08): escaneo iterativo HNSW activado por defecto (puede degradar consultas con filtro de distancia: usar CTE materializada); `probes` de IVFFlat por defecto √lists. HNSW: m=16, ef_construction=64, ef_search=40. Dimensiones indexables: `vector` 2.000, `halfvec` 4.000, `bit` 64.000. Almacenamiento: 4·d+8 bytes. https://raw.githubusercontent.com/pgvector/pgvector/master/CHANGELOG.md
- **Qdrant**: última versión v1.21.0 (redirección de releases/latest); ACORN desde 1.16.0; desactivar aristas extra por campo desde 1.17.0.
- **Faiss**: la wiki ya lista SVSVamana y RaBitQ entre las opciones.
- **llm-d**: plugins y nombres cambian; leídos de la rama main.
- **Límites de API**: valores por nivel en las páginas de cada proveedor; en Anthropic los tokens leídos de caché no cuentan para ITPM por defecto.

---

## Huecos

1. Papers leídos por fragmentos [F], no enteros. Ninguna cifra se reprodujo (salvo la medición propia de fuerza bruta, sin valor de benchmark).
2. Paralelismo por tensor y etapas: las fuentes primarias son de **entrenamiento**; para inferencia la base es la guía de vLLM, DistServe y el libro de escalado. Pope et al. ("Efficiently Scaling Transformer Inference", MLSys 2023) no se leyó y sería la primaria.
3. Paralelismo de expertos en inferencia: sin medición independiente de desbalance.
4. Sobrecosto de memoria fuera de pesos y KV: sin cifra; el ejemplo asume 2 GiB.
5. SGLang y TensorRT-LLM: no se leyó su documentación (la referencia de motor es casi solo vLLM).
6. Escalado y límites por tokens para modelo propio: una sola fuente de proveedor (GKE); no se leyó la doc de KEDA/KServe ni estudios comparativos.
7. Canales laterales: no se verificó si algún ataque se demostró contra un despliegue propio con ruteo por prefijo; las mitigaciones por K tokens son simulación.
8. Índices: no se leyeron DiskANN ni ScaNN (índices en disco y cuantización anisotrópica), ni ANN-benchmarks; actualizaciones y borrados en HNSW sin fuente sistemática; búsqueda híbrida dentro del motor vectorial no cubierta (ya está RRF en recuperacion.md).
9. No hay libro de texto abierto leído para índices.

## Corrección posterior (2026-12-26)

- **PromptPeek** no mide tiempos: usa el orden en que se atienden los pedidos con la planificación *Longest Prefix Match* de SGLang.
- **Orca**: `max_tokens` es el total del pedido, prompt incluido (nota 6 del paper).
- **Splitwise**: 1,4 veces más throughput con 20 % menos costo sale de un simulador de clústeres, con diseños de hardware igual y distinto por fase. En hardware real se midió la transferencia de la caché.
- **Paralelismo de expertos en vLLM**: DeepEP no es obligatorio. `--all2all-backend` ofrece otros medios, aunque los prerrequisitos de la página todavía piden instalarlo.
- **Gateway API Inference Extension**: su selector liviano se mudó a `gateway-api-conformance-images` y el completo, a `llm-d/llm-d-router`.
