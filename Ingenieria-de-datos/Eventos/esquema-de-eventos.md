---
resumen: >-
  El esquema de eventos es la definición de los campos y tipos de un evento, con reglas sobre qué
  cambios se aceptan para que productores y consumidores de versiones distintas se sigan entendiendo.
estado: vigente
estabilidad: estable
fuentes:
  - "Apache Avro 1.12.0, especificación, secciones Schema Resolution y Aliases: https://avro.apache.org/docs/1.12.0/specification/"
  - "Confluent, Schema Evolution and Compatibility, leído por fragmentos y entero el orden de actualización; parte interesada: https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html"
  - "Protocol Buffers, guía de proto3, leída por fragmentos: https://protobuf.dev/programming-guides/proto3/"
  - "Adam Bellemare, Fact vs. Delta Event Types (Confluent Developer), leído por fragmentos; parte interesada: https://developer.confluent.io/courses/event-design/fact-vs-delta-events/"
  - "Ingenieria-de-datos/.investigacion/eventos.md (sección 3)"
aliases: [event schema, schema registry, registro de esquemas, compatibilidad de esquemas, backward compatibility, forward compatibility, evento de estado, evento de cambio, fact event, delta event]
creado: 2026-12-26
revisado: 2026-12-27
---

# Esquema de eventos

El esquema de eventos es la definición de los campos y tipos de un evento, con reglas sobre qué
cambios se aceptan para que productores y consumidores de versiones distintas se sigan entendiendo.

En una API, la versión vieja desaparece cuando el último cliente migra. En un
[log de eventos](log-de-eventos.md), los mensajes viejos siguen ahí y alguien los puede releer.
Además, quien escribe y quien lee se despliegan por separado. Por eso conviven siempre varias
versiones, y un consumidor tiene que poder leer las que se escribieron antes que él y, a veces, las
que se escribieron después.

## El esquema de quien escribió y el de quien lee

El mecanismo compara dos esquemas: el del **escritor**, con que se codificó el mensaje, y el del
**lector**, que es el que conoce el programa. Las reglas de Avro, un formato de serialización,
muestran la idea:

1. Los campos se emparejan por nombre.
2. Un campo que está en el escritor y no en el lector se ignora.
3. Un campo que está en el lector y no en el escritor toma el valor por defecto del lector.
4. Si ese campo no tiene valor por defecto, la lectura falla.
5. Algunos tipos se amplían solos, como un entero corto a uno largo.

Otros formatos emparejan distinto. Protocol Buffers identifica cada campo por un número, y su guía
avisa que reusar uno «makes decoding wire-format messages ambiguous». Por eso los números de campos
borrados se reservan.

Un **registro de esquemas** es un servicio que guarda las versiones, le da un identificador a cada
una y rechaza la que rompe la regla elegida. Cumple el papel de un control en CI que no deja
publicar un cambio incompatible (la comparación es lectura de la base).

## Hacia atrás o hacia adelante

La regla de compatibilidad dice quién puede leer a quién, y de ahí sale a quién se actualiza primero.
Con las definiciones de Confluent, que vende una plataforma sobre Kafka:

| Compatibilidad | Qué permite | Quién se actualiza primero |
|---|---|---|
| Hacia atrás (*backward*) | el lector nuevo lee lo escrito con la versión anterior | los consumidores |
| Hacia adelante (*forward*) | el lector viejo lee lo escrito con la versión nueva | los productores |
| Completa (*full*) | las dos | cualquiera (inferencia de la base) |

El caso hacia adelante trae una condición. Antes de actualizar a los consumidores, hay que asegurar
que los datos escritos con esquemas viejos ya no estén disponibles para ellos. En un log con mucha
retención, esa condición casi nunca se cumple sola (lectura de la base).

## Tres versiones de un pedido

El ejemplo es propio. Se comprobó con un programa que aplica las reglas 2 a 4 de arriba:

| Versión | Campos de `PedidoCreado` |
|---|---|
| 1 | `id`, `total` |
| 2 | `id`, `total`, `moneda` con valor por defecto `"ARS"` |
| 3 | `id`, `total`, `moneda` sin valor por defecto |

De la 1 a la 2 el cambio es compatible en los dos sentidos: el lector nuevo completa `"ARS"` y el
viejo ignora `moneda`. De la 2 a la 3 también pasa hacia atrás, porque todo mensaje de la versión 2
trae `moneda`.

