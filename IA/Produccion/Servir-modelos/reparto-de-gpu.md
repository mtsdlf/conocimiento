---
resumen: >-
  Repartir GPU entre equipos es decidir quién usa las placas, cuánto le toca y qué pasa cuando no
  alcanzan: cuota por equipo, préstamo de lo que sobra y una regla para devolverlo.
estado: borrador
estabilidad: semi
fuentes:
  - "Kueue, Cluster Queue: https://kueue.sigs.k8s.io/docs/concepts/cluster_queue/"
  - "Kueue, Preemption: https://kueue.sigs.k8s.io/docs/concepts/preemption/"
  - "NVIDIA, Time-Slicing GPUs in Kubernetes: https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html"
  - "NVIDIA, MIG User Guide, Introduction: https://docs.nvidia.com/datacenter/tesla/mig-user-guide/introduction.html"
  - "Kubernetes, Schedule GPUs: https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/"
  - "Kubernetes, Resource Quotas: https://kubernetes.io/docs/concepts/policy/resource-quotas/"
  - "Kubernetes, Dynamic Resource Allocation: https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/"
aliases: [compartir GPU, GPU sharing, cuotas de GPU, MIG, time-slicing, Kueue, GPU quota]
creado: 2027-01-01
revisado:
---

# Reparto de GPU

Repartir GPU entre equipos es decidir quién usa las placas, cuánto le toca y qué pasa cuando no alcanzan: cuota por equipo, préstamo de lo que sobra y una regla para devolverlo.

Una GPU es cara, y darle placas fijas a cada equipo deja algunas ociosas mientras otros esperan. El problema tiene dos partes que conviene no mezclar: cómo se turnan las placas **enteras** y cuándo conviene **partir** una. Cuánta memoria necesita cada modelo está en [memoria y concurrencia](memoria-y-concurrencia.md).

## Cuota, préstamo y devolución

Un clúster con 8 GPU y dos equipos, con 4 de cuota cada uno y trabajos de una placa (ejemplo de la base):

| Momento | Equipo A | Equipo B | Qué pasa |
|---|---|---|---|
| A la noche | pide 6 | pide 0 | A usa sus 4 y toma 2 prestadas |
| A la mañana | usa 6 | pide 4 | quedan 2 libres; faltan las 2 que usa A |
| Con devolución | baja a 4 | usa 4 | se desaloja trabajo de A |
| Sin devolución | usa 6 | usa 2 y espera | B espera a que A termine |

La última fila es la que sorprende. En Kueue, un sistema de colas para Kubernetes, los grupos de un mismo *cohort* se prestan cuota sin usar, pero recuperarla por desalojo **viene apagado**: `reclaimWithinCohort` vale `Never` por defecto. Hay que activarlo.

Tres valores definen el trato de cada equipo:

- `nominalQuota`: lo que le toca.
- `borrowingLimit`: cuánto puede tomar de otros, como máximo.
- `lendingLimit`: cuánto presta, como máximo. Lo que no presta le queda siempre disponible.

Cada trabajo entra o sale entero. Si B pidiera las 4 placas en un solo trabajo, sin devolución no usaría las 2 libres: esperaría.

Desalojar tiene costo: el trabajo interrumpido se pierde si no guarda avances. Por eso se presta a trabajos que se pueden cortar, como entrenamientos con puntos de control o lotes, y un servicio con usuarios esperando corre dentro de la cuota propia (criterio de la base).

Kueue también define si un trabajo grande que no entra frena a los de atrás. Con `BestEffortFIFO`, el valor por defecto, los chicos pasan; con `StrictFIFO`, esperan. Con el primero, un pedido de muchas placas puede quedar postergado mientras sigan entrando chicos (inferencia de la base).

Sin una cola, la cuota simple de Kubernetes, `requests.nvidia.com/gpu: 4` por espacio de nombres, pone un tope pero no presta (lectura de la base).

## Partir una placa

En Kubernetes la GPU se pide por unidad, en los límites del contenedor. Si un modelo chico deja casi toda la placa libre, hay dos formas comunes de compartirla:

| | Turnos (*time-slicing*) | Partición (MIG) |
|---|---|---|
| Cómo | Los procesos se alternan sobre la misma placa | La placa se divide en hasta siete instancias, en el hardware |
| Memoria | Compartida, sin aislar | Propia de cada instancia |
| Si uno falla | Puede afectar a los demás | Aislado |
| Qué placas | También las viejas | Desde la arquitectura Ampere, las que lo soportan |
| Para | Pruebas de un mismo equipo | Equipos o clientes distintos |

La última fila es criterio de la base. Con turnos, pedir dos réplicas no da el doble: NVIDIA aclara que no garantiza una parte proporcional del cálculo.

Los turnos son mala idea para un servidor de modelos que reserva casi toda la memoria de la placa: el segundo no entra (lectura de la base).

Kubernetes sumó además una forma de pedir dispositivos por sus características, DRA (*Dynamic Resource Allocation*), estable desde la versión 1.35. Con DRA, por defecto, un trabajo de más prioridad no desaloja a otro que ya tiene la placa: se queda esperando. El soporte para eso está en alfa desde la 1.38.

## Por dónde empezar

1. Medí el uso real de cada placa durante una semana, antes de repartir nada.
2. Placa entera por defecto.
3. Cuota por equipo que sume el total, con préstamo y devolución activados.
4. Lo que atiende usuarios, dentro de la cuota; lo que se puede cortar, en lo prestado.
5. Partí con MIG solo si hay modelos chicos que dejan placas casi vacías.

El orden es criterio de la base.

## Todo reservado y las placas ociosas

Es la falla típica: la cola dice que no hay lugar y las placas están al 10 %. Reservar no es usar. Se ve comparando dos números por equipo: GPU asignadas y uso medido. Si alguien reserva y no usa, se le baja la cuota o se corta la reserva después de un tiempo sin actividad.

Con turnos esa medición se complica: el exportador de métricas de NVIDIA no puede asociar el uso a cada contenedor.

La prueba de que el reparto anda es provocarla. Con los dos equipos pidiendo a la vez, cada uno tiene que llegar a su cuota, y con uno solo activo, las placas no tienen que quedar vacías.

> [!NOTE]
> Sale de la documentación de cada herramienta; no se corrió en un clúster. Sin fuente todavía: una comparación con método entre Kueue y otras colas.
