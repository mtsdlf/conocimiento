---
resumen: >-
  La captura de cambios lee el registro de escrituras de una base y publica cada alta, modificación
  y borrado como un evento, después de una foto inicial de lo que ya existía, para mantener una copia
  al día sin consultar las tablas una y otra vez.
estado: vigente
estabilidad: semi
fuentes:
  - "Debezium, conector PostgreSQL, partes de snapshot, borrados y uso de disco del WAL: https://debezium.io/documentation/reference/stable/connectors/postgresql.html"
  - "PostgreSQL, Logical Decoding Concepts, leído por fragmentos: https://www.postgresql.org/docs/current/logicaldecoding-explanation.html"
  - "PostgreSQL, Replication, parámetros max_slot_wal_keep_size e idle_replication_slot_timeout: https://www.postgresql.org/docs/current/runtime-config-replication.html"
  - "Andreakis y Papapanagiotou, DBLog: A Watermark Based Change-Data-Capture Framework, abstract, introducción y algoritmo 1: https://arxiv.org/pdf/2010.12597"
  - "Gunnar Morling, Mastering Postgres Replication Slots, leído por fragmentos: https://www.morling.dev/blog/mastering-postgres-replication-slots/"
  - "Gunnar Morling, The Insatiable Postgres Replication Slot, leído por fragmentos: https://www.morling.dev/blog/insatiable-postgres-replication-slot/"
  - "Gunnar Morling, Reliable Microservices Data Exchange With the Outbox Pattern (2019), leído por fragmentos: https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/"
  - "Ingenieria-de-datos/.investigacion/eventos.md (sección 4)"
aliases: [CDC, change data capture, copia de cambios, foto inicial, snapshot inicial, slot de replicación, replication slot]
creado: 2026-12-26
revisado: 2026-12-27
---

# Captura de cambios

La captura de cambios lee el registro de escrituras de una base y publica cada alta, modificación
y borrado como un evento, después de una foto inicial de lo que ya existía, para mantener una copia
al día sin consultar las tablas una y otra vez.

Se la conoce como CDC (*change data capture*). El panorama está en
[ingesta](../../Datos/Ingesta-y-transformacion/ingesta.md): qué trae y cuándo conviene frente a un
lote. Acá importa cómo se arranca, qué le hace a la base de origen y cómo viajan los borrados. Si una
copia por día alcanza, una [carga incremental](../Pipelines/carga-incremental.md) es más simple.

## La foto y el log tienen que empalmar

La base no conserva todo su [registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md):
recicla los tramos que ya no necesita. Entonces no se puede reconstruir la tabla leyendo solo el
registro. Hace falta una foto inicial y seguir desde ahí sin dejar un hueco.

Debezium es una herramienta de código abierto que hace esta captura. En su conector para PostgreSQL,
los pasos son:

1. Abrir una transacción, que ve la base como estaba en ese instante.
2. Anotar la posición actual del registro de escrituras.
3. Recorrer las tablas y emitir un evento de lectura por fila.
4. Cerrar la transacción y registrar que la foto terminó.
5. Seguir leyendo el registro desde la posición anotada en el paso 2.

El orden importa. Si la posición se anotara al final, los cambios hechos durante la copia no estarían
en la foto ni en lo que se lee después. Es el mismo empalme que se hace al armar una réplica: copia
base y después el registro (lectura de la base).

La foto es la parte frágil. Si el conector se cae antes de terminarla, empieza una nueva. En una tabla
que tarda diez horas en copiarse, una falla en la hora nueve cuesta las nueve.

## Copiar de a trozos mientras el log avanza

La alternativa es una foto incremental, que intercala trozos de tabla con los cambios en vivo. La
describe DBLog, de Netflix. Para cada trozo:

1. Pausa la lectura del registro y escribe una marca baja en una tabla auxiliar. La marca aparece en
   el registro, como todo cambio.
2. Lee el trozo, por ejemplo mil filas por clave primaria, y lo guarda en memoria.
3. Escribe una marca alta.
4. Reanuda la lectura del registro. Entre las dos marcas, si aparece un cambio en una clave del
   trozo, saca esa fila de la memoria y deja pasar el cambio.
5. Al ver la marca alta, emite las filas que quedaron.

Así, una lectura vieja nunca pisa un cambio nuevo. No hace falta bloquear la tabla, y la copia se
puede pausar y retomar por el último trozo. Se paga con más complejidad y con permiso de escritura
para esa tabla auxiliar en el origen. A estas marcas las llaman *watermarks*, pero no son los
watermarks de [tiempo de evento](tiempo-de-evento.md).

## El lector que llena el disco del origen

Para no perder cambios, la base recuerda hasta dónde leyó cada consumidor y conserva el registro
desde ahí. En PostgreSQL ese marcador es un **slot de replicación**. La documentación avisa que los
slots «know nothing about the state of their consumer(s)» y que retienen el registro «even when there
is no connection using them».

