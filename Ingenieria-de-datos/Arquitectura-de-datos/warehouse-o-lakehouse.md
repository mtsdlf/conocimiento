---
resumen: >-
  La elección entre un warehouse integrado y un lakehouse abierto se decide por quién gobierna el
  catálogo y qué motores pueden escribir las tablas; que los archivos sean abiertos no alcanza para
  poder irse.
estado: vigente
estabilidad: semi
fuentes:
  - "Stonebraker y Pavlo, What Goes Around Comes Around... And Around (SIGMOD Record 53(2), 2024), introducción y conclusión; resto por fragmentos: https://db.cs.cmu.edu/papers/2024/whatgoesaround-sigmodrec2024.pdf"
  - "Jain y otros, Analyzing and Comparing Lakehouse Storage Systems (CIDR 2023), introducción y resultados por fragmentos; dos autores ligados a Databricks: https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf"
  - "Iceberg, REST Catalog Spec, introducción: https://iceberg.apache.org/rest-catalog-spec/"
  - "Comisión Europea, Data Act explained, capítulo VI: https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained"
  - "Dremio, State of the Data Lakehouse 2024, metodología y fragmentos; encuesta patrocinada por Dremio: https://www.dremio.com/wp-content/uploads/2023/11/whitepaper-2024-state-of-the-data-lakehouse_report.pdf"
  - "Dremio, cobertura de la encuesta siguiente, fragmentos; parte interesada: https://www.dremio.com/newsroom/why-data-lakehouses-are-poised-for-major-growth-in-2025/"
  - "Ingenieria-de-datos/.investigacion/arquitectura-de-datos.md (sección 2)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.2)"
aliases: [data warehouse vs lakehouse, lakehouse, encierro de proveedor, vendor lock-in, costo de salida]
creado: 2026-12-26
revisado: 2026-12-27
---

# Warehouse o lakehouse

La elección entre un warehouse integrado y un lakehouse abierto se decide por quién gobierna el
catálogo y qué motores pueden escribir las tablas; que los archivos sean abiertos no alcanza para
poder irse.

En un **warehouse** integrado, un solo motor controla el formato, los metadatos, los permisos y la
optimización. En un **lakehouse**, los datos son archivos en un
[almacenamiento de objetos](../Tablas-abiertas/almacenamiento-de-objetos.md) con un
[formato de tabla](../Tablas-abiertas/formato-de-tabla.md) público, y varios motores pueden usarlos.
Las definiciones y su historia están en
[almacenes analíticos](../../Datos/Modelado-y-almacenamiento/almacenes-analiticos.md).

Los dos se acercaron. Hay warehouses que leen y escriben formatos abiertos, y vendedores de lakehouse que
venden el catálogo. Por eso el nombre del producto dice poco, y conviene hacer dos preguntas:
quién gobierna el catálogo y quién puede escribir.

## Quién gobierna el catálogo decide qué versión vale

El [catálogo de tablas](../Tablas-abiertas/catalogo-de-tablas.md) dice cuál es la versión vigente de cada
una. Quien lo gobierna decide quién hace commit, es decir, quién publica una versión nueva, con qué
permisos y si se puede volver atrás. Por eso el encierro puede quedar en el catálogo aunque los archivos
sean abiertos.

Hay una defensa parcial: la especificación REST de Apache Iceberg, un formato de tabla, define «a common
API» para hablar con cualquier catálogo. Estandariza el pedido, pero no obliga a que todos acepten las
mismas operaciones.

## Leer desde afuera es común; escribir tiene letra chica

Un catálogo puede aceptar que otro motor lea y rechazar que escriba. También puede dejarlo escribir, pero
no vencer versiones ni volver atrás. A veces dos páginas del mismo proveedor se contradicen sobre qué
permite. Los límites de dos productos, leídos el 2026-12-26, están en la ficha de
[formatos de tabla y catálogos](../Tablas-abiertas/formatos-de-tabla-y-catalogos.md).

Armá la matriz motor × operación × tipo de tabla antes de elegir, y probala con escritura, borrado,
mantenimiento y vuelta atrás. Probá también los permisos: las reglas por fila y por columna tienen que
regir cuando entra el segundo motor. Quién define esas reglas es de
[Gobierno y calidad](../../Datos/Gobierno-y-calidad/gobierno-y-calidad.md).

## Menos piezas, o varios motores sobre una copia

| | Integrado | Abierto |
|---|---|---|
| Se gana | menos piezas; optimización, permisos y soporte juntos | varios motores sobre una copia; datos en un almacenamiento propio |
| Se paga | formato y precio de un proveedor | elegir y operar catálogo y [mantenimiento](../Tablas-abiertas/mantenimiento-de-tablas.md); usar solo lo que todos los motores entienden |

