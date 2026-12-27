---
resumen: >-
  Siete pasos para aprender ingeniería de datos viniendo de infraestructura, de la página en disco a
  la arquitectura de una plataforma: en cada uno, la idea que hay que tener en la cabeza, una
  predicción, un ejemplo resuelto, un caso modificado, un ejercicio para hacer solo y la prueba que
  dice si se puede seguir.
estado: vigente
estabilidad: semi
fuentes:
  - "Ejercicios y cuentas propios, ejecutados el 2026-12-26 con Python 3.13.14 y SQLite 3.53.2"
  - "Celonis, The problem with delta loads from transactional systems (la fila que se pierde, paso 5): https://careers.celonis.com/blog/engineering-problem-with-delta-loads"
  - "PostgreSQL, Database Page Layout (paso 1), leído por fragmentos: https://www.postgresql.org/docs/current/storage-page-layout.html"
  - "Kleppmann, Distributed Systems, apuntes de Cambridge 2021/22 (paso 2), leídos por pasajes: https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf"
  - "Apache Iceberg, Maintenance (limpieza de huérfanos, paso 4): https://iceberg.apache.org/docs/latest/maintenance/"
  - "Apache Kafka 4.3, Design (confirmación y compactación, paso 6): https://kafka.apache.org/43/design/design/"
  - "Data Engineering Zoomcamp, README: https://github.com/DataTalksClub/data-engineering-zoomcamp"
  - "Ingenieria-de-datos/.investigacion/, Bases-de-datos/.investigacion/interior-del-motor.md y Arquitectura/.investigacion/datos-repartidos.md"
aliases: [aprender ingeniería de datos, ejercicios de ingeniería de datos, curso de ingeniería de datos, data engineering roadmap]
creado: 2026-12-26
revisado: 2026-12-27
---

# Ruta de ingeniería de datos

Siete pasos para aprender ingeniería de datos viniendo de infraestructura, de la página en disco a
la arquitectura de una plataforma: en cada uno, la idea que hay que tener en la cabeza, una
predicción, un ejemplo resuelto, un caso modificado, un ejercicio para hacer solo y la prueba que
dice si se puede seguir.

El orden va de una máquina a muchas y de los mecanismos a las decisiones. Los pasos 1 y 2 están en
otros temas porque el resto reusa sus ideas: el registro de escrituras vuelve como log de eventos, y
el particionado, como sesgo. La arquitectura va al final porque compara piezas que para entonces ya
se entienden.

| Paso | Vertical | La pregunta que se aprende a contestar |
|---|---|---|
| 1 | [Interior del motor](../../Bases-de-datos/Interior-del-motor/interior-del-motor.md) | ¿Qué lee y qué escribe de verdad una base? |
| 2 | [Sistemas distribuidos](../../Arquitectura/Sistemas-distribuidos/sistemas-distribuidos.md) | ¿Qué deja de ser cierto cuando hay varias copias? |
| 3 | [Procesamiento](../Procesamiento/procesamiento.md) | ¿Por qué una tarea tarda cien veces más que las otras? |
| 4 | [Tablas abiertas](../Tablas-abiertas/tablas-abiertas.md) | ¿Cómo se comporta como tabla un montón de archivos? |
| 5 | [Pipelines](../Pipelines/pipelines.md) | ¿Cómo se rehace un período sin duplicar? |
| 6 | [Eventos](../Eventos/eventos.md) | ¿Qué se pierde y qué se repite cuando algo se cae? |
| 7 | [Arquitectura de datos](../Arquitectura-de-datos/arquitectura-de-datos.md) | ¿Qué piezas hacen falta y cuánto cuestan? |

## Qué hace falta para empezar

- **Python básico y una terminal.** Todo corre con la biblioteca estándar, que trae SQLite. No se instala nada.
- **SQL hasta agrupar y unir.** Si falta, los pasos 1 a 6 de la [ruta de SQL](../../Bases-de-datos/Fundamentos/ruta-de-sql.md).
- **El recorrido del dato.** Alcanza con leer [Datos](../../Datos/datos.md) y [OLTP y OLAP](../../Datos/Modelado-y-almacenamiento/oltp-y-olap.md).

Cada bloque de Python es un programa entero: se copia en un archivo nuevo y se ejecuta con
`python3 archivo.py`. Las salidas que se muestran salieron de ejecutarlos el 2026-12-26 con Python
3.13.14 y SQLite 3.53.2. Los datos son inventados y los programas son maquetas: muestran el mecanismo
y no miden el rendimiento de ningún motor.

## Cómo usar cada paso

1. Leé el modelo mental y escribí tu predicción. Hacelo antes de abrir las notas, porque varias resuelven el mismo caso.
2. Leé las notas enlazadas, corregí la predicción y recién entonces abrí la respuesta. Lo que erraste muestra qué falta entender.
3. Leé el ejemplo resuelto, ejecutalo y cambiale un número.
4. Hacé el caso modificado y el ejercicio solo. Después abrí las respuestas.
5. Hacé la prueba del final sin mirar las notas. Si no sale, volvé a la nota que la explica.

## Paso 1: la página, el índice y el registro

**Modelo mental.** Una base lee y escribe páginas de tamaño fijo, no filas. Un índice sirve para
leer pocas páginas. El registro de escrituras (WAL) se baja a disco antes que las páginas, y con él
se rehace lo confirmado después de una caída.

**Predicción.** Una tabla tiene 1.000.000 de filas de 100 bytes. Cada página es de 8.192 bytes, con
24 de cabecera y 4 más por fila para el puntero que la ubica. ¿Cuántas páginas se leen para
sumar una columna de 8 bytes en toda la tabla? ¿Y si esa columna estuviera guardada aparte?

<details><summary>Respuesta</summary>

Entran (8.192 − 24) / (100 + 4) = 78 filas por página, así que son 12.821 páginas: unos 105 MB para
usar 8 MB de datos. Con la columna aparte y sin comprimir alcanzan 8 MB, trece veces menos. Es la
razón de ser del [formato columnar](../Tablas-abiertas/formato-columnar.md) del paso 4. La cuenta
supone que los 100 bytes ya incluyen la cabecera propia de cada fila.

</details>

**Notas, en orden.** [Página y buffer pool](../../Bases-de-datos/Interior-del-motor/pagina-y-buffer-pool.md),
[registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md),
[árbol B](../../Bases-de-datos/Interior-del-motor/arbol-b.md) y
[versiones de fila](../../Bases-de-datos/Interior-del-motor/versiones-de-fila.md). Después,
[árbol LSM](../../Bases-de-datos/Interior-del-motor/arbol-lsm.md),
[optimizador de consultas](../../Bases-de-datos/Interior-del-motor/optimizador-de-consultas.md) y
[ejecución vectorizada](../../Bases-de-datos/Interior-del-motor/ejecucion-vectorizada.md).

