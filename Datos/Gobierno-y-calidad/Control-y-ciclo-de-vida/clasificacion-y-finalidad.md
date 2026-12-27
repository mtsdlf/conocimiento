---
resumen: >-
  Clasificar es anotar qué tipo de dato guarda cada columna y cuánto cuidado pide; la finalidad anota
  para qué se juntó y, por lo tanto, para qué se puede usar.
estado: vigente
estabilidad: semi
fuentes:
  - "Ley 25.326, art. 4, Infoleg: https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/norma.htm"
  - "RGPD, art. 5 (copia no oficial): https://gdpr-info.eu/art-5-gdpr/"
  - "Grupo del art. 29, Opinion 03/2013 on purpose limitation, pasajes: https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2013/wp203_en.pdf"
  - "Hulsebos y otros, GitTables (SIGMOD 2023), pasajes: https://arxiv.org/pdf/2106.07258"
  - "Agisha Ntwali, Rück y Heckmann, detección de datos personales con modelos de lenguaje (taller, 2025), pasajes: https://arxiv.org/pdf/2506.22305"
  - "Presidio, README (el proyecto sobre sí mismo): https://github.com/data-privacy-stack/presidio"
  - "Byun y Li, Purpose Based Access Control (VLDB Journal, 2008), abstract y pasajes: https://www.cs.purdue.edu/homes/ninghui/papers/pbac_vldbj.pdf"
  - "Meta, Privacy Aware Infrastructure (2024), la empresa habla de sí misma: https://engineering.fb.com/2024/08/27/security/privacy-aware-infrastructure-purpose-limitation-meta/"
  - "Sen y otros, Bootstrapping Privacy Compliance in Big Data Systems (S&P 2014), resumen e introducción: https://www.cs.columbia.edu/~wing/publications/Sen-Wing14.pdf"
  - "Datos/.investigacion/acceso-y-auditoria.md (sección 1)"
  - "Datos/.investigacion/simulaciones-gobierno-acceso.md (detector.py)"
aliases: [clasificación de datos, data classification, descubrimiento de datos personales, PII, etiquetado de datos, data tagging, limitación de finalidad, purpose limitation, propósito]
creado: 2026-12-26
revisado: 2026-12-27
---

# Clasificación y finalidad

Clasificar es anotar qué tipo de dato guarda cada columna y cuánto cuidado pide; la finalidad anota
para qué se juntó y, por lo tanto, para qué se puede usar.

Sin esas dos anotaciones, las reglas no tienen a qué aplicarse. No se puede enmascarar, borrar ni auditar un dato
personal que nadie sabe que está. Son dos preguntas distintas: un email es un dato personal siempre, pero avisar que
salió un pedido y mandar una promoción son dos usos.

## Una fila por columna, con uso permitido

Lo mínimo es una extensión del [diccionario de datos](../metadatos-y-linaje.md):

| Columna | Qué es | Cuidado | Se juntó para | Quién la usa |
|---|---|---|---|---|
| `clientes.email` | personal, identifica | medio | avisar sobre el pedido | Entregas, Reclamos |
| `clientes.acepta_promos` | personal | bajo | saber si se le puede escribir | Marketing |
| `empleados.sueldo` | personal | alto | liquidar haberes | Liquidaciones |
| `pedidos.observaciones` | texto libre, puede tener de todo | alto | entregar | Entregas |
| `pedidos.sede` | no personal | ninguno | operar | todos |

Tres o cuatro niveles de cuidado alcanzan si cada uno dispara algo distinto: una máscara, un registro, un plazo. Un
nivel que no cambia nada sobra (lectura de la base).

Conviene buscar donde nadie declara: campos de texto libre, JSON, logs de aplicación, parámetros guardados en
los logs de la base, exportaciones, copias de prueba, índices de búsqueda y respaldos (lectura de la base).

## Un detector ayuda, y se equivoca para los dos lados

Un detector mira el nombre de la columna y una muestra de valores, y propone una etiqueta. Usa expresiones regulares,
diccionarios o modelos. Este, de juguete, marca una columna si más de la mitad de la muestra parece un DNI (siete u
ocho dígitos) o un email:

| Columna | Muestra | ¿Es personal? | Detector |
|---|---|---|---|
| `dni` | `28114902` | sí | sí |
| `email` | `ana@ejemplo.com` | sí | sí |
| `usr_ref` | `caro@ejemplo.com` | sí | sí |
| `nro_pedido` | `20261101` | no | **sí** |
| `observaciones` | `dejar en lo de Marta Ruiz` | sí | **no** |
| `sede` | `norte` | no | no |

Marcó cuatro columnas y acertó tres: precisión de 75 %. Había cuatro personales y encontró tres: exhaustividad de 75 %
(ejecutado en Python). Los dos errores no pesan igual:

- **La que falta** (`observaciones`) no avisa. Queda sin máscara y nadie se entera.
- **La que sobra** (`nro_pedido`) molesta enseguida. Se enmascara una clave, se rompe un cruce y alguien pide una excepción.

### El puntaje publicado no vale para tus tablas

