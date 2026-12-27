---
resumen: >-
  Restaurar un respaldo trae de vuelta a las personas borradas después de esa copia; se evita con una lista
  de supresiones guardada aparte, que se vuelve a aplicar antes de abrir la base y se comprueba con un
  control que falle si algo quedó.
estado: borrador
estabilidad: semi
fuentes:
  - "CEPD, informe de la acción coordinada 2025 sobre el derecho de supresión (adoptado el 10-2-2026), resumen, recomendaciones y problemas 6 y 7: https://www.edpb.europa.eu/system/files/documents/2026-02/edpb_cef-report_2025_right-to-erasure_en.pdf"
  - "PostgreSQL, parámetro row_security: https://www.postgresql.org/docs/current/runtime-config-client.html"
  - "PostgreSQL, psql, \\copy y ON_ERROR_STOP: https://www.postgresql.org/docs/current/app-psql.html"
  - "Datos/.investigacion/borrado-y-anonimizacion.md (sección 1)"
  - "Datos/.investigacion/simulaciones-gobierno-borrado.md"
aliases: [lista de supresiones, registro de supresiones, suppression list, reaplicar borrados, borrados resucitados, restaurar un respaldo con datos borrados]
creado: 2026-12-26
revisado:
---

# Restaurar sin resucitar borrados

Restaurar un respaldo trae de vuelta a las personas borradas después de esa copia; se evita con una lista
de supresiones guardada aparte, que se vuelve a aplicar antes de abrir la base y se comprueba con un
control que falle si algo quedó.

El Comité Europeo de Protección de Datos (CEPD) admite que «it might not always be advisable to modify or
delete information from back-ups». En ese caso pide llevar registro de los pedidos y cumplirlos, en lo posible,
sobre los sistemas restaurados. Es una recomendación, no una ley. El resto del recorrido, copia por copia, está
en [retención y borrado](retencion-y-borrado.md).

## La lista de supresiones vive fuera de lo que se restaura

Cada renglón lleva el identificador interno y la fecha **con hora y zona** de la supresión. Si la lista
estuviera en la misma base, el respaldo la devolvería también a su estado viejo.

En el ejemplo, ejecutado en PostgreSQL 18, el respaldo es del 1 de junio y tiene a Ana (1), Beto (2) y Caro
(3). Dora (4) se registra el 3 y se borra el 5; Beto se borra el 10. El 20 se restaura:

| Momento | Clientes | Visitas de Beto |
|---|---|---|
| 10 de junio, tras los borrados | Ana, Caro | 0 |
| 20 de junio, recién restaurado | Ana, **Beto**, Caro | **2** |
| Después de aplicar la lista | Ana, Caro | 0 |

La factura de Beto sigue en los tres momentos, por la obligación de conservarla.

## El script que la reaplica y se frena si algo no cierra

Se corre en la base restaurada, todavía sin tráfico. Las visitas caen por la clave foránea en cascada.

```sql
-- psql -X -v filas=2 -v revisados='{}' -d restaurada -f reaplicar.sql
\set ON_ERROR_STOP on
BEGIN;
SET LOCAL row_security = off;  -- si una política ocultaría filas, da error
SELECT set_config('lista.filas', :'filas', true) AS filas,
       set_config('lista.revisados', :'revisados', true) AS revisados;
CREATE TEMP TABLE supresiones (
  persona_id bigint PRIMARY KEY,
  suprimido_en text NOT NULL CHECK (suprimido_en ~  -- exige hora y zona
    '^\d{4}-\d\d-\d\d[ T]\d\d:\d\d(:\d\d)?([+-]\d\d(:?\d\d)?|Z)$')
) ON COMMIT DROP;
\copy supresiones FROM 'supresiones.csv' WITH (FORMAT csv, HEADER match)
DELETE FROM public.clientes c USING supresiones s
 WHERE c.id = s.persona_id AND c.creado < s.suprimido_en::timestamptz;
DO $$
DECLARE n bigint; quedan bigint[];
BEGIN
  SELECT count(*) INTO n FROM supresiones;
  IF n = 0 OR n <> current_setting('lista.filas')::bigint THEN
    RAISE EXCEPTION 'lista incompleta: se cargaron % filas', n;
  END IF;
  SELECT array_agg(c.id) INTO quedan  -- solo por identificador, sin la fecha
    FROM public.clientes c JOIN supresiones s ON c.id = s.persona_id
   WHERE c.id <> ALL (current_setting('lista.revisados')::bigint[]);
  IF quedan IS NOT NULL THEN
    RAISE EXCEPTION 'siguen en la tabla: %', quedan;
  END IF;
END $$;
SELECT setval(q, greatest(nextval(q), (SELECT max(persona_id) FROM supresiones)))
  FROM pg_get_serial_sequence('public.clientes', 'id') AS q;
COMMIT;
```