**Ejemplo resuelto.** La base se cae con cambios a medio escribir. El log tiene todo lo que pasó; en
disco quedó solo la página de A, que ya tenía aplicado el cambio 1. Cada página recuerda el número
del último cambio que contiene (su LSN):

```python
log = [  # (lsn, transacción, página, valor nuevo) o la confirmación
    (1, "T1", "A", 80), (2, "T2", "B", 70), (3, "T1", "B", 120),
    (4, "T1", "COMMIT", None), (5, "T2", "A", 10),   # T2 nunca confirmó
]
disco = {"A": (80, 1), "B": (100, 0)}                 # página: (valor, lsn)

confirmadas = {t for _, t, p, _ in log if p == "COMMIT"}
for lsn, t, pagina, valor in log:
    if pagina == "COMMIT" or t not in confirmadas:
        continue
    if disco[pagina][1] >= lsn:
        print(f"lsn {lsn}: {pagina} ya lo tenía, se saltea")
    else:
        disco[pagina] = (valor, lsn)
        print(f"lsn {lsn}: se rehace {pagina} = {valor}")
print(disco)
```

```text
lsn 1: A ya lo tenía, se saltea
lsn 3: se rehace B = 120
{'A': (80, 1), 'B': (120, 3)}
```

La comparación de LSN hace que la recuperación se pueda repetir: si la máquina se cae otra vez
mientras recupera, se empieza de nuevo y el resultado es el mismo. Esa propiedad se llama
**idempotencia** y vuelve en los pasos 5 y 6. La maqueta simplifica: aplica solo lo confirmado,
mientras que un motor real rehace todo y después descarta o ignora lo que no se confirmó.

**Caso modificado.** Un árbol B guarda 300 claves por página. ¿Cuántos niveles hacen falta para
20 millones de filas? ¿Y para 1.000 millones?

<details><summary>Respuesta</summary>

Tres y cuatro. 300³ son 27 millones y 300⁴ son 8.100 millones. Multiplicar por cincuenta las filas
suma una sola lectura por búsqueda, y los niveles de arriba suelen estar en memoria.

</details>

**Para hacer solo.** Una tabla de SQLite ordenada por su clave (`WITHOUT ROWID`) ya tiene 200.000
filas. Insertá 1.000 más en una sola transacción, una vez con claves que siguen a la última y otra con
claves al azar. En modo WAL, el tamaño del archivo `-wal` dice cuántas páginas hubo que escribir. Antes
de ejecutarlo, anotá cuántas esperás en cada caso.

<details><summary>Respuesta</summary>

```python
import os, random, sqlite3

def paginas_escritas(viejas, nuevas, archivo):
    con = sqlite3.connect(archivo, isolation_level=None)
    con.execute("PRAGMA page_size = 8192")
    con.execute("PRAGMA journal_mode = WAL")
    con.execute("PRAGMA wal_autocheckpoint = 0")
    con.execute("CREATE TABLE t (k TEXT PRIMARY KEY, v TEXT) WITHOUT ROWID")
    for tanda in (viejas, nuevas):
        con.execute("PRAGMA wal_checkpoint(TRUNCATE)")      # deja el WAL vacío
        con.execute("BEGIN")
        con.executemany("INSERT INTO t VALUES (?, ?)", ((k, "x" * 50) for k in tanda))
        con.execute("COMMIT")
    escritas = os.path.getsize(archivo + "-wal") // (8192 + 24)   # 24: cabecera de cada página
    con.close()
    return escritas

numeros = list(range(201_000))
en_orden = [f"{n:032d}" for n in numeros]
random.seed(1)
random.shuffle(numeros)
al_azar = [f"{n:032d}" for n in numeros]
print("en orden:", paginas_escritas(en_orden[:200_000], en_orden[200_000:], "orden.db"))
print("al azar:", paginas_escritas(al_azar[:200_000], al_azar[200_000:], "azar.db"))
```

```text
en orden: 20
al azar: 1003
```

Las mil filas pesan lo mismo en los dos casos. En orden caen juntas en las últimas páginas; al azar,
casi cada una toca una página distinta, que hay que leer, cambiar y registrar entera. Por eso un
identificador aleatorio como clave de una tabla ordenada por ella encarece cada escritura cuando la
tabla no entra en memoria.

</details>

**Para seguir, tenés que poder:** explicar por qué confirmar una transacción no exige bajar a disco
las páginas que cambió; decir qué hace falta, además del WAL, para volver una base al martes a las
14:31, y nombrar dos cosas que pueden llenar el disco con WAL.

<details><summary>Qué tiene que decir la respuesta</summary>

- El WAL ya está en disco y alcanza para rehacer esas páginas.
- Hace falta una copia base anterior a esa hora y todos los segmentos de WAL desde entonces, sin huecos.
- El archivado que falla y una réplica o un lector de cambios que no avanza y retiene segmentos (el slot de replicación). Las dos están en [registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md).

</details>

## Paso 2: los mismos datos en varias máquinas

**Modelo mental.** Replicar copia y particionar divide. Con copias hay que decir qué puede ver un
lector; con particiones, a cuál va cada clave. Y ningún reloj de pared alcanza para saber qué pasó
antes en dos máquinas distintas.

**Predicción.** Las claves se reparten con `hash(clave) % N`. Se pasa de 12 a 13 nodos. ¿Qué parte
de las claves cambia de nodo? ¿Y si se pasa de 12 a 24?

<details><summary>Respuesta</summary>

```python
import hashlib

def h(x):   # el hash() de Python cambia en cada ejecución para los textos
    return int.from_bytes(hashlib.sha256(x.encode()).digest()[:8], "big")

claves = [f"pedido-{i}" for i in range(100_000)]
for a, b in ((12, 13), (12, 24)):
    movidas = sum(h(k) % a != h(k) % b for k in claves) / len(claves)
    print(f"{a} -> {b}: {movidas:.1%}")

def por_puntaje(k, n):   # cada clave va al nodo que le da el puntaje más alto
    return max(range(n), key=lambda nodo: h(f"{k}/{nodo}"))

muestra = claves[:20_000]
movidas = sum(por_puntaje(k, 12) != por_puntaje(k, 13) for k in muestra) / len(muestra)
print(f"12 -> 13 por puntaje: {movidas:.1%}")
```

