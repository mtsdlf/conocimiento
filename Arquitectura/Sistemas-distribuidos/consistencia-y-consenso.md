---
resumen: >-
  La consistencia dice qué puede devolver una lectura cuando hay varias copias; el consenso es cómo
  varios nodos acuerdan un valor o un orden aunque algunos fallen. El segundo es la forma habitual de
  dar la consistencia más fuerte, y se paga con idas y vueltas a una mayoría.
estado: vigente
estabilidad: estable
fuentes:
  - "Herlihy y Wing, Linearizability (TOPLAS 1990), pasajes: https://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf"
  - "Jepsen, Linearizability: https://jepsen.io/consistency/models/linearizable"
  - "Vogels, Eventually Consistent (2008), pasajes: https://www.allthingsdistributed.com/2008/12/eventually_consistent.html"
  - "Gilbert y Lynch, Perspectives on the CAP Theorem (2012), pasajes: https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf"
  - "Brewer, CAP Twelve Years Later (2012), pasajes: https://sites.cs.ucsb.edu/~rich/class/cs293-cloud/papers/brewer-cap.pdf"
  - "Brewer, Spanner, TrueTime and the CAP Theorem (2017), pasajes; autor de Google: https://research.google.com/pubs/archive/45855.pdf"
  - "Kleppmann, Please stop calling databases CP or AP (2015), pasajes: https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html"
  - "Kleppmann, A Critique of the CAP Theorem (2015), abstract, parte de la sección 3 y conclusión: https://arxiv.org/pdf/1509.05393"
  - "Abadi, Consistency Tradeoffs in Modern Distributed Database System Design (2012), pasajes: https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf"
  - "Ongaro y Ousterhout, In Search of an Understandable Consensus Algorithm (Raft, versión extendida), secciones 5 y 8 en parte: https://raft.github.io/raft.pdf"
  - "Kleppmann, Distributed Systems, apuntes de Cambridge 2021/22 (pasajes): https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf"
  - "Kleppmann, How to do distributed locking (2016), pasajes: https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html"
  - "Jepsen, etcd 3.4.3 (2020), pasajes: https://jepsen.io/analyses/etcd-3.4.3"
  - "etcd v3.6, API guarantees, FAQ, tuning y metrics (pasajes): https://etcd.io/docs/v3.6/learning/api_guarantees/"
  - "Cloudflare, A Byzantine failure in the real world (2020), pasajes: https://blog.cloudflare.com/a-byzantine-failure-in-the-real-world/"
  - "Arquitectura/.investigacion/datos-repartidos.md, sección 3"
aliases: [consistencia, consenso, consensus, linealizabilidad, linearizability, consistencia fuerte, consistencia eventual, eventual consistency, teorema CAP, CAP, PACELC, Raft, quórum, elección de líder, lease, permiso con vencimiento, fencing, fencing token, lock distribuido, distributed lock]
creado: 2026-12-26
revisado: 2026-12-27
---

# Consistencia y consenso

La consistencia dice qué puede devolver una lectura cuando hay varias copias; el consenso es cómo
varios nodos acuerdan un valor o un orden aunque algunos fallen. El segundo es la forma habitual de
dar la consistencia más fuerte, y se paga con idas y vueltas a una mayoría.

Las dos cosas hacen falta porque la red no avisa qué pasó. Un nodo que no contesta puede estar caído,
lento, pausado o del otro lado de un corte. Las copias salen de la [replicación](replicacion.md).

## De la última escritura a «alguna vez»

**Linealizable** es la garantía más fuerte para un dato suelto: el sistema se comporta como si hubiera
una sola copia. Herlihy y Wing (1990) lo definen así: cada operación parece ocurrir en un instante entre
su pedido y su respuesta. Si una escritura terminó, toda lectura que empiece después la ve.

El ejemplo es de Kleppmann. Alicia ve en su teléfono el resultado final de un partido y se lo cuenta a
Bruno. Bruno recarga después, le toca una réplica atrasada y el partido sigue en juego. Eso no es
linealizable.

