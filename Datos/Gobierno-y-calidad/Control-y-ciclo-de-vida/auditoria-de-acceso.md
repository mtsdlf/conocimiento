---
resumen: >-
  La auditoría de acceso deja un registro de quién leyó qué dato, cuándo y para qué, guardado donde el
  auditado no pueda cambiarlo, y alguien que lo revise.
estado: vigente
estabilidad: semi
fuentes:
  - "NIST SP 800-53 r5, controles AU-3, AU-8, AU-9 y AU-11: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf"
  - "NIST SP 800-92 (2006), pasajes: https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf"
  - "pgAudit, README, sección Caveats: https://github.com/pgaudit/pgaudit"
  - "PostgreSQL, Error Reporting and Logging, pasajes: https://www.postgresql.org/docs/current/runtime-config-logging.html"
  - "Snowflake, ACCESS_HISTORY, notas de uso: https://docs.snowflake.com/en/sql-reference/account-usage/access_history"
  - "AWS CloudTrail, data events, y S3 server access logs, pasajes: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html y https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerLogs.html"
  - "Fabbri y LeFevre, Explanation-Based Auditing (PVLDB 5, 2011), pasajes: http://vldb.org/pvldb/vol5/p001_danielfabbri_vldb2012.pdf"
  - "FTC, comunicado sobre Uber (2017): https://www.ftc.gov/news-events/news/press-releases/2017/08/uber-settles-ftc-allegations-it-made-deceptive-privacy-data-security-claims"
  - "Fiscalía de Nueva York, comunicado sobre Uber (2016): https://ag.ny.gov/press-release/2016/ag-schneiderman-announces-settlement-uber-enhance-rider-privacy"
  - "AAIP, Resolución 47/2018 (medidas recomendadas), pasajes: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-47-2018-312662/texto"
  - "Ley 25.326, art. 9, Infoleg: https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/norma.htm"
  - "Datos/.investigacion/acceso-y-auditoria.md (sección 3)"
  - "Datos/.investigacion/simulaciones-gobierno-acceso.md (el registro y los intentos de saltearlo)"
aliases: [audit log, registro de acceso, log de auditoría, access log, trazabilidad de accesos, quién vio el dato, pgaudit, access history]
creado: 2026-12-26
revisado: 2026-12-27
---

# Auditoría de acceso

La auditoría de acceso deja un registro de quién leyó qué dato, cuándo y para qué, guardado donde el
auditado no pueda cambiarlo, y alguien que lo revise.

Una empleada pregunta quién vio su sueldo. La base sabe quién **puede** verlo. Quién lo vio es otra cosa, y si no se
anotó en ese momento no hay forma de averiguarlo después.

## Lo que tiene que decir cada línea

El control AU-3 de NIST pide seis cosas: qué pasó, cuándo, dónde, desde qué origen, con qué resultado y la identidad de los
involucrados. Para una lectura de datos, eso se traduce así (lectura de la base):

| Campo | Ejemplo | Sin él |
|---|---|---|
| Persona, no solo la cuenta | `ana` | todo lo hizo `servicio_bi` |
| Tabla e identificador | `empleados`, 3 | se sabe que consultó, no a quién vio |
| Finalidad y ticket | `reclamo`, `T-812` | no se distingue trabajo de curiosidad |
| Resultado y cantidad de filas | `entregado`, 1 | los rechazos no se ven |
| Hora con zona | `02:30:17 UTC` | no se puede ordenar con otros sistemas |

La cantidad de filas separa mirar una ficha de llevarse la tabla.

## Una función que entrega el dato y lo anota

En PostgreSQL, Ana no tiene permiso sobre la tabla. Solo puede ejecutar esta función, que corre con los permisos del
rol dueño de la tabla:

