---
resumen: >-
  Anonimizar es transformar los datos hasta que nadie, con medios razonables, pueda volver a una
  persona; seudonimizar solo cambia el nombre por un código, y quien tenga la clave u otros datos para
  cruzar todavía puede volver.
estado: vigente
estabilidad: semi
fuentes:
  - "Grupo de Trabajo del Artículo 29, Opinión 05/2014 (WP216), en parte: https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf"
  - "CEPD, Directrices 02/2026 de anonimización, versión para consulta, en parte: https://www.edpb.europa.eu/system/files/2026-07/edpb_guidelines_202602_anonymisation_v1_en_0.pdf"
  - "CEPD, Directrices 01/2025 de seudonimización, versión para consulta, en parte: https://www.edpb.europa.eu/system/files/2025-01/edpb_guidelines_202501_pseudonymisation_en.pdf"
  - "Ley 25.326 (Argentina), arts. 2 y 11: https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/texact.htm"
  - "TJUE, C-413/23 P, SEPD contra JUR (4-9-2025), según resumen secundario: https://fpf.org/blog/rethinking-personal-data-the-cjeus-contextual-turn-in-edps-vs-srb/"
  - "Sweeney, Simple Demographics Often Identify People Uniquely (2000): https://dataprivacylab.org/projects/identifiability/paper1.pdf"
  - "Barth-Jones, The Re-Identification of Governor William Weld's Medical Information (2012): https://fpf.org/wp-content/uploads/2025/05/DBJ_Weld_Re-Identification.pdf"
  - "Sweeney, k-anonymity (2002), en parte: https://epic.org/wp-content/uploads/privacy/reidentification/Sweeney_Article.pdf"
  - "Li y otros, t-Closeness (ICDE 2007), en parte: https://www.cs.purdue.edu/homes/ninghui/papers/t_closeness_icde07.pdf"
  - "Ganta y otros, Composition Attacks (KDD 2008), abstract: https://arxiv.org/pdf/0803.0032"
  - "NIST SP 800-226, privacidad diferencial (2025), en parte: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-226.pdf"
  - "Stadler y otros, Synthetic Data (USENIX Security 2022), abstract: https://arxiv.org/pdf/2011.07018"
  - "Datos/.investigacion/borrado-y-anonimizacion.md (sección 3)"
  - "Datos/.investigacion/simulaciones-gobierno-borrado.md"
aliases: [anonimizar, seudonimizar, seudonimización, pseudonimización, disociación, reidentificación, cuasi-identificador, k-anonimato, k-anonymity, l-diversidad, privacidad diferencial, differential privacy, datos sintéticos]
creado: 2026-12-26
revisado: 2026-12-27
---

# Anonimización

Anonimizar es transformar los datos hasta que nadie, con medios razonables, pueda volver a una
persona; seudonimizar solo cambia el nombre por un código, y quien tenga la clave u otros datos para
cruzar todavía puede volver.

> [!WARNING]
> Lo legal es información general, no asesoramiento, consultada el 2026-12-26.

Sacar el nombre y el email no alcanza. Quedan columnas que parecen inofensivas y que juntas señalan a una
sola persona: los cuasi-identificadores, como el código postal, la fecha de nacimiento y el sexo. Si otra
lista tiene esas mismas columnas con nombres, se cruzan.

## El cruce, con números

En una simulación propia hay una ciudad inventada de 40.000 personas en 20 códigos postales. Una clínica
publica 2.000 fichas sin nombre, con código postal, fecha de nacimiento, sexo y diagnóstico. El atacante
tiene un padrón con nombre que cubre al 55 % de la ciudad. Busca, para cada ficha, si en el padrón hay
una sola persona que coincida:

| Qué se publica | Fichas únicas en la tabla | Con un solo candidato en el padrón | Nombre correcto | Nombre equivocado |
|---|---|---|---|---|
| Fecha completa, código postal, sexo | 1.998 | 1.073 | 1.052 | 21 |
| Mes y año, código postal, sexo | 1.881 | 838 | 521 | 317 |
| Año, código postal, sexo | 952 | 0 | 0 | 0 |
| Década, código postal, sexo | 2 | 0 | 0 | 0 |
| Década, zona de 10 códigos, sexo | 0 | 0 | 0 | 0 |

Con la fecha completa, el atacante le pone el nombre correcto a más de la mitad de la clínica. Pasar a
mes y año no lo frena: acierta 521 veces y además acusa a 317 personas equivocadas. Con el año, el padrón ya
no da un candidato único.

Pero 952 fichas siguen siendo únicas en la tabla. Un vecino que sabe que Ana se atendió ahí, y conoce su
año de nacimiento, encuentra su diagnóstico sin ningún padrón. **Lo que protege de un atacante puede no
proteger de otro.** Los números valen para esta ciudad, con fechas repartidas al azar.

El caso real más citado es parecido. Sweeney estimó con el censo de 1990 que el 87 % de la población de
Estados Unidos era probablemente única por código postal de cinco dígitos, sexo y fecha de nacimiento.

> [!IMPORTANT]
> **Única no quiere decir identificada.** Sweeney halló la ficha médica del gobernador Weld cruzándola
> con el padrón de Cambridge. Barth-Jones (2012) mostró que ese padrón tenía 54.805 personas, el 55 % de
> la ciudad, así que la coincidencia no daba certeza; cree que Weld era reidentificable sobre todo por ser
> una figura pública con una internación muy difundida. No niega el riesgo: discute generalizar desde ese
> caso.

## Un hash del email es un seudónimo

