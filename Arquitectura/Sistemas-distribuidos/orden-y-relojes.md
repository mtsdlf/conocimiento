---
resumen: >-
  En un sistema repartido, la hora de cada máquina no alcanza para saber qué pasó antes: los relojes se
  desvían y a veces retroceden. El orden se obtiene siguiendo quién se enteró de qué, con contadores, o
  haciendo pasar todo por un solo log.
estado: vigente
estabilidad: estable
fuentes:
  - "Lamport, Time, Clocks, and the Ordering of Events in a Distributed System (CACM 1978), pasajes: https://lamport.azurewebsites.net/pubs/time-clocks.pdf"
  - "Kleppmann, Distributed Systems, apuntes de Cambridge 2021/22 (pasajes de los cap. 3 a 5): https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf"
  - "Corbett y otros, Spanner (OSDI 2012), pasajes; autores de Google: https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf"
  - "Kulkarni y otros, Hybrid Logical Clocks (2014), abstract: https://cse.buffalo.edu/tech-reports/2014-04.pdf"
  - "Kingsbury, The trouble with timestamps (2013), pasajes: https://aphyr.com/posts/299-the-trouble-with-timestamps"
  - "Apache Cassandra, Dynamo architecture (pasajes): https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html"
  - "DeCandia y otros, Dynamo (SOSP 2007), pasajes: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf"
  - "PostgreSQL 19, Sequence Manipulation Functions (advertencia sobre huecos): https://www.postgresql.org/docs/current/functions-sequence.html"
  - "Celonis, The problem with delta loads from transactional systems (proveedor), pasajes: https://careers.celonis.com/blog/engineering-problem-with-delta-loads"
  - "RFC 9562, UUIDs (pasajes sobre UUIDv7): https://www.rfc-editor.org/rfc/rfc9562.html"
  - "Cloudflare, How and why the leap second affected Cloudflare DNS (2017), pasajes: https://blog.cloudflare.com/how-and-why-the-leap-second-affected-cloudflare-dns/"
  - "CockroachDB, Operational FAQs (pasajes): https://www.cockroachlabs.com/docs/stable/operational-faqs.html"
  - "chrony, chronyc (pasajes): https://chrony-project.org/doc/latest/chronyc.html"
  - "Arquitectura/.investigacion/datos-repartidos.md, sección 4"
aliases: [orden de eventos, relojes, relojes lógicos, logical clocks, reloj de Lamport, Lamport clock, relojes vectoriales, vector clock, happens-before, causalidad, última escritura gana, last write wins, LWW, desvío de reloj, clock skew, reloj monótono, orden total, UUIDv7]
creado: 2026-12-26
revisado: 2026-12-27
---

# Orden y relojes

En un sistema repartido, la hora de cada máquina no alcanza para saber qué pasó antes: los relojes se
desvían y a veces retroceden. El orden se obtiene siguiendo quién se enteró de qué, con contadores, o
haciendo pasar todo por un solo log.

En una máquina, dos líneas de un archivo de log están en el orden en que se escribieron. Con dos máquinas
esa certeza se pierde, y con ella varias decisiones que parecían simples: qué versión de un registro es la
última o desde dónde sigue una carga.

## Una escritura que se pierde sin ningún error

Dos nodos aceptan escrituras y, ante un conflicto, conservan la de hora más alta. Esa regla se llama
**última escritura gana** (*last write wins*). El nodo 1 tiene el reloj 5 segundos adelantado:

| Momento real | Nodo | Escritura | Hora anotada |
|---|---|---|---|
| 10:00:00 | 1 | precio = 90 | 10:00:05 |
| 10:00:02 | 2 | precio = 120 | 10:00:02 |

Queda 90, aunque 120 se escribió después. Nadie recibió un error. Durante esos cinco segundos, toda
corrección hecha desde el nodo 2 desaparece igual. El ejemplo es propio; la dependencia la reconoce la
documentación de Cassandra, que usa esta regla: «correctness does depend on these clocks».

Con relojes perfectos el problema baja, pero no se va. Si dos personas editan a la vez sin verse, la regla
descarta una de las dos escrituras. La alternativa es conservar ambas y fusionarlas, con otro costo: en
Dynamo el carrito no perdía agregados, pero «deleted items can resurface».

## La hora sirve para mostrar; la duración pide otro reloj

Cada máquina tiene dos relojes:

- **El de pared** da la fecha. Se corrige por red (NTP), y una corrección puede hacerlo saltar, también
  hacia atrás.
- **El monótono** solo avanza y no dice qué hora es. Sirve para medir cuánto tardó algo en esa máquina; no
  se compara entre máquinas.

Medir duraciones con el de pared falla pocas veces y mal. En el segundo intercalar del 1 de enero de 2017,
el software de DNS de Cloudflare calculó un valor negativo, entró en error y algunas consultas fallaron.
La causa, según su análisis, fue «the belief that time cannot go backwards».

## Antes, después o ninguno de los dos

Lamport propuso en 1978 definir el orden sin relojes. Un evento **pasó antes** que otro (*happens-before*)
en tres casos: ocurrieron en ese orden en el mismo proceso; el primero es el envío de un mensaje y el
segundo su recepción; o se llega de uno a otro encadenando los anteriores. Si no hay cadena, son
**concurrentes**: ninguno pudo influir en el otro, aunque los relojes marquen horas distintas.

