---
resumen: >-
  Procesamiento es la parte de una plataforma de datos que ejecuta los cálculos: divide el trabajo
  en pedazos que corren a la vez, mueve los datos entre ellos cuando hace falta y se recupera si un
  pedazo falla.
estado: vigente
estabilidad: estable
fuentes:
  - "Dean y Ghemawat, MapReduce (OSDI 2004), secciones 3, 4 y 5.4-5.5, pasajes: https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf"
  - "Zaharia y otros, Resilient Distributed Datasets (NSDI 2012), secciones 4 y 5, pasajes: https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf"
  - "McSherry, Isard y Murray, Scalability! But at what COST? (HotOS 2015), secciones 1, 4 y 5: https://www.usenix.org/system/files/conference/hotos15/hotos15-paper-mcsherry.pdf"
  - "Appuswamy y otros, Scale-up vs Scale-out for Hadoop (SoCC 2013), abstract e introducción: https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/a20-appuswamy.pdf"
  - "van Renen y otros, Why TPC Is Not Enough (PVLDB 17(11), 2024), secciones 1 a 3.1 y partes de 3 a 5; autores de AWS: https://vldb.org/pvldb/vol17/p3694-saxena.pdf"
  - "Ingenieria-de-datos/.investigacion/procesamiento.md"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.1)"
aliases: [procesamiento distribuido, distributed processing, cómputo distribuido, big data]
creado: 2026-12-26
revisado: 2026-12-27
---

# Procesamiento

Procesamiento es la parte de una plataforma de datos que ejecuta los cálculos: divide el trabajo
en pedazos que corren a la vez, mueve los datos entre ellos cuando hace falta y se recupera si un
pedazo falla.

La vertical empieza cuando los datos ya se pueden leer y termina cuando el resultado está calculado. Cómo
se guarda ese resultado sin que nadie lo vea a medias es de [Tablas
abiertas](../Tablas-abiertas/tablas-abiertas.md). Cuándo corre cada cálculo y cómo se repite es de
[Pipelines](../Pipelines/pipelines.md).

## Repartir es fácil hasta que hay que juntar

Sumar las ventas de un año se reparte bien: cada máquina suma un pedazo y al final se suman las
sumas. El problema aparece cuando el resultado de una fila depende de otras que están en otra
máquina, como al agrupar por cliente o al unir dos tablas. Ahí hay que mover filas por la red para
que las de una misma clave queden juntas. Ese movimiento se llama **shuffle**.

Casi todo lo que hay que entender de esta vertical sale de ese paso (lectura de la base):

- El shuffle corta el trabajo en **etapas**, y cada etapa se divide en **tareas** que corren en paralelo. Lo desarrolla [ejecución distribuida](ejecucion-distribuida.md).
- Una etapa termina cuando termina su última tarea. Si una clave tiene muchas más filas que las demás, una tarea carga con todas y el resto espera: es el [sesgo de datos](sesgo-de-datos.md).
- Para unir dos tablas se pueden redistribuir las dos o copiar la chica a todas las máquinas y ahorrarse el shuffle de la grande. Esa elección es el [join distribuido](join-distribuido.md).

```mermaid
flowchart LR
  T[(Tablas de entrada)] -->|se leen en pedazos en| E1[Etapa 1: filtrar y resumir]
  E1 -->|reparte filas por clave con| SH{{Shuffle}}
  SH -->|entrega cada clave a una tarea de| E2[Etapa 2: agrupar o unir]
  E2 -->|escribe| R[(Resultado)]
  SH -.->|si una clave pesa mucho, produce| SE[Sesgo]
```

El cálculo dentro de una sola máquina se explica en Bases de datos: cómo un motor procesa columnas por
tandas en un núcleo, en [ejecución
vectorizada](../../Bases-de-datos/Interior-del-motor/ejecucion-vectorizada.md), y cómo elige el orden de
las operaciones, en [optimizador de
consultas](../../Bases-de-datos/Interior-del-motor/optimizador-de-consultas.md).

## La primera pregunta es si hace falta repartir

