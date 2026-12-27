---
resumen: >-
  La regulación de IA vigente más desarrollada, la de la Unión Europea, exige según el riesgo del uso y no
  según el modelo: prohíbe algunos usos, pide controles en los de alto riesgo y transparencia en otros, con
  fechas escalonadas hasta 2030; los marcos de NIST e ISO son voluntarios.
estado: vigente
estabilidad: volatil
fuentes:
  - "Reglamento (UE) 2024/1689, texto original, considerando 12, arts. 2, 3, 5, 6, 12, 14, 25, 26, 50, 86, 99, 101, 111, 113 y anexo III: https://eur-lex.europa.eu/eli/reg/2024/1689/oj"
  - "Reglamento (UE) 2026/1744, que lo modifica (DO L del 24-7-2026), pasajes sobre los arts. 3, 4, 5, 6, 25, 57, 75 a 75 quater, 99, 111 y 113: http://publications.europa.eu/resource/celex/32026R1744"
  - "Comisión Europea, marco regulatorio de IA, pasajes: https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai"
  - "Comisión Europea, cronograma del AI Act Service Desk, pasajes: https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act"
  - "NIST AI 100-1, AI RMF 1.0, pasajes: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf"
  - "NIST SP 2400-101, borrador de SI RMF 2.0, pasajes: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.2400-101.ipd.pdf"
  - "ISO/IEC 42001:2023, solo la ficha de la norma, que es paga: https://webstore.iec.ch/en/publication/90574"
  - "Disposición 2/2023 de la Subsecretaría de Tecnologías de la Información (Argentina), pasajes: https://www.argentina.gob.ar/normativa/nacional/disposici%C3%B3n-2-2023-384656/texto"
  - "Resolución AAIP 161/2023 (Argentina), pasajes: https://www.argentina.gob.ar/normativa/nacional/resoluci%C3%B3n-161-2023-389231/texto"
  - "AAIP, guía de IA responsable, nota del 27-9-2024: https://www.argentina.gob.ar/noticias/guia-de-la-aaip-para-usar-la-inteligencia-artificial-de-manera-responsable"
  - "IA/.investigacion/agentes-identidad-y-regulacion.md (sección 3)"
aliases: [AI Act, Reglamento de IA, ley de IA, EU AI Act, Digital Omnibus on AI, NIST AI RMF, SI RMF, ISO 42001, alto riesgo, regulación de inteligencia artificial]
creado: 2026-12-26
revisado: 2026-12-27
---

# Regulación de IA

La regulación de IA vigente más desarrollada, la de la Unión Europea, exige según el riesgo del uso y no
según el modelo: prohíbe algunos usos, pide controles en los de alto riesgo y transparencia en otros, con
fechas escalonadas hasta 2030; los marcos de NIST e ISO son voluntarios.

> [!WARNING]
> Es información general, no asesoramiento legal. Si una norma alcanza a un caso concreto lo dice un abogado. Las
> fechas se leyeron el 2026-12-26 en los dos reglamentos publicados y se compararon con las páginas de la Comisión
> Europea. No se leyó un texto consolidado. «La más desarrollada» es lectura de la base sobre las normas que revisó.

## A quién alcanza el reglamento europeo

El Reglamento (UE) 2024/1689, conocido como AI Act, no mira solo dónde está la empresa. Alcanza a quien pone un
sistema en el mercado de la Unión y también a proveedores y usuarios profesionales de otros países «where the
output produced by the AI system is used in the Union» (art. 2). Una empresa argentina puede quedar adentro si
sus salidas se usan allá.

También alcanza a un modelo tabular, no solo a los de lenguaje. La definición abarca al sistema que «infers,
from the input it receives, how to generate outputs such as predictions, content, recommendations, or decisions»
(art. 3.1). El considerando 12 nombra el *machine learning* entre las técnicas y deja afuera las reglas
definidas solo por personas. Un puntaje de crédito para personas es, además, de alto riesgo, salvo que se use
para detectar fraude financiero (anexo III, punto 5 b).

Distingue sobre todo dos papeles:

- **Proveedor** (*provider*): desarrolla el sistema, o lo hace desarrollar, y lo ofrece o lo pone en servicio con su nombre, también para uso propio.
- **Responsable del despliegue** (*deployer*): lo usa bajo su autoridad, fuera de una actividad personal.

Los papeles cambian. Quien le pone su marca a un sistema de alto riesgo, lo modifica de forma sustancial o le cambia la
finalidad hasta volverlo de alto riesgo pasa a ser proveedor (art. 25). Integrar el modelo de otro en un producto propio
no deja todas las obligaciones del lado del otro (lectura de la base).

## La exigencia depende del uso

