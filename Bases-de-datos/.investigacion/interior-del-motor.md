# Investigación: Bases-de-datos/Interior-del-motor (2026-12-26)

## Cómo leer este informe

- Marcas: **[L]** leí la sección citada entera. **[F]** abrí la página o el PDF y leí solo los párrafos pertinentes (localizados por búsqueda), no el documento completo. **[M]** abstract o metadatos. **[S]** resumen secundario o resultado de buscador.
- Puntaje A/P/E/U = autoridad, profundidad, ejemplos, unicidad (1 a 3). «Pri» primaria, «Sec» secundaria.
- **PostgreSQL 19 salió el 2026-11-19**; `/docs/current/` ya es la 19. Lo que dependa de versión está marcado. Las notas viejas de la base miden en 18.4.
- Las citas van literales. «Inferencia» marca lo que no dice ninguna fuente leída.

## Desvíos del árbol (leer antes de escribir)

1. El campo suele partir el interior en **almacenamiento** (páginas, buffer pool, métodos de acceso: B-tree y LSM), **transacciones** (WAL y recuperación, control de concurrencia/MVCC) y **procesamiento de consultas** (optimizador y ejecución). Ver Hellerstein, Stonebraker y Hamilton, *Architecture of a Database System* (https://courses.cs.washington.edu/courses/cse544/20wi/papers/DBArchitecture.pdf) [F]. Las siete notas calzan; conviene ordenarlas así en la entrada de la vertical.
2. **Decodificación lógica** dentro de `registro-de-escrituras` se solapa con `Ingenieria-de-datos/Eventos/captura-de-cambios` (slots, foto inicial, borrados). Propuesta: acá solo «el WAL físico se puede traducir a cambios por fila, y el slot retiene WAL»; el resto, allá.
3. **Ejecución vectorizada** sola queda coja: la literatura la define contra Volcano (fila a fila) y contra la compilación de consultas. La nota debería cubrir los tres modelos. El formato columnar en disco ya tiene nota (`Tablas-abiertas/formato-columnar`) y `oltp-y-olap.md` explica por qué columnas.
4. **Algoritmos de unión** son parte del ejecutor, no del optimizador; dejarlos en `optimizador-de-consultas` sirve si se presentan como «lo que el optimizador elige». La unión distribuida ya está aparte.
5. `Bases-de-datos/SQL/indice.md` dice que el árbol B «queda fuera del tema»: al crear `arbol-b` hay que actualizar esa frase y enlazar. `nivel-de-aislamiento.md` menciona MVCC: enlazar a `versiones-de-fila`.

---

## 1. pagina-y-buffer-pool

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| PostgreSQL, Database Page Layout https://www.postgresql.org/docs/current/storage-page-layout.html | Pri | 3/2/2/2 | F |
| PostgreSQL, buffer manager README https://raw.githubusercontent.com/postgres/postgres/master/src/backend/storage/buffer/README | Pri | 3/3/2/3 | F (reemplazo y anillos) |
| PostgreSQL, Resource Consumption https://www.postgresql.org/docs/current/runtime-config-resource.html | Pri | 3/2/2/2 | F |
| Crotty, Leis, Pavlo, «Are You Sure You Want to Use MMAP…», CIDR 2022 https://www.cidrdb.org/cidr2022/papers/p13-crotty.pdf | Pri | 3/3/3/3 | F (abstract y conclusiones) |
| Hellerstein et al., Architecture of a Database System (2007), §5 https://courses.cs.washington.edu/courses/cse544/20wi/papers/DBArchitecture.pdf (copia de curso) | Sec | 3/3/1/2 | F (§5.1–5.2) |
| PostgreSQL, pg_buffercache https://www.postgresql.org/docs/current/pgbuffercache.html | Pri | 3/2/2/2 | F |

### Qué es y mecanismo

- «Every table and index is stored as an array of pages of a fixed size (usually 8 kB, although a different page size can be selected when compiling the server).» https://www.postgresql.org/docs/current/storage-page-layout.html
- Anatomía de la página (misma URL): cabecera de 24 bytes, arreglo de identificadores de ítem («4 bytes per item»), espacio libre, ítems y espacio especial. «New item identifiers are allocated from the start of this area, new items from the end.» El identificador no se mueve hasta liberarse, así que sirve de referencia estable (es lo que apunta un índice). El primer campo de la cabecera registra la última entrada de WAL que tocó la página (engancha con la nota 2).
- El buffer pool es la caché de páginas que administra el motor. PostgreSQL elige víctima con «a simple clock-sweep algorithm»: cada buffer tiene un contador de uso que sube al fijarlo (pin) y una «manecilla» circular lo recorre. README.
- Anillos para no arrasar la caché: «A page that has been touched only by such a scan is unlikely to be needed again soon, so instead of running the normal clock-sweep algorithm and blowing out the entire buffer cache, a small ring of buffers is allocated»; lectura masiva: «at least 256KB»; escritura masiva: 16MB; tope 1/8 de shared_buffers. README.
- Por qué el motor y no el sistema operativo: si usa la interfaz normal de archivos, «the OS buffering can confound the intention of the DBMS logic by silently postponing or reordering writes». Hellerstein et al. §5.2.

### Ejemplo

Pedir el pedido 48.213 (el ejemplo de `oltp-y-olap.md`) lee la página de 8 kB que lo contiene, con todas las filas vecinas; sumar una columna de todo un año lee todas las páginas con todas las columnas. Inferencia construida sobre el formato de página.

### Se gana y se paga; decisión

- «The default is typically 128 megabytes (128MB)»; en servidor dedicado, «a reasonable starting value for shared_buffers is 25% of the memory in your system … it is unlikely that an allocation of more than 40% of RAM to shared_buffers will work better», porque PostgreSQL «also relies on the operating system cache». Y más shared_buffers suele exigir más max_wal_size. https://www.postgresql.org/docs/current/runtime-config-resource.html
- Es una decisión propia de PostgreSQL (doble caché). Otros motores usan E/S directa; Hellerstein et al. discuten raw device y archivo grande y reportan una sola medición: «only a 6% degradation» de archivo grande contra raw en TPC-C. No leí fuente primaria de InnoDB sobre su recomendación de tamaño: **no generalizar el 25%**.
- `work_mem` es otra memoria, por operación: el total «could be many times the value of work_mem». Misma URL.

### Cómo falla y diagnóstico

- Síntoma: el conjunto activo no entra en memoria y cada consulta va a disco. Ver `blks_hit` y `blks_read` en https://www.postgresql.org/docs/current/monitoring-stats.html. Trampa literal de `blks_hit`: «this only includes hits in the PostgreSQL buffer cache, not the operating system's file system cache». Un `blks_read` no implica lectura física.
- `pg_buffercache` muestra qué hay en la caché y trae `pg_buffercache_usage_counts()`. https://www.postgresql.org/docs/current/pgbuffercache.html
- PostgreSQL 18 agregó E/S asíncrona (`io_method`) para recorridos secuenciales, bitmap y vacuum. https://www.postgresql.org/docs/release/18.0/

### Se confunde con

- **mmap** / caché del SO: el paper concluye «mmap is not a suitable replacement for a traditional buffer pool» y da cuándo no usarlo: «You need to perform updates in a transactionally safe fashion», «You want to handle page faults without blocking on slow I/O or need explicit control over what data is in memory», «You care about error handling and need to return correct results», «You require high throughput on fast persistent storage devices». https://www.cidrdb.org/cidr2022/papers/p13-crotty.pdf
- Caché de aplicación (Redis): guarda resultados, no páginas. Inferencia.
- Página de base de datos ≠ página del SO ≠ sector de disco («commonly 512 bytes each»; PostgreSQL escribe 8192). https://www.postgresql.org/docs/current/wal-reliability.html

### Recurso canónico

Página *Database Page Layout* de PostgreSQL (fijarse en que los ítems crecen desde el final y los punteros desde el principio) y la sección «Buffer Ring Replacement Strategy» del README. Para el «por qué no mmap», el paper de CIDR 2022 (introducción y conclusiones).

---

## 2. registro-de-escrituras

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| PostgreSQL 28.3 WAL https://www.postgresql.org/docs/current/wal-intro.html | Pri | 3/2/1/2 | L |
| PostgreSQL Reliability https://www.postgresql.org/docs/current/wal-reliability.html | Pri | 3/3/2/3 | L |
| PostgreSQL Asynchronous Commit https://www.postgresql.org/docs/current/wal-async-commit.html | Pri | 3/2/2/2 | L |
| PostgreSQL WAL Configuration https://www.postgresql.org/docs/current/wal-configuration.html | Pri | 3/3/2/2 | F |
| PostgreSQL Continuous Archiving and PITR https://www.postgresql.org/docs/current/continuous-archiving.html | Pri | 3/3/3/2 | F |
| PostgreSQL Logical Decoding Concepts https://www.postgresql.org/docs/current/logicaldecoding-explanation.html | Pri | 3/3/1/2 | F |
| PostgreSQL wiki, Fsync Errors https://wiki.postgresql.org/wiki/Fsync_Errors | Pri (del proyecto) | 2/3/2/3 | F |
| Rebello et al., «Can Applications Recover from fsync Failures?», USENIX ATC 2020 https://www.usenix.org/system/files/atc20-rebello.pdf | Pri | 3/3/3/3 | F (abstract y conclusiones) |
| Mohan et al., ARIES, TODS 1992 https://web.stanford.edu/class/cs345d-01/rl/aries.pdf (OCR ruidoso) | Pri | 3/3/1/3 | M |
| Pillai et al., «All File Systems Are Not Created Equal», OSDI 2014 https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-pillai.pdf | Pri | 3/3/2/2 | M |
| GitLab, postmortem 2017-01-31 https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/ | Pri | 2/2/3/3 | F |

### Qué problema resuelve y mecanismo

- Regla central: «changes to data files (where tables and indexes reside) must be written only after those changes have been logged, that is, after WAL records describing the changes have been flushed to permanent storage.» Por eso no hace falta bajar las páginas en cada commit; tras una caída se rehace desde el log («roll-forward recovery, also known as REDO»). wal-intro.
- La ganancia: el WAL se escribe en secuencia y «one fsync of the WAL file may suffice to commit many transactions» (group commit). wal-intro.
- ARIES, el diseño de referencia: WAL, «repeating history to redo all missing updates before performing the rollbacks of the loser transactions», un LSN en cada página, checkpoints difusos. Abstract, PDF de Stanford (cita recompuesta de un OCR a dos columnas: cotejar antes de publicarla). **No confundir**: PostgreSQL hace redo desde el último checkpoint pero no tiene undo de datos al estilo ARIES, porque las versiones viejas quedan en la tabla (inferencia a partir de MVCC; no la sustenta una frase leída).
- Checkpoint: «all dirty data pages are flushed to disk and a special checkpoint record is written to the WAL file». Por defecto se dispara cada `checkpoint_timeout` o al acercarse a `max_wal_size`: «The default settings are 5 minutes and 1 GB, respectively.» Se reparte en el tiempo (`checkpoint_completion_target` 0.9). wal-configuration.
- Trato: checkpoints más seguidos = recuperación más rápida, pero más escritura; con `full_page_writes`, «the first modification of a data page after each checkpoint results in logging the entire page content». wal-configuration.
- Escrituras parciales (torn pages): para protegerse, «PostgreSQL periodically writes full page images to permanent WAL storage before modifying the actual page on disk». wal-reliability.
- Capas que mienten: caché del SO, de la controladora y del disco; muchos SSD «have volatile write-back caches», y «many of these do not honor cache flush commands by default». Herramienta: diskchecker.pl; `pg_test_fsync` para medir. wal-reliability.

### Durabilidad como perilla

- Commit asíncrono: responde antes de bajar el WAL. «The risk that is taken by using asynchronous commit is of data loss, not data corruption.» Ventana máxima: «three times wal_writer_delay». No usarlo si el cliente actúa hacia afuera (ejemplo del cajero). wal-async-commit.
- `fsync=off` es otra cosa: puede dar «arbitrarily bad corruption». Misma URL. Solo si la base entera se puede recrear (https://www.postgresql.org/docs/current/runtime-config-wal.html).

### Recuperación a un punto (PITR)

- Copia base + secuencia **continua** de WAL archivado. «It is not necessary to replay the WAL entries all the way to the end … it is possible to restore the database to its state at any time since your base backup was taken.» continuous-archiving.
- «We do not need a perfectly consistent file system backup as the starting point.» Segmentos de 16MB. `pg_dump` no sirve: son copias lógicas «and do not contain enough information to be used by WAL replay». Solo se restaura el clúster entero. Misma URL.
- Líneas de tiempo: cada recuperación abre una nueva, para no pisar el WAL anterior y poder probar varios puntos. Misma URL.
- Ejemplo concreto (inferencia de procedimiento sobre esa página): copia base del domingo, WAL archivado, `DELETE` erróneo el miércoles 14:32 → restaurar copia en otro servidor, `restore_command`, objetivo de recuperación 14:31, verificar, exportar lo borrado.

### Decodificación lógica

- «the process of extracting all persistent changes to a database's tables into a coherent, easy to understand format», decodificando el WAL, «which describe changes on a storage level». logicaldecoding-explanation.
- Un slot lógico emite cada cambio una vez en operación normal, pero tras una caída puede retroceder: «Logical decoding clients are responsible for avoiding ill effects from handling the same message more than once.» Misma URL.
- **Volátil (PG 19)**: con `wal_level=replica`, la decodificación se activa sola al crear el primer slot lógico (`effective_wal_level`), sin reinicio. https://www.postgresql.org/docs/release/19.0/ . En versiones anteriores hacía falta `wal_level=logical` con reinicio.

### Cómo falla y diagnóstico

1. **pg_wal llena el disco.** Si el archivado falla repetidamente, «old WAL files will accumulate in pg_wal until the situation is resolved. A slow or failed standby server that uses a replication slot will have the same effect». wal-configuration. Los slots «persist across crashes and know nothing about the state of their consumer(s). They will prevent removal of required resources even when there is no connection using them» y en el extremo pueden forzar el apagado por wraparound (logicaldecoding-explanation). Mitigación: `max_slot_wal_keep_size` (por defecto -1, ilimitado; al acotarlo, el consumidor atrasado puede quedar inservible) e `idle_replication_slot_timeout` (0 = desactivado). https://www.postgresql.org/docs/current/runtime-config-replication.html . Diagnóstico: `pg_replication_slots`.
2. **fsync que falla (fsyncgate 2018).** PostgreSQL ahora hace PANIC (parche en 12, retroportado a 11, 10, 9.6, 9.5, 9.4). Wiki. En Linux < 4.13 «retrying fsync() can falsely report success». Parámetro `data_sync_retry` (off por defecto): en algunos SO «the second attempt may be reported as successful, when in fact the data has been lost» (https://www.postgresql.org/docs/current/runtime-config-error-handling.html). Rebello et al. estudian ext4, XFS y Btrfs y PostgreSQL, LMDB, LevelDB, SQLite y Redis: «although applications use many failure-handling strategies, none are sufficient»; «The widely perceived crash-restart fix in the face of fsync failures does not always work».
3. **Copias que no existen (GitLab, 2017).** Borraron datos del primario y, al ir por los `pg_dump`, «we found out they were not there. The S3 bucket was empty»: corría pg_dump 9.2 contra una base 9.6. Perdieron cambios entre 17:20 y 00:00 UTC, «roughly 5,000 projects». Lección para la nota: la restauración se ensaya.
4. **Ráfagas por checkpoint.** `checkpoint_warning` avisa en el log; mirar `num_timed` contra `num_requested` en `pg_stat_checkpointer` (vista en monitoring-stats). Si hay muchos pedidos, subir `max_wal_size`.

### Se confunde con

- WAL ≠ respaldo ≠ réplica. WAL sin copia base no recupera; réplica copia también el `DELETE` erróneo (inferencia).
- WAL de base relacional ≠ log de eventos (`Eventos/log-de-eventos`): el primero es físico e interno, y se recicla.
- WAL físico ≠ decodificación lógica.
- SQLite «WAL mode» es un modo de journal con checkpoint propio (https://www.sqlite.org/wal.html) [F, no citado en detalle].

### Recurso canónico

Capítulo 28 «Reliability and the Write-Ahead Log» de PostgreSQL (empezar por 28.1 y fijarse en las capas de caché) y 25.3 para PITR (líneas de tiempo y caveats). ARIES solo para quien quiera el diseño original.

---

## 3. arbol-b

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| PostgreSQL B-Tree Indexes (implementación) https://www.postgresql.org/docs/current/btree.html | Pri | 3/3/2/2 | F |
| PostgreSQL nbtree README https://raw.githubusercontent.com/postgres/postgres/master/src/backend/access/nbtree/README | Pri | 3/3/1/3 | F (inicio) |
| Winand, Anatomy of an SQL Index https://use-the-index-luke.com/sql/anatomy | Sec, practicante reconocido | 3/2/3/2 | F (página de entrada del capítulo) |
| PostgreSQL Index-Only Scans https://www.postgresql.org/docs/current/indexes-index-only-scans.html | Pri | 3/2/3/2 | F |
| Percona, «UUIDs are Popular, but Bad for Performance» https://www.percona.com/blog/uuids-are-popular-but-bad-for-performance-lets-discuss/ | Sec, **proveedor** | 2/2/3/2 | F |
| Graefe, *Modern B-Tree Techniques* (2011), doi 10.1561/1900000028 | Sec | 3/3/?/3 | **no leído** (de pago) |

### Qué es y mecanismo

- Winand: la base combina dos estructuras, «a doubly linked list and a search tree. These two structures explain most of the database's performance characteristics.» El índice «is pure redundancy».
- Divisiones: «New leaf pages are added to a B-Tree index when an existing leaf page cannot fit an incoming tuple.» La división inserta un enlace en el padre, que puede dividirse; «Page splits “cascade upwards” in a recursive fashion», y al dividir la raíz el árbol gana un nivel. btree.html. El árbol se mantiene balanceado porque crece por arriba (inferencia estándar).
- Concurrencia: PostgreSQL implementa Lehman y Yao, que «adds a right-link pointer to each page» para detectar una división concurrente. README.
- En PostgreSQL «All indexes … are secondary indexes», separados del heap; en InnoDB y SQL Server la tabla puede ser el índice (clustered). index-only-scans; Winand.
- Index-only scan: requiere que las columnas estén en el índice y además visibilidad: «Visibility information is not stored in index entries, only in heap entries», así que solo conviene con el mapa de visibilidad al día (lo mantiene vacuum). index-only-scans. Ejemplo oficial: `CREATE INDEX tab_x_y ON tab(x) INCLUDE (y);`.

### Se gana y se paga

- Lectura puntual y rangos ordenados; costo en cada escritura y espacio (ya en `indice.md`; no repetir).
- Versiones de MVCC ensucian el índice: cambiar una columna indexada obliga a entradas nuevas «for each and every index on the table». PostgreSQL amortigua con borrado de abajo hacia arriba y deduplicación (posting lists), que también puede «buy time» cuando una transacción larga bloquea la limpieza. btree.html.

### Cómo falla y diagnóstico

- **Claves aleatorias** (InnoDB, clustered): «all b-tree leaf pages are susceptible to receive the new row, there are no hot pages. Rows inserted out of the primary key order cause page splits causing a low filling factor.» Con tabla mayor que el buffer pool, la inserción pasa a estar limitada por E/S. Percona. Vale para índices clustered; en PostgreSQL el efecto es sobre el índice, no sobre el heap (inferencia). La página contiene un error menor (llama «purely random (version 3)» a UUID; el aleatorio es v4): no copiar esa clasificación.
- **Índice inflado**: ver https://www.postgresql.org/docs/current/routine-reindex.html [F]. Remedio: `REINDEX`.
- **PG 18** agrega «skip scan» para índices multicolumna (https://www.postgresql.org/docs/release/18.0/), ya mencionado en `indice.md`.

### Decisión / confusiones

- Es el índice por defecto para igualdad, rango y orden; se discute contra LSM cuando domina la escritura (nota 4).
- «B-tree» suele significar B+tree (datos en hojas enlazadas): **sin fuente leída que lo afirme literalmente**; declararlo o verificar en Graefe/Comer.
- B-tree ≠ árbol binario; índice ≠ clave primaria (inferencia).
- Ejemplo de cuentas (cálculo propio, rotular así): con ~200-400 claves por página de 8 kB, tres niveles cubren millones de filas y cuatro, miles de millones; una búsqueda lee 3-4 páginas, con las superiores casi siempre en caché.

### Recurso canónico

Winand, capítulo «Anatomy of an SQL Index» (nodos hoja, árbol, «slow indexes»); para PostgreSQL, «B-Tree Indexes → Implementation» (splits, borrado y deduplicación). Sin licencia abierta en Winand: se enlaza.

---

## 4. arbol-lsm

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| O'Neil et al., «The Log-Structured Merge-Tree» (1996) https://www.cs.umb.edu/~poneil/lsmtree.pdf | Pri | 3/3/2/3 | M |
| Luo y Carey, «LSM-based Storage Techniques: A Survey» https://arxiv.org/pdf/1812.07527 (v3, 2019) | Sec académica | 3/3/2/3 | F (§1–3) |
| RocksDB wiki, Compaction https://github.com/facebook/rocksdb/wiki/Compaction | Pri | 3/3/2/2 | F |
| RocksDB wiki, Tuning Guide https://github.com/facebook/rocksdb/wiki/RocksDB-Tuning-Guide | Pri | 3/3/3/2 | F |
| RocksDB wiki, Write Stalls https://github.com/facebook/rocksdb/wiki/Write-Stalls | Pri | 3/2/3/3 | F |
| RocksDB wiki, Bloom Filter https://github.com/facebook/rocksdb/wiki/RocksDB-Bloom-Filter | Pri | 3/2/2/2 | F |
| Callaghan, «Read, write & space amplification - pick 2» (2015) http://smalldatum.blogspot.com/2015/11/read-write-space-amplification-pick-2_23.html | Sec, practicante | 3/2/2/2 | F |
| Athanassoulis et al., RUM Conjecture, EDBT 2016 https://openproceedings.org/2016/conf/edbt/paper-12.pdf | Pri | 3/2/1/3 | F (abstract y enunciado) |
| Cassandra, Tombstones https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/tombstones.html (se sirve como «prerelease») | Pri | 3/2/2/2 | F |
| Discord, «How Discord Stores Billions of Messages» (2017) https://discord.com/blog/how-discord-stores-billions-of-messages | Pri (caso) | 2/2/3/3 | F |

### Qué es y mecanismo

- O'Neil: índice de bajo costo para muchas inserciones; «defers and batches index changes, cascading the changes from a memory-based component through one or more disk components in an efficient manner reminiscent of merge sort». Motivo: un B-tree «will effectively double the I/O cost» de la transacción en TPC-A. Y advierte: «indexed finds requiring immediate response will lose I/O efficiency in some cases».
- Luo y Carey: en lugar de actualizar en el lugar, «first buffers all writes in memory and subsequently flushes them to disk and merges them using sequential I/Os». Memtable → archivos ordenados inmutables → compactación. Las lecturas miran varios componentes; los filtros de Bloom evitan abrir los que no tienen la clave. (El nombre «SSTable» viene de Bigtable; **no leí ese paper**.)
- Dos políticas (survey): **leveling**, un componente por nivel, «optimizes for query performance»; **tiering**, hasta T por nivel, «more write optimized since it reduces the merge frequency».
- Costos asintóticos (survey, §2.3, T = razón de tamaños, L = niveles, B = entradas por página): escritura O(T·L/B) leveling, O(L/B) tiering; búsqueda de clave existente con Bloom O(1) en ambos; espacio O((T+1)/T) leveling contra O(T) tiering.
- RocksDB: «Level Compaction» es en realidad híbrido Tiered+Leveled; «Universal» es tiered. «Tiered compaction minimizes write amplification at the cost of read and space amplification.» wiki Compaction.
- Bloom: ~10 bits por clave dan «99% as effective» (1% de falsos positivos con 9.9 bits). wiki Bloom. No sirven para rangos (Tuning Guide: «Bloom filters are not useful for range scans»).

### Las tres amplificaciones (con ejemplo)

Definiciones del Tuning Guide:
- «Write amplification is the ratio of bytes written to storage versus bytes written to the database.» Ejemplo oficial: escribís 10 MB/s y el disco escribe 30 → 3. Con 50 y 500 MB/s de disco, sostenés 10 MB/s.
- «Read amplification is the number of disk reads per query.»
- «Space amplification is the ratio of the size of database files on disk to data size.»
- Ejemplo de niveles (misma página): niveles de 512 MB, 512 MB, 5GB, 51GB y 512GB sobre 500GB: espacio 1.14; escritura «approximately 1 + 2 + 10 + 10 + 10 = 33».
- Se mide con `rocksdb.stats` o dividiendo escritura de disco (iostat) por escritura de la base.

### Se gana y se paga; discrepancia

- Callaghan: «An algorithm can optimize for at most two from read, write and space amplification»; «a B-Tree has less read amplification than an LSM while an LSM has less write amplification than a B-Tree.» RUM lo formula como conjetura: acotar dos fija un piso para el tercero (no es un teorema).
- **Matiz/discrepancia**: «LSM escribe menos» convive con el 33x del ejemplo oficial de RocksDB y con Luo y Carey: leveling «still incurs relatively high write amplification», que además reduce la vida del SSD. Lo correcto: menos E/S aleatoria; la amplificación depende de la política y del conjunto activo. La comparación numérica contra B-tree depende de carga y configuración: **no dar cifra general**.

### Cómo falla y diagnóstico

- **Write stalls**: se frena o detiene la escritura por demasiados memtables, demasiados archivos en L0 o demasiados bytes pendientes de compactar. Se ve en el LOG («Stalling writes because we have 4 level-0 files»). Los límites son por column family pero «write stalls apply to the whole DB». wiki Write Stalls. Sin frenar, crecerían las amplificaciones de espacio y lectura (misma página).
- **Tombstones**: borrar es escribir una marca. Cassandra: «treats a deletion as an insertion». Periodo de gracia por defecto «864000 seconds (ten days)»; si un nodo está caído más que eso, lo borrado puede resucitar («zombie»). Docs Cassandra.
- Discord: un canal con 1 mensaje visible obligaba a Cassandra a «effectively scan millions of message tombstones»; escribir `null` generaba tombstones («We were writing 12 tombstones into Cassandra most of the time for no reason»); bajaron la gracia de 10 a 2 días porque reparaban cada noche.

### Decisión / confusiones

- Elegir LSM cuando la carga es de muchas inserciones/actualizaciones y el espacio importa; B-tree cuando dominan lecturas puntuales y de rango y la latencia estable (inferencia apoyada en O'Neil y Callaghan).
- LSM ≠ WAL: usa además un WAL para la memtable (conocimiento estándar; **sin cita leída**). LSM ≠ «NoSQL» (es el motor de almacenamiento, también bajo bases SQL: sin cita). Compactación de LSM ≠ compactación de tópicos de un log ≠ compactación de tablas abiertas (mismo verbo, tres sujetos).

### Recurso canónico

Luo y Carey, §2 (estructura, políticas, tabla de costos). Para operar, el Tuning Guide de RocksDB, sección «Amplification factors», y la página de Write Stalls.

---

## 5. versiones-de-fila

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| PostgreSQL Routine Vacuuming https://www.postgresql.org/docs/current/routine-vacuuming.html | Pri | 3/3/3/3 | F |
| PostgreSQL HOT https://www.postgresql.org/docs/current/storage-hot.html | Pri | 3/2/2/2 | F |
| MySQL 8.0, InnoDB Multi-Versioning (mirror de Oracle) https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/innodb-multi-versioning.html | Pri | 3/2/1/2 | F |
| Wu et al., «An Empirical Evaluation of In-Memory MVCC», VLDB 2017 https://www.vldb.org/pvldb/vol10/p781-Wu.pdf | Pri | 3/3/2/3 | F |
| Pavlo y Zhang, «The Part of PostgreSQL We Hate the Most» (2023) https://www.cs.cmu.edu/~pavlo/blog/2023/04/the-part-of-postgresql-we-hate-the-most.html | Sec; **parte interesada** (publicado para OtterTune, producto de tuning) | 2/3/3/2 | F |
| Sentry, XID wraparound https://blog.sentry.io/transaction-id-wraparound-in-postgres/ (fecha no verificada) | Pri (caso) | 2/2/3/3 | F |
| Mailchimp, caída de Mandrill (2019) https://mailchimp.com/what-we-learned-from-the-recent-mandrill-outage/ | Pri (caso) | 2/2/3/3 | F |
| AWS RDS, vacuum blockers https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Appendix.PostgreSQL.CommonDBATasks.Autovacuum_Monitoring.Resolving_Identifiableblockers.html | Pri, **proveedor** | 2/2/2/1 | F |

### Qué es y mecanismo

- «an UPDATE or DELETE of a row does not immediately remove the old version of the row … the row version must not be deleted while it is still potentially visible to other transactions.» routine-vacuuming. Así los lectores no bloquean escritores (ya explicado en `nivel-de-aislamiento.md`; no repetir).
- Dos diseños: PostgreSQL guarda la versión nueva como otra fila en el heap (append-only); InnoDB actualiza en el lugar y guarda la anterior en el **undo log** (rollback segment), al que apunta la fila, y un hilo de *purge* limpia la «history list» (docs MySQL; purge: https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/innodb-purge-configuration.html).
- HOT: si el update no toca columnas indexadas (salvo índices resumen, BRIN) y cabe en la misma página, «New index entries are not needed». Se favorece bajando `fillfactor`; se mide con `pg_stat_all_tables` (`n_tup_hot_upd`, `n_dead_tup`, `last_autovacuum`). storage-hot; monitoring-stats.
- Vacuum: marca espacio reutilizable, pero «will not return the space to the operating system» salvo páginas finales vacías. Para achicar: `VACUUM FULL`, `CLUSTER` o, en **PG 19**, `REPACK`; con `CONCURRENTLY` el bloqueo exclusivo solo dura el intercambio. «the idea is not to keep tables at their minimum size, but to maintain steady-state usage». routine-vacuuming; release 19.
- Disparo de autovacuum: umbral + `autovacuum_vacuum_scale_factor`, «The default is 0.2 (20% of table size)» (https://www.postgresql.org/docs/current/runtime-config-autovacuum.html). PG 19 agrega autovacuum paralelo de índices y priorización por puntaje.
- XID de 32 bits: más de 4 mil millones de transacciones dan la vuelta; «catastrophic data loss» si no se congela. Con menos de 3 millones restantes: «database is not accepting commands that assign new transaction IDs to avoid wraparound data loss». Avisos desde 100 millones (en el texto actual de la 19). routine-vacuuming. **Las cifras de aviso cambiaron entre versiones: citar con versión.**

### Ejemplo

Una tabla de 1 M de filas con `UPDATE` de todas crea 1 M de versiones muertas y ocupa cerca del doble hasta que vacuum recupera el espacio para reutilizarlo; el archivo no se achica (inferencia directa del mecanismo).

### Se gana y se paga; discrepancia

- Se gana lectura sin bloqueos; se paga limpieza, hinchazón y amplificación en índices.
- Pavlo y Zhang: la implementación de PostgreSQL «is the worst among the other widely used relational DBMSs»; en sus clientes, «roughly 46% of updates use the HOT optimization on average» (muestra de clientes de OtterTune).
- Wu et al. **no dan un ganador absoluto**: es un estudio en un motor **en memoria** (Peloton). «none of them achieve optimal performance»; «The append-only scheme is better for analytical queries that perform large scans»; delta gana (~2×) con 100 atributos y pocos modificados; en TPC-C append-only rinde comparativamente mejor. La combinación tipo Oracle/MySQL fue la mejor en su prueba final. El blog cita este paper para su veredicto: **la extrapolación a motores en disco es del blog, no del paper**.

### Cómo falla y diagnóstico

- Qué retiene la limpieza (routine-vacuuming y AWS): transacción larga o «idle in transaction», transacción preparada, slot de replicación, réplica con `hot_standby_feedback`. Buscar en `pg_stat_activity` `age(backend_xid)`/`age(backend_xmin)`, en `pg_replication_slots` `age(xmin)`/`age(catalog_xmin)`, y `pg_prepared_xacts`.
- Ante wraparound: terminar transacciones viejas, borrar slots viejos, `VACUUM`; «Do not use VACUUM FULL in this scenario» ni `VACUUM FREEZE`. El modo single-user ya «should be avoided whenever possible».
- **Sentry**: caída por XID wraparound; tras horas, todos los autovacuum habían terminado salvo uno sobre una tabla masiva. El texto describe la era del single-user mode.
- **Mandrill (2019)**: del 4 de febrero 05:35 UTC al 5 a las 22:09 UTC; un shard caliente, autovacuum atrasado; estimación de vacuum de hasta «40 days»; salieron truncando las tablas Search y Url. Ya habían detectado en noviembre de 2018 que iban por la mitad del límite y lo dejaron en el backlog sin monitoreo.
- MySQL: transacciones largas, incluso de solo lectura, impiden descartar undo «and the rollback segment may grow too big, filling up the undo tablespace».

### Decisión / confusiones

- No apagar autovacuum («unwise … unless you have an extremely predictable workload»). Para vaciar tablas, `TRUNCATE` (rompe MVCC estricto).
- VACUUM ≠ ANALYZE (espacio/visibilidad contra estadísticas). VACUUM ≠ VACUUM FULL. MVCC ≠ nivel de aislamiento. Versiones de fila ≠ versiones de tabla en formatos abiertos ≠ SCD.

### Recurso canónico

PostgreSQL «Routine Vacuuming» entero (fijarse en 24.1.5 y los multixacts). Para el contraste de diseños, Wu et al. §4 (version storage).

---

## 6. optimizador-de-consultas

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Selinger et al., «Access Path Selection…», SIGMOD 1979 https://people.csail.mit.edu/tdanford/6830papers/selinger-access-path-selection.pdf | Pri | 3/3/2/3 | M |
| Leis et al., «How Good Are Query Optimizers, Really?», VLDB 2015 https://www.vldb.org/pvldb/vol9/p204-leis.pdf | Pri | 3/3/3/3 | F (§3, §4, conclusiones) |
| PostgreSQL Planner Statistics https://www.postgresql.org/docs/current/planner-stats.html | Pri | 3/3/3/2 | F |
| PostgreSQL Multivariate Statistics Examples https://www.postgresql.org/docs/current/multivariate-statistics-examples.html | Pri | 3/2/3/3 | F |
| PostgreSQL CREATE STATISTICS https://www.postgresql.org/docs/current/sql-createstatistics.html | Pri | 3/2/2/2 | F |
| PostgreSQL Planner/Optimizer https://www.postgresql.org/docs/current/planner-optimizer.html | Pri | 3/2/1/2 | F |
| PostgreSQL Explicit JOIN https://www.postgresql.org/docs/current/explicit-joins.html | Pri | 3/2/2/2 | F |
| Clerk, postmortem 2026-02-19 https://clerk.com/blog/2026-02-19-system-outage-postmortem | Pri (caso, reciente) | 2/2/3/3 | F |
| Lista pgsql, regresión de orden de join PG15→16+ https://www.postgresql.org/message-id/CAGWVhepg33bkfuDcPMy7GU5RQJss7GUd4jTNoB25wNT4X86zeA%40mail.gmail.com | Pri (reporte, sin confirmar) | 2/2/3/2 | F |
| GoCardless, debugging the planner https://gocardless.com/blog/debugging-the-postgres-query-planner | Sec | 2/2/3/1 | F |

### Qué es y mecanismo

- SQL dice qué, no cómo. System R ya elegía «both join order and an access path for each table», minimizando un costo total (Selinger).
- Tres piezas: enumeración de planes, **estimación de cardinalidad** y modelo de costo.
- Estadísticas: `ANALYZE` sobre **muestra aleatoria**; por columna, valores más comunes e histograma; «The default limit is presently 100 entries» (`default_statistics_target`, ajustable por columna). planner-stats.
- Enumeración: casi exhaustiva por debajo de `geqo_threshold`; por encima, algoritmo genético. «Beyond ten or so input tables it's no longer practical to do an exhaustive search». `join_collapse_limit = 1` fuerza el orden escrito. planner-optimizer; explicit-joins.

### Algoritmos de unión (PostgreSQL, planner-optimizer)

- **Nested loop**: «The right relation is scanned once for every row found in the left relation»; bueno si el lado interno tiene índice.
- **Merge join**: ambos ordenados (por sort o índice), un solo recorrido de cada uno.
- **Hash join**: carga la derecha en una tabla hash y sondea con la izquierda. Sensible a memoria (`work_mem × hash_mem_multiplier`); si no cabe, va a disco.
- (`join.md` cubre la semántica SQL; no repetir.)

### Estimación contra real

- `EXPLAIN ANALYZE` (ya en `indice.md`). Lo nuevo: comparar `rows` estimado y real **nodo por nodo desde las hojas**; el primer nodo donde divergen es la causa (inferencia de práctica). Ojo con `loops`: en el nodo interno las filas son por vuelta.
- Leis et al.: «all estimators routinely produce large errors»; «we routinely observe misestimates by a factor of 1000 or more»; en PostgreSQL, 16% de las estimaciones con 1 join erran por 10× o más, 32% con 2 y 52% con 3; tienden a **subestimar**. «In contrast to cardinality estimation, the contribution of the cost model to the overall query performance is limited.» (PostgreSQL 9.4; Join Order Benchmark sobre IMDb, datos reales correlacionados.)
- Riesgo asimétrico: sin nested loops sin índice «we observed no more timeouts»; «nested-loop joins (without indexes) seldom have any upside». Es un experimento, **no** una receta de `enable_nestloop=off` en producción (inferencia).
- El mismo paper: la enumeración exhaustiva igual mejora, pese a estimaciones malas.

### Columnas correlacionadas

- «The planner normally assumes that multiple conditions are independent of each other, an assumption that does not hold when column values are correlated.» planner-stats.
- Ejemplo oficial ejecutable (multivariate-statistics-examples): dos columnas iguales; cada condición 1%, multiplica → 0.01%: estima `rows=1`, real 100 («two orders of magnitude higher»). Con estadísticas `dependencies`: `rows=100`.
- `CREATE STATISTICS` tiene tres tipos: `dependencies`, `ndistinct`, `mcv`. Límites: las dependencias funcionales solo aplican a igualdades con constantes e `IN`, no a rangos ni `LIKE`; y asumen condiciones compatibles (ciudad y código postal que no se corresponden igual estiman filas). planner-stats.
- **«Extended statistics are not currently used by the planner for selectivity estimations made for table joins.»** sql-createstatistics. La correlación entre tablas no tiene arreglo declarativo.

### Cómo falla y diagnóstico

- **Plan flip (Clerk, 2026-02-19)**: un auto-analyze cambió el plan. Columna 99.9996% NULL; la muestra vio solo NULL y concluyó 100%; el plan esperaba cero no nulos y había más de 17.000. «over 95% of traffic returning 429»; ~90 minutos; se arregló re-ejecutando `ANALYZE`, subiendo el statistics target y reescribiendo la consulta. Es el mejor ejemplo concreto para la nota.
- Regresión reportada en lista: mismo dato, ~70ms en PG 15 y ~1440ms en 16/17/18, estimando `rows=1` en cada nivel con 105-345 reales. Reporte de usuario, **no confirmado** como bug.
- Herramientas: `auto_explain` con `log_min_duration` (https://www.postgresql.org/docs/current/auto-explain.html) para capturar el plan real en producción; `pg_stats` para ver lo que cree el planificador. **PG 19** agrega `pg_plan_advice`/`pg_stash_advice` para estabilizar planes; «it operates by constraining the planner's choices, not by replacing it» (https://www.postgresql.org/docs/current/pgplanadvice.html).

### Orden de decisión (inferencia a partir de lo anterior)

1. ¿Estadísticas viejas? `ANALYZE`. 2. ¿Columna sesgada o rara? subir statistics target. 3. ¿Columnas correlacionadas de una tabla? `CREATE STATISTICS`. 4. ¿Error en un join? reescribir, materializar o índice. 5. Último recurso: fijar plan.

### Se confunde con

- «Columnas correlacionadas» (dependencia entre columnas) ≠ `pg_stats.correlation`, que es «Statistical correlation between physical row ordering and logical ordering of the column values» (https://www.postgresql.org/docs/current/view-pg-stats.html) ≠ subconsulta correlacionada (`subconsultas-y-cte.md`). **Trampa importante de vocabulario.**
- `cost` ≠ tiempo. Optimizador ≠ índice.

### Recurso canónico

Leis et al. (introducción, figura 3, §4) y la página de ejemplos de estadísticas multivariadas, que se puede correr en 5 minutos.

---

## 7. ejecucion-vectorizada

### Fuentes

| Fuente | Tipo | A/P/E/U | Marca |
|---|---|---|---|
| Boncz, Zukowski, Nes, «MonetDB/X100», CIDR 2005 https://www.cidrdb.org/cidr2005/papers/P19.pdf | Pri | 3/3/3/3 | F (abstract, §5.1.1) |
| Kersten et al., compiladas vs vectorizadas, VLDB 2018 https://www.vldb.org/pvldb/vol11/p2209-kersten.pdf | Pri | 3/3/3/3 | F (abstract, intro, tamaño de vector) |
| Neumann, compilación en HyPer, VLDB 2011 https://www.vldb.org/pvldb/vol4/p539-neumann.pdf | Pri | 3/3/2/2 | M |
| Abadi, Madden, Hachem, «Column-Stores vs. Row-Stores», SIGMOD 2008 https://www.cs.umd.edu/~abadi/papers/abadi-sigmod08.pdf | Pri | 3/3/2/2 | M |
| Behm et al., «Photon», SIGMOD 2022 https://www.databricks.com/wp-content/uploads/2022/07/Photon-A-Fast-Query-Engine-for-Lakehouse-Systems.pdf | Pri, **proveedor** | 3/3/2/2 | F (§1, §3.3) |
| DuckDB, Execution Format https://duckdb.org/docs/2.0/internals/vector.html | Pri, proyecto | 3/2/2/2 | F |
| DuckDB, Why DuckDB https://duckdb.org/why_duckdb | Pri, proyecto | 2/1/1/1 | F |
| PostgreSQL, JIT https://www.postgresql.org/docs/current/jit-reason.html | Pri | 3/1/1/1 | F |

### Qué problema resuelve y mecanismo

- El modelo clásico (Volcano) pide una fila por llamada a `next`; eso trae «both high interpretation overhead» y esconde paralelismo al CPU (X100).
- Vectorizado: «each next call fetches a block of tuples instead of just one tuple, which amortizes the iterator call overhead»; primitivas especializadas por tipo sobre columnas. Kersten §intro.
- Compilado: genera código por consulta que fusiona operadores de un pipeline en un bucle (push, fila a fila). Misma fuente; Neumann.
- DuckDB: vectores de tamaño fijo, «The default STANDARD_VECTOR_SIZE is 2048 tuples»; `DataChunk` = conjunto de vectores; formatos flat, constant, dictionary, sequence permiten operar sin descomprimir.

### Tamaño de vector

- X100: con tamaño 1 se comporta como fila a fila; óptimo cerca de 1000 para TPC-H Q1, «all values between 128 and 8K actually work well»; empeora cuando los intermedios no caben en caché.
- Kersten: 1000 es buen valor por defecto; vectores muy grandes (>64K) degradan. (DuckDB usa 2048: coherente.)

### Resultados y discrepancias

- X100: potencia cruda «between one and two orders of magnitude higher than previous technology» (TPC-H 100GB, hardware de 2005).
- Kersten: ambos modelos son eficientes: «Vectorization is better at hiding cache miss latency, whereas data-centric compilation requires fewer CPU instructions, which benefits cache-resident workloads.» (PDF parte la palabra «cacheresident».) No hay ganador general.
- Photon eligió vectorizado sobre compilado, aunque hay casos donde compilar rinde mejor: «easier to build, profile, debug, and operate at scale».
- PostgreSQL ejecuta fila a fila con JIT opcional; **desde PG 19 JIT viene desactivado** porque su criterio de costo «has been determined to be unreliable» (release 19). Las guías viejas dicen lo contrario.

### Se gana y se paga; cómo falla; decisión

- Gana en recorridos, filtros y agregaciones sobre muchas filas. Para DuckDB el objetivo son consultas que «process significant portions of the stored dataset».
- En búsquedas puntuales de pocas filas el lote no amortiza nada (inferencia del mecanismo; Kersten señala que el rendimiento OLTP pesa en la elección).
- Falla/diagnóstico: **no encontré fuente de operación específica**. Inferencia: si algo sale de la ruta vectorizada (funciones definidas por el usuario fila a fila, p. ej. en Python), se pierde la ventaja; verificar en la nota con una fuente.
- Decisión: no es una perilla sino una propiedad del motor; se decide al elegir motor según patrón de acceso (enlazar `Arquitectura-de-datos/eleccion-de-motores`).

### Se confunde con

- **Almacenamiento columnar** (disco) ≠ ejecución vectorizada (CPU). Abadi: emular columnas en un row-store no alcanza; «changes must be made to both the storage layer and the query executor».
- Vectorizado ≠ SIMD (SIMD es una de las cosas que habilita, Photon §3.3) ≠ **base vectorial** / búsqueda de vectores (`modelos-especializados`) ≠ ejecución distribuida.

### Recurso canónico

X100 (introducción y la figura de tamaño de vector) y Kersten et al. (§1 y conclusiones) para el contraste.

---

## Recursos transversales

- *Architecture of a Database System* (Hellerstein, Stonebraker, Hamilton, 2007): mapa de la vertical. Copia de curso, licencia no verificada: enlazar DOI 10.1561/1900000002.
- CMU 15-445 (https://15445.courses.cs.cmu.edu/): candidato natural a curso canónico de la vertical. **No pude abrir sus PDF** (notas y slides de buffer pool fallaron): solo [S], verificar antes de recomendar una edición.

## Huecos

1. Graefe, *Modern B-Tree Techniques*: de pago, no leído. Sin cita para «B-tree = B+tree» ni para factor de ramificación típico.
2. CMU 15-445 y libros (Petrov, *Database Internals*; Kleppmann): no leídos. Nada sobre LRU-K o «sequential flooding» con fuente propia.
3. InnoDB: solo MVCC/undo/purge; nada de su buffer pool, redo log o doublewrite.
4. LSM: sin fuente leída sobre el WAL de la memtable, el formato SSTable (Bigtable) ni una medición B-tree contra LSM actual.
5. ARIES, Selinger, O'Neil, Neumann, Abadi, Pillai: solo abstract o fragmento.
6. Vectorizada: sin fuente de fallas/diagnóstico en operación; no leí docs de ClickHouse ni el perfilado de DuckDB.
7. Decodificación lógica: no cubrí plugins (pgoutput), foto inicial ni el binlog de MySQL (corresponde a captura-de-cambios).
8. Algoritmos de unión: derrame a disco (grace/hybrid hash) sin fuente primaria.
9. Ejemplos numéricos marcados como inferencia o cálculo propio no se ejecutaron en ninguna base: correrlos (la base de conocimiento suele medir en PostgreSQL) antes de publicarlos.

## Correcciones posteriores al informe (2026-12-26)

- Las páginas de Winand sobre nodos hoja, árbol e índices lentos se leyeron después, al corregir la nota de árbol B.
