---
resumen: >-
  Reprocesar es volver a calcular un período ya cargado, porque cambió la lógica o el dato de origen, y
  reemplazar el resultado viejo por el nuevo sin duplicar filas ni mostrar un estado a medias a quien lee.
estado: vigente
estabilidad: estable
fuentes:
  - "Maxime Beauchemin, Functional Data Engineering (leído en la copia de web.archive.org): https://maximebeauchemin.medium.com/functional-data-engineering-a-modern-paradigm-for-batch-data-processing-2327ec32c42a"
  - "Apache Airflow, Best Practices: https://airflow.apache.org/docs/apache-airflow/stable/best-practices.html"
  - "Apache Airflow, Backfill: https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html"
  - "Apache Iceberg, Branching and Tagging, sección Audit Branch: https://iceberg.apache.org/docs/latest/branching/"
  - "Apache Iceberg, Spark Writes, pasajes: https://iceberg.apache.org/docs/latest/spark-writes/"
  - "Apache Iceberg, código de UpdateSnapshotReferencesOperation, chequeo del avance de rama: https://github.com/apache/iceberg/blob/main/core/src/main/java/org/apache/iceberg/UpdateSnapshotReferencesOperation.java"
  - "Delta Lake, Table batch reads and writes, sección replaceWhere: https://docs.delta.io/latest/delta-batch.html"
  - "Apache Spark, Configuration, partitionOverwriteMode: https://spark.apache.org/docs/latest/configuration.html"
  - "lakeFS, Write-Audit-Publish (parte interesada): https://lakefs.io/blog/data-engineering-patterns-write-audit-publish/"
  - "ONS, Guide to statistical revisions: https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/revisions/guidetostatisticalrevisions"
  - "Ingenieria-de-datos/.investigacion/pipelines.md (sección 2)"
aliases: [backfill, reprocesamiento, recálculo histórico, carga idempotente, idempotencia de cargas, write-audit-publish, WAP]
creado: 2026-12-26
revisado: 2026-12-27
---

# Reproceso de datos

Reprocesar es volver a calcular un período ya cargado, porque cambió la lógica o el dato de origen, y
reemplazar el resultado viejo por el nuevo sin duplicar filas ni mostrar un estado a medias a quien lee.

Para rehacer tres meses sin duplicar ni romper a los lectores: calculá los días en una tabla que
nadie lee, compará contra lo publicado y reemplazá el rango entero en un solo commit.

## Tres formas de escribir y qué pasa al repetirlas

Una escritura es *idempotente* si repetirla deja el mismo resultado que hacerla una vez. Hace falta
siempre, porque el orquestador reintenta solo. El 14 de septiembre tiene tres pedidos: A por 100, B por
50 y C por 30. La lógica corregida cobra B a 45 y descarta C, que era una prueba. El resultado correcto
son 2 filas y 145.

| Cómo se escribe el resultado nuevo | Qué queda | Por qué |
|---|---|---|
| Agregar las filas | 5 filas, 325 | lo viejo sigue ahí |
| Fusionar por pedido, dos veces | 3 filas, 175 | se puede repetir, pero C no se va |
| Reemplazar el día, dos veces | 2 filas, 145 | se borra el día y se escribe entero |

Los valores salen de correr los tres casos en SQLite. Fusionar es actualizar la fila si su clave existe e
insertarla si no; en SQL se escribe `MERGE` o `UPSERT`, según la base.

**Reemplazar el período** es la forma segura cuando la lógica puede dejar de producir filas. Beauchemin
la pone como regla: «A pure task should always fully overwrite a partition as its output». Una
*partición* es acá el trozo de tabla que corresponde a un período, y conviene que cada corrida escriba
exactamente uno. Sin particiones físicas, se borra y se inserta en la misma transacción:

```sql
BEGIN;
DELETE FROM ventas WHERE dia = '2026-09-14';
INSERT INTO ventas SELECT * FROM ventas_calculadas WHERE dia = '2026-09-14';
COMMIT;
```

