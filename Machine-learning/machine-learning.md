---
resumen: >-
  Machine learning es ajustar una función a partir de ejemplos para que acierte en casos que
  todavía no vio, y mantenerla útil cuando esos casos cambian.
estado: vigente
estabilidad: semi
fuentes:
  - "Zinkevich, Rules of ML, reglas citadas; practicante de Google: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015); experiencia de Google: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Kapoor y Narayanan, Leakage and the reproducibility crisis (2022), preprint: https://arxiv.org/abs/2207.07048"
  - "Machine-learning/.investigacion/aprendizaje.md"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md"
  - "Machine-learning/.investigacion/variables-y-operacion.md"
aliases: [ML, aprendizaje automático, aprendizaje supervisado, modelo predictivo, MLOps, ML engineering]
creado: 2026-12-26
revisado: 2026-12-27
---

# Machine learning

Machine learning es ajustar una función a partir de ejemplos para que acierte en casos que
todavía no vio, y mantenerla útil cuando esos casos cambian.

Un programa común lleva la regla escrita: «si debe más de tres cuotas, avisar». Un modelo la saca de
la historia: recibe miles de clientes pasados, con sus datos y con lo que terminó pasando, y ajusta
números internos hasta que su respuesta se parece a la real. Después recibe un cliente nuevo y
devuelve un puntaje. El tema trata sobre todo de ese caso, el **aprendizaje supervisado** (cada
ejemplo trae la respuesta) sobre tablas.

La idea que ordena el tema: el acierto sobre los ejemplos que el modelo ya vio dice poco. Importa
cómo le va con lo que viene, y eso solo se estima. Casi todas las fallas de este tema son maneras de
engañarse en esa estimación: un dato del futuro que se coló al entrenar, un promedio que tapa a un
grupo, un mundo que cambió desde que se midió (lectura de la base).

Dónde termina: construir con un modelo de lenguaje que entrenó otro es de [IA](../IA/ia.md). Medir una
muestra, la significancia y la causalidad son de [Estadística](../Datos/Estadistica/estadistica.md).
Las tablas y procesos que alimentan el entrenamiento son de
[Ingeniería de datos](../Ingenieria-de-datos/ingenieria-de-datos.md).

## De la historia a la decisión, y de vuelta

Las variables representan cada caso con lo que se sabía en ese momento. El aprendizaje ajusta el
modelo. La medición dice si sirve, para quién y desde qué puntaje conviene actuar. La operación lo
pone a responder, lo vigila y junta los casos nuevos con los que se vuelve a entrenar.

```mermaid
flowchart LR
  V[Variables] -->|describen cada caso a| A[Aprendizaje]
  A -->|entrega un modelo a| M[Medición]
  M -->|decide si pasa a| O[Operación]
  M -->|muestra qué falta en| V
  O -->|calcula de nuevo las| V
  O -->|devuelve lo que pasó a| M
```

- [Aprendizaje](Aprendizaje/aprendizaje.md) — qué se minimiza al entrenar, por qué un modelo puede memorizar sin aprender y con qué familia empezar.
- [Variables](Variables/variables.md) — cómo se convierte la historia en columnas, y cómo evitar que traigan información del futuro.
- [Medición de modelos](Medicion-de-modelos/medicion-de-modelos.md) — métricas, incertidumbre, calibración, segmentos y el paso del puntaje a la acción.
- [Operación de modelos](Operacion-de-modelos/operacion-de-modelos.md) — versiones, puesta en producción, vuelta atrás, monitoreo y reentrenamiento.
- [Fundamentos](Fundamentos/fundamentos-de-machine-learning.md) — de dónde viene el campo y qué discute, el [glosario](Fundamentos/glosario-de-machine-learning.md), las [fuentes](Fundamentos/fuentes-de-machine-learning.md) y la [ruta de estudio](Fundamentos/ruta-de-machine-learning.md).

El corte es de esta base.

## Antes de entrenar, probá si una regla alcanza

La primera de las *Rules of ML* de Zinkevich, escritas desde la experiencia de Google, es no tener
miedo de lanzar un producto sin machine learning. La tercera avisa lo contrario: una maraña de reglas
escritas a mano tampoco se puede mantener, y ahí conviene el modelo. Un modelo pide historia con la
respuesta anotada, alguien que lo vigile y una forma de volver atrás. Antes de pagar eso conviene
contestar tres preguntas (criterio de la base):

1. **¿Qué decisión cambia con el puntaje?** Si nadie va a actuar distinto, no hay nada que predecir.
2. **¿Cuánto acierta algo simple?** Una regla, el promedio o «lo mismo que la semana pasada» son la
   línea base. El modelo se justifica por lo que le gana, no por su acierto a secas.
3. **¿Vas a enterarte de cómo salió?** Sin la respuesta real, aunque llegue tarde, no se puede medir ni
   volver a entrenar.

Sculley y otros (2015), también de Google, describen el costo que viene después: el código del modelo
es una parte chica del sistema, y lo que lo rodea se mantiene durante años.

> [!IMPORTANT]
> **Las cifras de fracaso que circulan no tienen un estudio que las sostenga.** El «87 % de los
> proyectos nunca llega a producción» se repite sin una medición detrás. Los argumentos para dudar
> están en [Fundamentos](Fundamentos/fundamentos-de-machine-learning.md) y no necesitan esa cifra.

