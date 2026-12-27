---
tema: Ingeniería de datos
para: diseñar, operar y defender plataformas de datos que otros usan para analizar, entrenar modelos o alimentar productos; la leen quien construye plataformas y los agentes que trabajan con ellas
nivel: programa y conoce infraestructura (contenedores, redes, CI/CD, observabilidad); no se dan por sabidos los datos analíticos ni el procesamiento distribuido
escuela:            # neutral; donde el campo discute (warehouse o lakehouse, lote o flujo, centralizar o federar) van las posiciones con su evidencia
fuera:
  - "El recorrido del dato para quien analiza, y el panorama de ingesta, ETL y ELT, orquestación y almacenes: Datos/"
  - "Modelado dimensional, SCD y capa semántica: Datos/Modelado-y-almacenamiento/ y Datos/Visualizacion-y-BI/"
  - "Calidad, metadatos, linaje, datos maestros, privacidad y acceso: Datos/Gobierno-y-calidad/"
  - "SQL, transacciones y cómo está hecho un motor por dentro: Bases-de-datos/"
  - "Replicación, particionado, consenso, orden, outbox, saga y clave de idempotencia: Arquitectura/Sistemas-distribuidos/"
  - "Estilo de arquitectura guiado por eventos: Arquitectura/Estilos/event-driven.md"
  - "Entrenar y operar modelos: Machine-learning/ (tema previsto) e IA/"
  - "FinOps en general: Cloud/FinOps/"
fuentes: []
preguntas:
  - "¿Cómo reproceso tres meses de datos sin duplicar ni romper a quien los está leyendo?"
  - "Me piden tiempo real: ¿lo necesito o alcanza con lotes?"
  - "¿Warehouse administrado o lakehouse abierto para una empresa dada, y qué dato me haría cambiar de respuesta?"
  - "Un trabajo distribuido tiene casi todas las tareas terminadas y una que no termina nunca: ¿qué pasa y qué hago?"
  - "¿Qué garantiza de verdad «exactamente una vez» y dónde deja de valer?"
  - "Un equipo cambia una columna y se rompen tableros de otros: ¿cómo lo evito?"
aprobado: 2026-12-26
---

# Alcance: Ingeniería de datos

Ingeniería de datos explica cómo se construye y se opera la plataforma sobre la que otros analizan,
entrenan modelos o alimentan productos. Salió de una conversación del 2026-12-26 en la que se pidió
documentar de manera agnóstica todas las verticales de datos e IA. El alcance de Datos preveía
partirse si la ingeniería crecía y tenía otros lectores; este tema es esa parte. El mismo PR suma a
Bases de datos el interior del motor y a Arquitectura los fundamentos de los datos repartidos.

## Árbol