```text
12 -> 13: 92.3%
12 -> 24: 49.9%
12 -> 13 por puntaje: 7.6%
```

Al sumar un solo nodo se mueve casi todo: se queda una de cada trece. Al duplicar se mueve la mitad.
Con un reparto pensado para cambiar poco, como el puntaje del ejemplo o el hashing consistente, se
mueve cerca de una de cada trece, que es lo mínimo para llenar el nodo nuevo.

</details>

**Notas, en orden.** [Replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md),
[particionado](../../Arquitectura/Sistemas-distribuidos/particionado.md),
[consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) y
[orden y relojes](../../Arquitectura/Sistemas-distribuidos/orden-y-relojes.md). Quien opera
Kubernetes ya usa un consenso todos los días: el de etcd.

**Ejemplo resuelto.** Hay tres copias. Se escribe esperando a W y se lee preguntando a R. ¿Cuándo
la lectura toca seguro una copia con la última escritura confirmada?

```python
from itertools import combinations

copias = range(3)
for w, r in ((1, 1), (2, 1), (2, 2), (3, 1)):
    pares = [(e, l) for e in combinations(copias, w) for l in combinations(copias, r)]
    sin_cruce = sum(not set(e) & set(l) for e, l in pares)
    print(f"W={w} R={r}: {sin_cruce} de {len(pares)} combinaciones no se cruzan")
```

```text
W=1 R=1: 6 de 9 combinaciones no se cruzan
W=2 R=1: 3 de 9 combinaciones no se cruzan
W=2 R=2: 0 de 9 combinaciones no se cruzan
W=3 R=1: 0 de 3 combinaciones no se cruzan
```

Se cruzan siempre cuando W + R > 3. Que se crucen no alcanza para que el sistema se comporte como
una sola copia; la diferencia está en
[consistencia y consenso](../../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md).

**Caso modificado.** Una base confirma 500 transacciones por segundo y su réplica asíncrona viene 2
segundos atrás. El primario se pierde y se promueve la réplica. ¿Cuántas transacciones confirmadas
se pierden? ¿Qué cambia si la replicación es sincrónica y la réplica está a 40 ms de ida y vuelta?

<details><summary>Respuesta</summary>

Unas 1.000. Con replicación sincrónica no se pierden en ese caso, pero cada confirmación espera por
lo menos 40 ms, y si la réplica no contesta hay que elegir entre frenar las escrituras o seguir sin
la garantía. Una sesión que confirma de a una transacción pasa a un máximo de 25 por segundo
(1.000 / 40).

</details>

**Para hacer solo.** Dos nodos aceptan escrituras y, ante un conflicto, gana la marca de tiempo
mayor. El reloj de A está 5 segundos adelantado. A las 10:00:00 reales, A guarda `precio = 100`. A
las 10:00:03 reales, B lo corrige a `precio = 90`. ¿Qué queda? ¿Qué error ve quien corrigió?

<details><summary>Respuesta</summary>

Queda 100. A escribió con marca 10:00:05 y B con 10:00:03, así que la corrección pierde aunque
ocurrió después. No hay ningún error: B confirmó. Se evita con un solo escritor por clave o con un
número de versión que se compara antes de escribir.

</details>

**Para seguir, tenés que poder:** decir por qué una réplica no es un respaldo; explicar por qué un
proceso que tenía el lock y se quedó pausado puede romper datos al despertarse, y elegir una clave de
partición para una tabla de mediciones de sensores justificando qué consulta se vuelve cara.

<details><summary>Qué tiene que decir la respuesta</summary>

- El borrado equivocado también se replica.
- El lock venció mientras dormía y otro lo tomó. Hace falta un número creciente que el almacenamiento verifique (*fencing token*) y con el que rechace al dueño viejo.
- Por sensor: reparte bien si hay muchos, y leer un día de todos toca todas las particiones. Por fecha: ese día se lee de una sola, y todas las escrituras de hoy caen juntas. Una combinación de las dos es defendible si se dice qué se paga.

</details>

## Paso 3: repartir el cálculo

**Modelo mental.** Un trabajo se parte en etapas, y cada etapa en tareas iguales sobre particiones
distintas. Entre dos etapas hay un **shuffle**: los datos viajan por la red para que cada clave quede
junta. El trabajo termina cuando termina la última tarea.

**Predicción.** Un trabajo suma ventas por país: 8.000 tareas leen 5.000 millones de filas de 200
países. Cada tarea suma lo suyo antes de mandar nada. ¿Cuántas filas viajan como máximo? ¿Y si se
pide la cantidad de usuarios distintos por país?

<details><summary>Respuesta</summary>

Como máximo 8.000 × 200 = 1.600.000 filas, unas tres mil veces menos que las leídas. Con usuarios
distintos la suma parcial casi no ayuda: cada tarea tiene que mandar todos los pares de país y
usuario que vio, porque no puede saber si otra tarea vio los mismos.

</details>

**Notas, en orden.** [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md),
[join distribuido](../Procesamiento/join-distribuido.md),
[sesgo de datos](../Procesamiento/sesgo-de-datos.md) y
[lote o flujo](../Procesamiento/lote-o-flujo.md). Al lado,
[modelado dimensional](../../Datos/Modelado-y-almacenamiento/modelado-dimensional.md), para saber
qué representa cada fila.

**Ejemplo resuelto.** Un millón de filas se reparte por hash en 200 particiones. Una clave tiene el
40 % de las filas:

```python
import hashlib
from statistics import median

def h(x):
    return int.from_bytes(hashlib.sha256(x.encode()).digest()[:8], "big")

filas = {"caliente": 400_000}
filas.update({f"cliente-{i}": 10 for i in range(60_000)})

def medir(particiones, sal=1):
    carga = [0] * particiones
    for clave, n in filas.items():
        partes = sal if clave == "caliente" else 1
        for s in range(partes):
            carga[h(f"{clave}#{s}") % particiones] += n // partes
    return max(carga), median(carga)

for nombre, args in (("200 particiones", (200,)), ("2.000 particiones", (2000,)),
                     ("200 y sal de 50", (200, 50))):
    mayor, mediana = medir(*args)
    print(f"{nombre}: mayor {mayor}, mediana {mediana:.0f}, {mayor / mediana:.0f} veces")
```

```text
200 particiones: mayor 402750, mediana 3000, 134 veces
2.000 particiones: mayor 400260, mediana 300, 1334 veces
200 y sal de 50: mayor 19170, mediana 3080, 6 veces
```

