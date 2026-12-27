---
resumen: >-
  Un modelo es reproducible cuando se puede volver a obtener, o explicar por qué no sale igual, a partir
  del código, los datos, los parámetros, las semillas y el entorno con que se entrenó.
estado: vigente
estabilidad: estable
fuentes:
  - "Breck y otros, The ML Test Score (2017), pruebas Model 1 e Infra 1: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015), deuda de configuración y de reproducibilidad: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "PyTorch, Reproducibility, comienzo: https://docs.pytorch.org/docs/2.16/notes/randomness.html"
  - "scikit-learn, Controlling randomness: https://scikit-learn.org/stable/common_pitfalls.html#randomness"
  - "scikit-learn, Model persistence: https://scikit-learn.org/stable/model_persistence.html"
  - "Apache Iceberg, Maintenance, expiración de snapshots: https://iceberg.apache.org/docs/latest/maintenance/"
  - "Machine-learning/.investigacion/variables-y-operacion.md (sección 3)"
aliases: [reproducibilidad, reproducibility, semilla, random seed, determinismo, linaje del modelo, seguimiento de experimentos, experiment tracking]
creado: 2026-12-26
revisado: 2026-12-27
---

# Reproducibilidad de modelos

Un modelo es reproducible cuando se puede volver a obtener, o explicar por qué no sale igual, a partir
del código, los datos, los parámetros, las semillas y el entorno con que se entrenó.

Un cliente pregunta por qué se le rechazó un crédito en agosto. El modelo de agosto lo entrenó una persona que ya
no está, con un archivo en su máquina. Sin poder rehacerlo no se sabe con qué datos aprendió, ni se puede corregir
un error y medir solo ese cambio. Breck y otros nombran esos usos: auditar, depurar y comprobar que un refactor del
código de variables no cambió nada.

## Tres niveles, y casi siempre alcanza con los dos primeros

La clasificación es de esta base, de menor a mayor exigencia:

| Nivel | Qué se logra | Para qué alcanza |
|---|---|---|
| **Trazable** | se sabe con qué se hizo, aunque no se pueda repetir | auditar, investigar un incidente |
| **Equivalente** | se repite y las métricas dan dentro del ruido | cambiar de responsable, corregir y comparar |
| **Idéntico** | sale el mismo archivo, bit a bit | probar que un refactor no cambió nada |

La trazabilidad es barata y conviene tenerla siempre. La identidad puede costar velocidad y a veces no se consigue.

## Por qué fijar la semilla no alcanza

Un entrenamiento usa azar para partir los datos, elegir muestras e inicializar. La *semilla* fija esa secuencia. Aun
con semilla, quedan otras fuentes de diferencia:

- **El orden de las sumas.** Con decimales de máquina, `(0.1 + 0.2) + 0.3` da `0.6000000000000001` y
  `0.1 + (0.2 + 0.3)` da `0.6`. Varios hilos suman en el orden en que terminan, y millones de esas diferencias
  pueden llevar a otro modelo.
- **El orden de las filas.** Una consulta sin `ORDER BY` no promete ninguno.
- **La plataforma.** PyTorch, una biblioteca de redes neuronales, avisa: «Completely reproducible results are not
  guaranteed across PyTorch releases, individual commits, or different platforms». Tampoco entre CPU y GPU con la
  misma semilla. Su modo determinista suele ser más lento.

Breck y otros ponen como ideal que dos entrenamientos den modelos idénticos, y reconocen que en la práctica muchas
veces no pasa.

## La partición que se mueve al agregar un cliente

Un error común es partir con una semilla y creer que el conjunto de prueba quedó fijo. El programa parte 1.000
clientes, agrega uno y vuelve a partir:

```python
import random, hashlib

def sorteo(ids):
    ids = sorted(ids); random.Random(7).shuffle(ids)
    return set(ids[:len(ids) // 5])

def por_hash(ids):
    h = lambda i: int(hashlib.sha256(f"abandono-1:{i}".encode()).hexdigest(), 16)
    return {i for i in ids if h(i) % 100 < 20}

antes, despues = list(range(1000)), list(range(1001))
for f in (sorteo, por_hash):
    a, d = f(antes), f(despues)
    print(f.__name__, len(a), len((a ^ d) - {1000}))
```

