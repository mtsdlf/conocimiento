---
resumen: >-
  Migrar es cambiar de plataforma con la vieja todavía en pie; recuperarse es volver a un estado
  bueno después de una falla. Las dos dependen de comparar estados y de conservar un punto al que
  volver.
estado: vigente
estabilidad: semi
fuentes:
  - "Uber, How Uber Migrated from Hive to Spark SQL for ETL Workloads (2025); leído solo por extracto, sin usar sus cifras: https://www.uber.com/en-GB/blog/how-uber-migrated-from-hive-to-spark-sql-for-etl-workloads/"
  - "Iceberg, Table Migration: https://iceberg.apache.org/docs/latest/table-migration/"
  - "Iceberg, Maintenance, fragmentos: https://iceberg.apache.org/docs/latest/maintenance/"
  - "Iceberg, Spark Procedures, rewrite_table_path y register_table: https://iceberg.apache.org/docs/latest/spark-procedures/"
  - "Databricks, Work with table history, retención y restauración: https://docs.databricks.com/aws/en/delta/history"
  - "Conector Kafka Connect para Iceberg (repositorio original de Tabular), documento de diseño: https://raw.githubusercontent.com/tabular-io/iceberg-kafka-connect/main/docs/design.md"
  - "Apache Kafka 4.1, Basic Kafka Operations, fragmentos: https://kafka.apache.org/41/operations/basic-kafka-operations/"
  - "LakeVilla, transacciones multitabla (arXiv 2504.20768, preprint), fragmentos: https://arxiv.org/pdf/2504.20768"
  - "GitLab, Postmortem of database outage of January 31 (2017), fragmentos: https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/"
  - "Google Cloud, detalle del incidente de UniSuper (2024): https://cloud.google.com/blog/products/infrastructure/details-of-google-cloud-gcve-incident"
  - "Modelo de juguete propio en Python y sqlite3, ejecutado el 2026-12-26"
  - "Ingenieria-de-datos/.investigacion/arquitectura-de-datos.md (sección 6)"
aliases: [migración de plataforma de datos, corrida en sombra, shadow run, recuperación ante desastres, disaster recovery, rollback de tablas]
creado: 2026-12-26
revisado: 2026-12-27
---

# Migración y recuperación

Migrar es cambiar de plataforma con la vieja todavía en pie; recuperarse es volver a un estado
bueno después de una falla. Las dos dependen de comparar estados y de conservar un punto al que
volver.

## Primera mitad: cambiar de plataforma con la vieja en pie

Es un [strangler fig](../../Arquitectura/Estilos/strangler-fig.md), reemplazar de a partes, con años de
filas.

### Cinco pasos y un punto de no retorno

1. **Inventariar.** Qué tablas y pipelines se usan, quién los lee y cuáles no se migran.
2. **Correr en sombra.** La plataforma nueva procesa la misma entrada y escribe donde nadie lee.
3. **Comparar** hasta que las diferencias estén explicadas.
4. **Mover lectores**, por grupos. Volver atrás es apuntarlos de nuevo a lo viejo.
5. **Mover la escritura y retirar.** Desde que lo nuevo tiene datos que lo viejo no, volver exige
   copiarlos hacia atrás o reprocesarlos.

El punto de no retorno está en el paso 5 (inferencia de esta base). Ponele fecha y seguí
alimentando lo viejo hasta entonces.

### Comparar en capas, de lo barato a lo caro

Los totales iguales no prueban que las tablas lo sean. En este ejemplo, corrido en SQLite, la nueva
plataforma asignó mal dos montos:

| id | día | vieja | nueva |
|---|---|---|---|
| 1 | 01 | 100 | 100 |
| 2 | 01 | 250 | 250 |
| 3 | 02 | 80 | 90 |
| 4 | 02 | 120 | 110 |

Las dos tienen 4 filas, suman 550 y coinciden por día: 350 y 200. Solo la comparación fila a fila
encuentra los ids 3 y 4.

```sql
SELECT v.id, v.monto, n.monto
FROM vieja v JOIN nueva n USING (id)
WHERE v.monto <> n.monto;
```

