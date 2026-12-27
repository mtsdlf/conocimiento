---
resumen: >-
  Ingeniería de datos es construir y operar la plataforma que junta datos de muchos sistemas y los
  deja listos para que otros los analicen, entrenen modelos o alimenten productos, de forma
  repetible y con garantías conocidas.
estado: vigente
estabilidad: semi
fuentes:
  - "Akidau y otros, The Dataflow Model (VLDB 2015), abstract e introducción: https://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf"
  - "van Renen y otros, Why TPC Is Not Enough (PVLDB 17(11), 2024), secciones 1 a 3.1; autores de AWS: https://vldb.org/pvldb/vol17/p3694-saxena.pdf"
  - "Google, SRE Workbook, cap. 13 Data Processing Pipelines: https://sre.google/workbook/data-processing/"
  - "AWS, guía del examen Data Engineer Associate (DEA-C01): https://docs.aws.amazon.com/aws-certification/latest/data-engineer-associate-01/data-engineer-associate-01.html"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md"
aliases: [data engineering, data platform engineering, plataforma de datos, data platform, ingeniero de datos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Ingeniería de datos

Ingeniería de datos es construir y operar la plataforma que junta datos de muchos sistemas y los
deja listos para que otros los analicen, entrenen modelos o alimenten productos, de forma
repetible y con garantías conocidas.

El tema es para quien construye y opera esa plataforma. Empieza donde un sistema ya registró un
hecho y termina donde alguien puede leer una tabla y confiar en ella. Qué se concluye con esa tabla
es de [Datos](../Datos/datos.md), que explica el recorrido entero para quien analiza y trae el
panorama de [ingesta y transformación](../Datos/Ingesta-y-transformacion/ingesta-y-transformacion.md)
y de los [almacenes analíticos](../Datos/Modelado-y-almacenamiento/almacenes-analiticos.md). Acá se
explica cómo están hechos por dentro esos tramos, cómo fallan y cómo se eligen.

La idea que ordena el tema: un servicio que falla devuelve un error, pero un dato equivocado
llega igual. La carga termina en verde, la consulta responde y el número está mal. Por eso casi todo
lo que sigue busca lo mismo: que una operación se pueda repetir sin cambiar el resultado, que nadie
lea algo a medio escribir y que se sepa qué garantiza cada pieza y dónde deja de garantizarlo
(lectura de la base).

## De qué está hecha una plataforma de datos

Los datos entran por lotes o como eventos. Los pipelines los llevan a tablas y las rehacen cuando
hace falta. Las tablas viven en archivos baratos con una capa de metadatos que las vuelve
confiables. Un motor las procesa en una o en muchas máquinas. Y la arquitectura decide qué piezas
hay, porque cada una suma una copia de los datos, un permiso que administrar y una guardia que
atender.

```mermaid
flowchart LR
  EV[Eventos] -->|entregan cambios a| PI[Pipelines]
  PI -->|escriben y rehacen| TA[Tablas abiertas]
  PR[Procesamiento] -->|ejecuta los cálculos de| PI
  PR -->|lee y escribe| TA
  AD[Arquitectura de datos] -->|decide qué piezas hacen falta en| PR
  AD -->|decide quién gobierna| TA
  PI -->|muestra qué falla y cuánto cuesta a| AD
```

- [Procesamiento](Procesamiento/procesamiento.md) — cómo se calcula sobre más datos de los que entran cómodos en una máquina: etapas, shuffle, sesgo, y cuándo conviene procesar en continuo.
- [Tablas abiertas](Tablas-abiertas/tablas-abiertas.md) — cómo un montón de archivos se comporta como una base: versiones, commits, mantenimiento y catálogo.
- [Pipelines](Pipelines/pipelines.md) — cómo se mueven y transforman los datos de forma repetible: cargas incrementales, reprocesos, contratos y objetivos de servicio.
- [Eventos](Eventos/eventos.md) — los datos que no terminan: el log, los consumidores, la captura de cambios, el tiempo del evento y el estado.
- [Arquitectura de datos](Arquitectura-de-datos/arquitectura-de-datos.md) — cómo se elige, se justifica, se paga y se cambia el diseño.
- [Fundamentos](Fundamentos/fundamentos-de-ingenieria-de-datos.md) — de dónde viene el campo, sus posiciones en conflicto, el [glosario](Fundamentos/glosario-de-ingenieria-de-datos.md), las [fuentes](Fundamentos/fuentes-de-ingenieria-de-datos.md) y la [ruta de estudio](Fundamentos/ruta-de-ingenieria-de-datos.md).

El corte es de esta base. Las certificaciones de los proveedores dividen distinto: la de AWS pone
34 % en ingestión y transformación, 26 % en gestión de almacenes, 22 % en operación y soporte y 18 %
en seguridad y gobierno. Acá los eventos y las tablas tienen vertical propia porque sus mecanismos
se estudian por separado, y el gobierno vive en [Gobierno y calidad](../Datos/Gobierno-y-calidad/gobierno-y-calidad.md).

## Los cimientos están en otros dos temas

Una plataforma de datos es una base de datos desarmada en piezas (lectura de la base): el registro de
escrituras se volvió el log de eventos, el catálogo interno se volvió un servicio y los archivos
quedaron a la vista. Por eso conviene entender antes cómo lo resuelve una base entera, en
[Interior del motor](../Bases-de-datos/Interior-del-motor/interior-del-motor.md), y qué cambia
cuando los datos viven en varias máquinas: [replicación](../Arquitectura/Sistemas-distribuidos/replicacion.md),
[particionado](../Arquitectura/Sistemas-distribuidos/particionado.md),
[consistencia y consenso](../Arquitectura/Sistemas-distribuidos/consistencia-y-consenso.md) y
[orden y relojes](../Arquitectura/Sistemas-distribuidos/orden-y-relojes.md).

## La mayoría de las consultas medidas es chica, y unos pocos trabajos no

> [!IMPORTANT]
> **Cuánta escala hace falta de verdad.** En la flota medida, la de Redshift (un warehouse en la
> nube), casi todas las tablas y consultas son chicas, y a la vez unos pocos trabajos largos se
> llevan buena parte de los recursos (van Renen y otros, 2024, con autores de AWS). Ninguna fuente
> leída mide cuántas organizaciones pueden prescindir del procesamiento distribuido, así que la
> respuesta sale de medir la carga propia. Las cifras y cómo medir la tuya están en
> [requisitos de una plataforma](Arquitectura-de-datos/requisitos-de-una-plataforma.md).

## Qué leer según lo que tengas que resolver

- Si tenés que armar una plataforma desde cero, en este orden: [requisitos de una plataforma](Arquitectura-de-datos/requisitos-de-una-plataforma.md), [lote o flujo](Procesamiento/lote-o-flujo.md), [elección de motores](Arquitectura-de-datos/eleccion-de-motores.md), [warehouse o lakehouse](Arquitectura-de-datos/warehouse-o-lakehouse.md), [ingesta](../Datos/Ingesta-y-transformacion/ingesta.md), [modelado dimensional](../Datos/Modelado-y-almacenamiento/modelado-dimensional.md), [carga incremental](Pipelines/carga-incremental.md), [reproceso de datos](Pipelines/reproceso-de-datos.md), [confiabilidad de datos](Pipelines/confiabilidad-de-datos.md) y [privacidad de datos personales](../Datos/Gobierno-y-calidad/privacidad-de-datos-personales.md). Una empresa mediana puede empezar con requisitos con número, un lote diario y un solo motor, y sumar otra pieza cuando un requisito medido no se cumpla (lectura de la base).
- Si tenés que rehacer meses de datos sin duplicar ni romper a quien lee: [reproceso de datos](Pipelines/reproceso-de-datos.md) y [commit concurrente](Tablas-abiertas/commit-concurrente.md).
- Si te piden tiempo real: [lote o flujo](Procesamiento/lote-o-flujo.md) antes que nada; si se justifica, [Eventos](Eventos/eventos.md).
- Si tenés que elegir entre un warehouse administrado y un lakehouse abierto: [requisitos de una plataforma](Arquitectura-de-datos/requisitos-de-una-plataforma.md), [warehouse o lakehouse](Arquitectura-de-datos/warehouse-o-lakehouse.md) y [costo de una plataforma](Arquitectura-de-datos/costo-de-una-plataforma.md).
- Si un trabajo distribuido no termina: [sesgo de datos](Procesamiento/sesgo-de-datos.md) y [ejecución distribuida](Procesamiento/ejecucion-distribuida.md).
- Si una tabla se puso lenta o cara: [mantenimiento de tablas](Tablas-abiertas/mantenimiento-de-tablas.md) y [formato columnar](Tablas-abiertas/formato-columnar.md).
- Si un cambio de otro equipo te rompe tableros: [contrato de datos](Pipelines/contrato-de-datos.md) y [evolución de tabla](Tablas-abiertas/evolucion-de-tabla.md).
- Si tenés que copiar una base a otro lado sin frenarla: [captura de cambios](Eventos/captura-de-cambios.md); si alcanza con una copia por día, [carga incremental](Pipelines/carga-incremental.md).
- Si alguien promete «exactamente una vez»: [estado y checkpoints](Eventos/estado-y-checkpoints.md), para ver dónde empieza y dónde termina esa garantía.
- Si los usuarios encuentran los errores antes que el equipo: [confiabilidad de datos](Pipelines/confiabilidad-de-datos.md) y [calidad de datos](../Datos/Gobierno-y-calidad/calidad-de-datos.md).
- Si tenés que repartir la responsabilidad de los datos entre áreas: [dominios y federación](Arquitectura-de-datos/dominios-y-federacion.md).
- Si tus tablas tienen datos personales y hay que limitar quién los lee, registrarlo o borrarlos: [control y ciclo de vida del dato](../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/control-y-ciclo-de-vida.md).
- Si un equipo va a entrenar modelos con tus tablas: [variables correctas en el tiempo](../Machine-learning/Variables/variables-correctas-en-el-tiempo.md), para guardar qué se sabía en cada fecha.
- Si tenés que cambiar de plataforma: [migración y recuperación](Arquitectura-de-datos/migracion-y-recuperacion.md).

Todavía sin nota, con lo más cercano:

- Recuperar un log de eventos en otra región: [migración y recuperación](Arquitectura-de-datos/migracion-y-recuperacion.md).
- El costo del tráfico entre zonas y de los pedidos al almacenamiento: [costo de una plataforma](Arquitectura-de-datos/costo-de-una-plataforma.md).
- Red privada, cifrado y secretos de una plataforma de datos: en general, [redes](../Cloud/Redes/redes.md) de Cloud y [gestión de secretos](../DevOps/DevSecOps/gestion-de-secretos.md) de DevOps.
- Declararla como código y aislar cargas en Kubernetes: en general, [infraestructura como código](../Infraestructura/Aprovisionamiento/infraestructura-como-codigo.md) y [cluster de Kubernetes](../Infraestructura/Cluster-de-kubernetes/cluster-de-kubernetes.md).
- Extraer de una API de terceros, con autenticación y paginación: [extraer de un sistema de gestión](../Datos/Visualizacion-y-BI/BI-sobre-software-de-gestion/extraer-de-un-sistema-de-gestion.md).

## De la página en disco a la plataforma entera

Para aprender en orden, viniendo de infraestructura:

1. [Interior del motor](../Bases-de-datos/Interior-del-motor/interior-del-motor.md) y las cuatro notas de datos repartidos de [Sistemas distribuidos](../Arquitectura/Sistemas-distribuidos/sistemas-distribuidos.md), porque el resto reusa esas ideas.
2. [Procesamiento](Procesamiento/procesamiento.md), con [modelado dimensional](../Datos/Modelado-y-almacenamiento/modelado-dimensional.md) de Datos al lado para saber qué representa cada fila.
3. [Tablas abiertas](Tablas-abiertas/tablas-abiertas.md) y después [Pipelines](Pipelines/pipelines.md): juntas alcanzan para operar una plataforma por lotes.
4. [Eventos](Eventos/eventos.md), cuando un caso lo pida.
5. [Arquitectura de datos](Arquitectura-de-datos/arquitectura-de-datos.md) al final, porque compara lo que ya se entiende.

Con ejercicios, la [ruta de ingeniería de datos](Fundamentos/ruta-de-ingenieria-de-datos.md).