Los detectores rinden mucho menos lejos de los datos con que se armaron. Hulsebos y otros (2023) entrenaron un modelo de
tipos de columna con tablas de la web. Al pasarlo a tablas de GitHub, «the macro F1 score drops to 0.66», desde 0,77. El
F1 combina precisión y exhaustividad; 1 es perfecto.

Un trabajo de taller de 2025 comparó tres detectores de datos personales. El entrenado con el conjunto sintético sacó
0,996 ahí y 0,349 en tablas de Kaggle. Un modelo de lenguaje hizo lo contrario: 0,766 y 0,902. Son conjuntos chicos, los
autores proponen el método que mejor salió y no hay réplica. Sirve como advertencia, no para elegir producto.

El propio Presidio, un detector abierto, avisa que «there is no guarantee that Presidio will find all sensitive
information».

La prueba útil es local: etiquetar a mano unas cien columnas propias, correr el detector y contar los dos errores. Aparte
se cuenta lo que ni siquiera miró, como imágenes y archivos adjuntos (lectura de la base).

> [!NOTE]
> Sin fuente todavía: una evaluación independiente de los detectores comerciales, y cualquier medición con datos en
> español o identificadores argentinos.

## La etiqueta se corta donde se corta el linaje

Una etiqueta útil viaja: si `ventas_limpias` sale de `clientes`, su columna `email` tendría que heredarla. Algunos
motores la propagan, con límites. Conviene probar tres casos en el propio: qué queda si dos orígenes traen valores
distintos, si la columna hereda la etiqueta de su tabla y si una copia se entera cuando la etiqueta original cambia. Lo
que documentan dos motores está en la [ficha](herramientas-de-gobierno-de-datos.md).

Fuera de la plataforma no hay herencia: una exportación o un script propio la pierden (lectura de la base). Es como una
etiqueta de Kubernetes, que tampoco sigue a los datos que un pod copió a otro lado.

Cuando la etiqueta decide el permiso, un error al clasificar es un error de acceso. Quien puede sacarla puede abrir la
columna, así que ese permiso se cuida como un `GRANT` ([control de acceso](control-de-acceso-a-datos.md)).

## Para qué se juntó limita para qué se usa

> [!WARNING]
> Información general, no asesoramiento. Textos leídos el 2026-12-26.

En Argentina, el art. 4 inc. 3 de la Ley 25.326 dice: «Los datos objeto de tratamiento no pueden ser utilizados para
finalidades distintas o incompatibles con aquellas que motivaron su obtención». El detalle local está en
[privacidad de datos personales](../privacidad-de-datos-personales.md).

El reglamento europeo pide finalidades «specified, explicit and legitimate» y prohíbe el uso posterior incompatible. Para
evaluar esa compatibilidad, la Opinión 03/2013, una guía de las autoridades europeas y no una ley, mira la relación entre
las dos finalidades, el contexto y lo que la persona esperaba, el tipo de dato y su impacto, y las salvaguardas.

## Cinco maneras de hacer cumplir la finalidad

| Manera | Qué hace | Qué la limita |
|---|---|---|
| 1. Declarar | la finalidad queda escrita junto a la tabla | depende de que alguien la lea |
| 2. Separar | una vista o tabla por finalidad, con su rol | más objetos que mantener |
| 3. Acceso por finalidad (*purpose-based*) | cada dato lleva usos permitidos y prohibidos; la consulta trae el suyo y el motor compara | trabajo académico; el informe no encontró un motor comercial igual |
| 4. Control de flujo | la etiqueta viaja en ejecución y bloquea el destino prohibido | todo tiene que pasar por sistemas que la entiendan |
| 5. Análisis del código | un verificador compara los programas con la política | exige linaje de casi todo |

La diferencia entre las tres primeras y la cuarta es de fondo. El control de **acceso** decide quién puede leer. El de
**flujo**, adónde puede ir lo leído. Una persona autorizada a leer el email para entregar puede copiarlo a la lista de
promociones, y ningún permiso de lectura lo impide.

Meta lo cuenta de sí misma: con requisitos que cruzaban muchos sistemas, los controles puntuales «did not scale», y resolverlo
llevó años. En Bing se usó la quinta manera sobre millones de líneas de código (Sen y otros, 2014).

En el tercer caso, Byun y Li deducen la finalidad del rol y del contexto de quien consulta. Es mejor que preguntarle: un
campo «motivo» obligatorio se llena con cualquier cosa. Sirve para investigar después
([auditoría](auditoria-de-acceso.md)), no para frenar.

Para una empresa chica o mediana alcanzan las dos primeras. Con la tabla del principio: Marketing recibe una vista con los
emails de quienes aceptaron promociones, y no la tabla `clientes`. Las otras se justifican cuando muchos equipos reusan los
mismos datos (lectura de la base).

## Lo que ya no lleva etiqueta

Un modelo entrenado, un índice vectorial o un resumen salieron de datos con finalidad y no la conservan. Antes de
entrenar se revisa si ese uso es compatible, porque sacar el dato después es otro problema
([retención y borrado](retencion-y-borrado.md)). Quitar el nombre tampoco libera el dato por sí solo
([anonimización](anonimizacion.md)).

Para seguir: la parte III.2 y el anexo 4 de la Opinión 03/2013 traen ejemplos resueltos de compatibilidad, y el artículo
de Meta explica por qué los permisos no alcanzan.