Un motor distribuido paga costos que uno local no tiene: serializar (convertir los datos a bytes), mandar
por la red, coordinar y sobrevivir a la caída de un nodo. Con pocos datos, esos costos pesan más que el
cálculo.

La evidencia tiene dos lados:

- **La mayoría de los trabajos es chica.** Appuswamy y otros (2013) reportan que «the majority of real-world analytic jobs process less than 100 GB of input», con datos de 2011 a 2013. En la flota de un warehouse (una base para análisis) en la nube también es chica la mayoría de las consultas medidas ([requisitos](../Arquitectura-de-datos/requisitos-de-una-plataforma.md)).
- **La cola existe y se lleva los recursos.** En esa misma flota (van Renen y otros, 2024, con autores de AWS), «less than 0.1 % of queries run longer than an 1 h, they take up ≈25 % of all resources». La consulta del percentil 99,9 usa 250,6 GB de memoria, contra 0,6 GB de la mediana.

McSherry y otros (2015) agregan una advertencia: que un sistema escale bien no dice que sea rápido. En sus
pruebas, un solo hilo bien escrito le ganó a sistemas con 128 núcleos; las cifras están en [requisitos de una
plataforma](../Arquitectura-de-datos/requisitos-de-una-plataforma.md). El límite del estudio es grande: solo
grafos, con sistemas de 2014. Los autores reconocen otros motivos para repartir, como la alta disponibilidad o
la integración con lo que ya existe.

El criterio de esta base es medir antes de elegir: cuántos datos lee el trabajo más pesado, cuánta memoria
pide y cuánto crece por año. Si entra en una máquina grande con margen, se empieza ahí. Es la misma regla
de [empezar simple](../../Arquitectura/Decisiones/empezar-simple.md). Los números que hay que juntar están
en la nota de requisitos de una plataforma.

## Cada cuánto se calcula es otra decisión

Un mismo cálculo se puede correr una vez por noche, cada cinco minutos o sin parar. Esa decisión es
independiente del tamaño: hay flujos chicos y lotes enormes. También es independiente de si se
recalcula todo o solo lo nuevo. [Lote o flujo](lote-o-flujo.md) separa las dos preguntas y dice
cuándo se justifica un proceso continuo. Los mecanismos de ese proceso, como ventanas, estado y
checkpoints, están en [Eventos](../Eventos/eventos.md).

## Por dónde empezar cuando un trabajo anda mal

| Lo que se ve | Lo más probable | Dónde seguir |
|---|---|---|
| Casi todas las tareas terminaron y una no | sesgo, o una máquina lenta | [sesgo de datos](sesgo-de-datos.md) |
| Una tarea no lee ni escribe nada desde hace rato | está colgada: un bloqueo o una llamada externa | [ejecución distribuida](ejecucion-distribuida.md) |
| Todas las tareas tardan y vuelcan a disco | particiones muy grandes o poca memoria | [ejecución distribuida](ejecucion-distribuida.md) |
| Un join se queda sin memoria apenas arranca | se difundió una tabla que no era chica | [join distribuido](join-distribuido.md) |
| Las corridas programadas se apilan | el intervalo es menor que lo que tarda el trabajo | [lote o flujo](lote-o-flujo.md) |
| Lee mucho más de lo que devuelve | los archivos no dejan saltear datos | [formato columnar](../Tablas-abiertas/formato-columnar.md) y [mantenimiento de tablas](../Tablas-abiertas/mantenimiento-de-tablas.md) |

La tabla es lectura de la base.

## Qué nota leer según el problema

- [Ejecución distribuida](ejecucion-distribuida.md): etapas, tareas, shuffle, volcado a disco y qué se rehace cuando un nodo se cae.
- [Sesgo de datos](sesgo-de-datos.md): por qué una clave frena a todas las demás, cómo se confirma y qué remedios hay.
- [Join distribuido](join-distribuido.md): difundir la tabla chica o redistribuir las dos, y qué pasa cuando el motor estima mal.
- [Lote o flujo](lote-o-flujo.md): calcular solo lo nuevo y con qué demora, dos decisiones que se suelen mezclar.
- [Motores de procesamiento](motores-de-procesamiento.md): ficha con versiones, modelo de ejecución y valores por defecto de seis motores.
