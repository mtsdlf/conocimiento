---
resumen: >-
  Elegir motores es asignar uno a cada patrón de acceso que lo justifique; se empieza con uno y se
  suma otro solo cuando un requisito medido no se cumple después de ajustar el que ya está.
estado: borrador
estabilidad: semi
fuentes:
  - "Stonebraker y Çetintemel, «One Size Fits All»: An Idea Whose Time Has Come and Gone (ICDE 2005), abstract, introducción y conclusión: https://cs.brown.edu/~ugur/fits_all.pdf"
  - "Stonebraker y Pavlo, What Goes Around Comes Around... And Around (SIGMOD Record 53(2), 2024), introducción y conclusión; resto por fragmentos: https://db.cs.cmu.edu/papers/2024/whatgoesaround-sigmodrec2024.pdf"
  - "Dittrich y Jindal, Towards a One Size Fits All Database Architecture (CIDR 2011), abstract y parte de la introducción: https://www.cidrdb.org/cidr2011/Papers/CIDR11_Paper25.pdf"
  - "Fowler, PolyglotPersistence (2011): https://martinfowler.com/bliki/PolyglotPersistence.html"
  - "McKinley, Choose Boring Technology, fragmentos: https://mcfunley.com/choose-boring-technology"
  - "GitLab, Two sizes fit most: PostgreSQL and ClickHouse (2022): https://about.gitlab.com/blog/two-sizes-fit-most-postgresql-and-clickhouse/"
  - "Ingenieria-de-datos/.investigacion/arquitectura-de-datos.md (sección 3)"
aliases: [persistencia políglota, polyglot persistence, one size fits all, elegir un motor de datos]
creado: 2026-12-26
revisado:
---

# Elección de motores

Elegir motores es asignar uno a cada patrón de acceso que lo justifique; se empieza con uno y se
suma otro solo cuando un requisito medido no se cumple después de ajustar el que ya está.

Un motor es el sistema que guarda datos, los consulta o hace las dos cosas. Los que conviven en una
plataforma suelen leer los mismos hechos de formas distintas. Un solo motor obliga a algún uso a
esperar; muchos motores obligan a alguien a mantener las copias iguales.

## El patrón de acceso dice qué motor

El patrón de acceso es cómo se tocan los datos: cuántas filas, por qué clave y con qué espera
tolerable. La tabla es una síntesis de esta base.

| Patrón | Ejemplo | Qué necesita el motor |
|---|---|---|
| Transacciones por clave | cobrar un pedido | filas, índices y aislamiento |
| Escaneo y agregación | ventas por región en el año | columnas y ejecución por lotes de valores |
| Lectura puntual con poca espera | mostrar el saldo en una app | una clave ya calculada |
| Texto o similitud | buscar un producto mal escrito | un índice invertido o vectorial |
| Secuencia de eventos | repartir cambios a varios sistemas | un [log](../Eventos/log-de-eventos.md) |

La diferencia entre los dos primeros está en
[OLTP y OLAP](../../Datos/Modelado-y-almacenamiento/oltp-y-olap.md), y su causa física, en
[ejecución vectorizada](../../Bases-de-datos/Interior-del-motor/ejecucion-vectorizada.md). Elegir la
base de una aplicación es otra pregunta, y la contesta
[Bases de datos](../../Bases-de-datos/bases-de-datos.md).

Un patrón no equivale a un motor. Muchos motores cubren dos con un índice o una vista, y ese es el
primer lugar donde buscar.

## Lo que cuesta el segundo motor

El precio del motor es la parte visible. Cada motor nuevo suma además (lectura de la base):

1. **Una copia** de los datos, con su atraso.
2. **Un pipeline** que la mantiene, con sus fallas y sus [reprocesos](../Pipelines/reproceso-de-datos.md).
3. **Otra definición de permisos**, que puede quedar más abierta que la original.
4. **Otro lugar donde el número puede dar distinto.**
5. **Otra guardia** y otra cosa que restaurar de forma
   [coherente](migracion-y-recuperacion.md).

Fowler ya lo advertía al defender el uso de varios: «This will come at a cost in complexity. Each
data storage mechanism introduces a new interface to be learned». McKinley propone un presupuesto:
cada empresa tiene «about three innovation tokens», y él mismo aclara que el modelo es aproximado.

## Dos quejas sin motor nuevo y una que lo justifica

Una empresa inventada tiene su base transaccional y un motor analítico. Aparecen dos quejas.

