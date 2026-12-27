---
resumen: >-
  Particionar es repartir los datos entre nodos según una clave, para que entren y se escriban más de
  los que soporta uno solo. La clave decide qué consultas quedan baratas, cuáles tienen que preguntarle
  a todos y si la carga se reparte o se amontona.
estado: vigente
estabilidad: estable
fuentes:
  - "Karger y otros, Consistent Hashing and Random Trees (STOC 1997), pasajes: https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf"
  - "Chang y otros, Bigtable (OSDI 2006), pasajes: https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf"
  - "DeCandia y otros, Dynamo (SOSP 2007), pasajes: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf"
  - "Elhemali y otros, Amazon DynamoDB (USENIX ATC 2022), pasajes; autores de AWS: https://www.usenix.org/system/files/atc22-elhemali.pdf"
  - "AWS, DynamoDB, partition key design: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-uniform-load.html"
  - "AWS, DynamoDB, write sharding: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-sharding.html"
  - "MongoDB, Choose a Shard Key (pasajes): https://www.mongodb.com/docs/manual/core/sharding-choose-a-shard-key/"
  - "Citus 13, Choosing Distribution Column (pasajes): https://docs.citusdata.com/en/stable/sharding/data_modeling.html"
  - "PostgreSQL 19, Table Partitioning (pasajes): https://www.postgresql.org/docs/current/ddl-partitioning.html"
  - "Apache Kafka 4.1, Basic operations (pasajes): https://kafka.apache.org/41/operations/basic-kafka-operations/"
  - "Vitess, Sharding (pasajes): https://vitess.io/docs/reference/features/sharding/"
  - "Discord, How Discord Stores Trillions of Messages (2023), pasajes: https://discord.com/blog/how-discord-stores-trillions-of-messages"
  - "Foursquare, So that was a bummer (2010), copia de Internet Archive: https://web.archive.org/web/2011/http://blog.foursquare.com/2010/10/05/so-that-was-a-bummer/"
  - "Arquitectura/.investigacion/datos-repartidos.md, sección 2"
aliases: [partición, partition, partitioning, sharding, shard, fragmentación, clave de partición, partition key, shard key, consistent hashing, hashing consistente, clave caliente, hot key, hot partition, rebalanceo, partición de red]
creado: 2026-12-26
revisado: 2026-12-27
---

# Particionado

Particionar es repartir los datos entre nodos según una clave, para que entren y se escriban más de
los que soporta uno solo. La clave decide qué consultas quedan baratas, cuáles tienen que preguntarle
a todos y si la carga se reparte o se amontona.

Una réplica copia y una partición divide. Sumar réplicas reparte lecturas, pero cada una sigue
recibiendo todas las escrituras; para repartir escrituras hay que dividir. Lo habitual es combinar:
cada partición tiene su propio grupo de copias, con lo que explica [replicación](replicacion.md).

## «Partición» quiere decir cuatro cosas

| Sentido | Qué es | Dónde aparece |
|---|---|---|
| **Partición de datos** entre nodos (*shard*) | Un pedazo de los datos que vive en una máquina y no en las otras | Esta nota; también las particiones de un tópico en un [log de eventos](../../Ingenieria-de-datos/Eventos/log-de-eventos.md) |
| **Partición de una tabla** dentro de un servidor | La tabla se parte en tablas más chicas, a menudo por fecha, en la misma máquina | Bases relacionales; con archivos, el [formato de tabla](../../Ingenieria-de-datos/Tablas-abiertas/formato-de-tabla.md) usa una idea parecida |
| **Partición de un cálculo** | El pedazo de datos que procesa una tarea; dura lo que dura el cálculo | [Ejecución distribuida](../../Ingenieria-de-datos/Procesamiento/ejecucion-distribuida.md) |
| **Partición de red** | Un corte: grupos de nodos que siguen vivos y no se pueden hablar | La P de CAP, en [consistencia y consenso](consistencia-y-consenso.md) |

Las tres primeras se diseñan; la última ocurre. Acá «partición» sola es la primera.

## Por rango, por hash o con las dos

**Por rango.** Las claves se ordenan y se cortan en tramos: de la A a la F en un nodo, de la G a la M en
otro. Leer un tramo ordenado toca pocas máquinas. El riesgo es la clave que siempre crece: si es la
fecha, todo lo de hoy cae en el último tramo.

**Por hash.** Se calcula un número a partir de la clave y ese número elige la partición. Claves vecinas
caen lejos, así que la carga se reparte mejor y se pierde el orden: pedir «los últimos siete días»
obliga a preguntarles a todas.

**Compuesta.** Una parte de la clave elige la partición y otra ordena adentro. Discord guarda mensajes
por canal y ventana de tiempo: una conversación reciente se lee de un solo lugar, en orden.

## Por qué no alcanza con hash módulo N

La cuenta obvia es `hash(clave) % N`, con N nodos. Funciona hasta que N cambia. Con 100.000 claves y un
nodo más (de 4 a 5), una prueba propia en Python dio esto (MD5 entero como número; claves `cliente-0` a
`cliente-99999`; puntos `nodo-N-P`, con el nodo N y el punto P contados desde 0):

| Método | Claves que cambian de nodo |
|---|---|
| `hash % N` | 79.934 (80 %) |
| Hashing consistente, 200 puntos por nodo | 19.621 (20 %), todas hacia el nodo nuevo |

