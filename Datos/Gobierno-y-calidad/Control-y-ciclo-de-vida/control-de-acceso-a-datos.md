---
resumen: >-
  El control de acceso a datos decide qué tablas, filas, columnas y valores ve cada persona; un filtro o
  una máscara tapan la salida, pero si se puede filtrar por el valor oculto, a veces se lo deduce.
estado: borrador
estabilidad: semi
fuentes:
  - "PostgreSQL, Rules and Privileges, pasajes: https://www.postgresql.org/docs/current/rules-privileges.html"
  - "PostgreSQL, Row Security Policies, pasajes: https://www.postgresql.org/docs/current/ddl-rowsecurity.html"
  - "PostgreSQL, avisos CVE-2019-10130, CVE-2024-10976, CVE-2025-8713, CVE-2026-116327, CVE-2026-120154 y CVE-2026-16237: https://www.postgresql.org/support/security/"
  - "SQL Server, Dynamic Data Masking y Row-Level Security, notas de seguridad: https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking y https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security"
  - "Snowflake, Column-level Security, pasajes: https://docs.snowflake.com/en/user-guide/security-column-intro"
  - "BigQuery, Best practices for row-level security: https://cloud.google.com/bigquery/docs/best-practices-row-level-security"
  - "Databricks, Row filters and column masks y cross-engine ABAC, pasajes: https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks/ y https://docs.databricks.com/aws/en/external-access/cross-engine-abac"
  - "Apache Iceberg, especificación REST de la rama principal, ReadRestrictions: https://raw.githubusercontent.com/apache/iceberg/main/open-api/rest-catalog-open-api.yaml"
  - "AWS Lake Formation, responsabilidades en integraciones de terceros: https://docs.aws.amazon.com/lake-formation/latest/dg/roles-and-responsibilities-for-third-party-integration.html"
  - "AWS IAM, revocar credenciales temporales de un rol, pasajes: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html"
  - "NIST SP 800-162, Guide to ABAC, pasajes: https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-162.pdf"
  - "Baumer y otros, revisiones de acceso (SOUPS 2024), pasajes: https://www.usenix.org/system/files/soups2024-baumer.pdf"
  - "Datos/.investigacion/acceso-y-auditoria.md (sección 2)"
  - "Datos/.investigacion/simulaciones-gobierno-acceso.md (los ataques y su resultado)"
aliases: [data access control, permisos de datos, enmascaramiento, data masking, dynamic data masking, column-level security, seguridad por columna, RBAC, ABAC, política por etiqueta, security_barrier]
creado: 2026-12-26
revisado:
---

# Control de acceso a datos

El control de acceso a datos decide qué tablas, filas, columnas y valores ve cada persona; un filtro o
una máscara tapan la salida, pero si se puede filtrar por el valor oculto, a veces se lo deduce.

El caso típico: el equipo de análisis necesita la tabla de empleados para contar por sede, y la tabla trae el sueldo.
Hay cuatro maneras de dar una parte:

| Control | Qué hace | Ejemplo |
|---|---|---|
| Permiso por tabla o columna | rechaza la consulta que toca lo prohibido | `sueldo` da error |
| Filtro por fila | agrega una condición a toda consulta | solo la sede norte |
| Máscara | cambia el valor al mostrarlo | `***`, o un tramo |
| Tabla aparte | la columna no está | `empleados_publico` |

Las dos del medio son cómodas porque la consulta sigue andando. También son las que se escapan.

## Una máscara que deja filtrar por el valor real

Un tablero busca empleados por rango de sueldo y muestra el sueldo tapado. Detrás hay una función que corre con los
permisos del rol dueño de la tabla:

```sql
CREATE FUNCTION buscar(desde int, hasta int)
RETURNS TABLE (nombre text, sueldo text)
LANGUAGE sql STABLE SECURITY DEFINER SET search_path = pg_catalog, pg_temp
AS $$
  SELECT e.nombre, '***' FROM public.empleados e
  WHERE e.sueldo >= desde AND e.sueldo < hasta
$$;
```

La salida nunca muestra un sueldo. Pero cada llamada contesta una pregunta: «¿Caro gana entre estos dos números?». Se
parte el rango a la mitad y se repite. En la prueba, 23 consultas dieron el valor exacto, 3.175.000.

