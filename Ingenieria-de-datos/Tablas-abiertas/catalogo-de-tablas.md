---
resumen: >-
  Un catálogo de tablas es el servicio que, dado el nombre de una tabla, dice cuál es su versión vigente
  y cambia esa referencia de forma atómica; en muchos diseños también decide quién accede y entrega las
  credenciales para leer los archivos.
estado: vigente
estabilidad: semi
fuentes:
  - "Apache Iceberg, REST Catalog, OpenAPI (commit, credenciales, transacciones y cabeceras): https://github.com/apache/iceberg/blob/main/open-api/rest-catalog-open-api.yaml"
  - "Apache Iceberg, REST Catalog Spec, introducción: https://iceberg.apache.org/rest-catalog-spec/"
  - "Apache Polaris 1.7.0, entrega de credenciales: https://polaris.apache.org/releases/1.7.0/"
  - "Armbrust y otros, Delta Lake (VLDB 2020), sección 2.4; autores de Databricks: https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf"
  - "Delta Lake, PROTOCOL.md, comienzo de catalog-managed: https://github.com/delta-io/delta/blob/master/PROTOCOL.md"
  - "Jain y otros (CIDR 2023), secciones 1 a 3.2; con coautores de Databricks: https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf"
  - "Google Cloud, recuperación ante desastres del catálogo (Preview), pasajes: https://docs.cloud.google.com/lakehouse/docs/about-managed-disaster-recovery"
  - "Walia (Snowflake), Open Tables, Closed Doors, CDO Magazine (13 ago. 2026), fragmentos; parte interesada: https://www.cdomagazine.tech/data-management/open-tables-closed-doors-why-iceberg-alone-doesnt-solve-lakehouse-interoperability"
  - "Katz (lakeFS), Unity Catalog and the Quiet Return of Vendor Lock-In (18 jun. 2026), fragmentos; parte interesada: https://lakefs.io/blog/unity-catalog-quiet-return-of-vendor-lock-in/"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 8)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.2)"
aliases: [catálogo, table catalog, metastore, REST catalog, Iceberg REST catalog, credential vending, credenciales temporales, catálogo técnico]
creado: 2026-12-26
revisado: 2026-12-27
---

# Catálogo de tablas

Un catálogo de tablas es el servicio que, dado el nombre de una tabla, dice cuál es su versión vigente
y cambia esa referencia de forma atómica; en muchos diseños también decide quién accede y entrega las
credenciales para leer los archivos.

Los metadatos de una tabla son archivos, y cada versión tiene los suyos. Alguien tiene que saber cuál vale
ahora. Es el papel de etcd en Kubernetes: guarda poco, pero sin él nadie sabe cuál es el estado vigente
(lectura de la base).

## Un nombre, una referencia y un cambio condicionado

Lo mínimo que hace un catálogo entra en una tabla de dos columnas. Este ejemplo usa SQLite:

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE tablas (nombre TEXT PRIMARY KEY, metadatos TEXT)")
db.execute("INSERT INTO tablas VALUES ('ventas', 'v7.json')")

def cambiar(base, nuevo):
    cur = db.execute(
        "UPDATE tablas SET metadatos = ? WHERE nombre = 'ventas' AND metadatos = ?",
        (nuevo, base))
    return cur.rowcount