El rendimiento no viene con la apertura. Un estudio de 2023 comparó tres formatos abiertos con un
mismo motor: «performance varies by 1.7× between systems on average and ranges up to 10× for
individual queries». Usó versiones de 2022 y comparó formatos entre sí, no warehouse contra
lakehouse.

> [!IMPORTANT]
> **Hacia dónde va el campo.** Stonebraker y Pavlo sostienen que el almacenamiento de objetos con
> formatos abiertos «will be the OLAP DBMS archetype for the next ten years». La adopción actual, en
> cambio, está mal medida. Una encuesta patrocinada por Dremio, que vende lakehouse, dice que el 65 %
> corre más de la mitad de su analítica ahí (500 profesionales, 2023). La edición siguiente de la misma
> empresa da 55 %. Las dos series no son comparables, y en la primera un 84 % declara haber implementado
> data mesh, total o parcialmente. No sirven para decidir.

## El costo de salida está en lo que rodea a los datos

Sacar los bytes se puede calcular: es el volumen por el precio de egreso, lo que cobra la nube por GB que
sale. La ficha de [motores analíticos](../../Datos/Modelado-y-almacenamiento/motores-analiticos.md) tiene
el precio y la cuenta para 50 TB. Algún proveedor no lo cobra a quien se va, con condiciones. En la Unión
Europea, el Data Act elimina los cargos por cambiar de proveedor, egreso incluido, desde el 12 de enero de
2027. Nada de eso cubre el uso diario desde otra nube.

Lo que suele costar más es rehacer lo de alrededor (lectura de la base): el SQL con funciones propias,
los pipelines, los permisos, el catálogo y la costumbre de la gente. Un ejercicio útil es elegir diez
consultas y tres pipelines reales, y estimar cuántas horas lleva pasarlos.

> [!NOTE]
> Sin fuente todavía: un estudio que mida el costo de salida más allá del egreso, y una comparación
> independiente y reciente de costo total entre las dos opciones.

## Cómo falla lo abierto y cómo se ve

- **Solo un motor escribe.** El formato es público y nadie más puede hacer commit. Se ve probando una
  escritura desde otro motor.
- **La copia de metadatos atrasa.** Algunos productos escriben en un formato y generan después los
  metadatos de otro. El lector externo ve una versión vieja. Se ve comparando la última versión de
  cada lado.
- **Una función dejó a alguien afuera.** Activar una característica sube el protocolo de la tabla, y un
  cliente viejo deja de leer o escribir. Se revisa antes, porque a veces no se puede desactivar.
- **Nadie limpia.** Cada motor supone que lo hace otro.

Se confunden tres aperturas: el formato de archivo, el de tabla y el catálogo. Hacen falta las tres
para cambiar de motor sin copiar los datos.

## Dos empresas y dos respuestas

Las dos son inventadas por esta base para mostrar el criterio.

**Una distribuidora mayorista.** Tiene 2 TB, tres personas en datos, tableros y planillas. Todo se
consulta en SQL y un solo motor escribe.

*Respuesta: warehouse integrado.* No hay un segundo motor que aproveche la apertura, y tres personas
no deberían repartirse entre atender al negocio y operar un catálogo. Para no quedar atada, guarda
los archivos crudos en su propio almacenamiento, mantiene las transformaciones en el SQL más común
posible y prueba una exportación completa por año.

*Qué dato la cambiaría:* un segundo motor que **tenga que escribir** las mismas tablas. Que otro
motor solo lea no alcanza: se resuelve con una exportación o con lectura abierta desde el warehouse.

**Una empresa de logística con sensores.** Tiene 60 TB que crecen 2 por mes. El equipo de
finanzas consulta en SQL; el de modelos procesa las mismas tablas con otro motor y escribe
predicciones; un cliente grande exige leer sus datos desde otra nube. Seis personas operan la
plataforma.

*Respuesta: tablas abiertas, con un catálogo que acepte escrituras de los dos motores.* Hoy ya hay dos
que escriben y uno que lee de afuera. Con un warehouse cerrado mantendría copias de 60 TB y los
pipelines que las igualan. Antes de firmar prueba la matriz de operaciones, incluida la vuelta atrás.

*Qué dato la cambiaría:* que el equipo de modelos pueda escribir en tablas propias y solo leer las
compartidas. Entonces alcanza con un warehouse integrado con lectura abierta. También que la prueba
muestre que el segundo motor no puede hacer commit, o que no haya quién opere el catálogo.

En los dos casos el volumen pesó menos que la cantidad de motores que escriben hoy. Si escribe uno solo,
la apertura es una opción a futuro que se paga desde ahora; puede valerlo, pero conviene escribir para
qué. La decisión parte de los [requisitos](requisitos-de-una-plataforma.md) y se compara con el
[costo](costo-de-una-plataforma.md) de cada una.
