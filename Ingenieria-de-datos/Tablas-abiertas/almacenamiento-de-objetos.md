---
resumen: >-
  Un almacenamiento de objetos guarda archivos enteros bajo una clave, por HTTP: garantiza que cada
  objeto se escribe completo o no se escribe, pero no ofrece un cambio atómico sobre varios objetos
  ni carpetas que se puedan renombrar.
estado: vigente
estabilidad: semi
fuentes:
  - "Amazon S3, User Guide, What is Amazon S3, modelo de consistencia: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html"
  - "Amazon S3, Conditional writes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html"
  - "Amazon S3, anuncio de consistencia fuerte (dic. 2020): https://aws.amazon.com/about-aws/whats-new/2020/12/amazon-s3-now-delivers-strong-read-after-write-consistency-automatically-for-all-applications/"
  - "Amazon S3, anuncios de escrituras condicionales (20 ago. y 25 nov. 2024): https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-conditional-writes/ y https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-s3-functionality-conditional-writes/"
  - "Amazon S3, listado y rendimiento: https://docs.aws.amazon.com/AmazonS3/latest/userguide/ListingKeysUsingAPIs.html y https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html"
  - "Google Cloud Storage, Consistency y Request preconditions: https://docs.cloud.google.com/storage/docs/consistency y https://docs.cloud.google.com/storage/docs/request-preconditions"
  - "Azure Blob Storage, Manage concurrency: https://learn.microsoft.com/en-us/azure/storage/blobs/concurrency-manage"
  - "Armbrust y otros, Delta Lake (VLDB 2020), secciones 1 a 3; autores de Databricks: https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf"
  - "Apache Hadoop, S3A committers (pasaje sobre rename): https://hadoop.apache.org/docs/stable/hadoop-aws/tools/hadoop-aws/committers.html"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 1)"
aliases: [object storage, object store, blob storage, bucket, escritura condicional, conditional write, put-if-absent]
creado: 2026-12-26
revisado: 2026-12-27
---

# Almacenamiento de objetos

Un almacenamiento de objetos guarda archivos enteros bajo una clave, por HTTP: garantiza que cada
objeto se escribe completo o no se escribe, pero no ofrece un cambio atómico sobre varios objetos
ni carpetas que se puedan renombrar.

Es el piso de las [tablas abiertas](tablas-abiertas.md). Casi todo lo que hace un
[formato de tabla](formato-de-tabla.md) existe para cubrir lo que este piso no da.

## Una clave, un objeto entero

Se parece más a un mapa clave-valor que a un disco. La clave `ventas/dia=2026-03-01/a.parquet` es un
texto; la barra no crea una carpeta. Hay cuatro operaciones que importan acá:

- **PUT** sube un objeto entero. Para cambiar un byte se sube todo de nuevo.
- **GET** lo baja, entero o por un rango de bytes. El [formato columnar](formato-columnar.md) se apoya
  en esa lectura por rangos.
- **LIST** devuelve las claves que empiezan con un prefijo, por páginas.
- **DELETE** borra una clave.

No hay un renombrar barato. El paper de Delta Lake, un formato de tabla, lo resume: «cloud object stores
do not provide cheap renames of objects or of “directories”».

## Lo que garantiza hoy y desde cuándo

En S3, una lectura posterior a un PUT o un DELETE ve el cambio, y el listado también: es
«strong read-after-write consistency». Además, «Updates to a single key are atomic», así que nadie lee
un objeto a medias. Google Cloud Storage documenta la misma consistencia fuerte para leer y listar.

Quedan afuera tres cosas:

- **Varias claves juntas.** S3 es explícito: «There is no way to make atomic updates across keys».
- **Dos PUT a la vez sobre la misma clave.** Gana el de marca de tiempo más reciente y el otro se
  pierde sin error. En Azure Blob también, por defecto, gana el último que escribe.
- **Permisos, configuración y cachés.** En S3 la configuración del bucket, el contenedor que agrupa los
  objetos, se propaga con demora. En Google Cloud Storage pasa con los permisos y con los objetos
  públicos en caché.

> [!WARNING]
> **Obsoleto desde diciembre de 2020: «S3 es eventualmente consistente».** El paper de Delta Lake, de
> 2020, afirma que el LIST de S3 es «always eventually consistent» y que no existe crear solo si no
> existe. Lo primero dejó de ser cierto en diciembre de 2020 y lo segundo, el 20 de agosto de 2024.
> Mucho código y muchos artículos todavía se diseñan contra esos límites. El razonamiento del paper
> sirve; sus garantías, no.

