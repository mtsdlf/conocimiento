---
resumen: >-
  Un orquestador puede recibir tareas, que son pasos que se ejecutan, o assets, que son datos que
  tienen que existir junto con la forma de producirlos; la elección decide si el sistema sabe que un
  paso terminó o que una tabla está al día.
estado: vigente
estabilidad: semi
fuentes:
  - "Dagster, Assets (proveedor): https://docs.dagster.io/guides/build/assets"
  - "Dagster, Declarative Automation (proveedor): https://docs.dagster.io/guides/automate/declarative-automation"
  - "Dagster, Software-Defined Assets (2025, proveedor): https://dagster.io/blog/software-defined-assets"
  - "Dagster, Dagster vs Airflow (material comercial, solo encabezados): https://dagster.io/vs/dagster-vs-airflow"
  - "Apache Airflow 3.4.1, Asset Definitions, pasajes: https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/assets.html"
  - "Apache Airflow 3.4.1, Asset-Aware Scheduling, pasajes: https://airflow.apache.org/docs/apache-airflow/stable/authoring-and-scheduling/asset-scheduling.html"
  - "Apache Airflow, Tasks, pasajes: https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/tasks.html"
  - "Astronomer, Astro vs Dagster (parte interesada; según resumen del buscador): https://www.astronomer.io/airflow/astro-vs-dagster/"
  - "Ingenieria-de-datos/.investigacion/pipelines.md (sección 3)"
aliases: [asset, software-defined asset, orquestación por assets, orquestación declarativa, data-aware scheduling]
creado: 2026-12-26
revisado: 2026-12-27
---

# Tarea o asset

Un orquestador puede recibir tareas, que son pasos que se ejecutan, o assets, que son datos que
tienen que existir junto con la forma de producirlos; la elección decide si el sistema sabe que un
paso terminó o que una tabla está al día.

A las 8 de la mañana alguien pregunta si la tabla de ventas incluye los pagos de anoche. Un
[orquestador](../../Datos/Ingesta-y-transformacion/orquestacion.md) de tareas contesta otra cosa: que el
paso `armar_ventas` terminó bien a las 3:00. Para llegar de una respuesta a la otra hay que saber qué
paso escribe qué tabla, y eso suele estar en la cabeza de alguien.

## Qué declara cada modelo

**Con tareas** se escriben los pasos y el orden: correr A, después B. El orquestador guarda el estado de
cada ejecución. Qué lee y qué escribe cada paso queda adentro del código.

**Con assets** se escribe el resultado. Dagster, un orquestador de este tipo, lo define como «an object in
persistent storage, such as a table, file, or persisted machine learning model», y su definición es una
descripción en código de algo «that should exist and how to produce and update that asset». Cada asset nombra
sus insumos y el grafo se arma solo.

Para quien usa Kubernetes, la diferencia se parece a la que hay entre correr un script y declarar un
Deployment (lectura de la base). En el primer caso se sabe si el script terminó. En el segundo hay un
estado deseado, uno observado y algo que los compara.

La palabra cambia de sentido según la herramienta. En Airflow, un orquestador que nació con tareas, un asset
es «a logical grouping of data» identificado por una dirección, y la herramienta «makes no assumptions about
the content or location of the data». Es una etiqueta que una tarea marca como actualizada, y sirve para
disparar otras.

## Comparar horas para saber qué quedó viejo

Cuando se conocen los insumos, se puede calcular qué está desactualizado. Un asset es viejo si algún
insumo es más nuevo que él, o si algún insumo ya es viejo. Esa regla entra en pocas líneas:

```python
insumos = {'pedidos': [], 'pagos': [], 'ventas': ['pedidos', 'pagos'], 'tablero': ['ventas']}
hecho = {'pedidos': '02:10', 'pagos': '05:40', 'ventas': '03:00', 'tablero': '03:05'}

viejos = []
for a in insumos:  # en orden: primero los insumos
    if any(i in viejos or hecho[i] > hecho[a] for i in insumos[a]):
        viejos.append(a)
print(viejos)  # ['ventas', 'tablero']
```

Los pagos llegaron a las 5:40, después de armar ventas. Todas las tareas de la noche terminaron en verde y,
aun así, ventas y tablero están viejos. Con tareas, ese caso se ve solo si alguien escribió un control
aparte.