**Fusionar por clave** sirve cuando llegan cambios sueltos de cualquier fecha, como en una
[carga incremental](carga-incremental.md). Si se reprocesa con fusión, hay que borrar aparte lo que ya
no se produce.

> [!IMPORTANT]
> Las fuentes no coinciden en el método por defecto. Beauchemin reemplaza particiones. Airflow, un
> orquestador, recomienda cambiar `INSERT` por `UPSERT`. Iceberg, un formato de tabla, recomienda `MERGE
> INTO` antes que `INSERT OVERWRITE` dinámico, porque el alcance de este último cambia si cambia el
> particionado. Lo que decide es si el alcance queda escrito y si las filas sobrantes se van (lectura de la
> base).

La [clave de idempotencia](../../Arquitectura/Sistemas-distribuidos/clave-de-idempotencia.md) de una API
persigue lo mismo por otro camino: recuerda que la operación ya se hizo y devuelve la respuesta guardada.
Una carga que reemplaza un período rehace el trabajo y pisa el resultado; por eso también corrige.

## La fecha lógica hace repetible la corrida

La tarea recibe el período como parámetro: la *fecha lógica*. Si adentro usa «ahora», reprocesar
septiembre en diciembre calcula diciembre. Airflow lo prohíbe para el cálculo: `now()` «should never be
used inside a task». Conviene mirar cómo la define cada herramienta: un horario diario puede dar el día
que terminó o solo la hora de disparo. El caso de Airflow está en la [ficha de
herramientas](../../Datos/Ingesta-y-transformacion/herramientas-de-pipeline.md).

Repetir también exige las mismas entradas. Tres cosas cambian el resultado sin que cambie el código:

- **Dimensiones de hoy.** Si el cliente cambió de categoría en noviembre, septiembre se recalcula con la
  categoría nueva. Hace falta la versión de entonces, como en el [modelado
  dimensional](../../Datos/Modelado-y-almacenamiento/modelado-dimensional.md).
- **Reglas con vigencia.** Un impuesto que cambió el 1 de octubre va en el código con su fecha.
- **Orden no definido.** «El primer valor» de un grupo puede variar entre corridas si nadie fija el orden.

## Rehacer tres meses sin que nadie lo note

Son 91 días, del 1 de septiembre al 30 de noviembre. Los pasos son síntesis de la base sobre las fuentes.

1. **Fijá el alcance.** Anotá qué cambió, el rango y las tablas que se alimentan de esta, con el
   [linaje](../../Datos/Gobierno-y-calidad/metadatos-y-linaje.md). Comprobá que el dato crudo de esos
   meses todavía exista.
2. **Congelá código y entradas.** Usá una versión etiquetada de la lógica y, si la tabla de origen guarda
   versiones, leé siempre la misma.
3. **Probá un día.** Corré el 14 de septiembre dos veces en la tabla paralela. Si la segunda cambia algo,
   la tarea no es idempotente: frená acá.
4. **Calculá aparte.** Escribí los 91 días en `ventas_reproceso`, un día por corrida. Los lectores siguen
   en `ventas`.
5. **Limitá la concurrencia.** A 6 minutos por día, de a uno son 546 minutos; de a cuatro, 138. Subí
   mientras la carga diaria no se atrase. Si un día usa el resultado del anterior, no se puede paralelizar.
6. **Compará antes de publicar.** Listá los días cuyo total cambió y explicá cada diferencia:

   ```sql
   SELECT dia, SUM(antes), SUM(ahora) FROM (
     SELECT dia, importe AS antes, 0 AS ahora FROM ventas
     WHERE dia BETWEEN '2026-09-01' AND '2026-11-30'
     UNION ALL SELECT dia, 0, importe FROM ventas_reproceso) t
   GROUP BY dia HAVING SUM(antes) <> SUM(ahora);
   ```

   Compará también la cantidad de filas y que estén los 91 días.