- **`filas`** es cuántos renglones tiene que tener la lista. Sale del registro de casos, no de contar el
  archivo: si está truncado, la cuenta también lo estaría.
- **`revisados`** son los identificadores que siguen en la tabla y que alguien ya miró, porque hoy son de otra
  persona. Empieza vacío.
- **El control busca solo por identificador.** Si repitiera la condición de fecha del `DELETE`, no vería lo que
  esa misma condición dejó pasar.
- **`setval`** adelanta el contador de identificadores más allá de la lista. La restauración lo había hecho
  retroceder, y una clienta nueva habría recibido el 4 de Dora y lo que quedara de ella en índices o proveedores.

Ante cualquier error, `psql` termina con código 3 y no confirma ningún borrado. La base no se abre hasta
resolverlo.

## Las formas de saltearlo que se probaron

Una versión anterior de este script no traía esos controles. Contaba lo que quedaba con el mismo predicado del
`DELETE`: en los tres primeros casos informó `siguen = 0`, confirmó y dejó a la persona. Con la versión de arriba:

| Caso | Qué pasa ahora |
|---|---|
| Alta y baja el mismo día, y la lista trae fecha sin hora: la medianoche es anterior al alta | error al cargar; si la hora se rellenó con ceros, error `siguen en la tabla: {7}` |
| Una política de [seguridad por fila](control-de-acceso-a-datos.md) le oculta la fila al rol que borra | error: `row_security = off` no apaga la política, hace fallar la consulta que filtraría |
| Lista con solo el encabezado, sin el último renglón o cortada a la mitad | error: `lista incompleta`, o formato inválido |
| Falta el archivo, o no se pasó `filas` | error |
| Un disparador anula el borrado, o la fecha de alta es nula | error: `siguen en la tabla: {2}` |
| El 4 ya es de Elsa, clienta nueva | error hasta que se la mira y se pasa `revisados='{4}'` |

En los casos de error las filas quedaron como estaban. El rol que ejecuta tiene que ver todas las filas: en
PostgreSQL, un superusuario o un rol con `BYPASSRLS`.

### Lo que el script no ve

Cuatro casos pasaron sin error:

- **Una lista vieja con su cuenta vieja.** Coinciden entre sí, y falta quien se borró después. Compará la última
  supresión de la lista con el último caso cerrado.
- **Otra base, o la tabla vacía.** Da `DELETE 0`. Leé ese número: si alguien del respaldo está en la lista,
  no puede ser cero la primera vez.
- **Una vista que filtra filas** con el nombre de la tabla. Apuntá a la tabla real.
- **Copias sin clave foránea**, como una tabla de envíos con el email. Cada una necesita su propio borrado y
  su propio control.

Tampoco reconoce a quien vuelve con otro número. Una carga desde el sistema de clientes insertó de nuevo a Beto con
un identificador nuevo, y la lista no lo vio. Hay que borrarlo en el origen y revisar las altas automáticas.

## La lista vence cuando ya no hay copia desde donde recargar

La misma lista se aplica al [reprocesar](../../../Ingenieria-de-datos/Pipelines/reproceso-de-datos.md) un
log, reconstruir un índice desde una copia vieja o
[volver una plataforma atrás](../../../Ingenieria-de-datos/Arquitectura-de-datos/migracion-y-recuperacion.md).
Es a su vez un dato personal: guarda lo mínimo. Vence cuando ya no queda ninguna copia desde la que se pueda
recargar a la persona: respaldos, log, exportaciones o índices viejos.

Si los respaldos se guardan 35 días y son la copia que más dura, el borrado del 10 de junio termina el 15 de
julio, y eso es lo que hay que decirle a la persona. Un respaldo inmutable, que nadie puede borrar antes de
término, fija ese plazo de antemano.

El simulacro de restauración incluye este paso, con una persona inventada que esté en el respaldo y en la lista.

> [!NOTE]
> Sin fuente todavía: un criterio de la autoridad argentina sobre respaldos y el plazo de cinco días, y un
> caso público sancionado por borrados resucitados.
