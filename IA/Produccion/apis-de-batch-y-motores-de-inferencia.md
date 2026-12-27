---
resumen: >-
  Descuento, ventana y límites de las APIs de batch de los proveedores, técnicas que soporta un motor
  de inferencia de código abierto, y valores por defecto de vLLM, llm-d e índices vectoriales; leídos el
  2026-11-27 y el 2026-12-26.
estado: vigente
estabilidad: volatil
fuentes:
  - https://platform.claude.com/docs/en/build-with-claude/batch-processing
  - https://developers.openai.com/api/docs/guides/batch
  - https://docs.vllm.ai/en/latest/
  - "vLLM, Optimization and Tuning (leído el 2026-12-26): https://docs.vllm.ai/en/latest/configuration/optimization/"
  - "vLLM, Security, pasajes (leído el 2026-12-26): https://docs.vllm.ai/en/latest/usage/security/"
  - "pgvector, README y CHANGELOG, pasajes (leídos el 2026-12-26): https://github.com/pgvector/pgvector"
  - "Qdrant, Indexing, pasajes (leído el 2026-12-26): https://qdrant.tech/documentation/manage-data/indexing/"
  - "Faiss, Guidelines to choose an index (leído el 2026-12-26): https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index"
  - "llm-d, planificador del router, pasajes (leído el 2026-12-26): https://github.com/llm-d/llm-d/blob/main/docs/architecture/router/scheduling.md"
  - "IA/.investigacion/servir-modelos-e-indice-vectorial.md (sección Volátil)"
aliases: [batch API, Message Batches, vLLM, motor de inferencia, inference engine, pgvector, Qdrant, Faiss, llm-d]
creado: 2026-11-27
revisado: 2026-11-27
---

# APIs de batch y motores de inferencia

Descuento, ventana y límites de las APIs de batch de los proveedores, técnicas que soporta un motor
de inferencia de código abierto, y valores por defecto de vLLM, llm-d e índices vectoriales; leídos el
2026-11-27 y el 2026-12-26.

Implementa el batch y las optimizaciones del servicio de [Inferencia](inferencia.md). La fuente
viva de cada fila es la documentación enlazada.

## APIs de batch por proveedor

Copiado de las dos documentaciones el 2026-11-27.

