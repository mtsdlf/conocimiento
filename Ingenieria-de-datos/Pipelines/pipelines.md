---
resumen: >-
  Un pipeline de datos es la secuencia de pasos que trae datos de un origen, los transforma y los
  publica en una tabla que otros leen; operarlo bien es poder repetir cualquier paso, sobre cualquier
  período, sin cambiar el resultado ni sorprender a quien lee.
estado: vigente
estabilidad: estable
fuentes:
  - "Maxime Beauchemin, Functional Data Engineering (leído en la copia de web.archive.org): https://maximebeauchemin.medium.com/functional-data-engineering-a-modern-paradigm-for-batch-data-processing-2327ec32c42a"
  - "Google, SRE Workbook, cap. 13 Data Processing Pipelines, pasajes: https://sre.google/workbook/data-processing/"
  - "Google, SRE Book, cap. 25 Data Processing Pipelines, pasajes: https://sre.google/sre-book/data-processing-pipelines/"
  - "Ingenieria-de-datos/.investigacion/pipelines.md"
aliases: [data pipeline, pipeline de datos, tubería de datos, canalización de datos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Pipelines

Un pipeline de datos es la secuencia de pasos que trae datos de un origen, los transforma y los
publica en una tabla que otros leen; operarlo bien es poder repetir cualquier paso, sobre cualquier
período, sin cambiar el resultado ni sorprender a quien lee.

El panorama para quien analiza está en Datos: qué es la
[ingesta](../../Datos/Ingesta-y-transformacion/ingesta.md), en qué orden se transforma con [ETL y
ELT](../../Datos/Ingesta-y-transformacion/etl-y-elt.md) y qué hace un
[orquestador](../../Datos/Ingesta-y-transformacion/orquestacion.md). Esta vertical empieza después, cuando el
pipeline ya corre todas las noches y hay que sostenerlo: llegan datos tarde, cambia una regla, otro equipo
renombra una columna o un tablero amanece vacío.

## El pipeline se despliega como código, pero su error queda guardado

Quien viene de infraestructura conoce el pipeline de CI/CD: pasos en orden, reintentos, artefactos.
El de datos se parece en la forma y difiere en qué deja atrás. Si un despliegue sale mal, se vuelve a
la versión anterior y el servicio queda como estaba. Si una carga sale mal, volver al código anterior
no arregla las filas que ya se escribieron, y otras tablas pueden haberse calculado con ellas (lectura
de la base).

Por eso cada paso necesita dos propiedades:

- **Que se pueda repetir.** Correrlo dos veces deja lo mismo que correrlo una. A eso se lo llama ser
  *idempotente*.
- **Que reciba el período como parámetro.** El paso procesa «el 14 de septiembre» y no «ayer». Esa
  *fecha lógica* permite volver a correr un día viejo como si fuera ese día.

Maxime Beauchemin, creador de Airflow (un orquestador), lo resume en que una tarea «should be deterministic and
idempotent»: con las mismas entradas da la misma salida, y repetirla no agrega efectos. Cómo se
consigue está en [reproceso de datos](reproceso-de-datos.md).

## Las cinco decisiones de un pipeline

```mermaid
flowchart LR
  O[Origen] -->|entrega según lo acordado en| K[Contrato de datos]
  K -->|define qué puede traer| C[Carga incremental]
  C -->|escribe por período en| T[(Tabla publicada)]
  R[Reproceso de datos] -->|reemplaza períodos de| T
  Q[Tarea o asset] -->|decide cuándo corre| C
  Q -->|reparte en corridas| R
  T -->|se mide con| F[Confiabilidad de datos]
  F -->|dispara| R
```

- [Carga incremental](carga-incremental.md): cómo traer solo lo nuevo, y por qué una marca de avance pierde
  filas, no ve los borrados y se desvía con el tiempo.
- [Reproceso de datos](reproceso-de-datos.md): cómo escribir sin duplicar y cómo rehacer meses enteros
  mientras otros los leen.
- [Tarea o asset](tarea-o-asset.md): si al orquestador se le describen pasos que se ejecutan o tablas que
  tienen que existir.
- [Contrato de datos](contrato-de-datos.md): qué promete quien produce, cómo se detecta una rotura antes de
  publicarla y qué evidencia hay de que sirva.
- [Confiabilidad de datos](confiabilidad-de-datos.md): qué objetivos se miden, qué se hace cuando un dato sale
  mal y dónde se prueba un cambio.

## Una noche con dato tardío, de punta a punta

Una tienda carga sus ventas cada madrugada (ejemplo de la base). El 15 de septiembre a las 2:00 corre
la carga con fecha lógica 14 de septiembre:

1. La carga incremental pide al origen lo que cambió desde la última corrida, con unos minutos de solape.
2. El paso siguiente recalcula el 14 de septiembre entero y reemplaza ese día en la tabla de ventas.
3. Un control compara cuántos pedidos tiene el origen y cuántos la tabla. Si difieren, no se publica.
4. El 17 llega un pedido del 14 que una sucursal tenía sin sincronizar. La carga lo trae y el día 14 se
   vuelve a calcular entero, con el mismo código.
5. En diciembre se descubre que los descuentos se restaban dos veces. Se rehacen tres meses en una
   tabla paralela, se comparan los totales y se publican juntos.

Los pasos 2, 4 y 5 usan la misma operación: reemplazar un período. Si la carga diaria ya escribe así,
el reproceso es la misma tarea corrida muchas veces.

## Por dónde se rompe

El SRE Workbook de Google nombra el atraso y la corrupción de datos como las fallas más comunes, y los
errores de aplicación o de configuración como «the most common causes of outages». El SRE Book agrega
que el pipeline periódico «is fragile»: se ajusta cuando se instala y el crecimiento lo desajusta.

| Lo que se ve | Dónde mirar primero |
|---|---|
| La tabla tiene menos filas que el origen, y cada mes la diferencia crece | [Carga incremental](carga-incremental.md) |
| Un día quedó con el doble de ventas después de un reintento | [Reproceso de datos](reproceso-de-datos.md) |
| Todo terminó en verde y el tablero muestra datos de anteayer | [Tarea o asset](tarea-o-asset.md) y [confiabilidad de datos](confiabilidad-de-datos.md) |
| Falta una columna o cambió de significado | [Contrato de datos](contrato-de-datos.md) |
| La carga termina cada noche más tarde | [Ejecución distribuida](../Procesamiento/ejecucion-distribuida.md) y [mantenimiento de tablas](../Tablas-abiertas/mantenimiento-de-tablas.md) |

## Dónde termina la vertical

Los pipelines deciden qué se escribe y cuándo. Que la escritura sea atómica lo garantiza la tabla, con
su [commit](../Tablas-abiertas/commit-concurrente.md). Cómo se reparte el cálculo entre máquinas es de
[Procesamiento](../Procesamiento/procesamiento.md). Cuando los cambios llegan uno por uno y sin fin,
los mecanismos son los de [Eventos](../Eventos/eventos.md), y si conviene pasar a ese modo se decide en
[lote o flujo](../Procesamiento/lote-o-flujo.md). Las reglas sobre el contenido de las filas están en
[calidad de datos](../../Datos/Gobierno-y-calidad/calidad-de-datos.md).

Para leer en orden: reproceso de datos primero, porque los demás dan por sabido cómo se escribe sin
duplicar; después carga incremental, confiabilidad, contrato y, al final, tarea o asset.