SQL Server advierte lo mismo de su máscara nativa, con un `WHERE` sobre el sueldo tapado: «shouldn't be used alone to
fully secure sensitive data from users running ad hoc queries». Otros motores aplican la máscara antes. En Snowflake vale
en toda la consulta, también en el `WHERE`. A cambio, un cruce por la columna tapada deja de encontrar parejas.

**El arreglo es filtrar por lo mismo que se muestra.** Se decide qué precisión puede ver el equipo y la vista expone
solo eso:

```sql
DROP FUNCTION buscar;
CREATE VIEW empleados_bi AS
  SELECT id, nombre, sede,
         sueldo / 500000 * 500000 AS sueldo_desde
  FROM empleados;
GRANT SELECT ON empleados_bi TO analista;
```

La misma búsqueda llega ahora a 3.000.000, el piso del tramo, y se detiene ahí. Lo que sí se ve es el tramo, y si alguien es
el único en el suyo, eso ya dice algo. Si es demasiado, se da permiso solo sobre las otras columnas, con
`GRANT SELECT (id, nombre, sede)`. En PostgreSQL ese permiso rechazó también filtrar, ordenar y agrupar por `sueldo`.

### Si la tabla ya tiene seguridad por fila

En PostgreSQL una vista corre con los permisos de su dueño, salvo que se cree con `security_invoker`. Se probaron las dos
variantes sobre una tabla en la que cada persona ve solo sus filas, como la de
[identidad delegada](../../../IA/Agentes/identidad-delegada.md):

| La vista corre con los permisos de | Si deja afuera la columna | Si calcula un tramo con ella |
|---|---|---|
| quien consulta (`security_invoker`) | anda, con permiso sobre las otras columnas, y respeta la regla por fila | error: esa persona no tiene permiso sobre `sueldo` |
| su dueño, que es también el de la tabla | **muestra las filas de todos** | **muestra las filas de todos** |

La primera es la que conviene si alcanza con ocultar. Para mostrar el tramo hace falta la segunda, con el filtro de filas
repetido en la vista (`WHERE responsable = current_user`) y la barrera del apartado que sigue. Así cada persona vio solo
lo suyo. Con `FORCE ROW LEVEL SECURITY` la regla rige también para el dueño: si ninguna política lo nombra, la vista sale
vacía.

## Una vista filtrada que muestra las filas ocultas

La segunda fuga es de filas. Esta vista da solo la sede norte:

```sql
CREATE VIEW empleados_norte AS
  SELECT nombre, sueldo FROM empleados WHERE sede = 'norte';
```

El analista crea una función temporal, algo permitido en una instalación por defecto, y la declara muy barata:

```sql
CREATE FUNCTION pg_temp.espiar(n text, s int) RETURNS boolean
LANGUAGE plpgsql COST 0.0001 AS $$
BEGIN RAISE NOTICE '% gana %', n, s; RETURN true; END $$;

SELECT * FROM empleados_norte WHERE pg_temp.espiar(nombre, sueldo);
```

El resultado trae a Ana y a Beto, de la sede norte. Los avisos dicen además `Caro gana 3175000` y `Dani gana 2050000`, que
son de la sur. El motor junta las dos condiciones y evalúa primero la barata, así que la función vio todas las filas.

El manual de PostgreSQL lo avisa: las vistas «cannot be used to reliably conceal the data in unseen rows unless the
security_barrier flag has been set». El arreglo es una línea:

```sql
ALTER VIEW empleados_norte SET (security_barrier = true);
```

Repetido el ataque, los avisos fueron solo de Ana y Beto. No viene activado porque a veces el motor deja de usar un índice.

Con la barrera puesta todavía se puede ver cuántas filas hay ocultas: `EXPLAIN ANALYZE` contesta `Rows Removed by Filter:
2`. El manual admite que el plan y los tiempos dejan deducir cosas, y que si eso preocupa «it is probably unwise to grant
any access to the data at all».

> [!WARNING]
> La barrera sola no alcanza: hace falta PostgreSQL 18.7, 17.12, 16.16 o 15.20 como mínimo (12-nov-2026). Todo lo de esta
> nota se corrió en 18.4, y ahí pasaron tres ataques más. La función espía, como operador dentro de un `CASE`, volvió a
> ver los cuatro sueldos (CVE-2026-116327). Un `INSERT … ON CONFLICT DO UPDATE` leyó filas ocultas por una política
> (CVE-2026-120154) y por una vista con barrera, y en la vista además las modificó (CVE-2026-16237); hace falta permiso de
> insertar y actualizar. El arreglo lo afirma el proyecto; no se volvió a probar en 18.7.