Corrido con Python 3.13, imprime `sorteo 200 197` y `por_hash 185 0`. Con el sorteo, un solo cliente nuevo cambió
de lado a 197 de los 1.000. Clientes que el modelo anterior usó para entrenar pasan a la prueba del nuevo, y la
comparación entre los dos deja de ser limpia. Con el hash, cada cliente queda siempre en el mismo lugar; el precio es
que el tamaño es aproximado, 185 en lugar de 200. Es la idea de repartir claves con un hash estable en vez de por
posición.

Si el caso exige probar con datos posteriores, manda la partición por fecha, que se explica en
[generalización](../Aprendizaje/generalizacion.md).

## La consulta guardada no guarda los datos

Guardar el SQL deja escrito qué se pidió. Si la tabla cambió, la misma consulta devuelve otra cosa. Hay dos formas de
fijar los datos:

1. **Copiar el conjunto de entrenamiento** a un lugar que no se modifica y anotar su huella. Ocupa espacio y crea
   otra copia de datos personales, con sus [plazos de
   borrado](../../Datos/Gobierno-y-calidad/Control-y-ciclo-de-vida/retencion-y-borrado.md).
2. **Apuntar a una versión de la tabla**, si el [formato](../../Ingenieria-de-datos/Tablas-abiertas/formato-de-tabla.md)
   las guarda. Las versiones se vencen: la documentación de Iceberg recomienda expirarlas con regularidad. Hay que
   etiquetar esa versión para que el
   [mantenimiento](../../Ingenieria-de-datos/Tablas-abiertas/mantenimiento-de-tablas.md) no la borre, con
   vencimiento y anotada en el inventario de copias: la etiqueta también retiene a quien pidió que lo borren.

Si un pedido de borrado obliga a quitar a alguien de esos datos, el modelo ya no se podrá rehacer idéntico. Queda la
trazabilidad (lectura de la base).

## Lo que se anota en cada entrenamiento

La lista es criterio de la base. Va junto al modelo, escrita por el proceso y no a mano:

```yaml
modelo: abandono
version: 12
commit: 9f3c2e1
datos: {tabla: ejemplos_abandono, version: 8841, corte: 2026-11-30, filas: 412000}
particion: {metodo: hash, sal: abandono-1, prueba: 0.2}
parametros: {profundidad: 6, tasa: 0.1, arboles: 400}
semilla: 7
entorno: registro.example.com/entrenar@sha256:…   # huella, no etiqueta
metricas: {auc_prueba: 0.81}
umbral: 0.32
```

Los valores son inventados. El entorno va con la huella de la imagen porque una etiqueta como `latest` puede apuntar
mañana a otra cosa. Importa más que en un servicio común: scikit-learn, una biblioteca de Python, dice que cargar un
modelo con otra versión es «entirely unsupported and inadvisable». Puede cargar y dar resultados distintos.

Sculley y otros agregan la configuración. Debe vivir en el repositorio, pasar por revisión y permitir ver de un
vistazo en qué difieren dos modelos.

## Una sola semilla puede engañar

Fijar la semilla hace repetible el resultado, no más confiable. Si con la semilla 7 el modelo nuevo gana por 0,004 y
con otras cuatro pierde, la mejora era suerte.

> [!IMPORTANT]
> La documentación de scikit-learn da los dos consejos. Para repetir una ejecución, pide quitar todo uso de
> `random_state=None`. Para que la validación cruzada refleje también esa variación, recomienda dejar variar el azar
> del modelo y fijar solo el de las particiones.

Los dos conviven: se entrena con varias semillas anotadas, se informa la dispersión y se publica una versión con la suya
(lectura de la base). Cuánto de una diferencia es ruido lo trata [incertidumbre de una
métrica](../Medicion-de-modelos/incertidumbre-de-una-metrica.md).

## Comprobarlo antes de necesitarlo

La prueba es que otra persona, en otra máquina, tome la ficha de la versión 12 y la rehaga. Si no puede, el dato que le
faltó es el que hay que agregar a la lista. Si puede y las métricas difieren más que entre semillas, hay algo sin anotar:
los datos cambiaron, falta una dependencia o el orden no está fijado (lectura de la base).

Rehacer un modelo no es lo mismo que confirmar su resultado. Un entrenamiento con [fuga de
datos](../Aprendizaje/fuga-de-datos.md) se reproduce perfecto y sigue estando mal.

Dónde se guarda cada versión y cómo llega a producción sigue en [registro y promoción](registro-y-promocion.md).
