---
resumen: >-
  El registro de escrituras (WAL) es un archivo donde la base anota cada cambio, en orden, antes de
  modificar las tablas; con él se recupera de una caída y puede volver a un momento elegido.
estado: vigente
estabilidad: estable
fuentes:
  - "PostgreSQL Documentation, 28.3 Write-Ahead Logging: https://www.postgresql.org/docs/current/wal-intro.html"
  - "PostgreSQL Documentation, Reliability: https://www.postgresql.org/docs/current/wal-reliability.html"
  - "PostgreSQL Documentation, Asynchronous Commit: https://www.postgresql.org/docs/current/wal-async-commit.html"
  - "PostgreSQL Documentation, WAL Configuration: https://www.postgresql.org/docs/current/wal-configuration.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, Continuous Archiving and Point-in-Time Recovery: https://www.postgresql.org/docs/current/continuous-archiving.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, Logical Decoding Concepts: https://www.postgresql.org/docs/current/logicaldecoding-explanation.html (párrafos pertinentes)"
  - "PostgreSQL Documentation, parámetros de replicación: https://www.postgresql.org/docs/current/runtime-config-replication.html (párrafos pertinentes)"
  - "PostgreSQL wiki, Fsync Errors: https://wiki.postgresql.org/wiki/Fsync_Errors (párrafos pertinentes)"
  - "Rebello y otros, Can Applications Recover from fsync Failures? (USENIX ATC 2020), abstract y conclusiones: https://www.usenix.org/system/files/atc20-rebello.pdf"
  - "GitLab, Postmortem of database outage of January 31 (2017): https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/ (párrafos pertinentes)"
  - "Mediciones y ensayo de recuperación propios en PostgreSQL 18.4, 2026-12-26"
  - "Bases-de-datos/.investigacion/interior-del-motor.md (sección 2)"
