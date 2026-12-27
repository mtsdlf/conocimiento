---
resumen: >-
  Un commit concurrente ocurre cuando dos escritores preparan cambios sobre la misma versión de una
  tabla: solo uno puede publicar la siguiente, y el otro tiene que comprobar si su cambio todavía vale
  antes de reintentar.
estado: vigente
estabilidad: semi
fuentes:
  - "Apache Iceberg, Table Spec, Optimistic Concurrency y Commit Conflict Resolution and Retry: https://iceberg.apache.org/spec/"
  - "Delta Lake, Concurrency control: https://docs.delta.io/concurrency-control/"
  - "Delta Lake, Storage configuration: https://docs.delta.io/delta-storage/"
  - "Armbrust y otros, Delta Lake (VLDB 2020), secciones 1 a 3; autores de Databricks: https://www.vldb.org/pvldb/vol13/p3411-armbrust.pdf"
  - "Apache Iceberg, BaseRewriteFiles.java, validación de borrados nuevos: https://github.com/apache/iceberg/blob/main/core/src/main/java/org/apache/iceberg/BaseRewriteFiles.java"
  - "Jack Vanlightly, Apache Iceberg's Consistency Model, partes 2 y 3 (2024), pasajes citados: https://jack-vanlightly.com/analyses/2024/8/5/apache-icebergs-consistency-model-part-2 y https://jack-vanlightly.com/analyses/2024/8/6/apache-icebergs-consistency-model-part-3"
  - "AWS, Manage concurrent write conflicts in Apache Iceberg, pasajes: https://aws.amazon.com/blogs/big-data/manage-concurrent-write-conflicts-in-apache-iceberg-on-the-aws-glue-data-catalog/"
  - "Apache Iceberg, PR 2328 (2021) e issues 4686 (2022) y 18902 (nov. 2026): https://github.com/apache/iceberg/pull/2328, https://github.com/apache/iceberg/issues/4686 y https://github.com/apache/iceberg/issues/18902"
  - "Jain y otros (CIDR 2023), secciones 1 a 3.2; con coautores de Databricks: https://www.cidrdb.org/cidr2023/papers/p92-jain.pdf"
  - "Ingenieria-de-datos/.investigacion/tablas-abiertas.md (sección 4)"
aliases: [control optimista de tablas, optimistic concurrency control, OCC, conflicto de commit, commit conflict, escritores concurrentes]
creado: 2026-12-26
revisado: 2026-12-27
---

# Commit concurrente

Un commit concurrente ocurre cuando dos escritores preparan cambios sobre la misma versión de una
tabla: solo uno puede publicar la siguiente, y el otro tiene que comprobar si su cambio todavía vale
antes de reintentar.

Pasa más seguido de lo que parece: la carga de cada hora coincide con la compactación, que junta archivos
chicos en otros grandes, o un reproceso corre mientras entran datos nuevos. Un commit es la publicación
de una versión nueva, como explica [formato de tabla](formato-de-tabla.md).

## Preparar sin permiso y competir al final

Los formatos de tabla, como Apache Iceberg y Delta Lake, usan control optimista: nadie bloquea la tabla
para escribir. Es el mismo patrón que el [bloqueo optimista por
versión](../../Bases-de-datos/Transacciones/concurrencia.md) de una base:

1. El escritor lee la versión vigente, por ejemplo la 7.
2. Sube sus archivos de datos. Puede tardar una hora; nadie los ve.
3. Pide publicar la 8 con la condición «si la vigente sigue siendo la 7».
4. Si la condición se cumple, terminó. Si no, alguien publicó antes: lee la versión nueva, comprueba
   si su cambio sigue siendo válido y vuelve al paso 3.

El paso 3 tiene que ser atómico. Lo hace un [catálogo](catalogo-de-tablas.md) que cambia una referencia,
o una [escritura condicional](almacenamiento-de-objetos.md) que crea el archivo de la próxima versión
solo si no existe.