7. **Publicá el rango en un solo commit.** Borrá el rango de `ventas` e insertá el de `ventas_reproceso` en
   una transacción, o usá el reemplazo por condición de tu [formato de
   tabla](../Tablas-abiertas/formato-de-tabla.md). Si la tabla se lee por versiones, quien ya estaba leyendo
   termina con la anterior y quien empieza después ve la nueva. Diciembre no se toca.
8. **Seguí aguas abajo, en orden.** Si una tabla que se alimenta de `ventas` filtra por marca de
   avance, no se entera de que cambió septiembre. Si lee los cambios de la tabla, recibe el borrado y el
   alta, y puede duplicar. Reprocesá el mismo rango en cada una.
9. **Avisá y dejá la vuelta atrás.** Contá qué cambió y conservá la versión anterior hasta que los
   consumidores confirmen.

Mientras tanto, la carga diaria puede seguir si no escribe en el rango. Si rehace los últimos días por los
tardíos, pausá esa parte o recalculá esos días justo antes del paso 7. Dos escritores sobre el mismo rango
chocan o se pisan, según las reglas de [commit concurrente](../Tablas-abiertas/commit-concurrente.md).

## Escribir, auditar y publicar

Los pasos 4, 6 y 7 forman un patrón con nombre: *write-audit-publish*. lakeFS lo compara
con un despliegue blue-green: se prepara la versión nueva al lado y se cambia el puntero.

Algunos formatos lo resuelven con una rama de la tabla en lugar de una tabla paralela. En Iceberg se
escribe en una rama de auditoría y después se avanza la principal hasta ella. El avance exige que la
principal no se haya movido: el código falla con «Cannot fast-forward» si su versión actual no es
antepasada de la rama. Si la carga diaria escribe mientras dura el reproceso, la rama ya no puede avanzar.
Por eso, para rangos largos conviene la tabla paralela y el reemplazo del rango (lectura de la base).

El commit atómico es por tabla. Si dos tablas tienen que cambiar juntas, hace falta un
[catálogo](../Tablas-abiertas/catalogo-de-tablas.md) que confirme varias o vistas que se cambien a la vez.
Tampoco cubre lo que ya salió de la plataforma, como planillas exportadas o correos.

## Cómo sale mal

- **El reemplazo borra de más.** El modo *estático* elimina todas las particiones que cumplen la
  especificación. Sin filtro, es la tabla entera. Qué modo trae cada motor está en la [ficha de
  motores](../Procesamiento/motores-de-procesamiento.md).
- **El reemplazo borra de menos.** El modo *dinámico* toca solo las particiones que reciben datos. Un día que
  ahora da cero filas conserva las viejas. Un reemplazo con la condición escrita evita los dos casos.
- **El reproceso ahoga la producción.** Airflow aclara que, ya en marcha, esas corridas no tienen menor
  prioridad. Su límite de corridas simultáneas es el control principal.
- **El lector largo se queda sin archivos.** Si la limpieza borra la versión vieja mientras alguien la lee, su
  consulta falla. Ajustá la retención en [mantenimiento de
  tablas](../Tablas-abiertas/mantenimiento-de-tablas.md).

## Contar que un número cambió

La oficina de estadística británica (ONS) separa dos casos. Una *revisión* mejora una cifra con más datos o
mejores métodos; una *corrección* arregla un error. El aviso debería decir cuál es, qué período, cuánto
cambió, por qué y desde cuándo (lectura de la base).

> [!NOTE]
> Sin fuente todavía: cómo comunican revisiones las empresas; ONS es estadística pública.

También hay que decidir a qué período pertenece un dato tardío. Beauchemin parte por hora de recepción: los
períodos cerrados no cambian, pero filtrar por fecha del hecho lee más. Partir por fecha del hecho facilita la
consulta y obliga a reabrir días.

## Cuándo no reprocesar

Si la diferencia no cambia ninguna decisión, alcanza con aplicar la lógica desde hoy y dejar el corte
anotado. Si el dato crudo ya no existe, no se puede reprocesar: la opción depende de haberlo conservado
(lectura de la base).