Diez veces más particiones no achican la peor: una clave no se parte. La **sal** sí la parte: le
agrega un número a la clave caliente para repartirla en 50. La peor queda en 19.170 y no en 11.000
porque dos porciones cayeron en la misma partición. En un join hay que copiar 50 veces las filas de
esa clave del otro lado, y en una suma hace falta una segunda agregación para juntar las partes.

**Caso modificado.** Hay que unir una tabla de 500 GB con otra de 50 MB en 100 máquinas. ¿Cuántos
datos viajan si se difunde la chica (se copia a todas), y cuántos si se redistribuyen las dos? ¿Y si la
chica pesa 20 GB? ¿Desde qué tamaño deja de convenir copiarla?

<details><summary>Respuesta</summary>

| Tabla chica | Difundirla a las 100 | Redistribuir las dos |
|---|---|---|
| 50 MB | 5 GB | unos 500 GB |
| 20 GB | 2.000 GB | 520 GB |

Por red, el empate está donde 100 × R = R + 500 GB: R = 5,05 GB. En la práctica el límite llega
antes, porque la tabla copiada tiene que entrar en la memoria de cada máquina.

</details>

**Para hacer solo.** Una tarea tiene los importes 10, 20 y 30; otra, solo 100. Cada una calcula su
promedio y la etapa siguiente promedia los dos. ¿Qué da y qué debería dar? ¿Qué tiene que
mandar cada tarea?

<details><summary>Respuesta</summary>

Da (20 + 100) / 2 = 60 y debería dar 160 / 4 = 40. Cada tarea tiene que mandar la suma y la cantidad:
(60, 3) y (100, 1). La suma se puede juntar en cualquier orden y el promedio no. Es lo que hay que
verificar antes de repartir en dos fases un cálculo con sal.

</details>

**Para seguir, tenés que poder:** ante un trabajo con 199 tareas terminadas en 30 segundos y una que
lleva 40 minutos, decir qué número mirás primero, qué consulta corrés sobre los datos y por qué no
sirve sumar máquinas ni relanzar la tarea.

<details><summary>Qué tiene que decir la respuesta</summary>

- Los bytes o filas que leyó la peor tarea contra la mediana. Si son muchos más, hay sesgo; si son parejos, la máquina está lenta o la salida explota.
- Contar filas por clave y mirar las primeras veinte, con los NULL y los valores de relleno (`0`, `-1`, `desconocido`) incluidos.
- Una tarea usa un solo núcleo y la clave no se divide. La copia relanzada procesa los mismos datos con el mismo código.

</details>

## Paso 4: una tabla hecha de archivos

**Modelo mental.** Los archivos no se modifican: se agregan y se dejan de usar. La tabla es una lista
versionada que dice qué archivos valen. Confirmar un cambio es publicar la lista siguiente, y de dos
que lo intentan a la vez gana uno solo.

**Predicción.** Una tabla de 100.000 filas de un año está en 100 archivos. De cada archivo se conoce
la fecha mínima y la máxima. Una consulta pide un solo día. ¿Cuántos archivos hay que abrir si las
filas están ordenadas por fecha? ¿Y si están mezcladas?

<details><summary>Respuesta</summary>

```python
import random

random.seed(1)
dias = [random.randrange(365) for _ in range(100_000)]

def abiertos(filas, buscado=59):
    archivos = [filas[i:i + 1000] for i in range(0, len(filas), 1000)]
    return sum(min(a) <= buscado <= max(a) for a in archivos)

print("mezcladas:", abiertos(dias), "ordenadas:", abiertos(sorted(dias)))
```

```text
mezcladas: 100 ordenadas: 1
```

Las estadísticas están en los dos casos, pero solo sirven si cada archivo cubre un rango angosto. Con
las filas mezcladas todos los archivos van casi de enero a diciembre y ninguno se puede saltear.

</details>

**Notas, en orden.** [Almacenamiento de objetos](../Tablas-abiertas/almacenamiento-de-objetos.md),
[formato columnar](../Tablas-abiertas/formato-columnar.md),
[formato de tabla](../Tablas-abiertas/formato-de-tabla.md),
[commit concurrente](../Tablas-abiertas/commit-concurrente.md),
[cambios por fila](../Tablas-abiertas/cambios-por-fila.md),
[evolución de tabla](../Tablas-abiertas/evolucion-de-tabla.md),
[mantenimiento de tablas](../Tablas-abiertas/mantenimiento-de-tablas.md) y
[catálogo de tablas](../Tablas-abiertas/catalogo-de-tablas.md). Los tags de imagen dan una intuición:
el digest identifica contenido que no cambia y el tag es un puntero que se mueve.

**Ejemplo resuelto.** Un formato de tabla en miniatura. La versión N es el archivo `N.json`, y crearlo
con el modo `x` falla si ya existe: es la misma exclusión que da una escritura condicional en un
almacén de objetos.

```python
import json, os

os.makedirs("log", exist_ok=True)

def leer():
    versiones = sorted(int(n.split(".")[0]) for n in os.listdir("log"))
    vivos = set()
    for v in versiones:
        cambio = json.load(open(f"log/{v}.json"))
        vivos |= set(cambio["suma"])
        vivos -= set(cambio["quita"])
    return (versiones[-1] if versiones else 0), vivos

def confirmar(leida, suma=(), quita=()):
    while True:
        try:
            with open(f"log/{leida + 1}.json", "x") as f:
                json.dump({"suma": list(suma), "quita": list(quita)}, f)
            return f"confirmada la versión {leida + 1}"
        except FileExistsError:
            leida, vivos = leer()
            if not set(quita) <= vivos:
                return "conflicto: ya no están los archivos que quería quitar"
            print("  perdió la carrera, reintenta sobre la versión", leida)

print(confirmar(0, suma=["a", "b"]))
base, _ = leer()                       # los tres leen la versión 1
print("compacta:", confirmar(base, suma=["ab"], quita=["a", "b"]))
print("agrega c:", confirmar(base, suma=["c"]))
print("borra en a:", confirmar(base, suma=["a2"], quita=["a"]))
print(leer()[0], sorted(leer()[1]))
```

```text
confirmada la versión 1
compacta: confirmada la versión 2
  perdió la carrera, reintenta sobre la versión 2
agrega c: confirmada la versión 3
borra en a: conflicto: ya no están los archivos que quería quitar
3 ['ab', 'c']
```

