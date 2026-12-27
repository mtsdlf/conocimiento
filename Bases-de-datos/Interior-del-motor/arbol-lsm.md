---
resumen: >-
  Un árbol LSM junta las escrituras en memoria, las baja al disco como archivos ordenados que no se
  modifican y los fusiona después; escribe barato a cambio de leer en varios lugares y compactar siempre.
estado: vigente
estabilidad: estable
fuentes:
  - "O'Neil y otros, The Log-Structured Merge-Tree (1996), abstract: https://www.cs.umb.edu/~poneil/lsmtree.pdf"
  - "Luo y Carey, LSM-based Storage Techniques: A Survey (v3, 2019), §1 a 3: https://arxiv.org/pdf/1812.07527"
  - "RocksDB wiki, RocksDB Overview (memtable, archivos y WAL; párrafos pertinentes): https://github.com/facebook/rocksdb/wiki/RocksDB-Overview"
  - "RocksDB wiki, Compaction: https://github.com/facebook/rocksdb/wiki/Compaction (párrafos pertinentes)"
  - "RocksDB wiki, Tuning Guide: https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide (párrafos pertinentes)"
  - "RocksDB wiki, Write Stalls: https://github.com/facebook/rocksdb/wiki/Write-Stalls (párrafos pertinentes)"
  - "RocksDB wiki, Bloom Filter: https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter (párrafos pertinentes)"
  - "Mark Callaghan, Read, write & space amplification - pick 2 (2015): http://smalldatum.blogspot.com/2015/11/read-write-space-amplification-pick-2_23.html"
  - "Athanassoulis y otros, Designing Access Methods: The RUM Conjecture (EDBT 2016), abstract y enunciado: https://openproceedings.org/2016/conf/edbt/paper-12.pdf"
  - "Apache Cassandra, Tombstones: https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/tombstones.html (párrafos pertinentes)"
  - "Discord, How Discord Stores Billions of Messages (2017): https://discord.com/blog/how-discord-stores-billions-of-messages (párrafos pertinentes)"
  - "Bases-de-datos/.investigacion/interior-del-motor.md (sección 4)"
aliases: [LSM, LSM-tree, log-structured merge-tree, memtable, SSTable, tombstone, compactación LSM, amplificación de escritura, write amplification]
creado: 2026-12-26
revisado: 2026-12-27
---

# Árbol LSM

Un árbol LSM junta las escrituras en memoria, las baja al disco como archivos ordenados que no se
modifican y los fusiona después; escribe barato a cambio de leer en varios lugares y compactar siempre.

Un [árbol B](arbol-b.md) modifica la página donde va cada clave. Si las claves llegan desordenadas y el
índice no entra en memoria, cada inserción puede leer y escribir una página distinta. O'Neil y otros
propusieron en 1996 no ir a esa página: su diseño «defers and batches index changes» y los baja en
cascada, «reminiscent of merge sort». Las siglas son de *log-structured merge*.

## De la memoria al disco, y del disco al disco

1. **Memtable.** Cada escritura va a una estructura ordenada en memoria. Para no perderla en una caída,
   también se anota en un [registro de escrituras](registro-de-escrituras.md).
2. **Bajada.** Cuando la memtable se llena, se escribe entera como un archivo ordenado por clave, y el
   registro que la cubría se puede borrar. A ese archivo se lo llama **SSTable**.
3. **Inmutable.** El archivo no se toca más. Cambiar una clave es escribirla otra vez; la versión más nueva
   gana.
4. **Compactación.** En segundo plano, el motor fusiona archivos, se queda con la última versión de cada
   clave y borra los viejos.

```mermaid
flowchart LR
  E[Escritura] -->|se anota en| W[Registro]
  E -->|entra a| M[Memtable]
  M -->|al llenarse baja como| N0[Nivel 0: archivos recientes]
  N0 -->|se fusionan en| N1[Nivel 1]
  N1 -->|se fusionan en| N2[Nivel 2, diez veces mayor]
```

Buscar una clave recorre el camino al revés: memtable, archivos recientes y después cada nivel, hasta
encontrarla. Para no abrir archivos de más, cada uno lleva un **filtro de Bloom**, un resumen chico que
responde «seguro que no está» o «puede estar». Con unos 10 bits por clave se equivoca cerca del 1 % de las
veces, siempre hacia «puede estar». Para rangos no sirve, y hay que mirar todos los niveles.

## Las tres cuentas que hay que hacer

La guía de RocksDB, una biblioteca de almacenamiento LSM, mide el costo con tres razones, llamadas
**amplificaciones**:

- **De escritura**: bytes que llegan al disco por cada byte escrito en la base.
- **De lectura**: lecturas de disco por consulta.
- **De espacio**: tamaño en disco dividido por el tamaño de los datos.

Su ejemplo tiene 500 GB en niveles de 512 MB, 512 MB, 5 GB, 51 GB y 512 GB:

