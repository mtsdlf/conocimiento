# Retención y borrado, anonimización y reforma argentina: informe de investigación

Fecha: 2026-12-26. Alimenta `retencion-y-borrado`, `anonimizacion`, su parte de la ficha `herramientas-de-gobierno-de-datos` y una corrección urgente a `privacidad-de-datos-personales.md`.

Marcas: **[L]** leí el texto o la sección citada (PDF o HTML bajado y convertido a texto); **[M]** solo abstract o metadatos, o página leída a través de un extractor que resume; **[S]** resumen secundario o del buscador. «Literal» indica cita copiada. Puntaje: A autoridad, P profundidad, E ejemplos, U unicidad (1 a 3).

No repito la mecánica de borrado dentro de una tabla o un log (`Tablas-abiertas/cambios-por-fila.md`, que ya dice «Lo borrado sigue estando»; `Eventos/`): enlazar.

---

## 0. Lo urgente

1. **Las multas argentinas cambiaron por ley el 22-12-2026.** El Presupuesto 2027 (art. 67 del texto sancionado) reescribe el art. 31 de la Ley 25.326: de 5 a 1.000.000 de unidades móviles de $20.000, o sea **$100.000 a $20.000 millones**. Al 26-12 no encontré promulgación ni publicación en el Boletín Oficial. La nota de privacidad (máximo «$ 100.000») y la de `Emprender/…/tratamiento-de-datos-por-cuenta-de-otro.md` quedan viejas en cuanto se publique.
2. **La «media sanción en Diputados el 24-6-2026» no se sostiene.** Detalle en §6.

---

## 1. Retención y borrado

### Fuentes

| Fuente | Tipo | A | P | E | U | Marca |
|---|---|---|---|---|---|---|
| CEPD, informe CEF 2025 sobre supresión https://www.edpb.europa.eu/system/files/documents/2026-02/edpb_cef-report_2025_right-to-erasure_en.pdf | Primaria | 3 | 3 | 2 | 3 | [L] (resumen, recomendaciones, problema 6) |
| CNIL, balance 2025 https://cnil.fr/fr/droit-effacement-bilan-cnil-action-europeenne | Primaria | 3 | 1 | 1 | 1 | [L] |
| ICO, Right to erasure https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/ | Primaria | 3 | 2 | 1 | 3 | [S] (la página devolvió 403) |
| LOPDGDD art. 32 https://www.boe.es/buscar/act.php?id=BOE-A-2018-16673 | Primaria (ley española) | 3 | 2 | 1 | 3 | [L] |
| RGPD art. 17 https://gdpr-info.eu/art-17-gdpr/ | Copia no oficial (EUR-Lex no respondió) | 2 | 2 | 1 | 1 | [L] |
| NIST SP 800-88r2 (sept. 2025) https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r2.pdf | Primaria | 3 | 3 | 2 | 3 | [L] (§3.2) |
| Ley 25.326, texto actualizado https://servicios.infoleg.gob.ar/infolegInternet/anexos/60000-64999/64790/texact.htm | Primaria | 3 | 2 | 1 | 2 | [L] |
| CCyC art. 328 https://servicios.infoleg.gob.ar/infolegInternet/anexos/235000-239999/235975/texact.htm | Primaria | 3 | 1 | 1 | 2 | [L] |
| CNIL, multa a EXTIA https://cnil.fr/en/sanction-failure-rights-individuals-extia | Primaria | 3 | 2 | 3 | 2 | [L] |
| Latham & Watkins sobre Deutsche Wohnen https://www.lw.com/en/news/2026/06/landgericht-berlin-i-hebt-dsgvo-millionen-bussgeld-weitgehend-auf-mit-signalwirkung-fur-ki | Secundaria, **abogados de la parte sancionada** | 2 | 2 | 3 | 2 | [L] parcial |

### Qué es y el mecanismo

Retención: plazo por conjunto de datos y finalidad, con un proceso que borra al vencer. Borrado a pedido: localizar a una persona en todas las copias y eliminarla o dejarla inutilizable. Son dos cosas: el borrado automático no contesta el pedido. En EXTIA la CNIL dijo (inglés, página oficial) que el borrado automático no eximía de informar a quien lo pidió; multa de **EUR 300.000** (21-7-2026): de «265 requests for erasure received by the company in 2024», más de tres cuartos sin tratar o mal tratados. [L]

### Plazos y norma