**La primera**: el tablero de ventas tarda 40 segundos y el requisito es 3. Mirando el plan, cada apertura
lee dos años de pedidos para mostrar 30 días. Se [particiona por
fecha](../Tablas-abiertas/mantenimiento-de-tablas.md) y se guarda el total por día. Antes leía 730 días de
ventas; ahora lee 30 filas por región. El requisito se cumple y no entra ningún motor.

**La segunda**: el buscador de productos no encuentra «zapatila». El motor transaccional tiene
búsqueda por similitud, se prueba con el catálogo real de 50.000 productos y responde dentro del
tiempo pedido. Tampoco entra un motor.

Un año después el catálogo tiene 30 millones de productos de terceros y las búsquedas frenan los
cobros. Se ajustó el índice y se probó en una réplica, y no alcanzó. Ahora sí hay un requisito medido
que el motor no cumple, y se justifica pagar un buscador aparte. Los números son inventados; el orden
de las pruebas es lo que se recomienda.

## Uno solo o uno por tarea: veinte años de discusión

> [!IMPORTANT]
> **Separar.** Stonebraker y Çetintemel sostuvieron en 2005 que el mercado «will fracture into a
> collection of independent database engines». En un benchmark de flujo, las soluciones tradicionales
> quedaban «nearly an order of magnitude slower» que un motor especializado. Los autores tenían una
> empresa de ese tipo de motores.
>
> **Unificar.** Dittrich y Jindal respondieron en 2011 que el «zoo of systems» «makes life of a
> company harder and more costly», y propusieron un solo sistema con varias formas de guardar. Es una
> visión, no un producto adoptado.
>
> **Dos alcanzan para mucho.** GitLab contó en 2022 que para analítica la ventaja justifica «a
> separate database engine», y que para el resto se queda con el transaccional. Es la experiencia de
> una empresa.

El propio Stonebraker, con Pavlo, revisó la historia en 2024. Los sistemas que se apartaron de SQL y
del modelo relacional «have not dominated the DBMS landscape and often only serve niche markets».
Sobre los índices vectoriales dicen: «Such indexes are a feature, not the foundation of a new system
architecture». A la vez reconocen que guardar por columnas «revolutionized OLAP DBMS architectures».

Las dos cosas son compatibles (lectura de la base): el lenguaje converge y la forma física de guardar
se separa. De ahí sale una regla de desempate. Si la diferencia es una función que falta, conviene
esperar que el motor propio la sume o usar una extensión. Si es la forma física, como filas contra
columnas, el segundo motor suele estar justificado.

## Antes de sumar uno

1. Escribí el [requisito](requisitos-de-una-plataforma.md) que no se cumple, con su número.
2. Ajustá lo que hay: particiones, índices, vistas ya calculadas, caché. Las consultas se repiten más
   de lo que parece ([requisitos](requisitos-de-una-plataforma.md)).
3. Aislá la carga: otra réplica u otro grupo de cómputo sobre los mismos datos.
4. Probá el candidato con tus consultas y tus datos.
5. Nombrá quién lo atiende de noche y cómo se reconcilia su copia. Sin respuesta, no entra.
6. Escribí cuándo se retira. Si el motor reemplaza a otro, poné la fecha de apagado del viejo.

## Señales de que sobran o faltan motores

- **Sobran**: un motor atiende una sola consulta; hay pipelines cuya única tarea es alimentar a otro
  motor; dos tableros dan totales distintos. Se diagnostica contando pipelines por destino y horas de
  guardia por motor.
- **Faltan**: el informe de fin de mes frena la aplicación. Se ve comparando la latencia de las
  transacciones con el horario de los informes.

«Un motor por patrón» se confunde con uno por equipo, que multiplica copias sin que cambie el
acceso. Varios motores también pueden leer las mismas tablas sin copiarlas; ahí la pregunta pasa a
ser quién puede escribir, y es la de [warehouse o lakehouse](warehouse-o-lakehouse.md).

> [!NOTE]
> Sin fuente todavía: un estudio que mida el costo de operar un motor más, y una fuente reciente
> sobre los motores que prometen transacciones y analítica a la vez.

Conviene leer juntos el comienzo y el cierre del paper de 2005 y la conclusión del de 2024. Los
productos que implementan el cálculo están en la ficha de
[motores de procesamiento](../Procesamiento/motores-de-procesamiento.md); los precios de algunos, en
[motores analíticos](../../Datos/Modelado-y-almacenamiento/motores-analiticos.md).
