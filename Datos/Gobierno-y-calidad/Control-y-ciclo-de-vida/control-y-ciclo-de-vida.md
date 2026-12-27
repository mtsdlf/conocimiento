---
resumen: >-
  El control y ciclo de vida del dato hace cumplir las reglas del gobierno en los sistemas: anota qué dato
  es y para qué se juntó, limita quién lo lee, registra quién lo leyó y lo borra o lo transforma cuando
  ya no hace falta.
estado: vigente
estabilidad: semi
fuentes:
  - "NIST SP 800-162, Guide to Attribute Based Access Control, pasajes: https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-162.pdf"
  - "Meta, Privacy Aware Infrastructure (2024), la empresa habla de sí misma: https://engineering.fb.com/2024/08/27/security/privacy-aware-infrastructure-purpose-limitation-meta/"
  - "Mandiant, UNC5537 (2024), empresa de respuesta a incidentes, pasajes: https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion"
  - "Datos/.investigacion/acceso-y-auditoria.md"
  - "Datos/.investigacion/borrado-y-anonimizacion.md"
aliases: [control de datos, ciclo de vida del dato, data lifecycle, gobierno técnico de datos, protección de datos en la plataforma]
creado: 2026-12-26
revisado: 2026-12-27
---

# Control y ciclo de vida del dato

El control y ciclo de vida del dato hace cumplir las reglas del gobierno en los sistemas: anota qué dato
es y para qué se juntó, limita quién lo lee, registra quién lo leyó y lo borra o lo transforma cuando
ya no hace falta.

[Gobierno y calidad](../gobierno-y-calidad.md) nombra un dueño y decide las reglas. Esta parte es para quien
construye u opera la plataforma y tiene que convertir «solo Liquidaciones ve los sueldos» en permisos,
registros y tareas de borrado. Qué exige la ley argentina está en
[privacidad de datos personales](../privacidad-de-datos-personales.md).

## Una regla escrita se cumple en cinco lugares

```mermaid
flowchart LR
  CL[Clasificación y finalidad] -->|dice qué proteger a| AC[Control de acceso]
  AC -->|entrega lecturas que anota| AU[Auditoría]
  AU -->|muestra permisos sin uso a| AC
  CL -->|fija plazos para| RB[Retención y borrado]
  CL -->|dice qué transformar a| AN[Anonimización]
  AN -->|deja copias con menos riesgo para| AC
```

La columna `sueldo` de una tabla de empleados pasa por los cinco:

1. **Se clasifica.** Es un dato personal, se juntó para liquidar haberes y tiene un dueño.
2. **Se limita.** Liquidaciones ve el valor; el equipo de análisis, un tramo.
3. **Se registra.** Cada lectura del valor deja quién, de qué empleado y para qué.
4. **Se transforma.** Un informe para afuera lleva agregados, no filas.
5. **Se borra.** Cumplido el plazo, sale de la tabla y también de sus copias.

El primer paso condiciona a los demás. Una columna que nadie clasificó no tiene máscara, ni registro, ni plazo,
y nada avisa que falta (lectura de la base).

## Las copias se escapan de las reglas

El permiso vive en el sistema que lo aplica. Una exportación, un extracto del tablero, un índice de búsqueda o una
copia para pruebas salen sin él. Si la hizo alguien que ve todo, la copia tiene todo (lectura de la base).

Es el mismo problema en cada nota de esta parte. La máscara no viaja con la planilla, el registro no ve quién la
abrió y el borrado no la alcanza. El [linaje](../metadatos-y-linaje.md) sirve para encontrar las copias que pasaron
por procesos conocidos; las hechas a mano no figuran.

Por eso el control más barato es no crear la copia, o crearla sin la columna (lectura de la base).

## En qué orden conviene empezar

En 2024 alguien entró a cuentas de clientes de un warehouse en la nube con credenciales robadas. Según Mandiant, que
investigó el caso, unas 165 organizaciones quedaron notificadas y las cuentas afectadas no tenían un segundo factor.
Un filtro por fila no frena a quien entra con la cuenta de una persona autorizada. Ese caso apoya este orden, que es
criterio de la base:

1. **Una identidad por persona**, segundo factor y credenciales que vencen. Sin esto, el registro no sabe quién fue.
2. **Inventario de lo sensible.** Pocas tablas, con dueño y finalidad escritos. Una planilla alcanza.
3. **Permisos por rol**, y las columnas sensibles fuera de las tablas que lee todo el mundo.
4. **Registro de lecturas** en esas pocas tablas, guardado en otro sistema, y alguien que lo mire.
5. **Plazos de borrado**, con la lista de copias.
6. **Filtros y máscaras** donde la tabla separada no alcance.

La automatización completa viene después, si hace falta. NIST advierte sobre los permisos por atributos, que deciden
según las características de la persona y del dato: su costo «may exceed its benefits in the long term». Meta cuenta que
hacer cumplir la finalidad en todos sus sistemas le llevó años.

## Qué nota leer según la pregunta

- ¿Qué datos personales tengo y para qué los puedo usar? [Clasificación y finalidad](clasificacion-y-finalidad.md): etiquetar columnas, cuánto se equivocan los detectores y cómo se limita el uso.
- ¿Cómo doy acceso a una tabla sin mostrar todo? [Control de acceso a datos](control-de-acceso-a-datos.md): roles, filtros y máscaras, y por dónde se escapa un valor oculto.
- ¿Quién vio este dato y para qué? [Auditoría de acceso](auditoria-de-acceso.md): un registro que sirva como prueba y lo que nunca queda anotado.
- ¿Cómo borro a una persona de todas las copias? [Retención y borrado](retencion-y-borrado.md): plazos, el recorrido copia por copia y cómo se prueba.
- ¿Qué hago al restaurar un respaldo con gente ya borrada? [Restaurar sin resucitar borrados](restaurar-sin-resucitar-borrados.md): la lista de supresiones y un script que se frena si algo quedó.
- Saqué el nombre y el email, ¿ya es anónimo? [Anonimización](anonimizacion.md): qué protege seudonimizar, agregar o sumar ruido.
- ¿Con qué se hace? [Herramientas de gobierno de datos](herramientas-de-gobierno-de-datos.md): ficha con versiones, límites y valores por defecto.

## Lo que resuelven otras partes de la base

- Un agente o un servicio que consulta **en nombre de una persona**: [identidad delegada](../../../IA/Agentes/identidad-delegada.md), con la seguridad por fila probada contra ataques.
- El permiso sobre los **archivos** de una tabla abierta: [catálogo de tablas](../../../Ingenieria-de-datos/Tablas-abiertas/catalogo-de-tablas.md).
- Los permisos **funcionales** de un sistema de gestión, como quién aprueba una compra: [permisos y separación de funciones](../../../Software-de-gestion/Columnas-tecnicas/permisos-y-separacion-de-funciones.md).
- El reparto de la responsabilidad entre áreas: [dominios y federación](../../../Ingenieria-de-datos/Arquitectura-de-datos/dominios-y-federacion.md).

## Preguntas que la base todavía no contesta

- **Si ya rige el aumento de multas** en Argentina, y desde cuándo. Lo que se sabe está en [privacidad de datos personales](../privacidad-de-datos-personales.md); hay que mirar el Boletín Oficial.
- **Cómo se cumplen los cinco días hábiles de la supresión** si los respaldos tardan semanas en rotar. No se encontró un criterio de la autoridad argentina.
- **Cuánto tiempo guardar los registros de acceso**, y si una persona tiene derecho a saber quién vio sus datos.
- **Cuándo una disociación es suficiente** (que el dato ya no se pueda asociar a una persona) según la autoridad argentina.
- **Con qué herramienta coordinar** un pedido de supresión entre varios sistemas.
- **Permisos y borrado dentro de cada herramienta de tableros.** Lo más cercano es el [control de acceso](control-de-acceso-a-datos.md) en la base de la que leen.
- **Cuántos programas de gobierno o de clasificación fracasan.** Circulan pronósticos de consultoras, sin método publicado.

Lo legal se resuelve con un abogado: nada de esta parte es asesoramiento.