Es un orden parcial, porque hay pares sin orden. Dos tipos de contador lo siguen:

- **Reloj de Lamport**: un número por nodo. Sube en cada evento y viaja en cada mensaje; quien recibe
  toma el mayor entre el suyo y el recibido, y suma uno.
- **Reloj vectorial**: un número por cada nodo, todos juntos. Quien recibe toma el máximo de cada posición
  y suma uno en la suya.

La diferencia se ve con tres nodos. A le manda un mensaje a B; C trabaja solo.

| Evento | Lamport | Vector [A, B, C] |
|---|---|---|
| A envía el mensaje | 1 | [1, 0, 0] |
| B hace algo propio | 1 | [0, 1, 0] |
| B recibe el mensaje | 2 | [1, 2, 0] |
| Tercer evento de C | 3 | [0, 0, 3] |

El envío pasó antes que la recepción, y los dos relojes lo muestran: 1 < 2 y [1, 0, 0] es menor o igual en
cada posición a [1, 2, 0]. La recepción en B y el tercer evento de C son concurrentes. Lamport les da 2 y 3,
como si hubiera un orden. Los vectores [1, 2, 0] y [0, 0, 3] no se pueden ordenar, y eso delata la
concurrencia. El vector crece con la cantidad de nodos; el número de Lamport, no.

Ninguno ve lo que ocurre fuera del sistema. Si alguien guarda un pedido, avisa por teléfono y otra persona
guarda el suyo en otro nodo, el segundo puede quedar ordenado antes. Lamport lo llamó comportamiento
anómalo.

## Un orden para todos cuesta coordinación

Para que todos los nodos procesen lo mismo en el mismo orden, los eventos pasan por un solo log. Mantener
ese log aunque caiga un nodo es un problema de [consenso](consistencia-y-consenso.md). Un log partido
ordena dentro de cada [partición](particionado.md) y no entre particiones, por lo que la clave de
partición decide qué queda en orden; lo desarrolla
[log de eventos](../../Ingenieria-de-datos/Eventos/log-de-eventos.md).

Hay un camino intermedio: usar la hora y acotar su error. Spanner pide la hora y recibe un intervalo, y
antes de mostrar una transacción espera a que ese intervalo haya pasado con seguridad. En el paper de 2012
la incertidumbre iba de 1 a 7 ms, con GPS y relojes atómicos; si crece, el sistema va más lento. Los
relojes híbridos combinan hora y contador para conservar la causalidad con relojes comunes.

CockroachDB vigila su propio supuesto: un nodo se apaga si su reloj se aleja de al menos la mitad de los
otros en más del 80 % del máximo permitido. Es una buena pregunta para cualquier sistema que ordene por
hora: qué hace cuando el reloj está mal.

## Un id que crece no da el orden de los commits

Una secuencia de la base entrega números crecientes, pero deja huecos cuando una transacción se cancela: en
PostgreSQL no sirve para obtener «“gapless” sequences». Hay otra trampa, menos conocida:

1. La transacción T1 pide un id y recibe 101. Sigue trabajando.
2. T2 pide el 102 y confirma.
3. Una carga lee «todo lo mayor a 100», ve el 102 y anota 102 como última posición.
4. T1 confirma. La fila 101 aparece, y la carga siguiente pide desde 102: no la lee nunca.

Pasa porque el número se entrega al pedirlo y no al confirmar. Celonis lo reprodujo con fechas de
modificación y aclara que vale también para números autoincrementales. Cómo se protege una carga está en
[carga incremental](../../Ingenieria-de-datos/Pipelines/carga-incremental.md).

Los identificadores con hora adentro, como UUIDv7, llevan los milisegundos en sus primeros 48 bits. Ordenan
de forma aproximada y agrupan bien en un índice, pero heredan los defectos del reloj (lectura de la base).

## Encontrar el desvío y elegir con qué ordenar

Los síntomas de un reloj desviado son raros de reconocer (lectura de la base): correcciones que no quedan,
trazas donde la respuesta sale antes que el pedido, permisos que vencen antes de tiempo. Se mide el
desvío en cada nodo (`chronyc tracking` muestra el actual y su cota de error) y se alerta por la diferencia
entre nodos, como se haría con cualquier otra métrica.

Para elegir, la pregunta es qué hay que ordenar (lectura de la base):

- **Los cambios de una entidad**: un solo escritor o una sola partición, y un número de versión que se
  incrementa. Para no pisar un cambio ajeno, se escribe solo si la versión no cambió, como en el bloqueo
  optimista de [concurrencia](../../Bases-de-datos/Transacciones/concurrencia.md).
- **Escrituras simultáneas en varios nodos que hay que conservar**: relojes vectoriales y una regla de
  fusión.
- **Todo, para todos**: un log con consenso, con su latencia.
- **Nada crítico**: la hora alcanza para mostrar, para buscar en logs y para una última escritura gana en
  la que perder una de dos sea aceptable.

Queda aparte otra distinción: cuándo ocurrió un hecho y cuándo lo procesó el sistema. Esa es la de
[tiempo de evento](../../Ingenieria-de-datos/Eventos/tiempo-de-evento.md).

Para seguir, los capítulos 3 y 4 de los apuntes de Kleppmann, con ejercicios; conviene hacer a mano un
diagrama de tres nodos con los dos contadores.