Pero el lector de la versión 3 no puede leer un mensaje de la 1. Le falta `moneda` y no tiene con
qué completarla. Cada paso se aprobó por separado, pero el recorrido completo falla. El error
aparece el día que alguien relee el tópico desde el principio para rehacer una tabla.

La causa es que el control compara solo contra la versión anterior. Una compatibilidad
**transitiva** compara contra todas. Cuál trae cada registro por defecto está en la
[ficha](plataformas-de-eventos.md). Si los datos se van a releer completos, conviene pedir la
variante transitiva (lectura de la base sobre esas definiciones).

## Cambios que pasan el control y rompen igual

La compatibilidad mira la forma. Si `total` pasa de pesos a centavos, el tipo sigue siendo un número
y el registro lo acepta. Todos los tableros se multiplican por cien sin un solo error. Lo mismo pasa
si `estado` empieza a usar un valor nuevo con otro sentido.

El significado, el dueño y el aviso previo van en un
[contrato de datos](../Pipelines/contrato-de-datos.md). El esquema es la parte de ese contrato que
una máquina puede comprobar sola.

Para el significado hay una regla práctica (lectura de la base): no se cambia el sentido de un campo
existente. Se agrega otro, `total_centavos`, se escriben los dos por un tiempo y se retira el viejo.

## Cuando el cambio es incompatible

Renombrar `total` como `importe` rompe a los lectores en Avro, porque el emparejamiento es por
nombre. La especificación permite declarar un alias para que el lector reconozca el nombre anterior,
pero dice que una implementación «may optionally use aliases». Hay que probarlo con las bibliotecas
que se usan.

Cuando no hay forma compatible, Confluent describe dos salidas: actualizar a todos a la vez o, lo más
probable, «create a brand-new topic» y migrar. La segunda se parece a un cambio de base sin corte
(lectura de la base):

1. El productor escribe en el tópico viejo y en el nuevo.
2. Los consumidores se mudan de a uno, comparando resultados.
3. Se deja de escribir en el viejo cuando ya no tiene lectores.
4. Se borra cuando vence su retención.

El costo es escribir doble por semanas y saber quiénes leen.

## Contar el cambio o el estado completo

El esquema también fija cuánto lleva cada evento. Acá se usan dos nombres:

- **Evento de cambio**: qué pasó. `DescuentoAplicado {pedido: 77, monto: 300}`.
- **Evento de estado**: cómo quedó la entidad entera. `Pedido {id: 77, total: 1200, estado: "pagado"}`.

Bellemare los llama *delta* y *fact*. El segundo nombre confunde, porque en
[event-driven](../../Arquitectura/Estilos/event-driven.md) un evento es «algo que pasó», que se
parece más a su *delta*.

El evento de estado se consume fácil: el último valor alcanza. Bellemare avisa que puede ser un
orden de magnitud más grande y que «can lose the intent», o sea, no dice por qué cambió. El evento
de cambio es chico y conserva el motivo, pero obliga a cada consumidor a rearmar el estado, algo que,
a su juicio, es «risky and error-prone».

Para decidir (lectura de la base): si el tópico se compacta por clave, tiene que llevar estados. La
compactación guarda el último valor, y el último descuento no alcanza para reconstruir un pedido. Si
los consumidores reaccionan a un motivo, hace falta el cambio. Un evento puede llevar los dos: el
estado completo y un campo con la causa.

## Cómo se nota una rotura de esquema

El síntoma típico es un consumidor que falla siempre en el mismo offset tras un despliegue de otro
equipo. Mirá el identificador de esquema de ese mensaje y compará esa versión con la del lector. Si
el productor la publicó sin pasar por el registro, ese es el hueco que hay que cerrar. Qué hacer
mientras tanto con el mensaje está en [grupo de consumidores](grupo-de-consumidores.md).

> [!NOTE]
> Sin fuente todavía: un postmortem publicado y verificable de una rotura por cambio de esquema.

Se confunde con la [evolución de una tabla](../Tablas-abiertas/evolucion-de-tabla.md). Ahí hay una
definición vigente para toda la tabla; acá cada mensaje conserva la suya.

Para leer en la fuente: «Schema Resolution» en la especificación de Avro, que es corta, y después la
tabla de compatibilidades de Confluent con su orden de actualización.