Las filas ausentes y los nulos se buscan aparte. El orden útil es esquema, conteos,
sumas por partición y, al final, hash por fila, un resumen corto de sus valores. Si una capa difiere,
sobra la siguiente. Uber describe algo parecido en una migración entre motores: primero el conteo y
después «row-level checksums».

Hay diferencias que no son errores. El mismo relato nombra funciones no deterministas, como
`ROW_NUMBER` y `RAND`, y sumas de punto flotante. En Python, `(0.1+0.2)+0.3` da
`0.6000000000000001` y `0.1+(0.2+0.3)` da `0.6`: cambiar el orden de suma cambia el resultado. Antes
de empezar se acuerda la tolerancia y qué columnas se excluyen. Y las dos corridas leen el mismo
snapshot de entrada, es decir, la misma versión fija.

### Cambiar el formato sin copiar comparte el riesgo

Pasar una tabla a otro [formato](../Tablas-abiertas/formato-de-tabla.md) admite dos caminos. Según la
documentación de Apache Iceberg, uno de esos formatos, la copia completa queda aislada, pero es más lenta
y «doubles the space». Reusar los archivos es rápido, y si alguien limpia los de la tabla de origen, «the
new table will also be affected». Mientras convivan, hay que apagar esa limpieza en el origen.

El [catálogo](../Tablas-abiertas/catalogo-de-tablas.md) suma otro riesgo. Registrar los mismos metadatos
en dos catálogos «can lead to missing updates, loss of data, and table corruption». Se registra en el
nuevo solo cuando la tabla ya no está en el anterior, o como parte de moverla.

### La migración que no termina

Lo típico es quedarse con las dos plataformas, porque la parte difícil nunca se mueve (lectura de la
base). Se diagnostica con una lista de lo que queda, con dueño y fecha. Si a la vez
se corrigen cálculos, las diferencias no se pueden explicar: primero se iguala y después se corrige.

## Segunda mitad: volver a un estado bueno después de una falla

Hay tres formas:

- **Volver a una versión** de la tabla, si los datos están mal y la versión buena existe. Es rápido y
  vence con la retención.
- **Restaurar una copia** guardada en otro lado, si se perdió el almacenamiento, la cuenta o el
  catálogo. Con rutas absolutas en los metadatos, Iceberg pide reescribirlas antes de registrar una
  tabla en otra ubicación.
- **[Reprocesar](../Pipelines/reproceso-de-datos.md)** desde la fuente, si el cálculo estuvo mal
  durante mucho tiempo y la fuente todavía tiene los datos.

### Las versiones de una tabla vencen y no son un respaldo

Un snapshot se puede recuperar mientras existan sus metadatos **y** sus archivos. Son dos retenciones y
manda la más corta. En Delta Lake, otro formato, los plazos por defecto son distintos, y el historial
puede listar una versión cuyos archivos ya se borraron. La documentación de Databricks lo dice: «Don't use
table history as a long-term backup solution». Los plazos vigentes van en la ficha de [formatos y
catálogos](../Tablas-abiertas/formatos-de-tabla-y-catalogos.md).

La versión tampoco protege de quien borra el depósito entero. En el incidente de UniSuper de 2024,
un proveedor de nube borró por error la nube privada de un cliente; ayudaron los respaldos en otro
servicio y el software de terceros. En el de GitLab de 2017, «both finding and using backups failed
completely»: el respaldo fallaba en silencio y los avisos no llegaban. Ninguno era una plataforma
analítica; la lección se traslada (inferencia): una copia fuera del alcance de la misma orden de
borrado, y una restauración ensayada.

### Volver la tabla no vuelve al que la escribe

Una carga continua guarda su posición de lectura, el offset, en el
[grupo de consumidores](../Eventos/grupo-de-consumidores.md) o en su
[estado](../Eventos/estado-y-checkpoints.md). La tabla guarda otra cosa: sus datos. Si se mueve uno
solo, dejan de coincidir.

