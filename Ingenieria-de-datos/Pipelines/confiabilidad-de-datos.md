---
resumen: >-
  La confiabilidad de datos es operar tablas y pipelines con objetivos medibles de frescura,
  completitud y corrección, con una respuesta preparada para cuando un dato sale mal y un lugar donde
  probar los cambios antes de publicarlos.
estado: vigente
estabilidad: semi
fuentes:
  - "Google, SRE Workbook, cap. 13 Data Processing Pipelines, secciones de SLO, pruebas, causas de falla y caso Spotify: https://sre.google/workbook/data-processing/"
  - "Google, SRE Book, cap. 26 Data Integrity, pasajes: https://sre.google/sre-book/data-integrity/"
  - "dbt, Source freshness: https://docs.getdbt.com/reference/resource-properties/freshness"
  - "dbt, Continuous integration: https://docs.getdbt.com/docs/deploy/continuous-integration"
  - "dbt, Defer: https://docs.getdbt.com/reference/node-selection/defer"
  - "Public Health England, comunicado sobre casos no informados (octubre de 2020): https://www.gov.uk/government/news/phe-statement-on-delayed-reporting-of-covid-19-cases"
  - "Cloudflare, incidente del 18 de noviembre de 2025: https://blog.cloudflare.com/18-november-2025-outage/"
  - "Cloudflare, incidente del 14 de noviembre de 2024: https://blog.cloudflare.com/cloudflare-incident-on-november-14-2024-resulting-in-lost-logs/"
  - "Ingenieria-de-datos/.investigacion/pipelines.md (sección 5)"
