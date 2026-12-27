---
resumen: >-
  Replicar es mantener copias de los mismos datos en varios nodos, para seguir funcionando si uno
  cae y para leer más cerca o repartir lecturas. Lo que distingue un esquema de otro es quién acepta
  escrituras y cuántas copias tienen que confirmar antes de responder.
estado: vigente
estabilidad: estable
fuentes:
  - "PostgreSQL 19, 26.2 Log-Shipping Standby Servers (26.2.6 a 26.2.9): https://www.postgresql.org/docs/current/warm-standby.html"
  - "PostgreSQL 19, 26.3 Failover: https://www.postgresql.org/docs/current/warm-standby-failover.html"
  - "PostgreSQL 19, 26.4 Hot Standby (26.4.2): https://www.postgresql.org/docs/current/hot-standby.html"
  - "PostgreSQL 19, pg_stat_replication (apartado de atraso): https://www.postgresql.org/docs/current/monitoring-stats.html"
  - "PostgreSQL 19, 26.1 Comparison of Different Solutions (apartados multimaster): https://www.postgresql.org/docs/current/different-replication-solutions.html"
  - "PostgreSQL 19, 29.8 Logical replication conflicts (pasajes): https://www.postgresql.org/docs/current/logical-replication-conflicts.html"
  - "Patroni, Replication modes: https://patroni.readthedocs.io/en/latest/replication_modes.html"
  - "Patroni, Watchdog: https://patroni.readthedocs.io/en/latest/watchdog.html"
  - "MariaDB, Semisynchronous Replication (pasajes): https://mariadb.com/docs/server/ha-and-performance/standard-replication/semisynchronous-replication"
  - "DeCandia y otros, Dynamo (SOSP 2007), pasajes: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf"
  - "Kleppmann, Distributed Systems, apuntes de Cambridge 2021/22 (pasajes del cap. 5): https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf"
  - "Terry y otros, Session Guarantees (PDIS 1994), abstract: https://www.cs.cornell.edu/courses/cs734/2000FA/cached%20papers/SessionGuaranteesPDIS_1.html"
  - "GitHub, October 21 post-incident analysis (2018), pasajes: https://github.blog/news-insights/company-news/oct21-post-incident-analysis/"
  - "GitLab, Postmortem of database outage of January 31 (2017), pasajes: https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/"
  - "Alquraan y otros, An Analysis of Network-Partitioning Failures in Cloud Systems (OSDI 2018), pasajes: https://www.usenix.org/system/files/osdi18-alquraan.pdf"
  - "Arquitectura/.investigacion/datos-repartidos.md, sección 1"
aliases: [replicación, replication, réplica, replica, réplica de lectura, líder y seguidores, multi-líder, sin líder, leaderless, atraso de réplica, replication lag, failover, promoción, quórum, split-brain, cerebro dividido]
creado: 2026-12-26
revisado: 2026-12-27
---

# Replicación

Replicar es mantener copias de los mismos datos en varios nodos, para seguir funcionando si uno
cae y para leer más cerca o repartir lecturas. Lo que distingue un esquema de otro es quién acepta
escrituras y cuántas copias tienen que confirmar antes de responder.

La dificultad está en los cambios: mientras viajan, dos copias dicen cosas distintas, y si el nodo
que los originó cae en ese momento, algo se pierde. Repartir los datos en pedazos distintos es otra
operación, el [particionado](particionado.md).

## Un líder, varios o ninguno

| Esquema | Quién acepta escrituras | Qué evita | Qué obliga a resolver |
|---|---|---|---|
| **Un líder** | Un nodo; los demás aplican sus cambios en el mismo orden | Escrituras en conflicto | Quién reemplaza al líder cuando cae |
| **Varios líderes** | Dos o más nodos, que después se pasan los cambios | Esperar a un líder lejano o inaccesible | Dos escrituras distintas sobre el mismo dato |
| **Sin líder** | Cualquier réplica; el cliente o un coordinador escribe en varias | La promoción | Lecturas que encuentran versiones distintas, y copias que reparar |

**Un líder.** El líder anota cada cambio en su [registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md)
(WAL) y lo envía. Cada réplica lo aplica en ese orden y puede atender lecturas.

