---
resumen: >-
  Un índice vectorial encuentra los vectores más parecidos a una consulta sin compararla con todos;
  a cambio de esa velocidad, a veces se saltea alguno de los verdaderos vecinos.
estado: vigente
estabilidad: semi
fuentes:
  - "Malkov y Yashunin, HNSW, introducción y sección 4, pasajes: https://arxiv.org/abs/1603.09320"
  - "Jégou, Douze y Schmid, Product Quantization (TPAMI 2011), pasajes según el informe: https://inria.hal.science/inria-00514462v2/document"
  - "Douze y otros, The Faiss library, pasajes: https://arxiv.org/abs/2401.08281"
  - "Faiss, Guidelines to choose an index: https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index"
  - "pgvector, README, secciones de índices, filtros, inquilinos y monitoreo: https://github.com/pgvector/pgvector"
  - "Qdrant, Indexing, pasajes; parte interesada: https://qdrant.tech/documentation/manage-data/indexing/"
  - "Patel y otros, ACORN, pasajes: https://arxiv.org/abs/2403.04871"
  - "Indyk y Xu, Worst-case Performance of Graph-based ANN (NeurIPS 2023), abstract: https://arxiv.org/abs/2310.19126"
  - "Elliott y Clark, efecto del orden de inserción en HNSW, abstract; preprint de Marqo, parte interesada: https://arxiv.org/abs/2405.17813"
  - "Munyampirwa y otros, Down with the Hierarchy, abstract; preprint: https://arxiv.org/abs/2412.01940"
  - "Lin y otros, Vector Search with OpenAI Embeddings: Lucene Is All You Need, pasajes; preprint de 2023: https://arxiv.org/abs/2308.14963"
  - "IA/.investigacion/servir-modelos-e-indice-vectorial.md (sección 4)"
aliases: [vector index, base vectorial, vector database, vector store, ANN, vecinos más cercanos aproximados, approximate nearest neighbor, HNSW, IVF, product quantization]
creado: 2026-12-26
revisado: 2026-12-27
---

# Índice vectorial

Un índice vectorial encuentra los vectores más parecidos a una consulta sin compararla con todos;
a cambio de esa velocidad, a veces se saltea alguno de los verdaderos vecinos.

La [recuperación](recuperacion.md) por significado convierte cada fragmento en un vector, su
[embedding](../Modelos/token-y-embedding.md), y busca los más cercanos al de la pregunta. Un [índice de
base de datos](../../Bases-de-datos/SQL/indice.md) común ordena por un valor y descarta lo que
queda lejos. Con cientos de dimensiones no hay un orden así. Según Douze y otros, los métodos exactos
que podan, útiles con pocas dimensiones, ahí no le ganan a comparar contra todos.

## Comparar contra todos es la línea base, y puede alcanzar

La búsqueda exacta mide la distancia a cada vector y se queda con los mejores. No pierde ninguno, no pide
construir nada y su costo crece en línea recta con la colección. Conviene quedarse ahí cuando:

- **Hay pocas búsquedas.** La guía de Faiss, una biblioteca de búsqueda vectorial, habla de 1.000 a 10.000: armar el índice cuesta más que lo que ahorra.
- **Un filtro deja pocas filas.** Un índice común sobre la columna del filtro achica el conjunto, y sobre eso se compara todo.
- **El tiempo medido entra en el presupuesto.** Se prueba con tus datos y con las consultas simultáneas del pico (criterio de la base).

Un índice aproximado se mide por su **exhaustividad** (*recall*): de los 10 vecinos verdaderos, cuántos
devolvió. Se compara contra la búsqueda exacta. No dice si esos vecinos sirven para responder; eso lo mide la
[recuperación](recuperacion.md).

## Dos maneras de no mirar todo

**Un grafo (HNSW).** Cada vector se enlaza con unos pocos cercanos. La búsqueda entra por un punto, salta al
vecino más parecido a la consulta y repite hasta que ninguno mejora. Arriba hay capas con cada vez menos
vectores, para acercarse con saltos largos, como en una *skip list*, una lista enlazada con atajos. Al buscar se
elige cuántos candidatos se mantienen abiertos: más candidatos, más exhaustividad y más tiempo.