Reemplazar el email por su SHA-256 no lo anonimiza. Quien tenga una lista de emails calcula el hash de cada
uno y compara. En una prueba propia, una lista de tres emails reveló los dos de la tabla. Las directrices
europeas dan el mismo ejemplo con nombres.

Un hash con clave secreta (HMAC) frena esa prueba mientras la clave esté fuera del lago. Sigue siendo un
seudónimo: la misma persona da siempre el mismo código, y sus compras, lugares y horarios se acumulan
bajo él. La opinión europea de 2014 lo resume: «pseudonymisation is not a method of anonymisation».

## Tres preguntas para saber si alcanza

La opinión de 2014 pide revisar tres riesgos, y las directrices de 2026, todavía en versión para consulta,
los convierten en criterios:

1. **Aislar.** ¿Se puede separar el registro de una persona del resto?
2. **Vincular.** ¿Se pueden unir dos registros de la misma persona, en esta tabla o en otra?
3. **Inferir.** ¿Se puede deducir algo de alguien, aunque no se sepa cuál es su fila?

Según el borrador de 2026, si las tres respuestas son «no», los datos pueden considerarse anónimos. Con un solo
«sí», no se los puede dar por anónimos sin analizar más. Recomienda repetir la evaluación cada tanto, porque
aparecen otras listas para cruzar.

En Argentina el término es disociación: que la información «no pueda asociarse a persona determinada o
determinable» (Ley 25.326, art. 2). El art. 11 permite ceder sin consentimiento si los titulares, las personas de los datos, quedan
«inidentificables». No se encontró un criterio de la autoridad sobre cuándo se cumple.

> [!IMPORTANT]
> **¿Un seudónimo es dato personal para todos?** Para quien puede volver a la persona, sí. Para un tercero sin
> la clave, el Tribunal de Justicia de la Unión Europea sostuvo en 2025 que depende de si puede
> reidentificar con medios razonables (según un resumen; no se leyó la sentencia).

## Agrupar ayuda, y deja tres agujeros

**k-anonimato** es pedir que cada ficha comparta sus cuasi-identificadores con al menos otras k−1. Se
logra generalizando, como en la tabla, y suprimiendo lo que queda suelto. En la simulación, con década y
código postal, hay que quitar 167 de las 2.000 fichas para llegar a k = 5. Con década y zona no hace falta
quitar ninguna: el grupo más chico tiene 42. Se paga con detalle, porque ya no se puede comparar un código
postal con otro ni estudiar por edad exacta.

- **Todos iguales.** Si las cinco personas del grupo tienen el mismo diagnóstico, no hace falta saber cuál
  es Ana. La l-diversidad pide valores variados, y la t-cercanía, que el grupo se parezca al total.
- **Dos publicaciones.** Ana está en las tablas de dos hospitales. En una, su grupo tiene asma, VIH y
  diabetes; en la otra, VIH, hipertensión y depresión. Lo único en común es VIH. Ganta y otros (2008)
  mostraron que este cruce rompe el k-anonimato y varias de sus variantes.
- **Una columna olvidada.** El k se calcula sobre las columnas que alguien consideró cruzables. Un horario
  o un texto libre que quedó afuera no cuenta (lectura de la base).

## Entregar totales, con ruido si las consultas son muchas

Un total también filtra. Si ayer había 41 pacientes con un diagnóstico y hoy, después de una baja, hay 40,
la resta dice qué tenía quien se fue. Un mínimo de personas por celda no lo evita: 41 y 40 lo pasan.

La **privacidad diferencial** agrega un ruido calibrado para que el resultado cambie poco esté o no una
persona. Cuánto, lo fija ε: más chico, más ruido. En un conteo donde cada persona suma a lo sumo uno, el
ruido de Laplace desvía en promedio 1/ε: con ε = 1, una persona; con ε = 0,1, diez. Sobre 10.000 no se
nota; sobre 8, arruina el dato. Cada consulta nueva gasta presupuesto.

NIST recoge que valores menores que 1 se consideran razonables y que muchos despliegues usan entre 1 y 20,
donde los más altos «do not always provide meaningful real-world privacy». Agrega que cómo elegirlo es
una pregunta abierta. También hay que mirar qué se protege: un evento, un día o toda la historia de la persona.
Conviene usar una biblioteca probada, no ruido casero (lectura de la base).

Los **datos sintéticos** no son una salida automática. Stadler y otros (2022) encontraron que o no impedían
las inferencias o perdían utilidad.

## Cómo elegir qué entregar

1. **Alguien tiene que volver a la persona**, por ejemplo para avisarle algo: seudonimizá con la clave
   aparte y tratá la tabla como datos personales, con su [control de acceso](control-de-acceso-a-datos.md) y su
   [plazo](retencion-y-borrado.md).
2. **Alcanza con totales**: entregá totales con un mínimo por celda y sin restas posibles. Si las consultas son
   públicas o muchas, con privacidad diferencial.
3. **Hacen falta filas**: suponé que no son anónimas hasta evaluarlo. Dá acceso controlado en lugar de una
   descarga, y prohibí por contrato reidentificar.

Antes de publicar, intentá el ataque: listá los cuasi-identificadores, contá cuántas filas quedan solas y
cruzá con una lista que un tercero pueda conseguir. Si alguien reidentifica después, quitar el archivo no
recupera las copias descargadas.

Una [máscara](control-de-acceso-a-datos.md) tampoco anonimiza: esconde una columna a un usuario, y el dato
sigue debajo. La sección de criterios de las directrices de 2026 trae ejemplos de cada uno; conviene leerla
sabiendo que no es la versión final.