Hay dos fallas distintas. Quien agrega perdió la carrera, pero su cambio sigue valiendo: rehace la
lista y entra. Quien quería reescribir `a` tiene un conflicto de verdad, porque la compactación ya lo
reemplazó: tiene que volver a leer y calcular de nuevo.

**Caso modificado.** Un proceso escribe cada minuto en 10 particiones, un archivo de 2 MB en cada
una. ¿Cuántos archivos deja por día? ¿Cuántos quedan si cada noche se compactan a 512 MB?

<details><summary>Respuesta</summary>

10 × 1.440 = 14.400 archivos y 28.800 MB. Por partición son 2.880 MB, que entran en 6 archivos: 60 en
total. Los 14.400 viejos siguen ocupando lugar hasta que se vencen los snapshots que los nombran, así
que la compactación primero aumenta el almacenamiento.

</details>

**Para hacer solo.** Un trabajo de carga dura 30 horas y confirma al final. Una limpieza diaria borra
los archivos que ninguna versión nombra y que tienen más de 24 horas. ¿Qué pasa? ¿Quién se entera y
cuándo? ¿Cómo se arregla?

<details><summary>Respuesta</summary>

Los archivos de las primeras horas todavía no figuran en ninguna versión, así que la limpieza los
toma por restos y los borra. Al confirmar nadie revisa si siguen ahí, y la tabla queda apuntando a
archivos que no existen. Se entera el primero que los lee. Se arregla con una retención mayor que la
escritura más larga posible; la documentación de Iceberg, un formato de tabla abierto, avisa que un
intervalo más corto que una escritura en curso «might corrupt the table». El valor por defecto está
en la [ficha de formatos](../Tablas-abiertas/formatos-de-tabla-y-catalogos.md).

</details>

**Para seguir, tenés que poder:** decir por qué listar una carpeta no alcanza para saber qué hay en
una tabla; ordenar compactar, vencer versiones y borrar huérfanos explicando qué hace cada una, y
explicar por qué borrar una fila no siempre borra el dato del disco.

<details><summary>Qué tiene que decir la respuesta</summary>

- La lista muestra también archivos a medio cargar, reemplazados o abandonados, y no dice cuáles forman una versión confirmada.
- Compactar junta archivos chicos; vencer quita versiones viejas y permite borrar lo que solo ellas usaban; borrar huérfanos limpia lo que ninguna versión nombra.
- La fila puede estar solo marcada como borrada, y las versiones anteriores la conservan. Importa cuando alguien pide borrar sus datos personales.

</details>

## Paso 5: mover datos y poder repetirlo

**Modelo mental.** Todo pipeline se va a ejecutar dos veces: por un reintento, por un error o porque
cambió la lógica. Una carga bien hecha recibe el período como parámetro y deja lo mismo la primera
vez y la décima.

**Predicción.** Una carga guarda el mayor `updated_at` que vio y la próxima vez pide desde ahí,
inclusive. La transacción T1 empieza a las 10:00:00, marca su fila con esa hora y confirma a las
10:00:40. T2 marca la suya a las 10:00:10 y confirma enseguida. La carga corre a las 10:00:30 y a
las 10:01:00. ¿Qué filas trae cada corrida?

<details><summary>Respuesta</summary>

La primera trae solo T2 y guarda 10:00:10. La segunda pide desde 10:00:10 y trae otra vez T2. T1
no llega nunca: cuando se hizo visible, su marca ya había quedado atrás.

</details>

**Notas, en orden.** [Reproceso de datos](../Pipelines/reproceso-de-datos.md),
[carga incremental](../Pipelines/carga-incremental.md),
[confiabilidad de datos](../Pipelines/confiabilidad-de-datos.md),
[contrato de datos](../Pipelines/contrato-de-datos.md) y
[tarea o asset](../Pipelines/tarea-o-asset.md). La idea es la misma que en infraestructura como
código: declarar un estado y aplicarlo, en lugar de sumar pasos sobre lo que haya.

**Ejemplo resuelto.** El mismo caso en SQLite, con la hora en segundos desde las 10:00:00. La
columna `visible` simula cuándo confirmó cada transacción. El remedio relee los últimos 60 segundos y
fusiona por clave:

```python
import sqlite3

def cargar(solape):
    con = sqlite3.connect(":memory:")
    con.executescript("""
      CREATE TABLE origen (id INTEGER, updated_at INTEGER, visible INTEGER);
      INSERT INTO origen VALUES (1, 0, 40), (2, 10, 10);
      CREATE TABLE destino (id INTEGER PRIMARY KEY, updated_at INTEGER);
    """)
    for ahora in (30, 60):
        marca = con.execute("SELECT coalesce(max(updated_at), -1) FROM destino").fetchone()[0]
        con.execute("""
          INSERT INTO destino SELECT id, updated_at FROM origen
          WHERE visible <= ? AND updated_at >= ?
          ON CONFLICT (id) DO UPDATE SET updated_at = excluded.updated_at
        """, (ahora, marca - solape))
    return [f[0] for f in con.execute("SELECT id FROM destino ORDER BY id")]

print("sin solape:", cargar(0))
print("con solape de 60 s:", cargar(60))
```

```text
sin solape: [2]
con solape de 60 s: [1, 2]
```

El solape es una apuesta sobre cuánto dura la transacción más larga. Una que tarde más de lo que
cubre se pierde igual, y por eso hace falta comparar cada tanto los totales con el origen. Leer el
registro de la base evita la apuesta: es la [captura de cambios](../Eventos/captura-de-cambios.md) del
paso 6.

**Caso modificado.** Se corrige una regla y hay que rehacer el 2 de marzo. Antes el día tenía los
pedidos 1, 2 y 3; con la regla nueva, el 3 es de prueba y no va. Compará tres formas de escribir el
resultado: agregar, actualizar o insertar por clave (upsert), y reemplazar el día entero.

<details><summary>Respuesta</summary>

```python
import sqlite3

nuevo = [(1, "2026-03-02", 100), (2, "2026-03-02", 250)]   # el 3 ya no va

def rehacer(modo):
    con = sqlite3.connect(":memory:", isolation_level=None)
    con.execute("CREATE TABLE ventas (pedido INTEGER, dia TEXT, importe INTEGER)")
    if modo == "upsert":
        con.execute("CREATE UNIQUE INDEX u ON ventas (pedido)")
    con.executemany("INSERT INTO ventas VALUES (?, ?, ?)",
                    [(1, "2026-03-02", 100), (2, "2026-03-02", 200), (3, "2026-03-02", 999),
                     (4, "2026-03-03", 50)])
    con.execute("BEGIN")
    if modo == "reemplazar":
        con.execute("DELETE FROM ventas WHERE dia = '2026-03-02'")
    conflicto = "ON CONFLICT (pedido) DO UPDATE SET importe = excluded.importe"
    con.executemany(f"INSERT INTO ventas VALUES (?, ?, ?) {conflicto if modo == 'upsert' else ''}",
                    nuevo)
    con.execute("COMMIT")
    return con.execute("SELECT count(*), sum(importe) FROM ventas WHERE dia = '2026-03-02'").fetchone()

for modo in ("agregar", "upsert", "reemplazar"):
    print(modo, rehacer(modo))
```

