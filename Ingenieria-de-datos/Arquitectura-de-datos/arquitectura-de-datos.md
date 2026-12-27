---
resumen: >-
  La arquitectura de datos decide qué piezas tiene una plataforma, quién gobierna los datos que
  pasan por ellas, cuánto cuestan y cómo se cambian; empieza por requisitos con número y termina en
  un plan para migrar o recuperarse.
estado: vigente
estabilidad: semi
fuentes:
  - "Databricks, What is the medallion lakehouse architecture?; parte interesada: https://docs.databricks.com/aws/en/lakehouse/medallion"
  - "McKinley, Choose Boring Technology (fragmentos): https://mcfunley.com/choose-boring-technology"
  - "Ingenieria-de-datos/.investigacion/arquitectura-de-datos.md"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (secciones 4.1 a 4.8)"
aliases: [data architecture, arquitectura de una plataforma de datos, medallón, medallion architecture]
creado: 2026-12-26
revisado: 2026-12-27
---

# Arquitectura de datos

La arquitectura de datos decide qué piezas tiene una plataforma, quién gobierna los datos que
pasan por ellas, cuánto cuestan y cómo se cambian; empieza por requisitos con número y termina en
un plan para migrar o recuperarse.

Las otras verticales explican mecanismos: cómo se [procesa](../Procesamiento/procesamiento.md), cómo unos
archivos se vuelven una [tabla](../Tablas-abiertas/tablas-abiertas.md), cómo se arma un
[pipeline](../Pipelines/pipelines.md) y cómo circulan los [eventos](../Eventos/eventos.md). Cómo llegan
los datos desde sus fuentes está en [ingesta](../../Datos/Ingesta-y-transformacion/ingesta.md), en Datos.
Acá se decide qué hace falta. El trabajo es el mismo que en cualquier sistema, y las herramientas
generales (registrar la decisión, analizar el riesgo) están en
[Decisiones](../../Arquitectura/Decisiones/decisiones.md), en Arquitectura. Lo propio de los datos es que
cada pieza guarda una copia con historia, y esa copia hay que gobernarla, pagarla y poder restaurarla.

## Seis decisiones que se condicionan

El orden importa, porque cada decisión le pone límites a la siguiente (lectura de la base).

```mermaid
flowchart LR
  R[Requisitos con número] -->|descartan opciones de| M[Motores]
  R -->|ponen el techo a| C[Costo]
  M -->|cuántos escriben la misma tabla define| W[Warehouse o lakehouse]
  W -->|fija quién administra los permisos de| D[Dominios]
  M -->|suma copias que paga| C
  W -->|define qué se puede deshacer en| X[Migración y recuperación]
  C -->|obliga a revisar| R
```

- [Requisitos de una plataforma](requisitos-de-una-plataforma.md) — volumen, frescura, concurrencia y
  restricciones, cada uno con un número que descarta diseños.
- [Elección de motores](eleccion-de-motores.md) — qué motor sirve a cada patrón de acceso y qué se paga
  por sumar otro.
- [Warehouse o lakehouse](warehouse-o-lakehouse.md) — quién gobierna el catálogo y quién puede escribir,
  con el costo de salir y dos empresas de ejemplo.
- [Dominios y federación](dominios-y-federacion.md) — repartir la responsabilidad entre áreas: producto de
  datos, data mesh y qué muestran los estudios.
- [Costo de una plataforma](costo-de-una-plataforma.md) — costo por unidad de valor, lo que ninguna
  consulta se lleva y las palancas según el modelo de cobro.
- [Migración y recuperación](migracion-y-recuperacion.md) — cambiar de plataforma con la vieja en pie, y
  volver a un estado coherente después de una falla.

## Un pedido vago recorrido entero

El área comercial de una empresa inventada pide «ventas en tiempo real». Así recorre la vertical:

1. **Requisito.** Se pregunta qué decisión cambia con el dato. La respuesta es reponer góndolas dos
   veces por día. El número queda en «el 99 % de las ventas, visibles en menos de una hora».
2. **Motor.** Una hora la cumple una carga por lotes cada quince minutos sobre el motor que ya está.
   No hace falta procesar en continuo ([lote o flujo](../Procesamiento/lote-o-flujo.md)).
3. **Gobierno.** Un solo motor lee y escribe esas tablas, así que hoy no cambia nada que el formato sea
   abierto.
4. **Dueño.** El área comercial responde por qué cuenta como venta; el equipo de datos, por la carga.
5. **Costo.** Cuatro cargas por hora son 96 por día. Se estima cuánto cuesta cada una y se la
   compara con lo que vale reponer a tiempo.
6. **Vuelta atrás.** Se anota hasta cuándo se puede reconstruir la tabla desde la fuente.

Si el área hubiera necesitado frenar un fraude antes de entregar el pedido, el número del paso 1
serían segundos y todo lo que sigue cambiaría.

## Las piezas se agregan de a una

La mayoría de las consultas medidas es chica, y unas pocas muy largas se llevan buena parte de los
recursos ([requisitos](requisitos-de-una-plataforma.md)). Por eso se diseña con la carga propia medida, y
no con un caso ajeno. Es el criterio de
[empezar simple](../../Arquitectura/Decisiones/empezar-simple.md). McKinley lo dice desde la
operación: «the long-term costs of keeping a system working reliably vastly exceed any
inconveniences you encounter while building it».

La señal de una arquitectura sobrada es que casi todos sus pipelines existen para mover datos entre
piezas propias. La de una que quedó corta es que la gente espera, o que cada área se arma su copia por
afuera (lectura de la base).

## Bronce, plata y oro son nombres de etapas

El «medallón» llama bronce a los datos crudos, plata a los limpios y oro a los listos para usar. Suele
presentarse como una arquitectura. La documentación de Databricks, que lo difunde, lo llama «data design
pattern» y aclara: «Following the medallion architecture is a recommended best practice but not a
requirement».

Sirve como convención para saber qué se puede esperar de una tabla. No contesta ninguna de las seis
decisiones de arriba, y cada capa es otra copia que se procesa (lectura de la base).

> [!NOTE]
> Sin fuente todavía: cuánto cuesta mantener tres capas frente a menos. Las críticas encontradas son
> de blogs y no miden.

## Dónde están la seguridad y el gobierno

Quién responde por cada dato, cómo se registra su origen y qué exige la ley viven en
[Gobierno y calidad](../../Datos/Gobierno-y-calidad/gobierno-y-calidad.md), en Datos. Esta vertical
los toma como restricciones: dónde pueden estar los datos, quién los lee y qué pasa con los permisos
cuando un segundo motor entra a la misma tabla.