El **hashing consistente** (Karger y otros, 1997) pone nodos y claves en un mismo círculo de números, y
cada clave pertenece al primer nodo que encuentra al avanzar. Un nodo nuevo solo les saca claves a sus
vecinos en el círculo. Con un punto por nodo el reparto sale muy desparejo: en la misma prueba, un nodo
recibió 6589 claves y otro 62.718. Por eso Dynamo le da a cada nodo muchos puntos, los **nodos
virtuales**. Con 200, los cuatro quedaron entre 24.196 y 25.645.

La otra salida es crear desde el principio muchas más particiones que nodos y, al crecer, mover
particiones enteras sin recalcular la de cada clave. Lo que no se puede cambiar gratis es la cantidad
de particiones. Kafka lo avisa: si se reparte con `hash(key) % number_of_partitions`, agregar
particiones cambia el destino de las claves y los datos viejos no se mueven.

## Lo que se pierde al partir

- **Las consultas sin la clave le preguntan a todas las particiones**, y terminan cuando contesta la más
  lenta (lectura de la base).
- **Los joins son baratos solo si las dos tablas comparten clave** y las filas que se cruzan viven
  juntas. Si no, hay que mover datos por la red, como en un
  [join distribuido](../../Ingenieria-de-datos/Procesamiento/join-distribuido.md).
- **La unicidad vale dentro de cada partición.** En una tabla particionada de PostgreSQL, una
  restricción única tiene que incluir las columnas de partición. Un correo único en todo el sistema,
  con los datos partidos por cliente, necesita otro mecanismo.
- **Una operación que toca dos particiones** deja de ser una transacción local. Entre servicios se
  resuelve con una [saga](saga.md); algunas bases coordinan las particiones por su cuenta.

## La clave caliente

Una partición está caliente cuando recibe mucha más carga que las demás. El clúster muestra un promedio
bajo y los pedidos a esa partición fallan igual. MongoDB propone mirar tres propiedades de la clave:

- **Cardinalidad**: cuántos valores distintos hay. Con `continente` como clave no hay más de siete pedazos
  útiles, por muchos nodos que se sumen.
- **Frecuencia**: si unos pocos valores concentran las filas o los pedidos.
- **Monotonía**: si siempre crece, las escrituras nuevas van todas al final. El hash lo corrige.

Partir en dos una partición caliente no siempre sirve. En DynamoDB, la que recibe tráfico a un solo ítem o
se recorre en orden «will not benefit from split»: el ítem sigue entero en una de las mitades.

Cuando el valor caliente es inevitable, se lo reparte a propósito. El ejemplo de AWS es una clave por
fecha: en lugar de `2014-07-09` se escribe `2014-07-09.1` a `2014-07-09.200`, con un sufijo que se
calcula desde el número de pedido. Las escrituras del día se reparten en 200 valores; leer el día entero
cuesta 200 consultas y una fusión, y leer un pedido puntual sigue costando una, porque el sufijo se
puede volver a calcular.

El mismo fenómeno, cuando se da en el cálculo y no en el almacenamiento, es el
[sesgo de datos](../../Ingenieria-de-datos/Procesamiento/sesgo-de-datos.md).

## Mover datos cuando ya no hay margen

Rebalancear es mover particiones entre nodos. Copiar consume disco, red y memoria del nodo que ya está
al límite, así que se hace antes de necesitarlo (lectura de la base). Foursquare lo contó en 2010: un
shard recibía demasiadas escrituras, sumaron otro para aliviarlo y «the addition of this shard caused
the entire site to go down». Estuvieron caídos unas 11 horas. Es un caso viejo, con el software de
entonces; hoy varios sistemas copian mientras sirven tráfico. Vitess declara «a few seconds of
read-only downtime» en el corte final.

Para diagnosticar se mira cada partición por separado: pedidos, rechazos, tamaño y latencia del percentil
99. Una saturada con las demás ociosas indica un problema de clave; todas saturadas, falta de capacidad
(lectura de la base).

## Antes de partir, y cómo elegir la clave

1. **Comprobá que haga falta.** Una tabla grande se puede partir por fecha dentro de un solo servidor: el
   motor saltea las particiones que no corresponden y borrar un mes viejo es quitar una tabla. Eso no
   reparte escrituras entre máquinas, pero muchas veces el problema era el volumen (lectura de la base).
2. **Si faltan lecturas**, probá antes con réplicas.
3. **Listá las consultas que más pesan** y buscá una columna que esté en casi todos sus filtros y joins.
4. **Verificá cardinalidad, frecuencia y monotonía con datos reales**, contando filas y pedidos por valor.
5. **Elegí rango** si dominan los barridos ordenados; **hash**, si la clave crece siempre.

En un producto con muchos clientes, la clave habitual es el cliente, porque casi todas las consultas lo
filtran; cuánto se aísla a cada uno es la decisión de [multi-tenancy](multi-tenancy.md). El riesgo es
el cliente enorme, que vuelve a ser una clave caliente.

Para seguir, el paper de DynamoDB de 2022 cuenta qué falló con las particiones durante diez años de
producción; conviene leer la parte de control de admisión y fijarse en cómo partir por tamaño le dejaba
menos capacidad a la parte caliente.