```sql
CREATE FUNCTION ver_empleado(p_id int, p_finalidad text, p_ticket text)
RETURNS SETOF empleados
LANGUAGE plpgsql SECURITY DEFINER SET search_path = pg_catalog, pg_temp
AS $$
DECLARE filas int;
BEGIN
  IF p_finalidad IS NULL OR p_finalidad NOT IN ('liquidacion', 'reclamo')
     OR coalesce(p_ticket, '') = '' THEN
    RAISE LOG 'ACCESO %', jsonb_build_object('persona', session_user,
      'tabla', 'empleados', 'id', p_id, 'finalidad', p_finalidad,
      'ticket', p_ticket, 'resultado', 'rechazado');
    RAISE EXCEPTION 'falta una finalidad válida o el ticket';
  END IF;
  RETURN QUERY SELECT * FROM public.empleados e WHERE e.id = p_id;
  GET DIAGNOSTICS filas = ROW_COUNT;
  RAISE LOG 'ACCESO %', jsonb_build_object('persona', session_user,
    'tabla', 'empleados', 'id', p_id, 'finalidad', p_finalidad,
    'ticket', p_ticket, 'resultado', 'entregado', 'filas', filas);
END $$;
REVOKE EXECUTE ON FUNCTION ver_empleado FROM PUBLIC;
GRANT EXECUTE ON FUNCTION ver_empleado TO ana;
```

La línea va al log del servidor, y de ahí a otro sistema. La pregunta «¿quién vio al empleado 3 y para qué?» se contesta
filtrando por `id` (falta en la muestra la línea del tercer intento de abajo):

```text
02:30:17.465 UTC  ana   reclamo      "T-812"       entregado
02:30:17.467 UTC  ana   curiosidad   "T-1"         rechazado
02:30:17.472 UTC  ana   reclamo      "lo que sea"  entregado
02:30:17.713 UTC  beto  reclamo      "T-5"         entregado  <- FALSA: la escribió ana
```

`session_user` es la cuenta con que se abrió la conexión. Si todos entran con la misma, el registro dice siempre lo mismo,
y hace falta un rol de base por persona, como en [identidad delegada](../../../IA/Agentes/identidad-delegada.md). Pasar el
nombre en una variable de sesión no lo arregla: `session_user` no cambia.

## Cuatro intentos de leer sin dejar rastro

Se probó en PostgreSQL 18.4. El orden importa: el primero rompe el diseño más común.

1. **Anotar en una tabla y deshacer.** Una versión anterior hacía `INSERT` en `registro_acceso`. Ana abrió una transacción, leyó el sueldo y ejecutó `ROLLBACK`. Vio el dato y la tabla quedó con cero filas. La línea del log no pertenece a la transacción y sobrevivió.
2. **Apagar el registro.** `SET log_min_messages` y `SET ROLE` al dueño dieron error de permisos.
3. **Meter un salto de línea en el ticket** para fabricar una línea falsa. El JSON lo escapó.
4. **Escribir una línea falsa directamente.** Este **pasa**: cualquier usuario puede emitir un mensaje de log, y Ana dejó uno que acusa a Beto. Se detecta porque el servidor antepone la cuenta real a cada línea (`%u` en `log_line_prefix`). El análisis tiene que comparar esa cuenta con la del JSON, y nunca confiar solo en la segunda.

Otro pasa siempre: «lo que sea» fue aceptado como ticket. La función exige un motivo, no uno verdadero. Eso se comprueba
después, cruzando con el sistema de tickets.

## Lo que nunca queda anotado

Este registro solo ve la puerta que vigila. En la prueba, el administrador leyó la tabla directamente y no dejó ninguna línea.
Tampoco se ve:

- **Al superusuario.** pgAudit, la extensión que registra sentencias sin escribir una función por tabla, lo dice de sí misma: «It is not possible to reliably audit superusers with pgAudit».
- **La lectura directa de archivos.** Con una credencial temporal, el [catálogo](../../../Ingenieria-de-datos/Tablas-abiertas/catalogo-de-tablas.md) sabe que la entregó. Qué se leyó lo sabe el almacenamiento, si se activó su registro. En AWS, los eventos de lectura de objetos no se registran por defecto.
- **La vida posterior del dato.** Una planilla reenviada, un extracto, una caché, una foto de la pantalla.
- **Qué filas salieron.** El texto de una consulta dice qué se pidió. Para saber qué devolvió hace falta el estado de la tabla en ese momento, o anotar los identificadores.
- **Lo que se perdió.** pgAudit aclara que es «best-effort»: con el disco del log lleno puede confirmarse una operación sin su línea. El registro por función usa el mismo log y tiene el mismo límite (lectura de la base).