- Argentina, art. 4.7 (literal): «Los datos deben ser destruidos cuando hayan dejado de ser necesarios o pertinentes a los fines para los cuales hubiesen sido recolectados.»
- Art. 16.2 (literal): el responsable procede a la supresión «en el plazo máximo de cinco días hábiles de recibido el reclamo».
- Art. 16.4 (literal): «En el supuesto de cesión, o transferencia de datos, el responsable o usuario del banco de datos debe notificar la rectificación o supresión al cesionario dentro del quinto día hábil de efectuado el tratamiento del dato.»
- Art. 16.5 (literal): «La supresión no procede cuando pudiese causar perjuicios a derechos o intereses legítimos de terceros, o cuando existiera una obligación legal de conservar los datos.»
- Art. 16.7: conservar durante los plazos de las normas o del contrato con el titular. Art. 25.2: quien presta el servicio de tratamiento debe destruir al terminar, salvo autorización expresa.
- Obligación legal concreta: CCyC art. 328 (literal): «Excepto que leyes especiales establezcan plazos superiores, deben conservarse por diez años: a) los libros […]; b) los demás registros […]; c) los instrumentos respaldatorios». Que una factura obligue a conservar no autoriza a conservar el perfil de navegación del mismo cliente (lectura mía).
- UE: art. 17.3 exceptúa, entre otros, obligación legal (b) y «for the establishment, exercise or defence of legal claims» (e, literal). Art. 17.2: si se hicieron públicos los datos, «reasonable steps» para avisar a otros responsables. [L]
- Litigio (*legal hold*): el borrado programado tiene que poder suspenderse por persona o caso, con motivo y fecha de fin. No busqué fuente primaria sobre el deber de conservar en juicio en Argentina: hueco.

### España: bloquear antes de destruir

LOPDGDD art. 32 (literal): «El responsable del tratamiento estará obligado a bloquear los datos cuando proceda a su rectificación o supresión.» El bloqueo impide el tratamiento «incluyendo su visualización», salvo jueces, fiscalía y autoridades, «solo por el plazo de prescripción»; después se destruye. 32.4: si el sistema no permite bloquear o el esfuerzo es desproporcionado, «un copiado seguro» con evidencia de autenticidad, fecha y no manipulación. 32.5: la AEPD puede fijar excepciones. [L] Consecuencia de diseño: «borrar» en España tiene un estado intermedio con control de acceso. No es regla del RGPD. No encontré criterio de la AEPD específico sobre respaldos.

### Borrar a una persona de todas las copias

Inventario (lista propia, apoyada en los hallazgos del CEPD): base primaria; réplicas y réplicas diferidas; exportaciones y lago; versiones de tabla y retención del proveedor; log de eventos y temas compactados; colas de errores (*dead letter*); índices de búsqueda y vectoriales; cachés y CDN; logs de aplicación y trazas; respaldos y *snapshots*; entornos de prueba clonados de producción; proveedores (correo, CRM, analítica, soporte); planillas y adjuntos de correo; *features*, conjuntos de entrenamiento y modelos.

El CEPD: muchos responsables excluían los respaldos del alcance «by default, without providing a justification», y uno sostenía que los datos en correos quedaban fuera (literal). [L] Para hacerlo ejecutable hace falta linaje y un identificador de persona que atraviese sistemas (enlazar `metadatos-y-linaje.md` y `datos-maestros.md`).

Índices: en Elasticsearch, «the old version is not immediately removed but instead soft-deleted and marked with a "tombstone"»; se limpia en las fusiones de segmentos (literal, https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-forcemerge) [L]. S3 con versionado: un DELETE sin versión inserta un *delete marker* y el objeto «has not been erased» (literal, https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html) [L].

### Informe coordinado del CEPD (existe)

Acción coordinada 2025; adoptado el 10-2-2026 según el propio PDF («Adopted on 10 February 2026»), publicado el 18-2-2026 según la web. 32 autoridades, **764 responsables**. Siete problemas recurrentes; entre ellos la falta de procedimiento interno, los plazos de conservación, los respaldos y «inefficient anonymisation techniques […] as an alternative to deletion» (literal). Cumplimiento global «average». [L]

### Qué dicen las autoridades sobre respaldos

No hay una regla única; hay una posición práctica repetida.

- **CEPD** (literal): «it might not always be advisable to modify or delete information from back-ups. But, in that case, organisations should have appropriate procedures to keep track of erasure requests and comply with them on restored systems, as much as possible, in case of a data breach affecting the integrity of the organisation's system.» La mitad de las autoridades señaló preocupación; muchos responsables no tenían procedimiento y confiaban en la rotación. Recomienda (literal) «Verify that erasure has been carried out and be able to demonstrate such erasure.» Deja abierto qué significa «without undue delay» en respaldos y dice que podría dar guía. [L] Práctica citada como buena: reemplazar los datos por cadenas aleatorias dentro del respaldo.
- **ICO**: los respaldos están dentro del alcance; si no se pueden sobrescribir ya, hay que ponerlos «beyond use»: no usarlos para otra cosa, dejarlos hasta que rote el calendario y decírselo con claridad a la persona. La guía figura en revisión por la Data (Use and Access) Act. [S]
- **CNIL**: registra «des difficultés […] pour déterminer les durées de conservation ou supprimer les données personnelles des sauvegardes réalisées» (literal) [L]. No encontré en su texto una regla sobre cuándo purgar respaldos. Su guía de seguridad pide cifrarlos y probar la restauración: https://www.cnil.fr/fr/securite-sauvegarder [L]
- **AEPD**: nada específico hallado; rige el bloqueo del art. 32.