| Nivel | Qué entra | Qué se exige |
|---|---|---|
| Prohibido (art. 5) | manipulación dañina, puntuación social, inferir emociones en el trabajo o la escuela, salvo excepciones médicas o de seguridad; hay más | no hacerlo |
| Alto riesgo (art. 6) | productos del anexo I, o sus componentes de seguridad, que además requieren evaluación de conformidad por un tercero; y los usos del anexo III: empleo, educación, crédito, seguros de vida y salud, biometría, infraestructura crítica, justicia, migración y otros | gestión de riesgos, registros, supervisión humana, documentación |
| Transparencia (art. 50) | chats con personas, contenido sintético, *deep fakes* | avisar o marcar |
| El resto | la mayoría de los usos (lectura de la base) | capacitar al personal (art. 4) y las demás leyes |

La modificación de 2026 aclara que un sistema que solo da asistencia o comodidad no es un componente de
seguridad, salvo que su falla ponga en peligro la salud o la seguridad (art. 6). Un caso puede tener
obligaciones de más de un nivel. Los modelos de propósito general tienen, además, un capítulo propio, que no se
leyó en detalle.

**El mismo modelo, dos niveles.** Un asistente que contesta sobre envíos tiene que avisar que es una IA, salvo que sea
obvio. Si ese modelo ordena currículums, entra en el anexo III, punto 4, que nombra los sistemas para «analyse and
filter job applications». Cambió el uso, no el modelo (clasificación de la base sobre el texto).

El art. 6.3 deja salir del alto riesgo a un uso del anexo III que no plantea un riesgo significativo, por
ejemplo una tarea de procedimiento acotada. Esa salida no vale si el sistema perfila personas. Quien la usa
tiene que documentarla y registrar el sistema (art. 6.4).

## Qué le toca a ingeniería si el uso es de alto riesgo

- **Registros.** El sistema tiene que permitir «the automatic recording of events (logs)» durante su vida (art. 12). El responsable del despliegue conserva los que controla al menos seis meses, salvo que otra norma disponga otra cosa (art. 26).
- **Supervisión humana.** Quien supervisa tiene que poder entender los límites, ignorar o revertir una salida y detener el sistema (art. 14). El texto nombra el riesgo de confiar de más, «automation bias». Un botón de aprobar apretado en serie cumple mal ese fin; la evidencia está en [ejecución durable](../Agentes/ejecucion-durable.md).
- **Aviso.** Se informa a los trabajadores antes de usarlo en el lugar de trabajo, y a las personas sobre las que decide o ayuda a decidir (art. 26).
- **Explicación.** Una persona puede pedirle al responsable del despliegue «clear and meaningful explanations of the role of the AI system in the decision-making procedure and the main elements of the decision taken» (art. 86). Vale para decisiones basadas en un sistema del anexo III, menos los de infraestructura crítica, con efectos jurídicos o de peso similar que la persona considere perjudiciales para su salud, su seguridad o sus derechos. Hay excepciones legales, y no se aplica si otra norma de la Unión ya da ese derecho. Qué puede aportar el modelo está en [explicabilidad](../../Machine-learning/Aprendizaje/explicabilidad-de-modelos.md).

Los artículos 9 a 17 suman gestión de riesgos, gobierno de datos, documentación, exactitud y ciberseguridad para el
proveedor; acá solo se nombran. Las trazas de la [observabilidad](../Produccion/observabilidad-de-modelos.md) y los
[evals](../Evaluacion/evals.md) son buen material para esa evidencia, pero no equivalen a cumplir (lectura de la base).

## Las fechas, leídas el 2026-12-26

El Reglamento (UE) 2026/1744, llamado Digital Omnibus on AI, entró en vigor el 27-7-2026 y postergó el alto riesgo. Da
como motivo la demora de los estándares y de las autoridades nacionales.

| Fecha | Qué empieza a regir | Al 2026-12-26 |
|---|---|---|
| 1-8-2024 | Entrada en vigor del reglamento | pasada |
| 2-2-2025 | Definiciones, capacitación y prohibiciones originales | rige |
| 2-8-2025 | Modelos de propósito general, autoridades y sanciones, salvo las multas a esos modelos | rige |
| 27-7-2026 | Entrada en vigor de la modificación | rige |
| 2-8-2026 | Aplicación general, con la transparencia del art. 50 | rige |
| 2-12-2026 | Prohibición de generar imágenes íntimas sin consentimiento y material de abuso sexual infantil; fin del plazo para marcar contenido en sistemas que ya estaban en el mercado antes del 2-8-2026 | rige |
| 2-8-2027 | Un espacio de pruebas regulado por país; plazo para modelos de propósito general anteriores al 2-8-2025 | futura |
| **2-12-2027** | **Alto riesgo del anexo III** (antes, 2-8-2026) | futura |
| **2-8-2028** | **Alto riesgo del anexo I** (antes, 2-8-2027) | futura |
| 2-8-2030 | Alto riesgo ya existente destinado a autoridades públicas | futura |