El método tiene un límite: compara horas, no contenido. Si los pagos se cargaron vacíos a las 2:30, nada
figura como viejo. Para eso están los controles de [calidad de
datos](../../Datos/Gobierno-y-calidad/calidad-de-datos.md).

## Tres formas de disparar una corrida

- **Por horario.** Corre a las 3:00, estén o no los insumos. Es lo más fácil de predecir, y falla cuando
  un origen se atrasa.
- **Por dato.** Corre cuando se actualiza un insumo. En Airflow, si los insumos se dan como lista, espera a
  que todos se hayan actualizado al menos una vez desde la última corrida; con `|` alcanza con cualquiera. Con
  la lista, si pagos cambió cinco veces y pedidos una, hay una sola corrida (inferencia de la base).
- **Por condición declarada.** Se escribe la regla en cada asset. En Dagster hay una que propaga cada
  cambio y otra que corre una vez por horario, cuando ya se actualizaron todos los insumos.

Las dos últimas cambian la forma de fallar. Con horario, un origen atrasado da una tabla incompleta o un
paso en rojo. Con condición, si el insumo no llega, la corrida no se pide y no aparece ningún error. Por
eso conviene alertar sobre la antigüedad de la tabla, como explica [confiabilidad de
datos](confiabilidad-de-datos.md), y no solo sobre corridas fallidas.

El disparo por dato tampoco prueba que el dato esté bien. Airflow marca el asset «as updated only if the
task completes successfully»: mira la tarea, no las filas.

## Los reintentos piden lo mismo en los dos modelos

Una tarea que falla se reintenta, y un asset que se vuelve a producir se escribe otra vez. Los dos exigen
una escritura que se pueda repetir, como la que explica [reproceso de datos](reproceso-de-datos.md).

Reintentar tampoco arregla todo. Un corte de red se resuelve esperando; una credencial vencida, no.
Airflow por defecto reintenta igual sin mirar el tipo de error, así que conviene marcar los errores
permanentes para que fallen enseguida.

Para rehacer meses, los assets ayudan si están *particionados*, es decir, divididos por período: el sistema
puede mostrar qué días faltan. El disparo automático no hace ese trabajo. En Dagster, la condición por
horario pide solo la última partición, y los días viejos se lanzan aparte.

## Qué se paga por declarar datos

Con assets, cada tabla intermedia necesita nombre, insumos y dueño. Un pipeline de cuarenta pasos puede
tener cinco resultados que le importan a alguien, y declarar los otros treinta y cinco agrega ruido. Un
paso que escribe tres tablas o una tabla escrita por dos pasos encajan mal. Migrar un conjunto grande de
tareas tampoco da valor hasta que se declaran las tablas que la gente mira (lectura de la base).

Con tareas se paga después. El grafo de ejecución y el
[linaje](../../Datos/Gobierno-y-calidad/metadatos-y-linaje.md) viven separados y se desincronizan.

## Cuándo declarar tareas y cuándo assets

| Situación | Modelo |
|---|---|
| Se pregunta «¿está al día esta tabla y de qué sale?» | Assets |
| Muchos equipos encadenan tablas de otros | Assets, disparados por dato |
| El paso manda un correo, llama a una API o crea infraestructura | Tareas |
| Pocos pasos, un solo dueño, un horario fijo | Tareas |
| Ya hay un orquestador de tareas que funciona | Tareas, con assets en las tablas que cruzan equipos |

La tabla es lectura de la base. Los dos modelos no son excluyentes: las herramientas leídas permiten
mezclar.

> [!IMPORTANT]
> **Cuánto separa a las herramientas.** Dagster sostiene que Airflow «added assets to a task-first model.
> In Dagster, the asset is the model». Astronomer, que vende Airflow, sostiene que la brecha se achicó
> mucho (según el resumen del buscador). Las dos son partes interesadas.

> [!NOTE]
> Sin fuente todavía: una comparación neutral, con casos medidos, de cuándo conviene cada modelo.

## Un asset no es linaje, flujo ni producto de datos

- **Linaje.** El linaje registra de dónde salió un dato. La definición de un asset, además, lo
  produce.
- **Procesamiento en flujo.** Disparar por dato sigue corriendo lotes, solo que más seguido. Cuándo
  hace falta otra cosa está en [lote o flujo](../Procesamiento/lote-o-flujo.md).
- **Producto de datos.** Un asset es una pieza técnica. El [producto de
  datos](../Arquitectura-de-datos/dominios-y-federacion.md) agrega dueño, consumidores y promesas.