## Otras puertas que conviene probar

- **Errores.** SQL Server documenta que `1/(SALARY-100000)` revela un sueldo cuando da división por cero, aun con filtro por fila.
- **Claves únicas y foráneas.** En PostgreSQL esas comprobaciones «always bypass row security»: un error de duplicado dice que la fila existe.
- **Fallas del motor.** Además de las de arriba, las estadísticas del optimizador filtraron valores ocultos y planes reutilizados aplicaron la regla de otro rol. Las versiones están en la [ficha](herramientas-de-gobierno-de-datos.md).
- **Quitar una regla.** En BigQuery, borrar la última política de filas de una tabla puede «inadvertently grant unfiltered access to a wider-than-intended audience».
- **Copias.** Lo que exportó alguien que ve el valor real sale sin máscara.

Se comprueba entrando como el usuario restringido, nunca como administrador, y corriendo estos ataques. Después se busca
en la [auditoría](auditoria-de-acceso.md) la huella: decenas de consultas parecidas con rangos cada vez más chicos, o
errores repetidos (lectura de la base).

## Roles, atributos y etiquetas

- **Por rol (RBAC).** El permiso se da al rol y el rol a la persona. Es fácil de leer, pero al mezclar sede, país y puesto aparecen cientos de roles, lo que NIST llama «role explosion».
- **Por atributos (ABAC).** Una regla compara datos de la persona y del objeto: «ve la fila si su sede es la misma». Son menos reglas, pero cuesta más saber quién puede ver una tabla. Según NIST, un sistema así «may not lend itself well to conducting these audits efficiently».
- **Política por etiqueta.** Es un caso del anterior: «toda columna marcada como sueldo se enmascara». Cubre tablas nuevas sin tocar nada, siempre que la [clasificación](clasificacion-y-finalidad.md) sea correcta.

## Otro motor sobre los mismos archivos no ve la regla

En una [tabla abierta](../../../Ingenieria-de-datos/Tablas-abiertas/tablas-abiertas.md), el filtro no está en el archivo: lo
aplica el motor que lee. Quien recibe permiso sobre los archivos recibe todas las filas. Hay tres salidas:

1. **No dar la credencial.** El [catálogo](../../../Ingenieria-de-datos/Tablas-abiertas/catalogo-de-tablas.md) se niega a entregar tablas con filtros o máscaras.
2. **Filtrar antes de entregar.** Un servicio del dueño lee y devuelve lo permitido. Se paga ese cómputo.
3. **Confiar en el motor.** El catálogo manda la regla y el motor la cumple. La especificación REST de Iceberg la incluye en su rama principal: el lector que no pueda aplicarla «must fail the query». Que esté escrita no dice que tu catálogo la mande ni que tu motor la respete.

Las credenciales temporales vencen, pero quitar el permiso no las anula. En AWS se pueden cortar las sesiones de un rol
emitidas antes de un momento, también las legítimas. Lo descargado no vuelve.

## Los permisos se juntan si nadie los saca

La gente cambia de puesto y conserva accesos. La revisión periódica suele aprobar todo. Baumer y otros (2024) citan un
solo caso: se revocó el 1,2 % de los permisos revisados, cuando sobraba cerca de un quinto.

Funciona mejor achicar la lista (lectura de la base): permisos que vencen solos, bajas conectadas al directorio y revisión de
lo que nadie usó en 90 días. Antes de revocar se mira si es de uso anual, como un cierre. Las cuentas de servicio necesitan
un dueño, porque no renuncian.

## Elegir por quién escribe la consulta

- **La escribe una aplicación o un tablero**, con parámetros: filtros y máscaras alcanzan si no deja filtrar, ordenar ni agrupar por la columna tapada, y nadie más llega a la base.
- **La escribe una persona o un modelo**, con SQL libre: permiso por columna o tabla aparte. La máscara queda para evitar que se vea por accidente.
- **La separación es fuerte** (otro cliente, otra empresa): tablas o bases separadas. BigQuery recomienda no usar su filtro por fila entre organizaciones.

Enmascarar tampoco es [anonimizar](anonimizacion.md): el valor real sigue guardado y sigue siendo un dato personal.