Este programa imita el segundo caso. El modo `"x"` de Python crea un archivo y falla si ya está:

```python
import json, os, tempfile
log = tempfile.mkdtemp()

def confirmar(version, archivos):
    with open(f"{log}/{version:05d}.json", "x") as f:   # "x": falla si ya existe
        json.dump(archivos, f)

def agregar(leida, archivos):
    version = leida + 1
    while True:
        try:
            confirmar(version, archivos)
            return version
        except FileExistsError:                          # otro ganó: probar la siguiente
            version += 1

confirmar(7, ["a.parquet"])
print(agregar(7, ["b.parquet"]))   # 8: A leyó la versión 7
print(agregar(7, ["c.parquet"]))   # 9: B también había leído la 7
```

B perdió la 8, publicó la 9 y no tuvo que volver a escribir `c.parquet` (ejecutado el 2026-12-26). El
bucle vale solo para agregar filas. Cualquier otra operación necesita una comprobación antes de probar
la versión siguiente.

## Perder la carrera no es lo mismo que chocar

Hay dos fallas con nombres parecidos y tratamientos opuestos:

- **Perder la carrera.** Otro publicó primero, pero los dos cambios son compatibles. Se rehacen los
  metadatos sobre la versión nueva y se reintenta. Los datos ya subidos se reusan. La biblioteca lo hace
  sola.
- **Conflicto de datos.** Lo que publicó el otro invalida lo que se calculó. Reintentar solo el commit
  dejaría un resultado equivocado: hay que volver a leer y calcular, y eso lo decide la aplicación.

Qué se comprueba depende de la operación. La especificación de Iceberg lo fija así:

| Operación | Qué tiene que seguir siendo cierto para reintentar |
|---|---|
| Agregar filas | nada: siempre se puede aplicar, salvo que la tabla declare restricciones |
| Compactar | los archivos que reemplaza siguen en la tabla |
| Borrar archivos concretos | esos archivos siguen en la tabla |
| Cambiar el esquema o las particiones | el esquema no cambió desde la versión base |

Por ejemplo, una compactación reemplaza A, B y C por D. Mientras corre, un borrado reescribe B como B2.
Si la compactación publicara igual, D traería de vuelta las filas borradas de B. La comprobación lo ve,
porque B ya no está, y la compactación falla. Se pierde ese trabajo y ningún dato (ejemplo propio).

Eso vale si el borrado reescribe el archivo. Si solo [anota las filas borradas](cambios-por-fila.md), B
sigue en la tabla y la comprobación no alcanza: hay que mirar también que no haya borrados nuevos sobre A,
B o C. La biblioteca Java de Iceberg lo hace.

En Delta, dos inserciones no chocan, ni una inserción con una compactación. Las modificaciones pueden
chocar con inserciones, entre sí y con la compactación. También pueden chocar dos compactaciones. Cuando
hay un choque, la escritura «fails with a concurrent modification exception rather than corrupting the
table».

## El aislamiento depende de lo que el motor comprueba

Rechazar escrituras de más frena el trabajo y rechazar de menos deja pasar errores. Cuánto se comprueba
define el [nivel de aislamiento](../../Bases-de-datos/Transacciones/nivel-de-aislamiento.md). En Iceberg
quien escribe elige qué validar, así que la garantía depende también del motor.

> [!IMPORTANT]
> **¿Alcanza con que valide el motor?** La especificación deja esa decisión a quien escribe. Vanlightly
> modeló el protocolo en 2024, encontró una anomalía en un caso de cambios por fila y concluyó que ese
> reparto «is a little risky». Su modelo no cubre borrados por igualdad, particiones ni filtros de
> conflicto. Es el análisis de un practicante independiente, no un fallo confirmado en cada motor.

## Cuando no se sabe si el commit entró