**Eventual** es la más débil de uso común: si nadie más escribe, alguna vez todas las copias devuelven lo
último. No promete un plazo ni dice qué se ve mientras tanto. En el medio están las garantías de sesión,
como leer lo propio, que alcanzan para muchas pantallas.

Que los grupos de lectura y escritura se crucen (R + W > N) tampoco asegura linealizabilidad. Durante
una escritura a medias, un lector puede ver el valor nuevo y otro posterior, el viejo. Para impedirlo,
el que lee tiene que copiar lo que encontró a una mayoría antes de responder. Una operación como
«cambialo solo si sigue valiendo 5» ya pide consenso, según los apuntes de Kleppmann.

## CAP habla de un momento raro; la latencia se paga siempre

El teorema CAP dice qué se puede sostener durante una partición de red, un corte que separa nodos vivos.
Un nodo aislado que recibe un pedido tiene dos opciones: contestar con lo que sabe, que puede ser viejo,
o no contestar. C es linealizabilidad y A es que todo nodo vivo responda.

> [!IMPORTANT]
> **Para qué sirve CAP.** Gilbert y Lynch lo demostraron en un modelo formal. Brewer, que lo propuso,
> escribió en 2012 que «the "2 of 3" formulation was always misleading», porque solo prohíbe la
> combinación perfecta durante particiones, que son raras. Kleppmann (2015) sostiene que etiquetar bases
> como CP o AP confunde: una base con un líder y réplicas atrasadas no es ninguna de las dos en sentido
> formal. Brewer (2017, desde Google) llama a Spanner «effectively CA», porque sus caídas son tan pocas
> que los usuarios pueden ignorarlas. La etiqueta no reemplaza a mirar cada operación
> (lectura de la base).

PACELC (Abadi, 2012) completa la pregunta: si hay partición, disponibilidad o consistencia; si no la hay,
latencia o consistencia. La segunda mitad es la de todos los días: confirmar con otros nodos cuesta al
menos una ida y vuelta.

## Raft: una mayoría que ordena

El consenso resuelve algo concreto: que todos los nodos tengan la misma lista de operaciones en el mismo
orden. Raft lo hace así:

1. **Elegir.** El tiempo se divide en **mandatos** numerados (*terms*). Si un nodo deja de oír al líder,
   sube el número y pide votos. Cada nodo vota una vez por mandato y gana quien junta mayoría, así que hay
   como mucho un líder por mandato.
2. **Copiar.** El líder agrega cada operación a su log y la manda a los demás.
3. **Confirmar.** Cuando una entrada de su mandato está en la mayoría, queda confirmada.
4. **Proteger lo confirmado.** Un nodo no vota a un candidato con un log más atrasado que el suyo. Como
   dos mayorías siempre comparten un nodo, el nuevo líder tiene todo lo confirmado.

| Nodos | Mayoría | Fallas que tolera |
|---|---|---|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

El cuarto nodo suma trabajo y no tolerancia; por eso se usan impares. La seguridad no depende del tiempo:
una red lenta puede dejar al grupo sin líder, pero no hacerlo confirmar dos cosas distintas.

Un líder depuesto que no se enteró todavía puede contestar lecturas viejas. Por eso Raft hace que el líder
confirme con una mayoría que sigue siéndolo antes de responder. etcd lo hace por defecto y ofrece una
lectura más barata que «may access stale data»; la llama `serializable`, que ahí no significa el
[nivel de aislamiento](../../Bases-de-datos/Transacciones/nivel-de-aislamiento.md).

## Permisos con vencimiento y el líder que no se enteró

Un lock que nunca vence deja todo trabado si su dueño muere. Por eso se usa un **permiso con vencimiento**
(*lease*): vale, por ejemplo, 30 segundos, y el dueño lo renueva mientras viva. Si deja de renovar, se le
da a otro.