- Espacio: la suma da unos 569 GB, y 569 / 500 = 1,14.
- Escritura: 1 por bajar al nivel 0, 2 por entrar al 1 y 10 por cada uno de los tres niveles siguientes.
  Son 1 + 2 + 10 + 10 + 10 = 33.

El 10 sale de la razón entre niveles: meter 1 GB en un nivel diez veces mayor obliga a reescribir unos
10 GB que ya estaban. Si la aplicación escribe 10 MB por segundo, el disco escribe 330. Con un disco de
200 MB por segundo, esa carga no se sostiene (cuenta propia sobre el ejemplo).

## Fusionar seguido o dejar acumular

| Política | Cómo guarda | Qué favorece |
|---|---|---|
| Por niveles (*leveling*) | un grupo ordenado por nivel, se reescribe seguido | leer y ahorrar espacio |
| Por tandas (*tiering*) | varios grupos por nivel, se fusionan juntos | escribir |

Callaghan lo resume en que un algoritmo «can optimize for at most two from read, write and space
amplification». Athanassoulis y otros lo formularon como conjetura (RUM), no como teorema. La compactación
que RocksDB llama *level* es, según su wiki, una mezcla de las dos.

> [!IMPORTANT]
> **¿Un LSM escribe menos que un árbol B?** Callaghan dice que sí: «an LSM has less write amplification
> than a B-Tree». Luo y Carey advierten que la fusión por niveles «still incurs relatively high write
> amplification», y el ejemplo oficial de RocksDB da 33. Las dos cosas conviven, porque la comparación
> depende de la política, del tamaño de las filas y de cuánto entra en memoria. Lo que sí cambia siempre es
> el tipo de escritura: grandes y en orden en lugar de chicas y dispersas. No hay acá una medición propia
> ni una cifra general.

## Borrar también es escribir

Un archivo inmutable no permite sacar una clave. Borrar es escribir una marca, el **tombstone**, que tapa
las versiones anteriores hasta que una compactación elimina todo. Mientras tanto, los datos borrados ocupan
lugar y las lecturas pasan por encima de las marcas.

Discord lo contó en 2017, con Cassandra, una base repartida que usa LSM. En un canal habían borrado
millones de mensajes y quedaba uno. Al abrirlo, la base tenía que «effectively scan millions of message
tombstones». También descubrieron que escribir `null` crea una marca: la tabla tenía 16 columnas, cada
mensaje usaba 4 en promedio, y generaban 12 marcas por mensaje «for no reason».

En Cassandra, que guarda varias copias, las marcas esperan además un tiempo de gracia. Si una copia estuvo
caída más que ese plazo, puede no enterarse del borrado, y el dato vuelve.

## Cuando la compactación no alcanza a las escrituras

La falla típica no se ve en las pruebas cortas. La escritura es rápida hasta que los archivos sin fusionar
se acumulan. Entonces el motor frena o detiene las escrituras a propósito (**write stall**), porque si no
crecerían sin límite el espacio y las lecturas. En RocksDB pasa por tres motivos: demasiadas memtables sin
bajar, demasiados archivos en el nivel 0 o demasiados bytes pendientes. Basta con que lo dispare un grupo de
claves para que frene la base entera.

1. Buscá en el log las líneas `Stalling writes because…` o `Stopping writes because…`: dicen cuál de los
   tres motivos fue.
2. Calculá la amplificación real: escritura del disco (con `iostat`) dividida por escritura de la base.
3. Si el disco está al límite, bajá la amplificación con otra política o escribí menos. Si sobra disco, dale
   más hilos a la compactación.
4. Si lo lento son las lecturas de un rango con muchos borrados, sospechá de los tombstones.

Una prueba de carga tiene que durar lo suficiente para llegar a ese régimen; en los primeros minutos
solo se mide la memoria (lectura de la base).

## Las cargas que le convienen a un LSM

Conviene cuando dominan las inserciones y actualizaciones, los datos no entran en memoria y se busca por
clave: métricas, mensajes, eventos, estado de un proceso en flujo. El árbol B sigue siendo mejor punto de
partida con muchas lecturas por rango o si importa que la latencia no varíe (lectura de la base, apoyada en
O'Neil y Callaghan). Casi nunca se elige suelto: viene con el motor, así que la pregunta práctica es qué
estructura usa la [base que se está eligiendo](../Elegir-una-base/criterios-de-eleccion.md).

«Compactar» nombra tres operaciones distintas. Acá es fusionar archivos ordenados dentro del motor. En un
[log de eventos](../../Ingenieria-de-datos/Eventos/log-de-eventos.md) es quedarse con el último mensaje de
cada clave. En una [tabla abierta](../../Ingenieria-de-datos/Tablas-abiertas/mantenimiento-de-tablas.md)
es juntar archivos chicos.

Para ir más hondo conviene la sección 2 de Luo y Carey, con los dibujos de las dos políticas y la tabla
de costos. Para operar, sirve la sección de amplificaciones de la guía de RocksDB.