En un modelo de juguete hay 1.000 eventos y la carga confirmó en 300, 600 y 900. Se descubre
que lo posterior a 300 está mal, se arregla el código y se reanuda:

| Qué se vuelve atrás | Filas al final | Faltan | Duplicadas |
|---|---|---|---|
| Solo la tabla, a 300 | 400 | 600 | 0 |
| Solo el offset, a 300 | 1.600 | 0 | 600 |
| Los dos, a 300 | 1.000 | 0 | 0 |
| Los dos, pero el log guarda desde 450 | 850 | 150 | 0 |

El modelo supone una carga que solo agrega filas y confía en el offset. El documento de diseño de un
conector de Kafka hacia Iceberg cuenta que volver la tabla a un snapshot viejo también retrocede unas
posiciones internas que guarda en ella. Por eso el conector podría volver a confirmar los archivos
revertidos, y las posiciones del tópico fuente se corrigen aparte. El documento dice, de la
versión que describe: «For now, it is up to the user to manage how to proceed».

Con varias tablas, cada una versiona sola, y revertirlas a la misma hora puede mezclar
estados de cargas distintas (lectura de la base). La mezcla aparece también sin revertir nada: según los
autores de LakeVilla, un preprint, con transacciones multitabla en curso un lector puede ver una
«inconsistent combination of table versions». Y quien lee los cambios de la tabla se entera: en Delta,
restaurar «might result in duplicate data for downstream workloads».

### Una secuencia para volver a un corte coherente

> [!WARNING]
> **Inferencia de esta base, sin probar en un sistema real.** Los pasos unen documentación de cada pieza:
> ninguna fuente leída trata tablas, catálogo y posiciones como una unidad. Hay que ensayarlos, con los
> conectores propios, antes de usarlos como runbook.

1. **Frená los escritores y la limpieza.** Un mantenimiento en curso puede borrar la versión buena.
2. **Anotá el estado.** Por tabla: versión vigente, última buena y cuándo vence. Por carga: offsets y
   checkpoint. Por tópico: desde qué offset retiene.
3. **Elegí el corte.** El último punto en que todas las tablas afectadas estaban bien, y del que hay
   posición guardada.
4. **Comprobá que el log alcanza** desde ese corte. Si no, planeá reprocesar desde otra fuente lo que
   falta.
5. **Guardá el estado malo** en otra ubicación, para investigar y para poder deshacer.
6. **Volvé cada tabla** a su versión del corte, a través del catálogo.
7. **Volvé la posición** de cada carga al mismo corte: desde un estado guardado o moviendo los offsets.
   En Kafka, las herramientas piden que los consumidores estén inactivos.
8. **Revisá lo que el conector guarda por su cuenta** y lo que leyeron los consumidores de esas
   tablas.
9. **Aplicá la [lista de supresiones](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/restaurar-sin-resucitar-borrados.md)** antes
   de abrir tráfico: el corte trae de vuelta a las personas que se borraron después.
10. **Reanudá una carga** y compará conteos y duplicados con la fuente, por partición. Después, el resto.
11. **Medí cuánto tardó** y cuánto se perdió, contra el RTO (tiempo de vuelta) y el RPO (pérdida
    tolerada) de los [requisitos](requisitos-de-una-plataforma.md).

Si la escritura es idempotente, es decir, si repetirla da el mismo resultado, el paso 7 admite
retroceder de más sin dejar duplicados.

### Replicar no es respaldar

La replicación se confunde con el respaldo, pero copia también los borrados, como explica
[replicación](../../Arquitectura/Sistemas-distribuidos/replicacion.md). Una base con un solo
[registro de escrituras](../../Bases-de-datos/Interior-del-motor/registro-de-escrituras.md) es el
contraste útil: volver a un punto mueve todas sus tablas juntas. El análisis posterior es
un [postmortem sin culpa](../../DevOps/Cultura-y-medicion/postmortem-sin-culpa.md).

> [!NOTE]
> Sin fuente todavía: un postmortem de una plataforma analítica, y un caso de migración que cuente
> cómo volvió atrás.