aliases: [data reliability, SLO de datos, frescura, freshness, observabilidad de datos, data observability, incidente de datos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Confiabilidad de datos

La confiabilidad de datos es operar tablas y pipelines con objetivos medibles de frescura,
completitud y corrección, con una respuesta preparada para cuando un dato sale mal y un lugar donde
probar los cambios antes de publicarlos.

En octubre de 2020, la agencia de salud pública de Inglaterra informó que 15.841 casos de COVID-19 no habían
entrado en los reportes diarios entre el 25 de septiembre y el 2 de octubre. Algunos archivos superaban el
tamaño máximo que aceptaba la carga. Según el comunicado, ya había «a number of automated and manual checks».
El tablero siguió mostrando números, solo que más bajos.

Un servicio caído se nota. Una tabla incompleta responde rápido y sin error. Por eso mirar el estado de los
procesos no alcanza: hay que medir el dato que sale.

## Tres objetivos sobre la tabla

Un *objetivo de nivel de servicio* (SLO) es la meta para una medida que le importa al usuario, la misma
idea que se usa con la [observabilidad](../../DevOps/Operacion/observabilidad.md) de un servicio. En datos
las medidas son otras:

| Medida | Pregunta | Ejemplo de objetivo |
|---|---|---|
| Frescura | ¿Qué tan viejo es lo último? | Las ventas de ayer están a las 8:00 el 95 % de los días |
| Completitud | ¿Llegó todo lo que salió? | Llega el 99,9 % de los pedidos registrados |
| Corrección | ¿El valor es el que debía ser? | Menos del 0,1 % de las facturas del trimestre tiene errores |

Los dos primeros ejemplos son de la base; el tercero adapta uno del SRE Workbook de Google.

La **frescura** es la más barata de medir. La fecha del hecho más reciente ya sirve de alarma, aunque
suena en falso si de noche no hay ventas. Un objetivo con porcentaje pide la demora de cada hecho (la hora
en que se ve menos la hora en que ocurrió), resumida en percentiles (lectura de la base). Si se usa la
hora de carga como fecha del dato, un origen que reenvía datos de anteayer figura al día (inferencia de la
base).

La **completitud** se mide comparando los dos extremos. En el caso de Spotify que cuenta el Workbook, un
sistema aparte compara la cantidad de eventos publicados y entregados. Mirar solo si el conteo de hoy se parece
al de ayer es una versión más débil: no distingue un feriado de una pérdida.

La **corrección** es la más difícil, porque hay que conocer la respuesta. El Workbook propone cuentas de prueba
cuyo resultado se calcula aparte y se compara, y las llama «golden data».

### La cuenta del margen

Con el objetivo de frescura del 95 % y un trimestre de 91 días, el margen es de 4,55 días: hasta cuatro
mañanas tarde y se cumple; con la quinta, no. Si en la tercera semana ya hubo cuatro, conviene frenar los cambios
y arreglar la causa. Es el presupuesto de error de un servicio, contado en mañanas.

Con la completitud, si el origen registró 100.000 pedidos y llegaron 99.870, el resultado es 99,87 %. Faltan
130 y el objetivo de 99,9 % toleraba 100.

## Medir donde lee el usuario

Un pipeline de cuatro etapas, cada una a tiempo el 99 % de las veces, entrega a tiempo cerca del 96 % si las
fallas son independientes (0,99⁴ = 0,9606). Las cuatro cumplen su objetivo y el usuario recibe menos de lo que
sugiere cada tablero. El Workbook lo dice así: «customers only care about the SLO for the sum of all stages».

El objetivo se mide en la tabla final; las medidas por etapa sirven para ubicar la falla.

## Controlar antes de publicar

El 18 de noviembre de 2025, un cambio de permisos en Cloudflare hizo que una consulta devolviera columnas
repetidas. El archivo que generaba se duplicó en tamaño, superó un límite en el programa que lo leía y tumbó
parte de su red. Una de las medidas que anunciaron fue tratar los archivos de configuración generados
internamente igual que una entrada de usuario.

Lo mismo vale para cualquier pipeline: la salida es una entrada no confiable para quien la consume. Antes
de publicar conviene comprobar cantidad de filas, claves únicas y tamaño contra la versión anterior. Se
hace con la publicación que describe [reproceso de datos](reproceso-de-datos.md): escribir aparte,
auditar y recién después publicar.

El control también se puede exceder. El SRE Book recomienda «only validate invariants that cause devastation to
users», porque las reglas demasiado estrictas terminan abandonadas. Qué reglas escribir sobre las filas está en
[calidad de datos](../../Datos/Gobierno-y-calidad/calidad-de-datos.md).

## Qué hacer cuando un dato salió mal

1. **Frená la publicación.** Detener el proceso no alcanza si los tableros siguen leyendo la tabla mala. Frená
   también al que escribe y volvé a la versión anterior si la tabla la guarda. Si la tabla se llena desde un
   log o una captura de cambios, no la vuelvas sola: llevá al mismo corte la posición de lectura, como
   explica [migración y recuperación](../Arquitectura-de-datos/migracion-y-recuperacion.md).
2. **Delimitá el período.** Buscá la primera corrida mala y la última buena.
3. **Avisá a quienes consumen**, con el período y qué no usar, aunque falte la causa. El
   [linaje](../../Datos/Gobierno-y-calidad/metadatos-y-linaje.md) dice quiénes son.
4. **Arreglá la causa**, no las filas a mano.
5. **Reprocesá** el período, en orden de dependencia.
6. **Conciliá** contra el origen antes de cerrar.
7. **Publicá la corrección**: qué número cambió y cuánto.
8. **Escribí el control que lo habría encontrado.**

Los pasos son síntesis de la base. La urgencia depende de la medida que falló. En Spotify, si falla la
frescura, el cliente solo espera; si falla la completitud, se reprocesa y puede hacer falta involucrarlo:
un dato incompleto puede estar ya en una decisión.

No todo se recupera. El 14 de noviembre de 2024, una configuración en blanco activó en Cloudflare un modo que
enviaba los registros de todos los clientes. La sobrecarga hizo perder cerca del 55 % de los registros que
normalmente entregan, durante unas tres horas y media. Las protecciones existían sin configurar. Reprocesar
exige que el dato crudo haya quedado guardado en algún lado.

## Probar un cambio con datos parecidos a los reales

El código de un pipeline puede pasar sus pruebas y fallar con los datos de producción. El Workbook pide un
entorno previo con datos lo más parecidos posible a los reales. Hay cuatro formas, y se combinan:

- **Muestra fija.** Pocas filas elegidas, con los casos raros. Es rápida y no encuentra lo que nadie imaginó.
- **Esquema temporal por cambio.** La integración continua construye en un espacio propio solo las tablas
  modificadas y las que dependen de ellas. dbt, una herramienta de transformación en SQL, lo hace así y puede
  leer de producción lo que no cambió. Eso ahorra tiempo y mezcla datos de dos momentos (inferencia de la
  base).
- **Rama o clon de la tabla.** Se escribe sobre una versión aparte, sin copiar los archivos, si el
  [formato de tabla](../Tablas-abiertas/formato-de-tabla.md) lo permite.
- **Corrida paralela.** La versión nueva procesa lo mismo que la vigente y se comparan los resultados. Es la más
  cara y la que más muestra.

Copiar producción copia también los datos personales. Qué se puede usar está en [privacidad de datos
personales](../../Datos/Gobierno-y-calidad/privacidad-de-datos-personales.md).

## Cada objetivo suma una alerta: empezar por pocas tablas

Cada objetivo necesita una medición, un dueño y alguien que atienda la alerta. Con doscientas tablas vigiladas
y dos personas, las alertas se ignoran. Un orden razonable (lectura de la base):

1. Elegí las tres a cinco tablas que se miran para decidir.
2. Poneles frescura, con la hora que necesita quien las usa.
3. Sumá completitud contra el origen donde haya plata.
4. Dejá la corrección para las pocas reglas que, si se rompen, hacen daño.

Pasar de «a las 8:00» a «cada cinco minutos» cambia el diseño, como explica [lote o
flujo](../Procesamiento/lote-o-flujo.md).

> [!NOTE]
> Sin fuente todavía: un método para fijar objetivos de volumen cuando no se puede contar en el origen, y un
> informe público de un equipo de analítica que cuente un error de métricas y su reproceso.

## Calidad, observabilidad y SLA son otras cosas

- **Calidad de datos.** La calidad dice si las filas cumplen reglas. La confiabilidad fija cuánto
  incumplimiento se tolera y qué se hace al pasarlo.
- **Observabilidad de datos.** Es el nombre comercial de las herramientas que miden frescura, volumen y
  esquema. Miden; no fijan el objetivo ni responden.
- **Acuerdo de servicio (SLA).** Es una promesa a otro, con consecuencias. En datos suele ir en un
  [contrato de datos](contrato-de-datos.md).
