---
tema: Machine learning
para: entender, medir y operar modelos que aprenden de datos propios (riesgo, demanda, abandono, fraude), sin investigar algoritmos nuevos
nivel: programa y conoce infraestructura; no sabe machine learning
escuela: aprendizaje supervisado sobre datos tabulares como caso central, con la medición antes que el algoritmo; la operación sigue la práctica de MLOps
fuera:
  - construir productos con un modelo de lenguaje ya entrenado, que vive en IA
  - estadística descriptiva, muestreo, significancia y causalidad, que viven en Datos/Estadistica
  - pipelines, tablas y eventos sobre los que corre el entrenamiento, que viven en Ingeniería de datos
  - investigación de arquitecturas nuevas, visión, audio y aprendizaje por refuerzo
  - el pronóstico de demanda como proceso de negocio, que vive en Cadena de suministro y logística
fuentes: []
preguntas:
  - "¿Por qué mi modelo anda bien en las pruebas y mal en producción?"
  - "El modelo tiene 98 % de acierto: ¿es bueno, y desde qué puntaje conviene actuar?"
  - "Tengo una tabla con historia: ¿con qué modelo empiezo y cómo sé que le gana a algo simple?"
  - "¿Cómo armo los datos de entrenamiento sin que se cuele información del futuro?"
  - "¿Cómo paso una versión nueva del modelo a producción y cómo vuelvo atrás?"
  - "¿Cuándo hay que reentrenar?"
aprobado: 2026-12-26
---

# Alcance: Machine learning

Machine learning explica cómo un programa ajusta una función a partir de ejemplos, cómo se sabe si
aprendió algo que sirve para casos nuevos y cómo se lo mantiene útil en producción. Es la segunda
parte del pedido del 2026-12-26 de documentar de manera agnóstica las verticales de datos e IA. El
alcance de IA dejaba afuera el ML clásico y preveía que fuera a Datos; por tamaño y lectores va como
tema propio.

## Árbol

```
Machine-learning/
  machine-learning.md            el todo: aprender de ejemplos, medir y operar; cuándo no hace falta
  Aprendizaje/                   cómo se ajusta un modelo y qué hace que sirva para casos nuevos
    perdida-y-optimizacion       qué error se minimiza y cómo se ajustan los parámetros
    generalizacion               sobreajuste, partición de los datos y validación cruzada
    fuga-de-datos                información que no va a estar al predecir y se cuela al entrenar
    familias-de-modelos          línea base, lineales, árboles y sus conjuntos; con cuál empezar
    redes-neuronales             capas, retropropagación, y cuándo se justifican
    explicabilidad-de-modelos    qué dice una explicación y qué no prueba
  Variables/                     cómo se representa el dato para el modelo
    construccion-de-variables    categorías, fechas, historia, faltantes
    variables-correctas-en-el-tiempo   ver solo lo que se sabía, y calcular igual al servir
  Medicion-de-modelos/           saber si sirve, para qué y para quién
    metricas-de-clasificacion    matriz de confusión, curvas y clases desbalanceadas
    error-de-prediccion          cuánto se equivoca un modelo que predice cantidades
    incertidumbre-de-una-metrica cuánto de una mejora es ruido
    umbral-de-decision           del puntaje a la acción, según el costo de equivocarse
    calibracion                  cuándo un 0,7 quiere decir 70 %
    medicion-por-segmentos       el promedio que esconde a quién le falla
  Operacion-de-modelos/          mantenerlo útil después del primer despliegue
    reproducibilidad-de-modelos  código, datos, parámetros y entorno
    registro-y-promocion         versiones, compuertas, sombra, canario y vuelta atrás
    modos-de-prediccion          por lote, en línea o sobre eventos, y qué hacer si falla
    monitoreo-de-modelos         qué cambió, si importa y qué mirar cuando la respuesta tarda
    reentrenamiento              cuándo volver a entrenar y con qué evidencia
    ficha: herramientas-de-machine-learning
  Fundamentos/                   glosario, fuentes, historia y desacuerdos, ruta de estudio con ejercicios
```

En el mismo cambio, IA suma:

```
IA/
  Produccion/Servir-modelos/     operar un modelo de lenguaje propio
    memoria-y-concurrencia       qué ocupa la memoria de la GPU y cuántos pedidos entran juntos
    paralelismo-de-inferencia    repartir un modelo, replicarlo o separar sus fases
    ruteo-por-cache-de-prefijo   mandar cada pedido a la réplica que ya leyó su comienzo
  Contexto/indice-vectorial      encontrar vecinos parecidos sin comparar contra todos
  Agentes/ejecucion-durable      que un agente retome después de una falla sin volver a ejecutar los pasos registrados
  Agentes/identidad-delegada     que un agente vea solo lo que puede ver su usuario
  Fundamentos/regulacion-de-ia   qué exigen las normas según el riesgo del uso
```

Preguntas que suma IA: ¿cómo logro que un agente vea solo lo que puede ver su usuario?; ¿cuántos
pedidos a la vez aguanta un modelo propio y qué hago cuando no alcanza?; si se cae el proceso a mitad
de una tarea del agente, ¿cómo sigue sin repetir lo que ya hizo?

## Supuestos

- El dato tabular es el caso central, porque es el que aparece en la mayoría de los productos y procesos.
- Las bibliotecas y plataformas se nombran en la ficha fechada; el resto habla del mecanismo.
- Tras investigar se separaron las métricas de clasificación de las de cantidades, y el monitoreo del
  reentrenamiento, porque responden a decisiones distintas; y se sumaron incertidumbre y explicabilidad.
- Los modelos de lenguaje por dentro (tokens, atención, entrenamiento) ya están en IA/Modelos y se enlazan.