## Qué leer según el problema

- Si tenés que avisar qué clientes se van a ir: la [ruta](Fundamentos/ruta-de-machine-learning.md) recorre ese caso
  con datos inventados. Para uno propio, después de contestar las tres preguntas de arriba:
  1. Definir «se fue» y armar los datos: [Churn](../Datos/Analitica-de-producto/Retencion-y-churn/churn.md),
     [Variables correctas en el tiempo](Variables/variables-correctas-en-el-tiempo.md) y [Fuga de datos](Aprendizaje/fuga-de-datos.md),
     para no usar columnas como el motivo de la baja.
  2. Elegir el modelo: [Familias de modelos](Aprendizaje/familias-de-modelos.md), de la regla actual en adelante, y
     [Generalización](Aprendizaje/generalizacion.md), para probarlo con meses posteriores a los de entrenamiento.
  3. Medir y fijar a cuántos llamar: [Métricas de clasificación](Medicion-de-modelos/metricas-de-clasificacion.md);
     [Umbral de decisión](Medicion-de-modelos/umbral-de-decision.md), por costo o por cupo; [Calibración](Medicion-de-modelos/calibracion.md), [Medición por segmentos](Medicion-de-modelos/medicion-por-segmentos.md)
     e [Incertidumbre de una métrica](Medicion-de-modelos/incertidumbre-de-una-metrica.md).
  4. Operarlo: [Modos de predicción](Operacion-de-modelos/modos-de-prediccion.md), [Registro y promoción](Operacion-de-modelos/registro-y-promocion.md),
     [Monitoreo de modelos](Operacion-de-modelos/monitoreo-de-modelos.md) y [Reentrenamiento](Operacion-de-modelos/reentrenamiento.md).
  5. Comprobar que llamar sirve: se llama a una parte elegida al azar y se compara con el resto, como explica
     [Correlación y causalidad](../Datos/Estadistica/correlacion-y-causalidad.md). Acertar quién se va no prueba que llamar lo retenga.
- Si el modelo anda bien en las pruebas y mal en producción: [Fuga de datos](Aprendizaje/fuga-de-datos.md),
  [Variables correctas en el tiempo](Variables/variables-correctas-en-el-tiempo.md),
  [Generalización](Aprendizaje/generalizacion.md) y [Monitoreo de modelos](Operacion-de-modelos/monitoreo-de-modelos.md), en ese orden.
- Si te muestran un 98 % de acierto: [Métricas de clasificación](Medicion-de-modelos/metricas-de-clasificacion.md)
  e [Incertidumbre de una métrica](Medicion-de-modelos/incertidumbre-de-una-metrica.md).
- Si tenés que decidir desde qué puntaje actuar: [Umbral de decisión](Medicion-de-modelos/umbral-de-decision.md) y
  [Calibración](Medicion-de-modelos/calibracion.md).
- Si predecís cantidades (ventas, demora, demanda): [Error de predicción](Medicion-de-modelos/error-de-prediccion.md) y
  el [pronóstico de demanda](../Cadena-de-suministro-y-logistica/Planificacion/pronostico-de-demanda.md).
- Si tenés una tabla con historia y no sabés por dónde empezar: [Familias de modelos](Aprendizaje/familias-de-modelos.md) y
  [Construcción de variables](Variables/construccion-de-variables.md). Para saber si le gana de verdad a lo simple,
  [Incertidumbre de una métrica](Medicion-de-modelos/incertidumbre-de-una-metrica.md).
- Si el modelo decide sobre personas: [Medición por segmentos](Medicion-de-modelos/medicion-por-segmentos.md),
  [Explicabilidad de modelos](Aprendizaje/explicabilidad-de-modelos.md) y [Regulación de IA](../IA/Fundamentos/regulacion-de-ia.md).
- Si vas a poner o cambiar un modelo en producción: [Modos de predicción](Operacion-de-modelos/modos-de-prediccion.md) y
  [Registro y promoción](Operacion-de-modelos/registro-y-promocion.md).
- Si heredaste un modelo que nadie sabe rehacer: [Reproducibilidad de modelos](Operacion-de-modelos/reproducibilidad-de-modelos.md).
- Si te preguntan cada cuánto reentrenar: [Reentrenamiento](Operacion-de-modelos/reentrenamiento.md).

Todavía sin nota, con lo más cercano:

- Cuánta historia mínima hace falta para entrenar: [Incertidumbre de una métrica](Medicion-de-modelos/incertidumbre-de-una-metrica.md)
  dice cuántos casos hacen falta para medir, que es otra pregunta.
- A quién conviene contactar porque el contacto lo cambia (*uplift*), que puede no ser quien más riesgo tiene:
  [Incrementalidad](../Marketing/Medicion/incrementalidad.md) mide ese efecto en el conjunto, no cliente por cliente.
- Qué plazo, equipo y costo lleva un proyecto de este tipo: en general, [Capacidad y costo](../Gestion-de-proyectos/Planificacion/capacidad-y-costo.md),
  de Gestión de proyectos.