La falla más peligrosa es quedarse sin respuesta. El escritor manda el commit, la red se corta y no hay
forma inmediata de saber si entró.

- **Si supone que falló y borra sus archivos**, y el commit había entrado, la tabla nombra archivos que
  ya no existen. Pasó en Iceberg: el cambio que lo corrigió, de 2021, describe que tratar toda falla como
  definitiva «can lead to an unstable/corrupt table».
- **Si supone que falló y repite la carga**, los datos quedan dos veces. Un reporte de noviembre de 2026,
  sin confirmar por esta base, describe eso con un catálogo remoto. La tabla no lo impide: agregar dos
  veces las mismas filas es válido, porque Iceberg no aplica claves primarias.

La salida es la misma que con un cobro: identificar la operación. Un catálogo puede aceptar una
[clave de idempotencia](../../Arquitectura/Sistemas-distribuidos/clave-de-idempotencia.md), y Delta deja
grabar en el commit un identificador de aplicación con su número de versión. Si no hay nada de eso, la
carga tiene que poder repetirse sin duplicar, como explica
[reproceso de datos](../Pipelines/reproceso-de-datos.md). Antes de repetir a mano, mirá en la historia de
la tabla si está el snapshot, es decir, la versión que se quiso publicar.

## Cómo bajar los choques

1. **Separá por partición.** Dos trabajos que tocan días distintos no comparten archivos.
2. **Escribí el filtro en la operación.** No alcanza con que los datos sean de un solo día: la condición
   del `MERGE` tiene que decirlo, para que el motor sepa que no leyó el resto. La documentación de Delta
   pide las dos cosas.
3. **Compactá donde nadie escribe**, por ejemplo los días ya cerrados. Si no hay días cerrados, en
   [tandas chicas](mantenimiento-de-tablas.md).
4. **Juntá commits.** Uno por minuto con todo compite menos que sesenta por segundo.
5. **Si todos modifican lo mismo, poné un solo escritor.** Una cola delante de la tabla cuesta menos que
   recalcular choques (lectura de la base).

## Qué se paga por no bloquear

Leer no frena a escribir y un proceso muerto no deja la tabla trabada. A cambio se pierde trabajo cuando
hay choques: una operación de una hora puede fallar en el último segundo.

También hay un techo de ritmo, porque los commits de una tabla van de a uno. El paper de Delta habla de
«several transactions per second», con latencias de 2020. Y la transacción suele abarcar una sola tabla;
publicar varias juntas depende del catálogo.

> [!WARNING]
> **Qué sostiene la exclusión depende del almacenamiento y de las versiones.** Sin escritura condicional
> hace falta un servicio de bloqueo aparte. Que el almacén la ofrezca no alcanza: el formato y sus
> bibliotecas tienen que usarla. La documentación de Delta advierte que escribir en S3 desde varios procesos
> coordinadores sin esa protección «can lead to data loss». Verificá tus versiones en la
> [ficha](formatos-de-tabla-y-catalogos.md) antes de sumar un segundo escritor.

## Diagnosticar un commit que falla

| Lo que ves | Qué suele ser | Qué hacer |
|---|---|---|
| Reintentos que terminan entrando | carrera normal | nada; si crecen, juntar commits |
| Se agotan los reintentos | demasiados escritores sobre la tabla | bajar la frecuencia o serializar |
| Conflicto de datos siempre a la misma hora | choca con compactación u otra carga | separar horarios o particiones |
| Filas duplicadas después de un corte de red | se repitió un commit que había entrado | revisar la historia y volver idempotente la carga |
| Falta un archivo que la tabla nombra | lo borró una limpieza o un escritor que creyó fallar | ver [mantenimiento de tablas](mantenimiento-de-tablas.md) |

La tabla es lectura de la base a partir de los mecanismos anteriores. La parte 2 de Vanlightly recorre qué
valida cada operación, y la documentación de Delta trae la matriz de conflictos con sus excepciones.
