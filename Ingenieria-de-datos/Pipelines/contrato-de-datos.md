---
resumen: >-
  Un contrato de datos es un acuerdo escrito, versionado y verificable entre quien produce una tabla o
  un flujo de eventos y quien lo consume, sobre su estructura, su significado, su calidad y cuándo está
  disponible.
estado: vigente
estabilidad: semi
fuentes:
  - "Bitol, Open Data Contract Standard v3.2.0, índice, Schema, Data Quality y SLA: https://bitol-io.github.io/open-data-contract-standard/latest/"
  - "Data Contract CLI, README: https://raw.githubusercontent.com/datacontract/datacontract-cli/main/README.md"
  - "dbt, Model contracts (proveedor): https://docs.getdbt.com/docs/mesh/govern/model-contracts"
  - "dbt, Model versions (proveedor): https://docs.getdbt.com/docs/mesh/govern/model-versions"
  - "Andrew Jones (GoCardless), 7 Lessons From GoCardless' Implementation of Data Contracts, en el sitio de un proveedor: https://montecarlo.ai/blog-data-contracts"
  - "Chad Sanderson, The Rise of Data Contracts (2022): https://dataproducts.substack.com/p/the-rise-of-data-contracts"
  - "Chad Sanderson, The Consumer-Defined Data Contract (2023), pasajes: https://dataproducts.substack.com/p/the-consumer-defined-data-contract"
  - "Chad Sanderson, Why you can't seem to adopt data contracts (2026-07-21; vende una herramienta de contratos), pasajes: https://www.gable.ai/blog/why-you-cant-seem-to-adopt-data-contracts-no-matter-how-hard-you-try"
  - "Benn Stancil, Fine, let's talk about data contracts: https://benn.substack.com/p/data-contracts"
  - "David Jayatillake, We don't need data contracts (2024), con la respuesta de Andrew Jones: https://davidsj.substack.com/p/we-dont-need-data-contracts"
  - "BARC, Data Products and Data Contracts in 2026 (encuesta patrocinada, distribuida por Actian), secciones: https://www.actian.com/wp-content/uploads/2026/03/actian-barc-research-2026-data-products-data-contracts-foundation-ai-success.pdf"
  - "Ingenieria-de-datos/.investigacion/pipelines.md (sección 4)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.7)"
aliases: [data contract, data contracts, contratos de datos, ODCS, Open Data Contract Standard]
creado: 2026-12-26
revisado: 2026-12-27
---

# Contrato de datos

Un contrato de datos es un acuerdo escrito, versionado y verificable entre quien produce una tabla o
un flujo de eventos y quien lo consume, sobre su estructura, su significado, su calidad y cuándo está
disponible.

El equipo de pedidos renombra `total` a `total_bruto` en su base. Sus pruebas pasan y el despliegue sale
bien. A la madrugada se rompen cuatro tableros de otra área, porque un pipeline copiaba esa tabla. El
equipo de pedidos no hizo nada mal según lo que sabía: nadie le había dicho que su tabla interna era una
interfaz. El contrato la vuelve explícita.

Es lo que ya se hace con una API: esquema publicado, versiones y aviso antes de retirar algo (lectura de
la base).

## Qué se promete

Hay un estándar abierto, el Open Data Contract Standard (ODCS), que escribe el contrato en YAML. Este es
uno reducido, armado con su sintaxis y no validado con la herramienta:

```yaml
apiVersion: v3.2.0
kind: DataContract
id: ventas-diarias
version: 1.0.0
status: active
schema:
  - name: ventas
    properties:
      - name: pedido_id
        logicalType: string
        required: true
        quality:
          - metric: duplicateValues
            mustBe: 0
      - name: total
        logicalType: number
        required: true
        description: Importe cobrado, con impuestos y sin envío.
slaProperties:
  - property: timeOfAvailability
    value: 08:00-03:00
    element: ventas.pedido_id
```

Tiene cuatro clases de promesa:

- **Estructura**: columnas, tipos y cuáles no pueden faltar.
- **Significado**: qué quiere decir `total`. Es texto, y ninguna máquina lo comprueba.
- **Calidad**: reglas que se ejecutan contra las filas, como «ningún pedido repetido».
- **Servicio**: a qué hora está, cuánto se conserva, hasta cuándo se mantiene.

No todos llaman contrato a lo mismo. ODCS incluye calidad y niveles de servicio. En dbt, una herramienta de
transformación en SQL, el contrato es solo la forma de la tabla, y los tests de calidad quedan afuera.
Conviene aclararlo antes de discutir si hace falta uno.

## Qué cambio rompe y cuál no

| Cambio | ¿Rompe a quien lee? |
|---|---|
| Agregar una columna opcional | No, según dbt |
| Quitar o renombrar una columna | Sí |
| Cambiar el tipo | Sí; ampliarlo puede no romper |
| Quitar una restricción (la columna ahora admite nulos) | Sí, según dbt |
| Corregir un cálculo | dbt no pide versión nueva, pero los números cambian |
| Cambiar el significado sin tocar la forma | Sí, y ninguna comparación de esquemas lo ve |

Quitar una restricción rompe aunque la tabla siga teniendo las mismas columnas: quien confiaba en que no
había nulos ahora los recibe. Corregir un cálculo se maneja como una revisión de cifras, con aviso, según
explica [reproceso de datos](reproceso-de-datos.md).