## La escritura condicional: que el almacén rechace al segundo

La escritura condicional es un PUT que solo entra si se cumple una condición sobre esa clave. Es la
misma idea que la [actualización condicional](../../Bases-de-datos/Transacciones/concurrencia.md) de
una base, o que una transacción de etcd que compara la revisión antes de escribir (lectura de la base).

| Condición | S3 | Google Cloud Storage | Azure Blob |
|---|---|---|---|
| Crear solo si no existe | `If-None-Match: *` (desde el 20-ago-2024) | `ifGenerationMatch=0` | sin verificar |
| Reemplazar solo si no cambió | `If-Match: <ETag>` (desde el 25-nov-2024) | `ifGenerationMatch=<n>` | `If-Match` con ETag, o un lease |

El ETag y, en Google, el número de generación identifican la versión de un objeto. Un *lease* es un
bloqueo que se pide sobre él.

Por ejemplo, dos escritores leyeron la versión 7 de una tabla y los dos quieren crear la 8:

```
Escritor A   PUT _log/00008.json   If-None-Match: *   → 200 OK
Escritor B   PUT _log/00008.json   If-None-Match: *   → 412 Precondition Failed
```

B sabe que perdió y vuelve a leer. Sin la condición, los dos reciben 200 y el cambio de A desaparece.
Así, una sola clave alcanza para ordenar a los escritores. Es la base del
[commit concurrente](commit-concurrente.md).

El 412 no es la única respuesta posible en S3. Un 409 indica operaciones simultáneas y se reintenta;
si era una subida en partes, hay que empezarla de nuevo. Un 404 con `If-Match` indica que alguien borró
el objeto en el medio.

## Por qué listar una carpeta no dice qué hay en la tabla

Un listado consistente muestra bien los objetos que existen. No dice cuáles forman una versión
terminada (lectura de la base). Si una carga subió 130 de 200 archivos, el listado devuelve 130, y es
correcto.

Además es lento a escala. Cada página trae hasta 1.000 claves. Con un millón de objetos son 1.000
llamadas; a 100 ms cada una y en serie, 100 segundos antes de leer el primer dato (cuenta propia). El
paper de Delta mide «tens to hundreds of milliseconds» por llamada.

Tampoco sirve escribir en una carpeta temporal y renombrarla al final, el truco clásico en un sistema
de archivos. Sobre objetos, renombrar es copiar y borrar clave por clave. La documentación de Hadoop
advierte que hacerlo como commit «is unsafe as well as horribly slow».

## Cada pedido espera, y por eso convienen pocos archivos grandes

Se gana un lugar compartido, sin discos que dimensionar, al que llegan muchos motores a la vez.

Se paga en latencia por pedido. El paper de Delta da de 5 a 10 ms de base por lectura y de 50 a 100 MB/s
por conexión, cifras de 2020. Con esos números, un archivo de 1 MB gasta en esperar una parte grande de
su tiempo, y uno de 128 MB casi nada. De ahí sale la preferencia por pocos archivos grandes y muchas
lecturas en paralelo (lectura de la base).

## Síntomas que apuntan al almacenamiento

- **503 Slow Down.** S3 soporta al menos 3.500 escrituras y 11.000 lecturas por segundo por prefijo
  particionado (documentación al 2026-12-26), y responde 503 mientras escala. Se resuelve con reintentos
  espaciados y menos archivos chicos.
- **Costo que crece sin datos nuevos.** Las subidas en partes que no terminaron ocupan espacio. AWS
  recomienda una regla de ciclo de vida que las aborte.
- **Un cambio que desaparece sin error.** Dos procesos escriben la misma clave sin condición. Buscá
  en los registros de acceso dos PUT exitosos seguidos sobre ella (lectura de la base).
- **Resultados con filas de más tras una caída.** Alguien lee la carpeta en lugar de la tabla y toma
  restos de una carga fallida (lectura de la base).

## Cuándo alcanza con archivos sueltos

Si un solo proceso escribe, cada archivo se entiende solo y nadie lee mientras se escribe, una carpeta
con nombres claros alcanza. Cuando aparece un segundo escritor, una corrección o un lector que no puede
ver cargas a medias, hace falta un formato de tabla (lectura de la base).

> [!NOTE]
> Sin fuente todavía: si los almacenes compatibles con S3 que se instalan en servidores propios
> soportan las escrituras condicionales. Hay que probarlo antes de apoyar un commit en ellas.

El recurso para seguir es la sección 2 del paper de Delta, leída junto con la página de escrituras
condicionales de S3, que corrige sus dos afirmaciones viejas.