La cuenta es simple: una base que escribe 5 MB de registro por segundo, con el lector caído ocho
horas, retiene 144 GB. Si el disco se llena, se detiene la aplicación, no la copia.

Hay un caso menos obvio. El registro es de toda la instancia y el slot es de una sola base. Si la base
capturada casi no tiene cambios y otra vecina escribe mucho, el slot tampoco avanza. Se reprodujo en
PostgreSQL 18.4 con un slot sin lector en una base ociosa: tras crear una tabla de 400.000 filas en
otra base de la misma instancia, el slot retenía 217 MB. Se mide así:

```sql
SELECT slot_name, active, wal_status,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retenido
FROM pg_replication_slots;
```

```
 slot_name | active | wal_status | retenido
-----------+--------+------------+----------
 cdc       | f      | extended   | 217 MB
```

Con el lector conectado, el remedio es un latido: una escritura periódica en la base capturada, que
le da algo para confirmar. Con el slot abandonado, el remedio es borrarlo. Al borrar el de la prueba
y forzar dos checkpoints de la base, el directorio del registro bajó de 241 a 97 MB (con
`max_wal_size` en 100 MB).

También se puede poner un tope a lo que un slot retiene (`max_slot_wal_keep_size`). El tope cambia
una falla por otra: protege el disco de la aplicación, pero un lector que lo supere pierde la
continuidad y necesita otra foto. Para una base que sostiene un negocio, suele preferirse esa falla
(lectura de la base). Como punto de partida, Morling propone alertar si un slot lleva más de 30
minutos inactivo o retiene más de 10 a 20 GB, o si el disco pasa el 60 o 70 %. En otro texto usa 100
MB como ejemplo. Ajustalo al ritmo de cada base.

Si se promueve una réplica, el slot tiene que existir en ella. Si no se sincronizó, la captura
pierde la continuidad y necesita otra foto (lectura de la base). Ensayá la promoción con el lector
conectado; el ajuste está en la [ficha](plataformas-de-eventos.md).

## Un borrado viaja en dos mensajes

Una consulta por fecha de modificación no ve lo que ya no está. El registro sí. Al borrar el pedido
77, Debezium publica un evento de borrado y después un **tombstone**: la misma clave con valor nulo,
para que la compactación del [log](log-de-eventos.md) pueda eliminarla. El consumidor tiene que
aceptar ese nulo.

Otros casos que conviene probar antes de producción:

- **Cambia la clave primaria**: llegan un borrado y un tombstone con la clave vieja, y un alta con la
  nueva.
- **La fila anterior viene incompleta**: en PostgreSQL, con la identidad de réplica por defecto, el
  «antes» de un cambio trae solo la clave primaria. Para tener la fila entera hay que pedirlo
  (`REPLICA IDENTITY FULL`).
- **Un campo grande no cambió**: no viaja, salvo que se pida la fila entera, y en su lugar llega una
  marca de valor no disponible. Un destino que reemplace la fila entera puede pisar el dato bueno
  con la marca (lectura de la base).
- **Se vacía la tabla** (`TRUNCATE`): el evento no tiene clave, y con varias particiones no hay orden
  garantizado respecto de los demás.

## Los cambios se repiten después de una caída

La base guarda la posición del slot solo en sus checkpoints. Tras una caída, puede volver a una
anterior, «which will then cause recent changes to be sent again». El destino tiene que aplicar por
clave y descartar lo que sea más viejo que lo que ya tiene, comparando la posición del registro
(esto último es lectura de la base). La garantía completa se discute en
[estado y checkpoints](estado-y-checkpoints.md).

## Copiar tablas o publicar eventos pensados para otros

Capturar una tabla publica el modelo interno de la aplicación. Si el equipo dueño renombra una
columna, rompe a lectores que quizá no conoce. Con el
[outbox](../../Arquitectura/Sistemas-distribuidos/outbox.md), la aplicación escribe a propósito un
evento en una tabla aparte, y se captura solo esa. Según Morling, los consumidores «won't break when
for instance altering the internal domain model».

| Situación | Conviene |
|---|---|
| Llevar las tablas propias a un almacén que mantiene el mismo equipo | capturar las tablas |
| Otros equipos reaccionan a los eventos | outbox, con un [esquema](esquema-de-eventos.md) acordado |
| Aplicación que no se puede modificar | capturar las tablas y traducir antes de compartir |

La tabla es lectura de la base.

> [!NOTE]
> Sin fuente todavía: cómo se comporta la captura en motores distintos de PostgreSQL, y un postmortem
> formal de un disco lleno por un slot.

Para leer en la fuente: Morling, «Mastering Postgres Replication Slots», fijándose en latidos,
monitoreo y cambio de servidor principal. Para la foto por trozos, el algoritmo 1 de DBLog.