### Restaurar resucita borrados

Mecanismo: el respaldo es anterior al borrado; al restaurar vuelven las filas. Lo mismo al reprocesar un log o reconstruir un índice desde una copia vieja. Patrón (diseño propio, coherente con la cita del CEPD): un **registro de supresiones** fuera del sistema que se restaura, con identificador seudónimo, alcance y fecha, que se reaplica como paso obligatorio de la restauración y antes de reabrir tráfico; se prueba en los simulacros. El registro es a su vez dato personal: guardar lo mínimo y vencerlo cuando venza el último respaldo que contenga a la persona. No encontré un caso público documentado, con resolución, de sanción por borrados resucitados: hueco.

### Borrado criptográfico y sus límites

Mecanismo: se cifra lo de cada persona (o grupo) con una clave propia; borrar es destruir la clave. NIST lo admite como técnica de *purge* y para almacenamiento lógico o nube dice que «cryptographic erase may be the only viable purge sanitization technique option» (literal). Límites, literales de 800-88r2 §3.2 [L]:

- «Sanitization using CE should not be trusted on ISM that have been backed up or escrowed unless the organization has a high level of confidence regarding how and where the keys were stored and managed outside of the ISM.»
- Si las claves se pueden recuperar, «CE may not be an acceptable sanitization technique».
- Con KMS externo, la evidencia de destrucción puede limitarse a lo que registre el KMS, y la clave pudo respaldarse en otro lado.

Límites propios de datos (razonamiento mío): no alcanza a lo ya descifrado y derivado (índices, cachés, agregados, exportaciones, modelos); la clave por persona no sirve para escaneos analíticos que mezclan millones de filas cifradas; la rotación y el respaldo del almacén de claves pueden conservar la clave «destruida». AWS KMS: espera de 7 a 30 días antes de borrar una clave, y «Scheduling the deletion of a KMS key might not immediately affect data keys encrypted by the KMS key» (literal, https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html) [L]: una clave de datos en memoria sigue sirviendo. NIST 800-88 trata de medios de almacenamiento; extenderlo a registros por persona es una analogía. No leí ningún pronunciamiento del CEPD que diga que destruir la clave equivale a borrar en sentido del art. 17: hueco.

### Cómo se prueba

No se puede probar que no quede ninguna copia en el mundo; se prueba que se ejecutó un proceso sobre un inventario (lectura mía). Evidencia: pedido y verificación de identidad; lista de sistemas; por sistema, consulta previa, operación y consulta posterior; fecha de expiración física (versiones, respaldos); acuse de proveedores; excepciones con su base legal; respuesta a la persona. NIST 800-88r2 trae en su apéndice C un modelo de «Certificate of Sanitization» para medios [L, índice y §]. Cuidado: el registro de borrado no debe copiar los datos borrados.

### Casos

- **Deutsche Wohnen** (Berlín): multa de ~14,5 millones EUR (2019) por un archivo de inquilinos sin posibilidad de borrar; el TJUE (C-807/21, 5-12-2023) exigió culpabilidad para multar [S]; el Landgericht Berlin I la redujo en junio de 2026 a **900.000 EUR** [L, fuente de la defensa]. No sé si quedó firme.
- **Taxa 4x35** (Dinamarca, 2019): «anonimizaba» borrando nombres a los dos años pero conservaba el teléfono, sobre ~8,9 millones de viajes; la autoridad propuso multa de DKK 1,2 millones por vía penal. https://www.enforcementtracker.com/ETid-21 [S]. Resultado judicial: hueco. Es el mejor ejemplo didáctico de falsa anonimización usada como borrado.
- **AAIP** (2-11-2026): suspensión de la base de 5 ON LINE S.R.L. y sanciones por cobranza telefónica y por no atender supresiones. https://www.argentina.gob.ar/noticias/la-aaip-sanciono-empresas-por-incumplimientos-la-ley-ndeg-25326 [L]

### Se gana / se paga; cómo falla; cómo se decide; con qué se confunde

- Gana: menos daño en una filtración y menos costo. Paga: identificadores transversales, trabajos de borrado, reescrituras, pérdida de historia analítica.
- Falla: sistema fuera del inventario; la sincronización vuelve a crear a la persona desde el CRM; restauración; consumidor que reprocesa; respaldo inmutable más largo que lo prometido; borrado lógico presentado como físico. Se diagnostica con un usuario centinela: crearlo, pedir su baja y buscarlo en todos los almacenes a los N días y después de un simulacro de restauración (propuesta propia).
- Decisión: partición por fecha para retención (se borra la partición); identificador aislado en una tabla puente para que borrar la relación desvincule (ojo: eso es seudonimización hasta que se demuestre lo contrario); clave por persona solo donde no se pueda reescribir.
- Confusiones: borrado lógico, `DELETE` sin purga, archivar, bloquear, anonimizar, revocar acceso.