También hay huecos por producto. El historial de accesos de Snowflake no incluye las consultas fallidas, que son la huella de
quien prueba errores para [deducir un valor oculto](control-de-acceso-a-datos.md). Están en otra vista.

La pregunta para cualquier herramienta es qué no registra. Suele estar en las notas de uso, y los valores por defecto están
en la [ficha](herramientas-de-gobierno-de-datos.md).

## Que el auditado no lo pueda cambiar

- **Otro sistema.** NIST propone guardar los registros en un sistema distinto del auditado (AU-9). El administrador de la base no debería administrar también su registro. Es la misma razón para mandar los logs de un nodo afuera del nodo.
- **Escritura única.** Algunos almacenamientos de objetos impiden borrar o pisar una versión hasta que vence su plazo, incluso a la cuenta raíz. El plazo se decide antes de activarlo, porque en el modo más estricto no se puede acortar, tampoco para cumplir un borrado.
- **Resúmenes criptográficos.** Un hash muestra que el archivo cambió solo si el hash está guardado en un lugar protegido. Si no, se recalcula.
- **Relojes sincronizados y en UTC.** Con dos relojes corridos, una secuencia se puede leer al revés.

## El registro también es un dato personal

Dice qué hizo Ana y a quién miró. Además puede copiar lo que se quería proteger: el manual de PostgreSQL avisa que las
sentencias registradas «might reveal sensitive data and even contain plaintext passwords». En la prueba, el log guardó también
la sentencia completa del intento con el salto de línea.

Por eso lleva identificadores internos en lugar de nombres o documentos, tiene plazo propio y su lectura también se registra.
Cómo convive con el pedido de borrar a una persona está en [retención y borrado](retencion-y-borrado.md).

> [!NOTE]
> Información general, no asesoramiento; Argentina, al 2026-12-26. El art. 9 de la Ley 25.326 pide medidas «que permitan
> detectar desviaciones, intencionales o no, de información». La Resolución AAIP 47/2018 menciona registro y trazabilidad
> entre sus medidas **recomendadas**. Sin fuente todavía: un plazo legal para conservar registros de acceso.

## Registrar sin mirar

Según la FTC, la autoridad de consumo de Estados Unidos, Uber armó en diciembre de 2014 un sistema para vigilar el acceso
interno a datos de pasajeros, «but the company stopped using it less than a year after it was put in place». La fiscalía
de Nueva York había abierto otra investigación tras denuncias públicas. En una, una periodista contó que un gerente la recibió
con «I was tracking you».

Leer todo a mano no escala. Fabbri y LeFevre (2011) propusieron explicar cada acceso con otros datos: si la paciente tenía
turno con esa médica, la lectura se explica. En el registro de un hospital, así explicaron más del 94 % de los accesos, y
queda el resto para revisar.

La misma idea sirve con tickets (lectura de la base). Cada semana se cruzan las lecturas con los tickets de esa persona y se
miran tres listas:

1. lecturas sin ticket, o con un ticket que no existe o es de otro empleado;
2. personas que leyeron muchas más filas que lo habitual en ellas;
3. líneas cuya cuenta no coincide, o huecos en los que el registro no recibió nada.

La tercera es la que más se olvida: un registro que dejó de llegar se parece a una semana tranquila.

## Cuánto registrar

Registrar toda consulta de toda tabla cuesta espacio y velocidad, y nadie lo revisa. Conviene empezar por las pocas tablas
que la [clasificación](clasificacion-y-finalidad.md) marcó como de más cuidado. La función sirve para fichas que se miran de a
una. Para análisis con SQL libre va el registro del motor, con la persona identificada, y la columna sensible fuera de esa
vista.

El registro de acceso no reemplaza al permiso: avisa después. La [auditoría de
cambios](../../../Software-de-gestion/Columnas-tecnicas/auditoria-de-cambios.md) anota quién modificó un valor; acá se
anota quién lo leyó. Tampoco es el [linaje](../metadatos-y-linaje.md), que dice qué procesos leyeron y escribieron una
tabla, y no qué persona.

Para seguir: la sección «Caveats» de pgAudit y las notas de uso de `ACCESS_HISTORY` enseñan qué preguntar.