**Varios líderes.** En su forma asincrónica, según PostgreSQL, «each server works independently, and
periodically communicates with the other servers to identify conflicting transactions». El conflicto
aparece cuando las dos escrituras ya se confirmaron, así que hace falta una regla: conservar una,
fusionarlas o pedirle a alguien que decida. En la replicación lógica de PostgreSQL, si la fila ya fue
modificada por otro origen, «the update is always applied»: queda la que llega, sin mirar cuál es más
nueva. Por qué elegir «la más nueva» también pierde datos está en [orden y relojes](orden-y-relojes.md).

**Sin líder.** Dynamo, un almacén interno de Amazon, popularizó tres números: N copias, W confirmaciones
para dar por hecha una escritura y R respuestas para dar por buena una lectura. Si R + W > N, todo grupo
de lectura comparte al menos una copia con todo grupo de escritura. Con N = 3, W = 2 y R = 2 siempre se
cruzan; con W = 2 y R = 1, no. Las copias que quedaron atrás se ponen al día al leerlas (*read repair*)
o con un proceso de fondo que las compara (*anti-entropy*).

Ese cruce tiene dos límites. Dynamo, ante fallas, escribe en los primeros N nodos sanos, que pueden no
ser los que guardan el dato (*sloppy quorum*), y entonces el cruce deja de estar asegurado (lectura de
la base). Y aun cuando los grupos se cruzan, no hay garantía de ver siempre el último valor, como
explica [consistencia y consenso](consistencia-y-consenso.md).

## Cuándo se le responde al que escribió

Con un líder, la pregunta es qué se espera antes de contestar «confirmado»:

- **Asincrónico**: nada. La escritura es rápida, y lo que no llegó a la réplica se pierde si el líder
  muere y se la promueve a líder.
- **Sincrónico**: que la réplica lo tenga en disco. «The minimum wait time is the round-trip time
  between primary and standby», dice PostgreSQL, y los bloqueos se retienen durante la espera.
- **Sincrónico y aplicado**: que además ya se vea al leer en la réplica. Es un paso más: un cambio
  puede estar guardado en la réplica y todavía no ser visible.

Un ejemplo con números inventados: un líder confirma 2000 transacciones por segundo y la réplica
asincrónica va 300 ms atrás. Si el líder se pierde, faltan unas 600 transacciones que el cliente ya vio
confirmadas. En modo sincrónico, una conexión que confirma de a una transacción no pasa de 1000 por
segundo con 1 ms de ida y vuelta, ni de 14 con 70 ms.

El modo se puede elegir por transacción. La documentación de PostgreSQL da el ejemplo de una aplicación
con 10 % de cambios importantes, que esperan, y 90 % de mensajes de chat, que no.

> [!IMPORTANT]
> **Qué pasa si falta la réplica sincrónica.** Los productos hacen cosas opuestas bajo nombres
> parecidos. En PostgreSQL, si no hay suplente, el commit puede no terminar nunca: se protege el
> dato y se frena la escritura. El modo semisincrónico de MariaDB vence un plazo y «the primary
> switches to asynchronous replication»: se protege la escritura y se debilita la garantía. Patroni,
> que administra clústeres de PostgreSQL, ofrece las dos conductas.

Sincrónico tampoco es pérdida cero. Patroni documenta que, si el cliente cancela mientras espera la
confirmación, el cambio queda visible sin estar replicado y puede perderse en una promoción.

## Leer lo propio de una réplica atrasada

Una persona guarda su dirección, la página recarga desde una réplica y aparece la dirección vieja. La
escritura no se perdió: la réplica todavía no la aplicó. La garantía que falta se llama leer lo propio
(*read your writes*), una de las cuatro garantías de sesión que definieron Terry y otros en 1994.

Hay tres salidas, de menor a mayor costo (lectura de la base):

1. Mandá al líder las lecturas de quien acaba de escribir.
2. Guardá la posición del registro después de confirmar y esperá a que la réplica la alcance.
3. Hacé que la escritura espere a que la réplica aplique el cambio.