```text
agregar (5, 1649)
upsert (3, 1349)
reemplazar (2, 350)
```

El resultado correcto es 2 filas y 350. Agregar duplica. El upsert corrige el pedido 2 pero deja vivo
el 3, porque nadie le dijo que sobraba. Reemplazar el período entero, borrando y escribiendo en la
misma transacción, es la única de las tres que quita lo que ya no va.

</details>

**Para hacer solo.** Escribí `cargar_dia(con, dia)`, que rehace un día de `ventas` a partir de una
tabla `crudo`. Tiene que cumplir tres cosas: correrla dos veces deja lo mismo, una falla en el medio
no deja el día a medias y no toca otros días. Probá las tres.

<details><summary>Respuesta</summary>

```python
import sqlite3

con = sqlite3.connect(":memory:", isolation_level=None)
con.executescript("""
  CREATE TABLE crudo (pedido INTEGER, dia TEXT, importe INTEGER);
  INSERT INTO crudo VALUES (1, '2026-03-02', 100), (2, '2026-03-02', 250), (4, '2026-03-03', 50);
  CREATE TABLE ventas (pedido INTEGER, dia TEXT, importe INTEGER);
""")

def cargar_dia(con, dia, fallar=False):
    con.execute("BEGIN")
    try:
        con.execute("DELETE FROM ventas WHERE dia = ?", (dia,))
        if fallar:
            raise RuntimeError("se cayó en el medio")
        con.execute("INSERT INTO ventas SELECT pedido, dia, importe FROM crudo WHERE dia = ?", (dia,))
        con.execute("COMMIT")
    except Exception:
        con.execute("ROLLBACK")
        raise

def foto():
    return con.execute("SELECT * FROM ventas ORDER BY pedido").fetchall()

cargar_dia(con, "2026-03-02")
cargar_dia(con, "2026-03-03")
antes = foto()
cargar_dia(con, "2026-03-02")
print("repetir deja lo mismo:", foto() == antes)
try:
    cargar_dia(con, "2026-03-02", fallar=True)
except RuntimeError as e:
    print(e, "- sigue igual:", foto() == antes)
print(antes)
```

```text
repetir deja lo mismo: True
se cayó en el medio - sigue igual: True
[(1, '2026-03-02', 100), (2, '2026-03-02', 250), (4, '2026-03-03', 50)]
```

El día entra como parámetro. Si la función leyera la fecha de hoy, rehacer marzo en abril escribiría
abril.

</details>

**Para seguir, tenés que poder:** describir cómo rehacés tres meses de una tabla que otros están
leyendo, sin duplicar y sin que vean un estado intermedio; decir cuándo una carga incremental no
ve un borrado, y proponer un objetivo de frescura que se pueda medir desde quien consume.

<details><summary>Qué tiene que decir la respuesta</summary>

- Fijar la versión de la lógica y de la entrada, escribir aparte, comparar totales viejos y nuevos por día, publicar en un paso y avisar qué cambió. Después, rehacer lo que depende de esa tabla.
- Cuando filtra por fecha de modificación: la fila borrada ya no está para mostrar su fecha.
- Por ejemplo: «el 99 % de las ventas aparece en la tabla antes de 30 minutos», medido de punta a punta y no por etapa.

</details>

## Paso 6: datos que no terminan

**Modelo mental.** Un log guarda eventos en orden dentro de cada partición, y cada consumidor
recuerda por dónde va. Ante una caída, algo se pierde o algo se repite; se elige cuál. El momento en
que pasó un hecho y el momento en que se lo procesa son dos relojes distintos.

**Predicción.** Un consumidor lee los mensajes 0 a 4 en un lote y se cae justo después de procesar el
2. Al volver sigue desde el último offset confirmado. ¿Qué mensajes se pierden o se repiten si
confirma el lote antes de procesarlo? ¿Y si lo confirma después?

<details><summary>Respuesta</summary>

Si confirma antes, se pierden el 3 y el 4: quedaron confirmados sin procesar (como mucho una vez). Si
confirma después, se repiten el 0, el 1 y el 2, porque el lote nunca se confirmó (al menos una vez).

</details>

**Notas, en orden.** [Log de eventos](../Eventos/log-de-eventos.md),
[grupo de consumidores](../Eventos/grupo-de-consumidores.md),
[esquema de eventos](../Eventos/esquema-de-eventos.md),
[captura de cambios](../Eventos/captura-de-cambios.md),
[tiempo de evento](../Eventos/tiempo-de-evento.md) y
[estado y checkpoints](../Eventos/estado-y-checkpoints.md). Antes de empezar, releé
[lote o flujo](../Procesamiento/lote-o-flujo.md).

**Ejemplo resuelto.** Para que repetir no cambie el resultado, el offset se guarda en la misma
transacción que el efecto:

```python
import sqlite3

mensajes = [10, 20, 30, 40, 50]

def consumir(juntos):
    con = sqlite3.connect(":memory:", isolation_level=None)
    con.executescript("""CREATE TABLE estado (total INTEGER, desde INTEGER);
                         INSERT INTO estado VALUES (0, 0);""")
    caidas = 1
    while True:
        desde = con.execute("SELECT desde FROM estado").fetchone()[0]
        if desde == len(mensajes):
            return con.execute("SELECT total FROM estado").fetchone()[0]
        con.execute("BEGIN")
        con.execute("UPDATE estado SET total = total + ?", (mensajes[desde],))
        if not juntos:
            con.execute("COMMIT")          # el efecto queda, el offset todavía no
        if desde == 2 and caidas:
            caidas = 0
            if juntos:
                con.execute("ROLLBACK")    # lo que hace la base al caerse el proceso
            continue
        con.execute("UPDATE estado SET desde = desde + 1")
        if juntos:
            con.execute("COMMIT")

print("por separado:", consumir(False), "en la misma transacción:", consumir(True))
```

```text
por separado: 180 en la misma transacción: 150
```