La prórroga no alcanza a las prohibiciones ni a la transparencia: esas ya rigen. Un sistema de alto riesgo que
ya estaba en el mercado antes de su fecha queda alcanzado solo si después cambia de forma significativa su
diseño, con la excepción de las autoridades públicas (art. 111). El derecho a una explicación del art. 86 no
figura entre lo postergado, pero depende de que el sistema sea de alto riesgo; qué se puede exigir antes del
2-12-2027 es una pregunta para el abogado (lectura de la base).

La misma modificación suavizó el art. 4. Pide tomar medidas para apoyar la capacitación en IA del personal, y aclara que
no obliga a garantizar un nivel determinado.

## Las multas máximas

| Infracción | Tope |
|---|---|
| Prácticas prohibidas | EUR 35.000.000 o 7 % de la facturación mundial anual |
| Las obligaciones que lista el art. 99.4: proveedores, representantes, importadores, distribuidores, organismos notificados y arts. 26 y 50; desde la modificación, también 25.2 y 25.4 | EUR 15.000.000 o 3 % |
| Información falsa o incompleta a las autoridades | EUR 7.500.000 o 1 % |

Vale el mayor de los dos valores; para pymes, el menor. La modificación extiende ese trato a las empresas de mediana
capitalización, salvo en las prácticas prohibidas (art. 99.6 bis). En los sistemas que supervisa la Oficina de IA de la
Comisión, el segundo tope alcanza a cualquier obligación del reglamento (art. 75 quater). Son topes, no montos fijos.

## NIST e ISO ordenan el trabajo, pero no dan cumplimiento

**NIST AI RMF 1.0** es un marco voluntario de Estados Unidos. Ordena la gestión de riesgos en cuatro funciones: gobernar,
mapear, medir y gestionar. El 9-12-2026 NIST publicó un borrador que lo actualiza, **SI RMF 2.0**, y recibe
comentarios hasta el 8-2-2027. Las siglas SI son de *Super Intelligence*, un cambio de nombre. Al 2026-12-26, lo
vigente sigue siendo la versión 1.0.

**ISO/IEC 42001:2023** define un sistema de gestión de IA, y una organización se puede certificar. El texto es pago y no
se leyó. Certificarse no equivale a cumplir el reglamento europeo (lectura de la base).

## En Argentina

Al 2026-12-26, una búsqueda no exhaustiva no encontró una ley general de IA sancionada. Hay proyectos en el Congreso, y no se verificó su estado. Lo que sí hay:

- **La Ley 25.326**, cuando el sistema trata datos personales. Sus obligaciones están en [privacidad de datos personales](../../Datos/Gobierno-y-calidad/privacidad-de-datos-personales.md), y mandar esos datos a un modelo alojado afuera puede ser una transferencia internacional (lectura de la base).
- **Disposición 2/2023**: aprueba las «Recomendaciones para una Inteligencia Artificial Fiable», dirigidas al sector público.
- **Resolución AAIP 161/2023**: crea un programa de transparencia y protección de datos en el uso de IA. La AAIP es la autoridad de datos personales.
- **Guía de la AAIP** para entidades públicas y privadas. Se publicó en 2024 como versión preliminar; no se encontró la final.

No se revisaron normas provinciales ni sectoriales, como las del Banco Central o las de salud.

## Cuatro preguntas antes de llamar al abogado

1. ¿Hay clientes en la Unión Europea, o salidas del sistema que se usen ahí?
2. ¿Quién ofrece el sistema, o lo pone en servicio, con su nombre? ¿Quién lo usa?
3. ¿El **uso** está prohibido, figura en los anexos I o III, o pide transparencia? Se responde por cada uso, no una vez por modelo.
4. ¿Qué datos personales trata y a dónde viajan?

Conviene hacerlas al [planificar la aplicación](../planificar-una-aplicacion.md), porque registros y supervisión
cuestan más si se agregan al final (lectura de la base).

> [!NOTE]
> Sin fuente todavía: las directrices de la Comisión sobre el art. 6, los códigos de práctica, el estado de las normas
> armonizadas, las autoridades de cada país y qué diferencia de resultados entre grupos de personas se acepta.

La fuente viva para las fechas es el [cronograma de la
Comisión](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act). Para
el contenido, los arts. 2, 5, 6, 26 y 50 y el anexo III, leídos junto con la modificación de 2026.
