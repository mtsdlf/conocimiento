---
resumen: >-
  La retención fija hasta cuándo se guarda cada conjunto de datos y lo borra al vencer; el borrado a
  pedido busca a una persona en todas las copias, la elimina o deja escrito por qué algo se conserva,
  y prueba que se hizo.
estado: vigente
estabilidad: semi
fuentes:
  - "CEPD, informe de la acción coordinada 2025 sobre el derecho de supresión (adoptado el 10-2-2026), resumen, recomendaciones y problemas 6 y 7: https://www.edpb.europa.eu/system/files/documents/2026-02/edpb_cef-report_2025_right-to-erasure_en.pdf"
  - "Ley 25.326 (Argentina), texto actualizado, arts. 4, 16 y 25: https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/texact.htm"
  - "Código Civil y Comercial (Argentina), art. 328: https://servicios.infoleg.gob.ar/infolegInternet/anexos/235000-239999/235975/texact.htm"
  - "Ley Orgánica 3/2018 (España), art. 32: https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673"
  - "CNIL, multa a EXTIA (publicada el 9-9-2026): https://cnil.fr/en/sanction-failure-rights-individuals-extia"
  - "NIST SP 800-88r2 (2025), secciones 3.2 y 3.2.2: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r2.pdf"
  - "Elasticsearch, Force merge, pasajes: https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-forcemerge"
  - "Amazon S3, Deleting object versions, pasajes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html"
  - "Amazon S3, qué se replica: https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-what-is-isnot-replicated.html"
  - "PostgreSQL, CREATE PUBLICATION, parámetro publish: https://www.postgresql.org/docs/current/sql-createpublication.html"
  - "CEPD, Opinión 28/2024 sobre modelos de IA, en parte: https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf"
  - "Thudi y otros (USENIX Security 2022), abstract: https://arxiv.org/pdf/2110.11891"
  - "Shi y otros, MUSE, abstract: https://arxiv.org/pdf/2407.06460"
  - "Datos/.investigacion/borrado-y-anonimizacion.md (secciones 1 y 2)"
  - "Datos/.investigacion/simulaciones-gobierno-borrado.md"