La suma correcta es 150. Por separado, el mensaje 2 se cuenta dos veces. En la misma transacción se
procesa dos veces y cuenta una: eso es lo que promete «exactamente una vez», y deja de valer cuando
el efecto está fuera de la transacción, como un correo o un cobro.

**Caso modificado.** Una ventana suma los eventos ocurridos de 12:00 a 12:05. El **watermark** es la
hora máxima vista menos 20 segundos, y la ventana se cierra cuando la pasa. Llegan, en este orden,
eventos de las 12:04:10, 12:05:05, 12:04:50, 12:05:30, 12:04:55 y 12:06:00. ¿Cuáles entran en la
ventana y cuál llega tarde?

<details><summary>Respuesta</summary>

```python
def seg(t):
    h, m, s = map(int, t.split(":"))
    return h * 3600 + m * 60 + s

fin, demora = seg("12:05:00"), 20
maximo, cerrada = 0, False
for t in ("12:04:10", "12:05:05", "12:04:50", "12:05:30", "12:04:55", "12:06:00"):
    if seg(t) >= fin:
        destino = "otra ventana"
    else:
        destino = "TARDE" if cerrada else "entra"
    maximo = max(maximo, seg(t))
    if not cerrada and maximo - demora >= fin:
        cerrada = True
        destino += ", y cierra la de 12:00"
    print(t, destino)
```

```text
12:04:10 entra
12:05:05 otra ventana
12:04:50 entra
12:05:30 otra ventana, y cierra la de 12:00
12:04:55 TARDE
12:06:00 otra ventana
```

El de 12:04:50 llegó desordenado y entró, porque el watermark estaba en 12:04:45. El de 12:04:55
llegó tarde: el de 12:05:30 ya había llevado el watermark a 12:05:10. Con 60 segundos de tolerancia
habría entrado, y el resultado habría salido más tarde.

</details>

**Para hacer solo.** Un tópico compactado conserva al menos el último valor de cada clave, y un valor
nulo marca un borrado. Llegan `(k1, a) (k2, b) (k1, c) (k2, nulo) (k3, d)`. ¿Qué queda después de
compactar? Un consumidor que ya había leído los dos primeros vuelve cuando también se limpiaron las
marcas de borrado. ¿Con qué se queda y qué está mal?

<details><summary>Respuesta</summary>

```python
log = [("k1", "a"), ("k2", "b"), ("k1", "c"), ("k2", None), ("k3", "d")]

def aplicar(tabla, eventos):
    for k, v in eventos:
        if v is None:
            tabla.pop(k, None)
        else:
            tabla[k] = v
    return tabla

ultimo = {k: i for i, (k, _) in enumerate(log)}
compactado = [(i, *log[i]) for i in sorted(ultimo.values())]
sin_marcas = [(i, k, v) for i, k, v in compactado if v is not None]
print("compactado:", compactado)
print("al día:", aplicar({}, log))
print("atrasado:", aplicar({"k1": "a", "k2": "b"}, [(k, v) for i, k, v in sin_marcas if i >= 2]))
```

```text
compactado: [(2, 'k1', 'c'), (3, 'k2', None), (4, 'k3', 'd')]
al día: {'k1': 'c', 'k3': 'd'}
atrasado: {'k1': 'c', 'k2': 'b', 'k3': 'd'}
```

El atrasado conserva `k2`, que ya no existe en el origen: una fila fantasma. Nunca vio el borrado
porque la marca se limpió antes de que volviera. Por eso el atraso máximo tiene que ser menor que el
plazo en que se conservan esas marcas. Los offsets no se renumeran: quedan huecos.

</details>

**Para seguir, tenés que poder:** decir qué le pasa al orden de los eventos de un pedido al
aumentar las particiones; explicar por qué una fuente sin datos puede frenar todas las ventanas, y
dibujar dónde empieza y dónde termina «exactamente una vez» en un flujo que lee de un log, suma y manda
un correo.

<details><summary>Qué tiene que decir la respuesta</summary>

- Los eventos nuevos pueden caer en otra partición, y nada ordena una respecto de la otra: se puede leer «cancelado» antes que «creado».
- El watermark de un operador con varias entradas es el mínimo, y la partición callada no avanza. Hay que declararla inactiva.
- Cubre la lectura, el estado y la salida que se confirma junto con el checkpoint. El correo queda afuera: se puede mandar dos veces.

</details>

## Paso 7: elegir, pagar y volver atrás

**Modelo mental.** El diseño sale de números: cuántos datos, con qué frescura, cuántas consultas a
la vez y cuánto se puede perder. Cada pieza que se suma trae una copia de los datos, un permiso que
administrar y una guardia que atender. Toda decisión tiene un costo de salida que conviene conocer
antes.

**Predicción.** Un tablero recibe 20 consultas por segundo y cada una tarda 3 segundos. ¿Cuántas hay
en curso a la vez, en promedio? ¿Y si pasan a tardar 30 segundos?

<details><summary>Respuesta</summary>

60 y 600. Es la ley de Little: en curso = llegadas por segundo × duración. Una consulta más lenta
también pide más capacidad. El promedio no dice nada del pico de los lunes a la mañana.

</details>

**Notas, en orden.** [Requisitos de una plataforma](../Arquitectura-de-datos/requisitos-de-una-plataforma.md),
[elección de motores](../Arquitectura-de-datos/eleccion-de-motores.md),
[warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md),
[dominios y federación](../Arquitectura-de-datos/dominios-y-federacion.md),
[costo de una plataforma](../Arquitectura-de-datos/costo-de-una-plataforma.md) y
[migración y recuperación](../Arquitectura-de-datos/migracion-y-recuperacion.md). Las posiciones
encontradas están en [Fundamentos](fundamentos-de-ingenieria-de-datos.md).

**Ejemplo resuelto.** ¿Qué frescura da una cadena por lotes? La ingesta corre cada 15 minutos y tarda
5; la transformación, cada 60 y tarda 10; el tablero se refresca cada 30 y tarda 2. Cada etapa arranca
por su propio reloj:

```python
import random

etapas = [(15, 5), (60, 10), (30, 2)]                 # (cada cuánto corre, cuánto tarda), en minutos
print("peor caso:", sum(cada + tarda for cada, tarda in etapas))

random.seed(1)
def demora():
    llega = t = random.uniform(0, 60)
    for cada, tarda in etapas:
        fase = random.uniform(0, cada)                # cuándo arranca el reloj de esta etapa
        t += (fase - t) % cada + tarda                # espera la próxima corrida y su duración
    return t - llega

muestras = sorted(demora() for _ in range(200_000))
print("promedio:", round(sum(muestras) / len(muestras)), "p99:", round(muestras[198_000]),
      "máximo visto:", round(muestras[-1]))
```