### Recurso canónico

Informe CEF 2025 del CEPD, §4.2.5 a 4.2.7; para claves, NIST 800-88r2 §3.2.

---

## 2. Borrado y aprendizaje automático

### Fuentes

| Fuente | Tipo | A | P | E | U | Marca |
|---|---|---|---|---|---|---|
| Bourtoule et al., SISA, IEEE S&P 2021 https://arxiv.org/pdf/1912.03817 | Paper | 3 | 3 | 2 | 3 | [M] |
| Thudi et al., USENIX Sec 2022 https://arxiv.org/pdf/2110.11891 | Paper | 3 | 3 | 2 | 3 | [M] |
| Shi et al., MUSE https://arxiv.org/pdf/2407.06460 | Benchmark | 3 | 3 | 3 | 2 | [M] |
| Zhang et al. (cuantización), ICLR 2025 https://arxiv.org/abs/2410.16454 | Paper | 3 | 2 | 3 | 3 | [M] |
| Cooper, Choquette-Choo et al. https://arxiv.org/pdf/2412.06966 | Posición | 3 | 3 | 2 | 3 | [M] |
| Carlini et al., USENIX Sec 2021 https://arxiv.org/pdf/2012.07805 | Paper | 3 | 3 | 3 | 3 | [M] |
| CEPD, Opinión 28/2024 https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf | Primaria | 3 | 3 | 1 | 3 | [L] parcial |

### Qué está demostrado

- Los modelos memorizan y se les puede extraer: de GPT-2, «hundreds of verbatim text sequences», incluidos «names, phone numbers, and email addresses», algunos presentes en un solo documento; los modelos grandes, más vulnerables (literal). [M]
- **Desaprendizaje exacto** = reentrenar sin el dato. SISA abarata eso partiendo los datos en fragmentos y cortes para reentrenar solo lo afectado; hay que diseñarlo antes de entrenar. [M]
- Legalmente: el CEPD considera que «AI models trained on personal data cannot, in all cases, be considered anonymous»; para serlo, la probabilidad de extraer datos del modelo u obtenerlos con consultas debe ser «insignificant» (literal). [L] No todo modelo es dato personal y ninguno queda fuera por defecto.
- Orden de borrar modelos: la FTC exigió a Everalbum (2021) eliminar «any facial recognition models or algorithms developed with Ever users' photos or videos» (literal). https://www.ftc.gov/news-events/news/press-releases/2021/01/california-company-settles-ftc-allegations-it-deceived-consumers-about-use-facial-recognition-photo [M]

### Qué no está demostrado

- Que un método **aproximado** haya borrado. Thudi et al.: la definición de cercanía al modelo reentrenado es incorrecta porque se obtiene el mismo modelo con datos distintos, y «even for a given training trajectory one cannot formally prove the absence of certain data points»; lo único auditable es haber usado un algoritmo determinado (literal el fragmento). [M]
- MUSE, ocho algoritmos sobre modelos de 7B: la mayoría evita la memorización textual «to varying degrees», pero «only one algorithm does not lead to severe privacy leakage», y degradan utilidad y no sostienen pedidos sucesivos (literal). [M]
- Lo «olvidado» puede volver: con restricciones de utilidad se retiene en promedio 21% a precisión completa y **83% tras cuantizar a 4 bits** (abstract de ICLR 2025). [M]
- Cooper et al.: desaprender no es «a general-purpose solution»; quitar información de los parámetros y suprimirla en las salidas son problemas distintos (literal el fragmento). [M]

Posición práctica (mía): para modelos propios chicos, reentrenar en ciclo fijo sin los suprimidos y guardar qué datos entraron en cada versión; para LLM, no afinar con datos personales y dejarlos en recuperación (RAG), donde sí se borran (índice incluido); un filtro de salida es supresión, no borrado.

### Recurso canónico

SISA §I para entender el exacto; Thudi y MUSE para no creerle al aproximado.

---

## 3. Seudonimización y anonimización

### Fuentes

| Fuente | Tipo | A | P | E | U | Marca |
|---|---|---|---|---|---|---|
| GT29, Opinión 05/2014 (WP216) https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf | Primaria | 3 | 3 | 3 | 3 | [L] parcial |
| CEPD, Directrices 01/2025 de seudonimización https://www.edpb.europa.eu/system/files/2025-01/edpb_guidelines_202501_pseudonymisation_en.pdf | Primaria, versión para consulta | 3 | 3 | 2 | 2 | [L] parcial |
| CEPD, **Directrices 02/2026 de anonimización** https://www.edpb.europa.eu/system/files/2026-07/edpb_guidelines_202602_anonymisation_v1_en_0.pdf | Primaria, **borrador** | 3 | 3 | 3 | 3 | [L] parcial |
| AEPD y SEPD, hash como seudonimización https://www.edps.europa.eu/sites/default/files/publication/19-10-30_aepd-edps_paper_hash_final_en.pdf | Primaria | 3 | 2 | 3 | 2 | [L] parcial |
| TJUE C-413/23 P, SEPD contra JUR (SRB), 4-9-2025 https://eur-lex.europa.eu/case/EN/C_413_23_P | Primaria | 3 | 3 | 2 | 3 | **[S]** (no pude abrir el texto) |