El problema es que el dueño puede creer que lo tiene cuando ya venció:

1. A recibe el permiso y se pausa: una recolección de memoria larga o una máquina virtual congelada.
2. El permiso vence y lo recibe B, que escribe.
3. A despierta y completa su escritura, sin saber que pasó el tiempo. Pisa la de B.

Mirar el reloj antes de escribir no alcanza, porque la pausa puede caer entre la mirada y la escritura. La
solución es que decida **quien recibe la escritura**. Cada permiso trae un número que siempre crece, el
*fencing token*, y el recurso rechaza los menores al más alto que ya vio:

```sql
-- B, con el número 34: cambia 1 fila
UPDATE recurso SET valor = 'B', token = 34 WHERE id = 1 AND token <= 34;
-- A despierta con el 33: cambia 0 filas
UPDATE recurso SET valor = 'A', token = 33 WHERE id = 1 AND token <= 33;
```

Se ejecutó en SQLite partiendo de `token = 32`: queda el valor de B. La comparación y la escritura van
en la misma operación atómica; separadas, vuelve el problema. Hay un límite: el recurso rechaza a A solo
después de haber visto el 34. Por eso conviene que B registre su número antes de leer el estado del que
va a partir (lectura de la base).

El mandato de Raft cumple el mismo papel adentro del grupo: un mensaje con número viejo se rechaza.
Afuera no protege. Jepsen, que prueba sistemas repartidos bajo fallas, encontró en 2020 que las
operaciones de clave y valor de etcd parecían correctas y que, aun así, sus locks eran «fundamentally
unsafe»: dos procesos podían tener el mismo a la vez, también en clústeres sanos.

Si el recurso no puede comparar números (una API ajena, un equipo), quedan dos salidas parciales: aislar
al viejo, apagándolo o cortándole el acceso, o hacer que repetir la acción no cambie nada, con una
[clave de idempotencia](clave-de-idempotencia.md). La segunda cubre el pedido repetido, no dos pedidos
distintos (lectura de la base).

## Un grupo que cambia de líder todo el tiempo

- **Elecciones repetidas.** Suele ser red inestable, sobrecarga o disco lento, porque cada entrada se
  guarda en disco antes de confirmarse. En etcd se miran `leader_changes_seen_total` y
  `wal_fsync_duration_seconds`.
- **Falla parcial de red.** En Cloudflare, en 2020, un switch a medias dejó nodos que se veían con algunos
  y no con otros. etcd no sostenía un líder, y el administrador de bases promovió réplicas sin necesidad.
  Seis minutos de falla de red terminaron en 6 horas y 33 minutos de degradación: por un defecto, promover
  obligaba a rehacer todas las réplicas, y mientras tanto un primario quedó sobrecargado.

## Qué operación necesita qué

Se elige por operación y no por base (lectura de la base):

- **Linealizable**, si una lectura vieja rompe una regla: quién es el líder, si un nombre está libre, si
  queda saldo.
- **Eventual con garantías de sesión**, si solo molesta: un perfil, un contador, un listado.
- **Consenso** para lo chico y decisivo, como configuración, membresía o el puntero a la versión vigente.
  El volumen va por otro lado, salvo que la base traiga un grupo de consenso por
  [partición](particionado.md). No conviene escribir uno propio.

Hay tres confusiones frecuentes. La C de CAP no tiene que ver con la C de ACID, que habla de reglas
sobre los datos en una [transacción](../../Bases-de-datos/Transacciones/transaccion.md). Linealizable
habla de un dato y del tiempo real; serializable, de transacciones enteras en algún orden. Y el commit
en dos fases exige que contesten todos los participantes, mientras que al consenso le alcanza con la
mayoría.

Para seguir, el paper de Raft, sección 5, con la vista puesta en qué pasa cuando el líder cae entre copiar
y confirmar. Por qué un log con consenso da un orden que los relojes no dan está en
[orden y relojes](orden-y-relojes.md).