print(cambiar("v7.json", "v8-a.json"))  # 1: entró
print(cambiar("v7.json", "v8-b.json"))  # 0: la base ya no es v7
```

El segundo escritor recibe un cero y sabe que perdió (ejecutado el 2026-12-26). Qué hace después,
reintentar o rendirse, lo explica [commit concurrente](commit-concurrente.md).

Un catálogo real suma nombres agrupados en espacios, permisos, credenciales y una API para que lo use
cualquier motor.

## Qué viaja en un commit

La API REST que define Apache Iceberg, un formato de tabla, muestra el contrato completo. El cliente no
manda «la versión nueva es esta». Manda dos listas:

- **Requisitos**: lo que tiene que seguir siendo cierto, como «la rama principal apunta al snapshot 7».
- **Cambios**: lo que hay que aplicar, como «agregar el snapshot 8 y mover la rama».

El servidor comprueba y aplica todo junto. Las respuestas que importan son tres:

| Respuesta | Qué significa | Qué hace el cliente |
|---|---|---|
| 200 | entró | sigue |
| 409 | un requisito ya no se cumple | relee, comprueba y puede reintentar |
| 500, 502 o 504 | «the commit state is unknown» | no supone nada: ni borra archivos ni repite a ciegas |

Para la tercera fila, la API prevé una
[clave de idempotencia](../../Arquitectura/Sistemas-distribuidos/clave-de-idempotencia.md), que identifica
la operación para poder repetirla sin aplicarla dos veces. También define una operación que confirma varias
tablas de una vez, algo que los archivos solos no permiten. Que la especificación lo tenga no asegura que
tu servidor lo implemente: hay que probarlo.

## El catálogo como portero

Si cada motor tiene una clave permanente del bucket, los permisos por tabla no valen nada: quien puede leer
el bucket puede leer todo (lectura de la base). La entrega de credenciales (*credential vending*) lo
resuelve:

1. El motor se identifica ante el catálogo y pide cargar `ventas`.
2. El catálogo revisa si esa identidad puede leerla.
3. Responde con la referencia a los metadatos y una credencial temporal para los archivos de esa tabla.
4. El motor lee directo del [almacenamiento](almacenamiento-de-objetos.md). Los datos no pasan por el
   catálogo.

La alternativa es que el servidor firme cada pedido. En la API de Iceberg el cliente dice qué mecanismos
acepta, y el servidor puede dar uno, varios o ninguno.

El modelo tiene dos límites. Una herramienta que va al bucket por su cuenta no recibe esas credenciales: la
documentación de Polaris, un catálogo abierto, cuenta el caso con la limpieza de huérfanos, los archivos
que ninguna versión nombra. Además, un trabajo más largo que la credencial necesita renovarla (lectura de
la base). Quién debería ver cada dato es de
[gobierno](../../Datos/Gobierno-y-calidad/gobierno-y-calidad.md).

## Qué pasa si se cae

El catálogo está en el camino de cada carga de tabla y de cada commit. Caído, no se puede confirmar nada, y
en general un motor no puede averiguar la versión vigente. Una consulta que ya cargó los metadatos puede
terminar, si su credencial no vence (lectura de la base).

> [!IMPORTANT]
> **¿Conviene depender de un servicio?** El paper de Delta Lake, otro formato (2020, Databricks), argumenta
> que no: un servicio de metadatos afecta la disponibilidad y ata al proveedor, y su diseño no necesita
> servidores prendidos. LHBench, un estudio con coautores de Databricks, coincide en que un catálogo
> externo suma dependencias de operación. Del otro lado, Iceberg lo usa para el commit, y el propio
> protocolo de Delta sumó tablas administradas por catálogo, en las que el catálogo decide si un commit
> entró. La dirección reciente es hacia el servicio, y eso obliga a operarlo como una pieza crítica
> (lectura de la base).

Operarlo pide tres cosas (lectura de la base):

- **Un objetivo de servicio propio.** Ninguna tabla puede estar más disponible que su catálogo.
- **Copia de seguridad de su base, probada.** Si se pierde, los archivos siguen intactos, pero nadie sabe
  cuáles valen. Restaurar una copia vieja tiene otro riesgo: las referencias apuntan a versiones
  anteriores, y una limpieza de huérfanos podría borrar los archivos de los commits posteriores. Por eso,
  tras restaurar, se frenan los escritores y la limpieza, y se compara cada referencia con el último
  archivo de metadatos de su tabla.
- **Un plan para otra región que incluya los datos.** Copiar el catálogo no copia los archivos. Google
  distingue en su servicio, en etapa preliminar, un cambio de región ordenado, sin pérdida, de uno forzado,
  que prioriza volver a funcionar.

> [!NOTE]
> Sin fuente todavía: cómo se comporta cada motor con el catálogo caído, y qué alta disponibilidad ofrecen
> los catálogos abiertos.

## Fallas que se ven en otro lado

- **Dos catálogos para la misma tabla.** Cada uno mueve su propia referencia y ninguno ve los cambios del
  otro. Se pierden escrituras sin error. Una tabla se registra en un solo catálogo, y quien la
  necesite desde otro lado la lee a través de él (lectura de la base).
- **Un motor ve datos viejos.** Guardó la referencia en memoria o apunta a otro catálogo. Compará el
  identificador del snapshot en los dos lados (lectura de la base).
- **Acceso denegado a mitad de un trabajo largo.** Venció la credencial temporal (lectura de la base).
- **Datos repetidos después de un corte.** El cliente trató un estado desconocido como falla.

## Elegir catálogo es elegir de qué se depende

> [!IMPORTANT]
> **¿Los formatos abiertos eliminan el encierro?** A favor, la especificación REST da una API
> común para hablar con cualquier catálogo de Iceberg. En contra, Walia (de Snowflake) sostiene que «The
> lock-in has moved up the stack, into the catalog and the operational layer around it». Katz (de lakeFS)
> agrega: «An open table format without open, interchangeable catalogs is only open in name». Los dos
> trabajan en empresas con interés en el tema, y las acusaciones concretas de Katz contra Databricks no se
> cotejaron. La idea general se sostiene por el mecanismo: quien controla la referencia controla quién
> escribe (lectura de la base).

Las preguntas para compararlos (síntesis de la base):

1. ¿Habla un protocolo que tus motores ya soportan, para leer **y** para escribir?
2. ¿Entrega credenciales temporales, o cada motor necesita acceso al bucket?
3. ¿Implementa commits de varias tablas e idempotencia? Probalo.
4. ¿Quién opera y respalda su base?
5. ¿Cómo se sale? Registrar las tablas en otro catálogo tiene que ser posible sin copiar datos. Los permisos
   y las políticas hay que rehacerlos.

Si un solo motor lee y escribe, el catálogo que trae alcanza. La decisión pesa cuando entra el segundo. El
marco completo está en [warehouse o lakehouse](../Arquitectura-de-datos/warehouse-o-lakehouse.md), y los
catálogos concretos con su versión, en la [ficha](formatos-de-tabla-y-catalogos.md).

## No es el catálogo de datos

El [catálogo de datos](../../Datos/Gobierno-y-calidad/metadatos-y-linaje.md) es para personas: descripciones,
dueños, búsqueda. El de tablas es para motores: referencias, commits, credenciales. Un producto puede hacer
las dos cosas, pero si se cae el primero nadie encuentra una definición, y si se cae el segundo no corre
ninguna carga.

En el OpenAPI de Iceberg conviene leer la operación `updateTable` y la cabecera
`X-Iceberg-Access-Delegation`.