Un cambio que rompe se hace en dos pasos: se publica la versión nueva al lado de la vieja y se retira la
vieja en una fecha anunciada. dbt señala el costo: migrar seguido el código de quienes consumen, o
mantener varias versiones de la misma tabla. Otra salida es que el productor publique eventos pensados
para otros en vez de exponer su tabla, con un outbox (una tabla de mensajes que se escribe en la misma
transacción que el cambio), como explica [captura de cambios](../Eventos/captura-de-cambios.md). Las
reglas de compatibilidad para mensajes están en [esquema de eventos](../Eventos/esquema-de-eventos.md), y
cómo cambia una columna sin reescribir archivos, en [evolución de
tabla](../Tablas-abiertas/evolucion-de-tabla.md).

## Dónde se comprueba

Un contrato que nadie ejecuta envejece como cualquier documentación. Hay tres momentos para ejecutarlo:

1. **En el pull request del productor.** Se compara el contrato propuesto con el vigente y la integración
   continua falla si el cambio rompe. Con la herramienta abierta que acompaña al estándar es
   `datacontract breaking v1.odcs.yaml v2.odcs.yaml`. Es el único control que avisa antes.
2. **Al construir la tabla.** Se comparan nombres y tipos antes de escribir.
3. **Sobre los datos ya cargados.** `datacontract test` corre las reglas contra las filas. Si se hace antes
   de publicar, frena el dato malo.

En el caso del renombre, con el contrato en el repositorio de pedidos, el cambio de `total` por
`total_bruto` aparece en el paso 1 como una columna quitada y el equipo se entera antes de desplegar. Pero
el control compara contratos, no bases. Si alguien cambia la tabla sin tocar el archivo, hace falta el
paso 3 contra un entorno de prueba.

Dos huecos quedan abiertos. El motor puede aceptar una restricción y no hacerla cumplir: dbt avisa que en
algunas plataformas es «definable and not enforced». Y un cambio de significado pasa los tres controles. Si
`total` empieza a incluir el envío, la columna, el tipo y las reglas siguen igual.

## Quién lo escribe

> [!IMPORTANT]
> Quien popularizó el término cambió de posición. En 2022 Chad Sanderson escribía que los productores son
> dueños del contrato y los consumidores piden cambios. En 2023, que «producer-defined data contracts do not
> work», porque el productor no sabe cómo se usan sus datos, aunque aclara que el problema es que exigen una
> madurez que la organización suele no tener. Propuso que empiece el consumidor declarando de qué depende.
> En 2026 agregó que el límite no es técnico: «A contract enforces what people have already agreed about a
> piece of data. It cannot produce the agreement». Hoy vende una herramienta de contratos.
>
> Benn Stancil objeta la negociación misma, «impractical to achieve, impossible to maintain». Propone que el
> equipo de datos reciba en un área intermedia, pruebe y recién entonces publique. David Jayatillake sostiene que
> con gente de datos dentro del equipo de producto el contrato es «like having a contract with yourself». Andrew
> Jones, de GoCardless, le responde que el contrato permite acercarse a eso sin reorganizar la empresa.

Los dos caminos resuelven cosas distintas (lectura de la base). El área intermedia evita publicar un dato roto,
pero la tabla queda vieja hasta que alguien arregle el pipeline. El contrato en el origen evita la rotura, y
necesita que otro equipo acepte un control en su despliegue.

## No se encontró evidencia de que reduzca incidentes

Ningún estudio encontrado mide si los contratos reducen incidentes. Lo que hay son datos de adopción,
contados por partes interesadas:

- GoCardless informó, a los seis meses, unos 30 contratos que cubrían cerca del 60 % de los eventos asíncronos
  entre servicios. La adopción fue mayor en flujos nuevos y más lenta entre los consumidores de analítica, que
  son el caso de los tableros rotos.
- Una encuesta de BARC (en línea, noviembre de 2025, 308 respuestas) encontró que el 61 % los usa «at least in
  specific areas». Está patrocinada, es autorreporte y no define qué cuenta como contrato.

El argumento a favor es de mecanismo: un control en el pull request ve ciertos cambios antes que un control
posterior. Es razonable y no está medido. Para saber si sirve en un caso, contá los incidentes por cambio de
esquema de los últimos meses y volvé a contar después.

## Por dónde empezar, y cuándo no hace falta

1. Tomá el último incidente grave causado por un cambio del origen. Es el consejo de Sanderson.
2. Escribí el contrato de esa sola tabla, con las columnas que alguien usa de verdad.
3. Acordá con el equipo productor quién responde y con cuánta anticipación se avisa.
4. Poné la comparación en su integración continua, primero como aviso y después como bloqueo.
5. Sumá otra tabla cuando esa haya evitado algo.

Los pasos 2 a 5 son lectura de la base. Si productor y consumidor son el mismo equipo, alcanzan un test y un
mensaje. Si el origen es un software de terceros, no hay con quién acordar: quedan los controles al recibir.

Un contrato falla cuando no tiene dueño, cuando cubre cada columna y todo cambio se vuelve un trámite, o cuando
se impone sin acuerdo y el productor lo saltea.

## Un test, un objetivo o un producto de datos no son un contrato

- **Test de datos.** El test de [calidad de datos](../../Datos/Gobierno-y-calidad/calidad-de-datos.md)
  encuentra el problema en las filas. El contrato lo usa y agrega quién promete y cómo se avisa.
- **Objetivo de servicio.** El objetivo interno se mide en [confiabilidad de
  datos](confiabilidad-de-datos.md); el contrato lo convierte en promesa a otro.
- **Producto de datos.** El contrato es la interfaz de un [producto de
  datos](../Arquitectura-de-datos/dominios-y-federacion.md), no el producto.