### Qué es

Seudonimizar: reemplazar identificadores de modo que volver a la persona exija información adicional guardada aparte. Sigue siendo dato personal para quien pueda usarla. Anonimizar: que nadie pueda identificar con medios razonablemente probables. Argentina llama «disociación» (art. 2, literal): «Todo tratamiento de datos personales de manera que la información obtenida no pueda asociarse a persona determinada o determinable»; permite ceder sin consentimiento si los titulares quedan «inidentificables» (art. 11.3.e) [L].

- WP216 (literal): «pseudonymisation is not a method of anonymisation. It merely reduces the linkability…». Tres riesgos: singularizar (*singling out*), vincular (*linkability*) e inferir. [L]
- Directrices 2026: reemplazan el marco por tres criterios, «No Record Isolation, No Linkage and No Inference»; si se pasan los tres, es anónimo; si falla alguno, hay que analizar más. La evaluación es por la perspectiva de cada entidad y hay que reevaluar periódicamente (una filtración puede obligar). Adoptadas para consulta el 7-7-2026; consulta cerrada el 30-10-2026 [S las fechas; L el resto]. No son finales. Aclaran que no interpretan las normas que obliguen a borrar el original.
- Directrices 2025: aunque el seudonimizador borre toda la información adicional, los datos son anónimos solo si cumplen las condiciones de anonimato (§22 aprox.). Un SHA-256 de un nombre se revierte hasheando todos los nombres que se tengan; usar secreto (clave) y, para funciones de un solo sentido, hashes de contraseña como argon2. [L]
- AEPD/SEPD: WP216 «establishes hash functions as a pseudonymisation technique»; para usarlo como anonimización hace falta análisis de riesgo del mensaje (entropía, datos vinculados). Un sal de un solo uso puede anonimizar. [L]
- **SRB** [S]: el TJUE (§86) sostuvo que los datos seudonimizados no son necesariamente datos personales en todos los casos y para toda persona: depende de si el receptor puede reidentificar con medios razonables. El deber de informar del responsable original se mide desde él, al momento de recoger, aunque el receptor no pueda identificar. Anuló la sentencia del Tribunal General y devolvió el caso. Comentario: https://fpf.org/blog/rethinking-personal-data-the-cjeus-contextual-turn-in-edps-vs-srb/
- Discusión abierta [S]: la Comisión propuso en el *Digital Omnibus* escribir esa definición relativa en el art. 4.1; el Consejo (mandato del 21-10-2026) la sacó y propuso un art. 25a sobre seudonimizados. No es ley. Verificar antes de citar.

Ejemplo: `sha256(email)` para «anonimizar» el lago. Falla: quien tenga una lista de emails lo revierte, y sirve para cruzar con terceros. Con HMAC y clave fuera del lago es seudonimización decente, no anonimato.

### k-anonimato, l-diversidad, t-cercanía