```
Ingenieria-de-datos/
  ingenieria-de-datos.md         el todo: qué es una plataforma de datos y cómo se conectan sus partes
  Procesamiento/                 cómo se calcula sobre más datos de los que entran en una máquina
    ejecucion-distribuida        etapas, tareas y shuffle
    sesgo-de-datos               una clave concentra el trabajo y retrasa a todos
    join-distribuido             difundir la tabla chica o redistribuir las dos
    lote-o-flujo                 cuándo se justifica procesar en continuo
    ficha: motores-de-procesamiento
  Tablas-abiertas/               una base confiable a partir de archivos
    almacenamiento-de-objetos    qué garantiza y qué no
    formato-columnar             bloques, codificación y estadísticas que evitan leer
    formato-de-tabla             la tabla como metadatos versionados
    commit-concurrente           varios escritores y un solo puntero
    cambios-por-fila             copiar al escribir o fusionar al leer
    evolucion-de-tabla           cambiar columnas y particiones sin reescribir
    mantenimiento-de-tablas      diseño físico, compactar, vencer versiones y limpiar
    catalogo-de-tablas           quién dice cuál es la versión vigente
    ficha: formatos-de-tabla-y-catalogos
  Pipelines/                     mover y transformar de forma repetible
    carga-incremental            traer solo lo nuevo, con tardíos y borrados
    reproceso-de-datos           rehacer un período sin duplicar (backfill)
    tarea-o-asset                orquestar pasos o declarar datos
    contrato-de-datos            el acuerdo entre quien produce y quien consume
    confiabilidad-de-datos       objetivos de servicio, incidentes y entornos
  Eventos/                       datos que no terminan
    log-de-eventos               el log particionado, durabilidad, retención y compactación
    grupo-de-consumidores        reparto, atraso, cuándo confirmar y mensajes que fallan
    esquema-de-eventos           versiones que conviven y compatibilidad
    captura-de-cambios           de la base al log: foto inicial, slots y borrados
    tiempo-de-evento             ventanas, watermarks y tardíos
    estado-y-checkpoints         recordar, recuperarse y el alcance de «exactamente una vez»
    ficha: plataformas-de-eventos
  Arquitectura-de-datos/         elegir, justificar y cambiar el diseño
    requisitos-de-una-plataforma volumen, frescura, concurrencia y restricciones con número
    warehouse-o-lakehouse        integrado o abierto, con el costo de salida
    eleccion-de-motores          un motor por patrón de acceso, y cuándo no sumar otro
    dominios-y-federacion        producto de datos, data mesh y su evidencia
    costo-de-una-plataforma      costo por unidad de valor y palancas
    migracion-y-recuperacion     cambiar de plataforma y volver de una falla
  Fundamentos/
    fundamentos-de-ingenieria-de-datos   historia, posiciones en conflicto e ideas que no se sostienen
    glosario-de-ingenieria-de-datos
    fuentes-de-ingenieria-de-datos
    ruta-de-ingenieria-de-datos          orden de estudio con ejercicios

Bases-de-datos/Interior-del-motor/       vertical nueva de un tema que ya está
    pagina-y-buffer-pool         por qué una base lee páginas y no filas
    registro-de-escrituras       WAL, durabilidad y recuperación a un punto
    arbol-b                      cómo está hecho un índice ordenado
    arbol-lsm                    escribir en orden y ordenar después
    versiones-de-fila            MVCC por dentro y la limpieza que exige
    optimizador-de-consultas     estadísticas, estimaciones y algoritmos de unión
    ejecucion-vectorizada        procesar columnas por lotes

Arquitectura/Sistemas-distribuidos/      componentes nuevos en una vertical que ya está
    replicacion                  copias, atraso y promoción
    particionado                 repartir por clave y qué se pierde
    consistencia-y-consenso      qué ve un lector, CAP, Raft y cómo frenar a un líder viejo
    orden-y-relojes              por qué la hora no alcanza para ordenar
```

## Supuestos

- Tema aparte y no verticales de Datos: Datos ya tiene siete, y este lector construye plataformas en
  lugar de analizar. Las notas de panorama de Datos quedan donde están y enlazan acá para ir más hondo.
- El interior del motor había quedado fuera de Bases de datos por pedido (2026-11-27). Se suma con el
  sí del 2026-12-26, y se corrige su `ALCANCE.md`.
- Los productos se nombran solo en las fichas y como fuente; las notas hablan del mecanismo.
- Machine learning, IA y gobierno van en PR siguientes.
- Tras la investigación (2026-12-26): `union-distribuida` pasó a `join-distribuido`, porque en SQL
  `UNION` es otra operación; la durabilidad del log quedó en `log-de-eventos`; la idempotencia de
  las cargas se explica una sola vez, en `reproceso-de-datos`; y `lote-o-flujo` es dueña de la
  decisión, mientras que Eventos explica los mecanismos.
- Seguridad y gobierno pesan en las certificaciones del campo y no son vertical acá: viven en
  Datos/Gobierno-y-calidad, que se amplía en otro PR.