aliases: [WAL, write-ahead log, write-ahead logging, redo log, log de transacciones, PITR, point-in-time recovery, recuperación a un punto, checkpoint de base de datos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Registro de escrituras

El registro de escrituras (WAL) es un archivo donde la base anota cada cambio, en orden, antes de
modificar las tablas; con él se recupera de una caída y puede volver a un momento elegido.

Un `COMMIT` promete que el cambio sobrevive a un corte de luz: es la D de [ACID](../Transacciones/transaccion.md#qué-promete-cada-letra-de-acid-y-qué-no).
Cumplirlo bajando al disco todas las [páginas](pagina-y-buffer-pool.md) tocadas sería lento, porque están
repartidas por toda la base. El registro lo resuelve con una sola escritura al final de un archivo.

## Anotar primero, modificar después

La regla, en la documentación de PostgreSQL: los cambios en los archivos de datos «must be written only
after those changes have been logged, that is, after WAL records describing the changes have been flushed
to permanent storage». En orden:

1. La transacción modifica páginas en memoria y agrega entradas al WAL. Cada entrada tiene una posición
   creciente, el **LSN** (*log sequence number*).
2. En el `COMMIT`, la base baja el WAL con `fsync`, la llamada que pide al sistema operativo escribir de
   verdad en el disco, y recién entonces responde.
3. Las páginas modificadas quedan en memoria y bajan más tarde.
4. Cada tanto, un **checkpoint** baja todas las páginas sucias y anota hasta dónde llegó.
5. Tras una caída, la base busca el último checkpoint y vuelve a aplicar el WAL desde ahí. Eso se llama
   **redo**.

Un solo `fsync` puede confirmar muchas transacciones que esperan juntas. Quien opera etcd ya vio la misma
idea: anotar en un log durable antes de aplicar el cambio (lectura de la base).

En una prueba propia se insertaron 100.000 filas y se cortó el proceso sin dejarlo cerrar. Al arrancar, el
log mostró `redo starts at 0/FBD125F0` y `redo done at 0/FC347AF0`: unos 6 MB de registro, 0,06
segundos. Las 100.000 filas estaban.

## Más checkpoints, menos espera y más escritura

Un checkpoint frecuente acorta la recuperación, porque queda menos WAL por repetir. También escribe más,
por dos motivos: baja páginas más seguido y obliga a guardar imágenes completas.

Lo segundo viene de las páginas a medio escribir. Un corte puede dejar 4 de los 8 kB, y una entrada del
tipo «cambiar este campo» no arregla una página rota. Por eso la primera modificación de cada página
después de un checkpoint «results in logging the entire page content». En la prueba, el primer `UPDATE`
de una fila generó 23.968 bytes de WAL. El de la fila vecina, enseguida, 176.

## Cuánta durabilidad se compra

| Ajuste | Qué se puede perder | Cuándo |
|---|---|---|
| Commit normal | nada confirmado, si el disco dice la verdad | por defecto |
| Commit asíncrono | las últimas transacciones confirmadas: «data loss, not data corruption» | eventos o métricas que se toleran perder |
| `fsync` apagado | la base entera: «arbitrarily bad corruption» | solo si se puede recrear desde cero |

El commit asíncrono responde antes de bajar el WAL. No sirve si el cliente hace algo afuera con esa
respuesta; el ejemplo de PostgreSQL es un cajero que entrega billetes.

Todo depende de que el disco cumpla. Hay cachés en el sistema operativo, en la controladora y en el propio
disco. En muchos SSD esa caché es volátil, y «many of these do not honor cache flush commands by
default». `pg_test_fsync` mide cuánto tarda cada método; un número demasiado bueno es sospechoso (lectura
de la base).

## Volver al minuto anterior a un DELETE

Si se guardan una copia base y todo el WAL posterior, se puede repetir la historia y frenar donde
convenga. Es la **recuperación a un punto** (PITR). La copia no tiene que ser perfectamente consistente,
porque el WAL la corrige. Lo que no puede faltar es un segmento, cada uno de los archivos en que se
parte el WAL.

El ensayo propio siguió estos pasos: 1000 pedidos, copia base, 500 pedidos más, y un `DELETE` de todo dos
segundos después de anotar la hora. La copia se levantó aparte con esta configuración:

```ini
restore_command = 'cp /archivo/%f %p'
recovery_target_time = '2026-12-26 21:29:25.072599-03'
recovery_target_action = 'promote'
```

Con un archivo vacío `recovery.signal` al lado, la base aplicó el WAL y escribió `recovery stopping
before commit of transaction 755`, que era el `DELETE`. Volvieron los 1500 pedidos. Después abrió una
**línea de tiempo** nueva, para no pisar el WAL anterior y poder probar otra hora.

Dos límites: se restaura el servidor entero y no una tabla, y un `pg_dump` no sirve de copia base,
porque es una copia lógica.

## El mismo registro alimenta réplicas y copias

Una réplica puede recibir el WAL y aplicarlo, como explica
[replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md). También se lo puede traducir de
cambios en páginas a cambios por fila: eso es la **decodificación lógica**, la base de la
[captura de cambios](../../Ingenieria-de-datos/Eventos/captura-de-cambios.md), donde se explica entera.

Cada consumidor puede tener un **slot**, una marca que dice hasta dónde leyó, y la base retiene el WAL
que le falta. Los slots «know nothing about the state of their consumer(s)». Uno abandonado retiene para
siempre.

## Disco lleno, ráfagas y respaldos que no estaban

- **El disco del WAL se llena.** El archivado falla o un slot quedó atrás. Mirá `pg_replication_slots` y
  el log del archivado. `max_slot_wal_keep_size` pone un tope, a cambio de que el consumidor atrasado
  quede inservible y haya que copiarlo de nuevo.
- **Ráfagas de disco.** En `pg_stat_checkpointer`, muchos `num_requested` contra pocos `num_timed`
  indican checkpoints pedidos, también a mano. Si el log dice que fue por volumen de WAL, subir
  `max_wal_size` los separa.
- **`fsync` devuelve error.** Reintentar no alcanza: algunos sistemas informan éxito la segunda vez con
  los datos ya perdidos. Desde que el caso se conoció, en 2018, PostgreSQL se detiene y se recupera
  desde el WAL. Rebello y otros probaron cinco aplicaciones, entre ellas PostgreSQL, SQLite y Redis, y
  ninguna estrategia les alcanzó: «none are sufficient». Tampoco detenerse y recuperar, que «does not
  always work».
- **El respaldo no estaba.** En 2017 GitLab borró datos de su primario y fue a buscar los `pg_dump`: «The
  S3 bucket was empty». El respaldo venía fallando por una diferencia de versiones. Perdieron seis horas y
  cuarenta minutos de cambios, con unos 5000 proyectos afectados. Una restauración que nadie ensayó no
  cuenta como respaldo (lectura de la base).

## Qué se confunde con el WAL

- **Respaldo**: sin copia base, el WAL no reconstruye nada.
- **Réplica**: copia también el `DELETE` equivocado (lectura de la base).
- **[Log de eventos](../../Ingenieria-de-datos/Eventos/log-de-eventos.md)**: también es un archivo al que
  se agrega al final, pero está hecho para que lo lean otros. El WAL es interno y se recicla.
- **[Checkpoint de un flujo](../../Ingenieria-de-datos/Eventos/estado-y-checkpoints.md)**: guarda el estado
  de un cálculo, no páginas.

El recurso para seguir es el capítulo 28 de PostgreSQL, «Reliability and the Write-Ahead Log». Conviene
empezar por 28.1 y contar cuántas cachés hay entre el `fsync` y el disco.