- k-anonimato (Sweeney 2002, https://epic.org/wp-content/uploads/privacy/reidentification/Sweeney_Article.pdf [L parcial]): cada registro es indistinguible de al menos k−1 en los cuasi-identificadores (fecha de nacimiento, sexo, código postal). Se logra generalizando y suprimiendo.
- Ataques: homogeneidad (todo el grupo tiene la misma enfermedad) y conocimiento previo; l-diversidad exige variedad del atributo sensible en cada grupo (Machanavajjhala 2006; no pude bajar el paper: [S]). l-diversidad cae ante el **sesgo** y la **similitud** (valores distintos pero semánticamente parecidos), y «is neither necessary nor sufficient to prevent attribute disclosure»; de ahí t-cercanía (Li et al., ICDE 2007, https://www.cs.purdue.edu/homes/ninghui/papers/t_closeness_icde07.pdf) [L parcial].
- **Ataque de composición** (Ganta et al., KDD 2008, https://arxiv.org/pdf/0803.0032): cruzando publicaciones independientes anonimizadas de poblaciones que se solapan se rompe la privacidad; afecta a k-anonimato y variantes (abstract) [M]. Es el que importa al operar: dos exportaciones seguras por separado pueden no serlo juntas.

### Privacidad diferencial

Fuente: NIST SP 800-226 (marzo 2025) https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-226.pdf (A3 P3 E3 U2) [L parcial].

- Promete: el resultado cambia poco (acotado por ε, y δ) según esté o no una persona; vale ante atacantes con información auxiliar y se compone entre publicaciones. No promete que no se aprendan cosas sobre vos a partir del grupo, ni reemplaza el control de acceso al dato crudo.
- La garantía son dos cosas: ε **y la unidad de privacidad** (qué es «una persona»: ¿un evento, un día, toda su historia?). Dos ε iguales no siempre son comparables. [L]
- En la práctica (literal): «ε of 0.1 generally provides strong privacy protection, and […] ε values less than 1 are considered to be reasonable […] many deployments of differential privacy have used larger values (i.e., 1 < ε ≤ 20) […] ε values on the larger end of this scale do not always provide meaningful real-world privacy». Y «How to set ε is still an active area of research».
- Ejemplo de letra chica: Tang et al. 2017 (https://arxiv.org/pdf/1709.02753) midieron en macOS 10.12 pérdida de hasta 16 por día en cuatro aplicaciones, con presupuesto renovado a diario [L parcial]. Versión vieja: no extrapolar a hoy.
- **Censo de EE. UU. 2020**: ε total 19,61 para los datos de redistritación (17,14 personas, 2,47 viviendas), subido respecto de la demo para ganar precisión. https://www.census.gov/newsroom/press-releases/2021/2020-census-key-parameters.html [L]. Discusión [S]: Ruggles sostuvo que un ε tan alto protege poco; Kenny et al. (https://arxiv.org/pdf/2105.14197), sobre una versión de demostración, que distorsionaba la redistritación; otros (boyd y Sarathy) discuten contra qué «verdad» se compara. Las dos críticas tiran en sentidos opuestos: demasiado ruido para unos, demasiado poca protección para otros.
- Se paga: exactitud, sobre todo en grupos chicos; presupuesto que se gasta con cada consulta; implementaciones con fallas (punto flotante, canales laterales). Para una empresa sin expertos: usar una biblioteca o el agregado con DP del motor, nunca ruido casero (lectura mía).

### Datos sintéticos

Stadler, Oprisanu y Troncoso, USENIX Security 2022, https://arxiv.org/pdf/2011.07018 [M]: los datos sintéticos «either [do] not prevent inference attacks or [do] not retain data utility»; no dan mejor compromiso que las técnicas tradicionales y la ganancia de privacidad es muy variable; los atípicos y minorías quedan expuestos (literal el primer fragmento). Contrapunto: generadores entrenados con DP sí tienen garantía formal, con su costo de utilidad (no leí paper que lo mida: hueco). Las directrices 2026 del CEPD piden evaluar si consultando datos sintéticos se puede inferir sobre una persona (criterio *No Inference*) [L].

### Reidentificación documentada

| Caso | Qué pasó | Matiz posterior | Fuente y marca |
|---|---|---|---|
| Sweeney, 2000 | «87% (216 million of 248 million)» de EE. UU. probablemente únicos con ZIP de 5 dígitos, sexo y fecha de nacimiento (censo 1990) | Es unicidad estimada, no identificación hecha | https://dataprivacylab.org/projects/identifiability/paper1.pdf [L] |
| Gobernador Weld, 1997 | Cruce de altas hospitalarias sin nombre con el padrón de Cambridge: seis personas con su fecha de nacimiento, tres varones, uno solo en su ZIP | **Barth-Jones 2012**: el padrón (54.805) cubría poco más de la mitad de ~99.000 habitantes (~45% fuera); Weld era reidentificable sobre todo por ser figura pública con una internación muy difundida. No niega el riesgo; niega la certeza y la generalización | https://fpf.org/wp-content/uploads/2025/05/DBJ_Weld_Re-Identification.pdf [L] |
| Netflix Prize | «With 8 movie ratings (of which 2 may be completely wrong) and dates that may have a 14-day error, 99% of records [can] be uniquely identified» (Narayanan y Shmatikov, S&P 2008) | La unicidad en el dataset exige información auxiliar para nombrar a alguien | https://arxiv.org/pdf/cs/0610105 [L] |
| AOL, 2006 | ~20 millones de búsquedas de más de 650.000 usuarios; el NYT identificó a Thelma Arnold, usuario 4417749 | Borrado a los 3 días, ya copiado: publicar no se deshace | https://en.wikipedia.org/wiki/AOL_search_log_release [L, secundaria] |
| Taxis de NY, 2014 | Licencia y medallón con MD5 sin sal; espacio chico, se revirtieron todos (~173 millones de viajes) | Trabajo posterior: aun con seudónimos perfectos, el cruce espacio-temporal reidentifica a la mayoría (>91% de los taxis) | https://www.helpnetsecurity.com/2014/06/24/improperly-anonymized-taxi-logs-reveal-drivers-identity-movements/ y https://ieeexplore.ieee.org/document/7796899 [S] |
| Rocher et al., 2019 | «99.98% of Americans would be correctly re-identified in any dataset using 15 demographic attributes»; el muestreo no salva | Es estimación de un modelo (AUC 0,84 a 0,97), no 99,98% identificados | https://doi.org/10.1038/s41467-019-10933-3 [M, abstract] |

Posición contraria general: defensores de la desidentificación bajo HIPAA (Barth-Jones) sostienen que, bien aplicada, el riesgo real es bajo y el costo de no publicar, alto. No leí una revisión sistemática de ataques exitosos (El Emam 2011): hueco.

### Cómo se decide

1. ¿Alguien necesita volver a la persona? Sí: seudonimizar con clave aparte y tratarlo como dato personal. 2. ¿Se puede entregar solo agregados? Umbral mínimo por celda y cuidado con restas entre consultas; DP si las consultas son muchas o públicas. 3. ¿Microdatos a terceros? Asumir que no son anónimos sin evaluación; contrato que prohíba reidentificar y acceso controlado en lugar de descarga. Para responder «saqué el nombre y el email, ¿ya es anónimo?»: no; probar los tres criterios.

Recurso canónico: Directrices 02/2026 del CEPD (criterios y ejemplos) con WP216 como texto estable; NIST 800-226 para DP.

---

## 4. Volátil (para la ficha), al 2026-12-26

| Producto | Qué retiene tras borrar | Fuente |
|---|---|---|
| BigQuery | *Time travel*: 7 días por defecto (configurable, máximo 7); luego *fail-safe* de 7 días más, no configurable | https://docs.cloud.google.com/bigquery/docs/time-travel [L] |
| Snowflake | *Fail-safe* de 7 días, «non-configurable», después del *Time Travel*; recuperación por Snowflake, *best-effort*. Ofrece además *Backups* propios, que retienen lo que se configure | https://docs.snowflake.com/en/user-guide/data-failsafe [L] |
| S3 versionado | DELETE simple deja *delete marker*; hay que borrar cada versión (o regla de ciclo de vida) | URL en §1 [L] |
| AWS Backup Vault Lock, modo *compliance* | Tras el período de gracia, nadie puede borrar los puntos de recuperación hasta que venzan, «by any user or by AWS» | https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html [L] |
| AWS KMS | Borrado de clave con espera de 7 a 30 días, 30 por defecto | URL en §1 [L] |
| Elasticsearch | Borrado marcado hasta la fusión de segmentos | URL en §1 [L] |

El respaldo inmutable (defensa contra *ransomware*) choca con el borrado: su retención fija el plazo real de supresión. Decidirlo antes de activar el candado. No relevé herramientas dedicadas de orquestación de pedidos de supresión ni de anonimización (ARX, OpenDP, etc.): hueco para la ficha.

---

## 5. Correcciones a notas existentes

- `privacidad-de-datos-personales.md`, «Qué arriesga quien no cumple»: ver §6. También puede cerrar «Actualización de las multas» y «La reforma a 2026».
- Misma nota, «Seudonimizar o agregar»: hay ahora criterio europeo (SRB, directrices 2025 y 2026) que no es derecho argentino; el art. 2 (disociación) y el 11.3.e son el ancla local.
- No encontré la Resolución AAIP sobre criterios de disociación vigente; no la busqué a fondo: hueco.

---

## 6. Reforma argentina y multas al 2026-12-26

### Multas: hecho nuevo

| Fuente | Tipo | Marca |
|---|---|---|
| Proyecto de Presupuesto 2027, art. 70 https://www.mecon.gob.ar/onp/documentos/presutexto/proy2027/ley/pdf/proy2027.pdf | Primaria (proyecto, no texto sancionado) | [L] |
| Palabras del Derecho, sanción https://www.palabrasdelderecho.com.ar/articulo/7189/El-Congreso-sanciono-el-Presupuesto-2027-con-un-acuerdo-universitario-de-$9,3-billones-y-superavit-financiero-proyectado | Secundaria | [L] |
| Bruchou & Funes https://bruchoufunes.com/aumento-sustancial-de-las-multas-por-infracciones-a-la-ley-de-proteccion-de-datos-personales/ | Secundaria (estudio) | [L] |
| Senado, prensa del 18-12-2026 https://www.senado.gob.ar/prensa/24730/noticias | Primaria; confirma que el Presupuesto volvió a Diputados, no menciona datos | [M] |

- Diputados convirtió en ley el Presupuesto el **22-12-2026** (144 a favor, 6 en contra, 85 abstenciones), aceptando cambios del Senado del 17-12. Su **art. 67** reforma el art. 31. Texto sancionado enlazado por Palabras del Derecho: https://www.hcdn.gob.ar/_ext/www3.hcdn.gob.ar/dependencias/dcomisiones/periodo-144/144-709.pdf (no lo abrí; hcdn rechaza pedidos automáticos).
- Texto del proyecto (literal, donde era art. 70): «Las multas se establecerán sobre la base de una unidad móvil de cuenta cuyo valor inicial se fija en PESOS VEINTE MIL ($20.000). El monto de las sanciones pecuniarias graduará entre un mínimo de CINCO (5) unidades móviles y un máximo de UN MILLÓN (1.000.000) de unidades móviles.» Actualización anual por IPC; mismas clases de sanción (apercibimiento, suspensión, multa, clausura, cancelación); graduación por reglamento. Las cifras coinciden con las dos fuentes sobre el texto sancionado.
- Bruchou lo llama todavía «el Proyecto» que «propone»; una nota de CiberLATAM del 26-12 (https://ciberlatam.com/noticias/argentina-cambia-multas-ley-25) dice que faltaban promulgación y publicación. No las encontré en el Boletín Oficial. **Antes de publicar la nota: verificar número de ley, publicación y vigencia.**
- **Resolución AAIP posterior a la 126/2024 que cambie la escala: no encontré ninguna.** La nueva ley deja «condiciones y procedimientos» a la reglamentación, así que cabe esperar una. No revisé el Boletín Oficial número por número.

### Reforma integral: en qué está

**No hay reforma integral aprobada ni, que se pueda confirmar, media sanción ni dictamen del Senado. Ley 25.326 vigente.** Límite: hcdn.gob.ar devolvió 403, así que el estado de los expedientes de Diputados no lo verifiqué en la fuente oficial.

Contra la afirmación del sitio secundario (que no tengo identificado):
- El 24-6-2026 hubo sesión, y la media sanción que se informa es la del «Súper RIGI» (130 a 106); la cobertura no menciona datos personales. https://www.infobae.com/politica/2026/06/24/diputados-en-vivo-ultimas-noticias-hoy-24-de-junio-sobre-la-votacion-del-super-rigi-y-el-pago-a-holdou/ [L: busqué el término en la página; agenda previa en notas, S]
- Expediente 644/25 del Senado (Doñate, ingreso a comisiones 09-05-2025): «ingreso del dictamen: SIN FECHA». https://www.senado.gob.ar/parlamentario/comisiones/verExp/644.25/S/PL [L, primaria]
- Marval (27-8-2026) describe el proyecto de Agustín Rossi, ingresado el 16-7-2026 (reingreso del texto de la AAIP de 2023, que perdió estado parlamentario), como pendiente, sin dictamen ni votación. https://www.marval.com/Publicacion/nuevo-proyecto-de-ley-de-proteccion-de-datos-17691?lang=en [M]
- IAPP (2-6-2026): proyecto 1751-D-2026 (Yeza), 72 artículos, deroga la 25.326; presentado, sin trámite informado. https://iapp.org/news/a/se-impulsa-un-nuevo-proyecto-de-reforma-del-r-gimen-de-protecci-n-de-datos-en-argentina [M]
- Otros: 3397-D-2026 (el de Rossi), 2580-D-2026 (cesión de datos en el Estado) [S].
- Posible origen de la confusión (conjetura): el buscador informó un dictamen en Diputados sobre el expediente 3862-D-2026 (uso abusivo de datos por entidades financieras, Orden del Día 0433/2026). No lo pude abrir ni confirmar. [S]

---

## Huecos

1. Publicación en el Boletín Oficial del Presupuesto 2027 y texto sancionado del art. 67.
2. Estado oficial de los expedientes de reforma en Diputados; identificar el sitio que afirma la media sanción.
3. Texto de C-413/23 P (párrafos literales) y de la guía ICO.
4. Posición de CNIL y AEPD específica sobre plazo de purga en respaldos; aceptación expresa del borrado criptográfico como supresión por alguna autoridad europea.
5. Caso público sancionado por borrados resucitados al restaurar.
6. Norma argentina sobre deber de conservación por litigio; criterios de la AAIP sobre disociación y supresión en respaldos.
7. Propagación a proveedores (arts. 19 y 28 RGPD) y cómo se verifica: no investigado más allá del art. 16.4 argentino.
8. Cachés y CDN: sin fuente.
9. Paper original de l-diversidad; PDF de Rocher; final de Taxa 4x35; firmeza de Deutsche Wohnen.
10. Herramientas para la ficha.

## Sobre la división del árbol

`retencion-y-borrado` y `anonimizacion` funcionan como dos notas. El desaprendizaje entra en la primera (enlazando a IA). La privacidad diferencial alcanza como sección de `anonimizacion`. La anonimización **no** debe presentarse como forma de borrar sin advertencia: el CEPD lo señala como uno de los siete problemas.

## Corrección posterior (2026-12-26)

- **§1, registro de supresiones.** La fecha tiene que llevar hora y zona: con el día solo, quien se dio de alta y de baja el mismo día sobrevive a la lista. El registro vence cuando no queda ninguna copia desde la que recargar a la persona (respaldos, log, exportaciones, índices viejos), no con el último respaldo. Pruebas en `simulaciones-gobierno-borrado.md`.
- **§1, borrado criptográfico.** Falta una condición previa: NIST 800-88r2 §3.2.2, citando ISO/IEC 27040, pide que el dato nunca se haya guardado sin cifrar en ese medio.
- **§1, inventario.** Las réplicas no siempre reciben el borrado. S3 no replica el borrado de una versión concreta (https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-what-is-isnot-replicated.html), y una publicación lógica de PostgreSQL puede excluir los `DELETE`.