**Listas (IVF).** Se agrupan los vectores alrededor de unos centros y cada uno va a la lista de su centro más
cercano. La consulta mira solo las listas de los centros más próximos. Al buscar se elige cuántas listas se
abren.

Una prueba propia muestra la perilla: 20.000 vectores sintéticos de 64 dimensiones, en 141 listas, con 200 consultas:

| Listas abiertas | Vectores comparados | Exhaustividad en los 10 primeros |
|---|---|---|
| 1 | 1,0 % | 0,69 |
| 4 | 2,9 % | 0,99 |
| 12 | 8,5 % | 1,00 |
| 141 | 100 % | 1,00 |

Con una sola lista se pierde casi un tercio: los vecinos que caen del otro lado de un borde. Los datos tienen 60
grupos marcados, un caso fácil; con datos reales hay que medir la curva.

<details>
<summary>Código de la prueba (NumPy, semilla 7)</summary>

```python
import numpy as np
rng = np.random.default_rng(7)
N, D, L, K, Q = 20000, 64, 141, 10, 200
temas = rng.normal(size=(60, D))

def muestra(n):
    x = temas[rng.integers(60, size=n)]
    x = x + rng.normal(scale=1.2, size=(n, D))
    return x / np.linalg.norm(x, axis=1, keepdims=True)

X, C = muestra(N), muestra(Q)
centros = X[rng.choice(N, L, replace=False)]
for _ in range(10):  # k-means
    lista = (X @ centros.T).argmax(1)
    for j in range(L):
        if (lista == j).any():
            c = X[lista == j].mean(0)
            centros[j] = c / np.linalg.norm(c)
lista = (X @ centros.T).argmax(1)

exacto = np.argsort(-(C @ X.T), axis=1)[:, :K]
orden = np.argsort(-(C @ centros.T), axis=1)
for p in (1, 4, 12, 141):
    hits = vistos = 0
    for q in range(Q):
        cand = np.flatnonzero(np.isin(lista, orden[q, :p]))
        top = cand[np.argsort(-(X[cand] @ C[q]))[:K]]
        hits += len(set(top) & set(exacto[q]))
        vistos += len(cand)
    print(p, hits / (Q * K), vistos / (Q * N))

for frac in (0.5, 0.1, 0.01):  # filtrar después de buscar 40
    pasa = rng.random(N) < frac
    top40 = np.argsort(-(C @ X.T), axis=1)[:, :40]
    print(frac, np.minimum(pasa[top40].sum(1), K).mean())
```

</details>

| | Grafo (HNSW) | Listas (IVF) |
|---|---|---|
| Velocidad a igual exhaustividad | mejor, según pgvector | peor |
| Memoria y tiempo de construcción | más | menos |
| Con la tabla vacía | se puede crear | conviene cargar datos antes: ubican los centros |
| Si los datos cambian mucho | se inserta de a uno | los centros envejecen y hay que rehacerlo (lectura de la base) |

pgvector es la extensión de PostgreSQL para vectores.

## Achicar los vectores y volver a puntuar

Un vector de 1.536 dimensiones de 4 bytes ocupa 6.144 bytes. Un millón son 6,1 GB, y un grafo con 32 enlaces suma
256 bytes por vector, según la fórmula de Faiss. Si la memoria no alcanza, se comprime:

- **Por partes** (*product quantization*, Jégou y otros): se corta el vector en tramos y cada tramo se reemplaza por el número del más parecido de un catálogo. Con 64 tramos de un byte quedan 64 bytes.
- **A un bit por dimensión**: 200 bytes en la variante que documenta Faiss, unas 30 veces menos.

La distancia sobre el vector comprimido es una estimación. El arreglo es pedir de más y corregir: traer 20 candidatos con
los comprimidos, recalcular con los originales y quedarse con 5. Eso repara el orden entre los 20, pero no
recupera un vecino que quedó afuera.

## Un filtro puede vaciar el resultado

«Los más parecidos, pero solo del cliente 123» mezcla dos búsquedas, y el índice sabe hacer una. Hay dos salidas
básicas:

- **Filtrar antes** y comparar exacto con lo que queda. Funciona con filtros estrictos; con uno amplio, vuelve a comparar contra casi todo.
- **Buscar antes** y descartar lo que no cumple. Funciona con filtros amplios. Con uno estricto, casi nada sobrevive.

En la misma prueba, se piden 10 resultados entre los 40 más cercanos. Si el filtro deja pasar la mitad, llegan
los 10. Si deja pasar el 10 %, llegan 4 en promedio. Con el 1 %, menos de uno. La consulta no falla: devuelve
pocos, y nadie se entera.

Los motores lo atacan siguiendo la búsqueda hasta juntar suficientes, con un tope; agregando enlaces al grafo
según los campos filtrables, o recorriendo solo los nodos que cumplen, como propone ACORN. Si se filtra por
pocos valores, pgvector sugiere un índice parcial para cada uno; si son muchos, particionar la tabla por esa
columna. Los filtros intermedios, según Qdrant, son los más difíciles.

Entre clientes hay algo más. La documentación de pgvector avisa que, en un índice aproximado compartido, los
vectores de uno pueden afectar la exhaustividad y la velocidad de otro, y recomienda particiones o tablas
separadas. Un filtro olvidado, además, muestra datos ajenos, como en cualquier sistema
[multi-tenant](../../Arquitectura/Sistemas-distribuidos/multi-tenancy.md).

## Encontrar cuál de tres cosas falla

Tomá una muestra de consultas reales y corré cada una dos veces: con el índice y exacta. En PostgreSQL:

```sql
BEGIN;
SET LOCAL enable_indexscan = off;  -- búsqueda exacta
SELECT id FROM fragmentos
ORDER BY embedding <=> $1 LIMIT 10;
COMMIT;
```

Es el procedimiento del README de pgvector; acá no se ejecutó. La búsqueda exacta lee toda la tabla, así que
conviene hacerlo en una réplica o fuera del pico. Con las dos listas (lectura de la base):

- **La exacta tampoco trae lo que servía.** El problema es el embedding o la partición en fragmentos. Tocar el índice no cambia nada.
- **La exacta lo trae y el índice no.** Falta exhaustividad: subí los candidatos o las listas que se abren y volvé a medir.
- **Sin filtro anda y con filtro no.** Es el caso de la sección anterior.

Cambiar el modelo de embedding obliga a recalcular todos los vectores, porque los de dos modelos no se comparan. Armá un
índice nuevo al lado, medilo y recién entonces pasale las consultas (lectura de la base).

Repetí la prueba por filtro frecuente, por cliente grande y después de cargas o borrados masivos. Si se
borró a una persona, comprobá además que sus fragmentos ya no estén ([retención y
borrado](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/retencion-y-borrado.md)). Un promedio
alto puede tapar a un cliente que recibe la mitad.

No hay una garantía que reemplace esa medición. Indyk y Xu construyeron casos donde HNSW necesita un tiempo
proporcional al tamaño de la colección. Elliott y Clark, de una empresa de búsqueda, vieron que el orden de
inserción puede mover la exhaustividad «by up to 12 percentage points».

> [!IMPORTANT]
> **¿Hacen falta las capas del grafo?** Malkov y Yashunin las presentan como la clave para escalar. Munyampirwa y otros
> (preprint) no encontraron beneficio con muchas dimensiones: un grafo plano rindió casi igual con menos memoria.
>
> **¿Hace falta una base vectorial aparte?** Lin y otros (2023) sostienen que no se justifica si ya hay un buscador o una base
> que indexa vectores, aunque reconocen que el suyo era más lento. Los productos dedicados se apoyan en sus filtros y su
> escala. No se encontró una comparación independiente reciente.

## De lo simple a lo comprimido

1. Empezá exacto, en la base que ya tenés. Guardá esos resultados: son la referencia.
2. Si no entra en el tiempo, probá un grafo. Si la memoria o la construcción pesan demasiado, listas.
3. Si los vectores no entran en memoria, comprimí y volvé a puntuar.
4. Pasá a un motor aparte cuando una medición muestre qué le falta al que tenés.

Es criterio de la base. La guía de Faiss trae el árbol completo, con los bytes por vector de cada opción. Los
valores por defecto de cada motor están en la [ficha](../Produccion/apis-de-batch-y-motores-de-inferencia.md).