```text
peor caso: 122
promedio: 69 p99: 110 máximo visto: 122
```

El peor caso es la suma de los intervalos y las duraciones. Bajar la ingesta a un minuto mejora 14
minutos de 122; encadenar las etapas, para que cada una arranque cuando termina la anterior, quita
las esperas de 60 y de 30. Conviene hacer esta cuenta antes de aceptar que hace falta un flujo.

**Caso modificado.** Hay que sacar 50 TB de una nube por internet. La lista, inventada, cobra por
tramos: los primeros 10 TB del mes a 0,09 USD por GB, los 40 siguientes a 0,08, los 100 siguientes a
0,07 y el resto a 0,05. ¿Cuánto cuesta? ¿Y 120 TB? ¿Es ese el costo de cambiar de plataforma?

<details><summary>Respuesta</summary>

```python
tramos = [(10, 0.09), (40, 0.08), (100, 0.07), (float("inf"), 0.05)]

def egreso(tb):
    total = 0
    for tamano, precio in tramos:
        usado = min(tb, tamano)
        total += usado * 1024 * precio
        tb -= usado
    return round(total)

print(egreso(50), egreso(120))
```

```text
4198 9216
```

En dólares. Para una cuenta real, usá la lista vigente de tu proveedor; los precios con fecha están
en [motores analíticos](../../Datos/Modelado-y-almacenamiento/motores-analiticos.md). El egreso
suele ser la parte chica: también hay que reescribir consultas, pipelines y permisos, y correr las
dos plataformas en paralelo mientras se comparan (lectura de la base; no hay una fuente que lo
mida).

</details>

**Para hacer solo.** Un proceso lee de un log y suma en una tabla con versiones. El offset vive en el
consumidor, aparte de la tabla. Las filas de las versiones 4 y 5 salieron con un error de código. Se
corrige el código, se vuelve la tabla a la versión 3 y se reinicia el proceso. Simulalo: ¿qué falta
en la tabla? ¿Qué más había que mover?

<details><summary>Respuesta</summary>

```python
log = [10, 20, 30, 40, 50, 60]

def simular(mover_offset):
    versiones = [[]]                          # versión 0: la tabla vacía
    offset_de = [0]                           # hasta dónde había leído cada versión
    def procesar(offset, hasta, con_error):
        while offset < hasta:
            valor = log[offset]
            if con_error and offset >= 3:     # el error empieza en el mensaje 3
                valor = -valor
            versiones.append(versiones[-1] + [valor])
            offset += 1
            offset_de.append(offset)
        return offset
    offset = procesar(0, 5, con_error=True)   # versiones 1 a 5
    versiones.append(versiones[3])            # volver a la 3 es una versión nueva
    offset_de.append(offset_de[3])
    if mover_offset:
        offset = offset_de[3]
    procesar(offset, 6, con_error=False)
    return versiones[-1]

print("solo la tabla:", simular(False))
print("tabla y offset:", simular(True))
```

```text
solo la tabla: [10, 20, 30, 60]
tabla y offset: [10, 20, 30, 40, 50, 60]
```

Si se vuelve solo la tabla, faltan 40 y 50: el consumidor ya los había confirmado y sigue desde el
6.º mensaje. No aparece ningún error. Hay que frenar a quien escribe, elegir el corte, volver la
tabla y también el offset, y comprobar que el log todavía retenga esos mensajes. La secuencia es
lectura de la base: ninguna fuente leída la trata como una unidad.

</details>

**Para seguir, tenés que poder:** defender una arquitectura en una página. Tomá este caso: una empresa
con 2 TB de historia, 5 GB nuevos por día, 40 personas que miran tableros a la mañana, un equipo de
tres y un pedido de «tiempo real» del área comercial. Escribí los requisitos con número, las piezas
que ponés, las que dejás afuera y el dato que te haría cambiar de respuesta.

<details><summary>Qué tiene que decir la respuesta</summary>

No hay una sola respuesta (lectura de la base). Una defendible:

- Preguntar qué decisión cambia con el dato fresco y ponerle un número antes de aceptar «tiempo real». Si nadie actúa en minutos, van lotes, quizá más seguidos.
- Con ese volumen, un solo motor analítico y un orquestador. Dejar afuera el log de eventos, el segundo motor y el procesamiento distribuido.
- Para tres personas pesa más la guardia que el precio por consulta, y eso inclina hacia un servicio administrado.
- Cambiarían la respuesta un segundo motor que tenga que escribir las mismas tablas, una acción automática en segundos o una carga medida que no entre en una máquina.

La respuesta está mal si nombra productos antes que números, o si no dice qué la haría cambiar.

</details>

## Las seis preguntas del final

Con los siete pasos hechos, tendrías que poder contestar estas sin abrir una nota. Cada enlace lleva a
donde se controla la respuesta.

1. ¿Cómo reproceso tres meses sin duplicar ni romper a quien lee? [Reproceso de datos](../Pipelines/reproceso-de-datos.md).
2. Me piden tiempo real: ¿lo necesito o alcanza con lotes? [Lote o flujo](../Procesamiento/lote-o-flujo.md).
3. ¿Warehouse administrado o lakehouse abierto, y qué dato me haría cambiar? [Warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md).
4. Una tarea no termina nunca: ¿qué pasa y qué hago? [Sesgo de datos](../Procesamiento/sesgo-de-datos.md).
5. ¿Qué garantiza «exactamente una vez» y dónde deja de valer? [Estado y checkpoints](../Eventos/estado-y-checkpoints.md).
6. Otro equipo cambia una columna y se rompen tableros: ¿cómo lo evito? [Contrato de datos](../Pipelines/contrato-de-datos.md).

## Práctica con herramientas de verdad

Los ejercicios enseñan los mecanismos, no las herramientas. Para eso, el
[Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) lleva un
proyecto de punta a punta en seis módulos: pipelines, orquestación, warehouses y lakehouses,
analytics engineering, plataforma para IA y operación. Según su README, «All videos, materials, and
homework are free and open-source». El material de motores distribuidos y de flujo quedó en el archivo
de `cohorts/2026/`. Conviene después del paso 5. Lo demás para leer está en las
[fuentes](fuentes-de-ingenieria-de-datos.md), y los términos, en el
[glosario](glosario-de-ingenieria-de-datos.md).