| | Anthropic (Message Batches) | OpenAI (Batch API) | Google |
|---|---|---|---|
| Descuento | "cutting costs by 50 percent" | "50% cost discount compared to synchronous APIs" | no se leyó |
| Ventana | "most batches finishing in less than 1 hour"; vence si no termina en 24 horas | "Each batch completes within 24 hours" | — |
| Límite por lote | 100.000 pedidos o 256 MB | 50.000 pedidos y 200 MB por archivo | — |
| Prompt cache | se combina, con descuentos que se acumulan; recomienda la cache de 1 hora; aciertos "ranging from 30 percent to 98 percent" | la página no lo dice | — |
| Fuente | [batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) | [batch](https://developers.openai.com/api/docs/guides/batch) | — |

## vLLM, un motor de inferencia de código abierto

Según la portada de su [documentación](https://docs.vllm.ai/en/latest/) (pie de página del
2026-11-06), vLLM soporta:

- cuantización FP8, INT8, INT4, GPTQ/AWQ y GGUF;
- decodificación especulativa con los métodos n-gram, suffix, EAGLE y DFlash (no se leyeron);
- "Disaggregated serving: separate prefill, decode, and encode stages";
- prefix caching, el equivalente autoalojado del prompt cache;
- PagedAttention, que nació con el mismo proyecto ([paper](https://arxiv.org/abs/2309.06180)).

## Motores, routers e índices vectoriales, leídos el 2026-12-26

Implementa [Servir modelos](Servir-modelos/servir-modelos.md) e
[Índice vectorial](../Contexto/indice-vectorial.md). Esta sección se leyó un mes después que las de arriba.

### vLLM 0.36.0

La versión es la última publicada en [PyPI](https://pypi.org/project/vllm/), del 2026-12-25; la documentación
leída es la de `latest`.

| Tema | Valor o comportamiento | Fuente |
|---|---|---|
| Memoria que usa (`gpu_memory_utilization`) | 1,0 por defecto en CUDA y ROCm, con caché KV (*KV cache*) extensible; 0,92 en el resto | [optimization](https://docs.vllm.ai/en/latest/configuration/optimization/) |
| Desalojo de pedidos | recalcula (`RECOMPUTE`) por defecto; se sigue con `vllm:num_preemptions` | [optimization](https://docs.vllm.ai/en/latest/configuration/optimization/) |
| Prefill por partes | activado por defecto cuando se puede; se ajusta con `max_num_batched_tokens` (valores chicos, como 2048, cuidan el tiempo entre tokens; para throughput recomienda más de 8192, sobre todo con modelos chicos en GPU grandes) | [optimization](https://docs.vllm.ai/en/latest/configuration/optimization/) |
| Tope de cola | `--max-num-queued-reqs` y `--max-num-queued-tokens`, para todo el servidor; `--max-num-seqs` es por réplica de datos | [data parallel](https://docs.vllm.ai/en/latest/serving/data_parallel_deployment/) |
| Hash de la caché de prefijo | `sha256` por defecto; `xxhash` es más rápido, no es criptográfico, y la documentación advierte que una colisión puede filtrar datos entre clientes | [prefix caching](https://docs.vllm.ai/en/latest/design/prefix_caching/) |
| Aislar la caché por cliente | `cache_salt`, opcional en cada pedido | [prefix caching](https://docs.vllm.ai/en/latest/design/prefix_caching/) |
| Prefill y decode separados | experimental | [disaggregated prefilling](https://docs.vllm.ai/en/latest/features/disagg_prefill/) |
| Paralelismo de expertos | `--enable-expert-parallel`; el medio de comunicación se elige con `--all2all-backend`. DeepEP es uno de varios, aunque los prerrequisitos todavía piden instalarlo; `auto` usa FlashInfer donde puede y `allgather_reducescatter` en el resto | [expert parallel](https://docs.vllm.ai/en/latest/serving/expert_parallel_deployment/) |
| Clave de acceso | `--api-key` cubre solo `/v1`, `/v2`, `/inference` y `/cohere`; otras rutas, algunas de inferencia, quedan sin autenticar | [security](https://docs.vllm.ai/en/latest/usage/security/) |

### Ruteo por prefijo en Kubernetes

[llm-d](https://github.com/llm-d/llm-d/blob/main/docs/architecture/router/scheduling.md) puntúa réplicas por
prefijo (`prefix-cache-scorer`), cola y carga. Si no se configura otra cosa usa el modo aproximado; el preciso se activa
con `precise-prefix-cache-producer`. Los nombres salen de la rama `main` y cambian. La
[Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/) define dónde se
enchufa ese selector. El suyo, liviano, es para pruebas de conformidad y se mudó a otro repositorio; el completo pasó a
[llm-d-router](https://github.com/llm-d/llm-d-router), según su [README](https://github.com/kubernetes-sigs/gateway-api-inference-extension).

### Índices vectoriales

| | pgvector 1.0.0 (2026-12-08) | Qdrant 1.21.0 | Faiss |
|---|---|---|---|
| Índices | HNSW e IVFFlat; sin índice, búsqueda exacta | HNSW | exacto, HNSW, IVF, con compresión PQ o RaBitQ, entre otros |
| Valores por defecto | HNSW: `m` 16, `ef_construction` 64, `ef_search` 40. IVFFlat: `probes` = √`lists` | no se copiaron | se eligen al construir |
| Filtros | desde 1.0, HNSW sigue leyendo el índice por defecto, con tope `hnsw.max_scan_tuples` de 20.000 | enlaces extra por campo filtrable: el índice del campo se crea antes de cargar; ACORN desde 1.16.0 | no se leyó |
| Límites | dimensiones indexables: `vector` 2.000, `halfvec` 4.000, `bit` 64.000 | — | HNSW no admite borrar vectores |
| Fuente | [README](https://github.com/pgvector/pgvector) | [indexing](https://qdrant.tech/documentation/manage-data/indexing/) | [guía](https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index) |

Al pasar a pgvector 1.0, las consultas HNSW que filtran por distancia pueden volverse más lentas. Las notas
de actualización proponen poner ese filtro afuera de una CTE materializada.

Para IVFFlat, pgvector sugiere crear el índice con datos ya cargados y empezar con `lists` = filas/1.000 hasta un millón
de filas, y √filas por encima.

> [!NOTE]
> Sin fuente todavía: la API de batch de Google, la documentación de cada técnica en detalle y la de
> otros motores de inferencia.