aliases: [retención de datos, borrado de datos personales, derecho de supresión, derecho al olvido, right to erasure, borrado criptográfico, crypto-shredding, legal hold, bloqueo de datos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Retención y borrado

La retención fija hasta cuándo se guarda cada conjunto de datos y lo borra al vencer; el borrado a
pedido busca a una persona en todas las copias, la elimina o deja escrito por qué algo se conserva,
y prueba que se hizo.

> [!WARNING]
> Lo legal es información general, no asesoramiento, consultada el 2026-12-26.

La supresión es el pedido legal; el borrado, el acto técnico. Un borrado automático no contesta el pedido.
En julio de 2026 la autoridad francesa multó a EXTIA con 300.000 euros: más de tres cuartos de 265 pedidos
estaban sin tratar o mal tratados. El borrado automático de muchos datos no la eximía de informar el resultado.

## El plazo sale de la finalidad y de lo que obliga a conservar

Cada conjunto de datos lleva un plazo atado a su [finalidad](clasificacion-y-finalidad.md). En
Argentina, el art. 4 de la Ley 25.326 manda destruir los datos «cuando hayan dejado de ser necesarios o
pertinentes a los fines para los cuales hubiesen sido recolectados». El art. 16 da «cinco días hábiles»
para suprimir desde el reclamo. La excluye si hay «una obligación legal de conservar los datos» o si puede
perjudicar derechos o intereses legítimos de terceros.

La obligación de conservar cubre un documento, no a la persona entera. El Código Civil y Comercial argentino
hace guardar diez años los libros y los comprobantes que los justifican (art. 328). Eso alcanza a una
factura, y del texto no se sigue que alcance al historial de navegación del mismo cliente (lectura de la base).

En España hay un paso intermedio: los datos se bloquean, solo los ven jueces y autoridades, y se destruyen
al prescribir las responsabilidades (art. 32 de la Ley Orgánica 3/2018).

Para la retención conviene particionar por fecha: vencer un mes es soltar una partición. Ese borrado tiene que
poder suspenderse por persona o por caso, ante un juicio o un requerimiento, con motivo y fecha de fin. Una
partición con datos retenidos no se suelta (lectura de la base; sin fuente argentina).

Para borrar a una persona hace falta un identificador que la siga por todos los sistemas. De eso se
ocupan los [datos maestros](../datos-maestros.md) y el [linaje](../metadatos-y-linaje.md).

## El recorrido, copia por copia

| Copia | Qué se hace | Cuándo deja de estar |
|---|---|---|
| Base principal | borrar las filas y las dependientes, salvo las que obliga a conservar una norma o un contrato. Revisar antes las claves foráneas en cascada, que pueden llevarse una factura. Buscar aparte el email y el texto libre | al reescribirse el espacio, no al confirmar el `DELETE` |
| Réplicas | comprobar en cada destino y borrar ahí si hace falta. Una física recibe el borrado; una lógica, una captura de cambios o una copia de objetos pueden no propagarlo | al comprobarlo en cada una |
| Registro de escrituras archivado | vencer el archivo y borrar los [slots abandonados](../../../Ingenieria-de-datos/Eventos/captura-de-cambios.md), marcadores de un lector que ya no lee y que lo retienen | al vencer, con los respaldos |
| Lago y versiones | forzar la reescritura de los archivos afectados, vencer versiones y limpiar ([cambios por fila](../../../Ingenieria-de-datos/Tablas-abiertas/cambios-por-fila.md)) | al vencer la última versión, rama o etiqueta, más lo que retenga el proveedor |
| Exportaciones, tablas derivadas y almacén analítico | borrar o recalcular | al reescribir y vencer versiones |
| [Log de eventos](../../../Ingenieria-de-datos/Eventos/log-de-eventos.md) | por tiempo, esperar el plazo; por clave, publicar una marca de borrado por cada clave de la persona y reconstruir los destinos que se atrasaron más que el plazo de la marca. Revisar la cola de errores | al vencer el segmento o cuando la compactación pase por la clave; no alcanza a eventos con otra clave que la nombran |
| Logs de aplicación y trazas, también las de IA | no escribir el dato, o filtrarlo y vencer pronto | al vencer |
| Registro de [quién accedió](auditoria-de-acceso.md) | conservar identificadores internos, con plazo y motivo propios | al vencer ese plazo |
| Índices de búsqueda y vectoriales | borrar el documento y sus fragmentos | al fusionar o reconstruir |
| Cachés y CDN | invalidar por clave, o esperar el vencimiento | al vencer |
| Respaldos | no usarlos para otra cosa, anotar la supresión, dejarlos rotar y [reaplicarla si se restauran](restaurar-sin-resucitar-borrados.md) | al vencer el último que la contiene |
| Proveedores | pedir el borrado y guardar el acuse | cuando lo confirman |
| Copias a mano | buscar en entornos de prueba, planillas y correo | cuando el dueño lo confirma |
| [Memoria de agentes](../../../IA/Contexto/memoria.md) | borrar lo guardado sobre la persona | al borrarlo |
| Predicciones registradas y conjuntos de entrenamiento | quitar a la persona | al regenerarlos y vencer los anteriores |
| Modelos | reentrenar sin la persona, o justificar por qué no | al retirar la versión anterior |

La tabla es una síntesis de la base; para la fila de cachés no hay fuente todavía. En la Unión Europea, los
registros de una IA de alto riesgo se conservan al menos seis meses, salvo otra norma
([regulación de IA](../../../IA/Fundamentos/regulacion-de-ia.md)).

Varias copias dejan de mostrar el dato antes de eliminarlo:

- **Elasticsearch**, un motor de búsqueda: el documento borrado queda «marked with a "tombstone"» hasta que se
  fusionan los segmentos.
- **S3 con versiones**, un almacén de objetos: un borrado simple agrega un marcador y el objeto «has not been
  erased». Borrar una versión concreta no la borra en el depósito replicado.
- **PostgreSQL 18**, en una prueba propia: `VACUUM` dejó el espacio libre y, según qué fila se había borrado,
  el email seguía o no en el archivo. `VACUUM FULL` reescribió la tabla y ahí desapareció, pero quedó en el
  registro de escrituras. En otra prueba, una réplica lógica configurada sin borrados conservó la fila.

Si los datos se cedieron, la ley argentina obliga a avisar la supresión al cesionario, quien los recibió, «dentro
del quinto día hábil» (art. 16 inc. 4). Quien los trata por encargo los destruye al terminar, con una
excepción de hasta dos años ([tratamiento de datos por cuenta de
otro](../../../Emprender/Legal-e-impuestos/tratamiento-de-datos-por-cuenta-de-otro.md)). Los plazos de cada
producto van en la [ficha](herramientas-de-gobierno-de-datos.md).

## Quién hace cada parte

Quien recibe el pedido verifica la identidad, abre el caso, cuida el plazo y responde. El dueño de cada
conjunto de datos decide qué se borra y qué se conserva, con su motivo. El equipo de plataforma ejecuta
con un trabajo que se pueda repetir sin daño, y otra persona comprueba. Es criterio de la base; lo mínimo es un responsable anotado por copia.

## Destruir la clave en lugar del dato

El borrado criptográfico cifra lo de cada persona con una clave propia y después destruye la clave. Se usa
donde no se puede reescribir, y solo sirve si el dato se cifró desde la primera escritura: lo que alguna vez
se guardó en claro necesita otra técnica. NIST, el instituto de estándares de Estados Unidos, lo pone como
condición previa. También advierte que no hay que confiar en él si el medio tiene respaldos o copias de
claves, salvo con mucha confianza en cómo se guardaron.

Tampoco alcanza a lo ya descifrado: índices, exportaciones, modelos (lectura de la base). No se encontró una
autoridad que lo acepte expresamente como supresión.

## Un modelo entrenado no se corrige con un DELETE

El Comité Europeo de Protección de Datos (CEPD) considera que un modelo entrenado con datos personales
«cannot, in all cases, be considered anonymous», y pide mirar caso por caso. Reentrenar sin la persona es el
camino exacto. Los métodos aproximados no dan esa certeza: en MUSE, una prueba con ocho algoritmos sobre
modelos de 7.000 millones de parámetros, solo uno evitó una filtración grave de privacidad. Thudi y otros
sostienen que ni siquiera se puede probar mirando el modelo.

Conviene no [ajustar](../../../IA/Ajuste/finetuning.md) un modelo de lenguaje con datos personales y
dejarlos en la [recuperación](../../../IA/Contexto/recuperacion.md), donde sí se borran (criterio de la base).

## Probar el borrado sin guardar lo borrado

Lo que se prueba es que un proceso corrió sobre un inventario (lectura de la base). El CEPD recomienda
comprobar el borrado y poder demostrarlo. El expediente guarda por cada copia la consulta previa, la
operación, la consulta posterior y la fecha en que vence lo que falta, más los acuses y las excepciones. Las
consultas van por identificador interno y guardan solo conteos, porque un `WHERE email = …` ya es el dato. El
expediente tiene su propio plazo.

El proceso se ensaya con una persona inventada: se la crea, se pide su baja y se la busca en todas las
copias a los pocos días y tras un simulacro de restauración.

## Lo que parece borrar y no borra

Archivar, quitar permisos o marcar `borrado = true` no eliminan el dato. [Anonimizar](anonimizacion.md)
puede servir si nadie vuelve a la persona; el CEPD encontró responsables que usaban técnicas
ineficaces como alternativa a borrar.
