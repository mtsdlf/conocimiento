---
resumen: >-
  Los permisos por fila en Power BI (row-level security, RLS) hacen que dos personas abran el mismo
  tablero y cada una vea solo sus filas; filtran filas, no esconden columnas, y no rigen para quien
  puede editar el espacio de trabajo.
estado: borrador
estabilidad: volatil
fuentes:
  - "Microsoft, Row-level security (RLS) with Power BI: https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security"
  - "Microsoft, Row-level security (RLS) guidance in Power BI Desktop: https://learn.microsoft.com/en-us/power-bi/guidance/rls-guidance"
  - "Microsoft, Object-level security (OLS): https://learn.microsoft.com/en-us/fabric/security/service-admin-object-level-security"
aliases: [RLS, row-level security, seguridad a nivel de fila, roles de Power BI, object-level security, OLS]
creado: 2027-01-01
revisado:
---

# Permisos por fila en Power BI

Los permisos por fila en Power BI (row-level security, RLS) hacen que dos personas abran el mismo tablero y cada una vea solo sus filas; filtran filas, no esconden columnas, y no rigen para quien puede editar el espacio de trabajo.

Es el filtro por fila de [control de acceso a datos](../Gobierno-y-calidad/Control-y-ciclo-de-vida/control-de-acceso-a-datos.md), aplicado en un [tablero](tablero.md). Evita mantener una copia del informe por sucursal. Lo que sigue sale de la documentación de Microsoft leída el 2027-01-01; los menús cambian.

## Un rol es un filtro con nombre

Un rol lleva una condición en [DAX](dax.md) que se evalúa en cada fila. Las que dan verdadero se ven; las demás, para esa persona, no existen: tampoco entran en los totales.

| Tipo | Condición | Cuándo |
|---|---|---|
| Fijo | `[sucursal] = "Norte"` | Pocos grupos que casi no cambian; un rol por grupo |
| Dinámico | `[email] = USERPRINCIPALNAME()` | Muchas personas: un solo rol y una tabla que dice qué le toca a cada una |

Conviene poner el filtro en la tabla de categorías (sucursales) y no en la de ventas, y dejar que llegue por la relación. Microsoft avisa que solo pasa por relaciones activas.

## Dos sucursales, paso a paso

1. En Power BI Desktop, en **Modelado**, abrí **Administrar roles** y creá `Norte`.
2. Elegí la tabla `sucursales`, pasá al editor de DAX y escribí `[sucursal] = "Norte"`. En ese cuadro los argumentos se separan con coma, aunque la computadora use punto y coma.
3. Repetí con `Sur`.
4. Probá cada uno con **Ver como**, en la misma pestaña, y anotá los totales.
5. Publicá el informe.
6. En el servicio web, abrí **Seguridad** en el modelo semántico y agregá las personas o los grupos de seguridad a cada rol; los grupos de Microsoft 365 no sirven. Desde Desktop no se puede.
7. Probá de nuevo ahí, con la opción de probar el rol. Si la condición es dinámica, esa prueba usa tu propia identidad: hay que entrar con la cuenta de una persona lectora.

La comprobación es una suma: `Norte` más `Sur` tiene que dar el total sin filtro. Si da menos, hay ventas sin sucursal o de una tercera que nadie ve (criterio de la base).

## A quién no le aplica

RLS rige para quien entra como lector (**Viewer**). Administradores, miembros y colaboradores del espacio de trabajo ven todo. Es la falla más fácil de cometer: se arma bien el rol y después se suma a la persona como colaboradora para que «pueda entrar».

Tampoco protege el archivo. Quien recibe el `.pbix` con datos importados tiene los datos de todos, porque los roles se asignan a personas recién en el servicio (inferencia de la base; no se encontró la frase en la documentación leída).

## Dos roles suman, no restan

Si una persona está en dos roles, ve las filas de los dos. Microsoft lo aclara porque en los permisos sobre objetos de SQL Server es al revés, y lo negado gana. Recomienda darle a cada persona un solo rol que junte lo que necesita.

Con reglas dinámicas, lo inesperado tiene que dar vacío. Una regla del tipo «si es empleado, filtrar; si no, mostrar todo» muestra todo ante un nombre mal escrito. Se escribe al revés: cada caso permitido, y para el resto, nada.

## Lo que no esconde

- **Columnas y medidas.** Microsoft lo dice: los filtros «can't be configured to restrict access to model objects, including tables, columns, or measures». Para tablas y columnas está la seguridad por objeto (OLS), que se define con TMDL o con una herramienta externa. Lo más seguro es no traer al modelo la columna que nadie debería ver (criterio de la base).
- **Lo que se deduce.** El total también sale filtrado. Pero si se agrega el total general en una tabla aparte, sin filtro, y hay dos sucursales, cada una calcula la otra restando.
- **La base de origen.** Quien entra directo a la base no pasa por Power BI. Si el dato es delicado, el permiso va también ahí.

Antes de publicar datos de personas, el marco es la [privacidad de datos personales](../Gobierno-y-calidad/privacidad-de-datos-personales.md). Qué licencia hace falta para compartir está en [herramientas de BI](herramientas-de-bi.md).

> [!NOTE]
> Los pasos siguen la documentación; no se corrieron en Power BI. Los nombres de los menús en español pueden variar.