La segunda, en PostgreSQL 19, con el ejemplo de su documentación (no se ejecutó acá):

```sql
-- en el líder, después del COMMIT
SELECT pg_current_wal_insert_lsn();   -- 0/306EE20
-- en la réplica, antes de leer
WAIT FOR LSN '0/306EE20';             -- success
```

## Promover sin quedar con dos líderes

La promoción tiene tres pasos, y el que se olvida es el segundo:

1. **Detectar** que el líder no responde. Por la red, caído y lento se ven igual.
2. **Aislar** al viejo, para que no siga aceptando escrituras si vuelve. PostgreSQL lo pide para
   evitar que «both systems think they are the primary, which will lead to confusion and ultimately
   data loss». Eso es el cerebro dividido (*split-brain*).
3. **Promover** una réplica y redirigir a los clientes.

Un administrador automático suele guardar quién es el líder en un almacén con consenso, con un permiso
que vence. Cómo se frena al que no se enteró está en [consistencia y consenso](consistencia-y-consenso.md).

El caso de GitHub en 2018 muestra que el consenso sobre quién lidera no trae los datos que faltan. Un
corte de 43 segundos hizo que el administrador promoviera bases en la otra costa. Las viejas tenían
escrituras sin replicar (954 en uno de los clústeres más activos) y las nuevas recibieron tráfico
durante casi 40 minutos, así que no se podía volver sin perder algo. El servicio estuvo degradado 24
horas y 11 minutos. Una de las correcciones fue impedir promociones entre regiones.

Un estudio de 136 fallas por particiones de red en 25 sistemas (Alquraan y otros, 2018) encontró que
la elección de líder era el mecanismo más vulnerable, y dos líderes a la vez, su defecto más común.

## Atraso, disco lleno y consultas canceladas

- **La réplica va atrás.** Se mira el atraso en tiempo y en bytes: en PostgreSQL, `replay_lag` pasa a
  nulo sin actividad y no predice cuánto falta para alcanzar al líder.
- **El líder se queda sin disco.** Un *slot* de replicación guarda el registro hasta que la réplica lo
  lee. Si la réplica no vuelve, el registro crece hasta llenar el disco. Se le pone un tope y se acepta
  que esa réplica haya que rehacerla.
- **La réplica ya no puede seguir.** Sin slot, el líder borra registro que ella necesitaba. En GitLab,
  en 2017, al rehacer una en ese estado alguien borró los datos del líder, y los respaldos fallaron.
- **Se cancelan los informes largos.** La réplica tiene que elegir entre demorar los cambios o cancelar
  la consulta que choca con ellos. Pedirle al líder que conserve las
  [versiones viejas](../../Bases-de-datos/Interior-del-motor/versiones-de-fila.md) evita las
  cancelaciones por limpieza de filas, no las que provoca un cambio de esquema, y le deja al líder esas
  versiones acumuladas. Conviene una réplica para reemplazar al líder y otra para informes.

## Con qué números se elige

Se decide con cuatro respuestas (lectura de la base): cuántas transacciones confirmadas se pueden
perder (RPO), cuánto tiempo se puede estar sin escribir (RTO), cuánto tarda la ida y vuelta entre nodos
y qué lecturas toleran atraso.

- Si perder unos segundos es aceptable, alcanza un líder con réplicas asincrónicas.
- Para reducir al mínimo la pérdida hacen falta una réplica sincrónica cercana, al menos tres nodos
  (Patroni los recomienda para seguir escribiendo si cae uno) y un modo que frene las escrituras antes
  que seguir sin réplica; en Patroni, `synchronous_mode_strict`. Ni así es pérdida cero.
- Varios líderes o ninguno, si hay que aceptar escrituras aun sin contacto entre nodos y el dato admite
  una regla de conflicto que alguien del negocio entienda.

La promoción se prueba a propósito y con regularidad.

Una réplica no es un respaldo: un `DELETE` equivocado también se replica (lectura de la base). Lo que
permite volver atrás es la copia más el registro de escrituras, y qué pedirle a un servicio
contratado está en [base administrada](../../Bases-de-datos/Elegir-una-base/base-administrada.md).
