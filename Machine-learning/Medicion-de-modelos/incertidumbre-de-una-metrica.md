---
resumen: >-
  La incertidumbre de una métrica es cuánto habría cambiado el número si al conjunto de prueba le
  hubieran tocado otros casos o si el modelo se hubiera entrenado otra vez; sin ella no se sabe si
  una mejora existe.
estado: vigente
estabilidad: estable
fuentes:
  - "Bouthillier y otros, Accounting for Variance in Machine Learning Benchmarks (MLSys 2021), muestreo del conjunto de prueba, resultados y recomendaciones: https://arxiv.org/pdf/2103.03098"
  - "Machine-learning/.investigacion/medicion-y-posicion-contraria.md (sección 1)"
aliases: [intervalo de confianza de una métrica, varianza de una métrica, ruido de evaluación, bootstrap, comparación de modelos, significancia de una mejora]
creado: 2026-12-26
revisado: 2026-12-27
---

# Incertidumbre de una métrica

La incertidumbre de una métrica es cuánto habría cambiado el número si al conjunto de prueba le
hubieran tocado otros casos o si el modelo se hubiera entrenado otra vez; sin ella no se sabe si
una mejora existe.

El modelo nuevo encuentra el 93 % de los fraudes y el viejo el 90 %. Antes de cambiarlo hay que saber si con otras
operaciones de la misma población habría pasado lo mismo. El conjunto de prueba es una muestra, y
la métrica que sale de él es una estimación. Qué dice y qué no dice un intervalo está en [muestreo e
inferencia](../../Datos/Estadistica/muestreo-e-inferencia.md#qué-dice-un-intervalo-de-confianza); acá se
aplica a la medición de un modelo.

## Cuenta la clase rara, no la tabla

La exhaustividad se calcula solo sobre los positivos. Un conjunto de 10.000 filas con 50 fraudes tiene
50 casos para estimarla. Si los casos son independientes, cada uno se encuentra o no, como una moneda
cargada, y el margen aproximado del 95 % es:

margen = 1,96 × √( p × (1 − p) / n )

donde p es la métrica y n es la cantidad de casos **de su denominador**. Bouthillier y otros (2021) comprobaron que ese
modelo binomial describe bien el ruido del acierto por muestreo de la prueba en sus tres casos de
clasificación, con imágenes y texto.

| Métrica | Valor | Casos en el denominador | Margen |
|---|---|---|---|
| Acierto | 98 % | 1.000 operaciones | ±0,9 puntos |
| Exhaustividad | 80 % | 50 fraudes | ±11 puntos |
| Exhaustividad | 90 % | 200 fraudes | ±4,2 puntos |
| Precisión | 16,4 % | 1.100 alertas | ±2,2 puntos |

(Cálculo propio.) Las dos últimas filas son del [ejemplo de la vertical](medicion-de-modelos.md) avisando desde 0,05.

La misma fórmula dice cuánto juntar. Para medir una exhaustividad cercana al 80 % con ±5 puntos hacen falta
unos 246 positivos. Con 2 % de fraude, son 12.300 operaciones. Agregar operaciones legítimas no achica
ese margen.

La fórmula falla con pocos casos o con métricas muy cerca de 0 o de 100 %: si se encontraron 10 de 10, da
un margen de cero, que es absurdo. Ahí se usa un intervalo binomial exacto (lectura de la base).

## Dos modelos se comparan caso por caso

Poner los intervalos de cada modelo uno al lado del otro desperdicia información, porque los dos se midieron
sobre los mismos fraudes. Lo que decide son los casos donde **difieren**.

De 200 fraudes, los dos modelos encuentran 172 y a los dos se les escapan 6. El viejo encuentra 8 que el
nuevo pierde, y el nuevo 14 que el viejo pierde. El viejo da 180 de 200, 90 %; el nuevo, 186, 93 %.
Los tres puntos de mejora salen de 14 contra 8.

El ***bootstrap*** estima cuánto se mueve esa diferencia. Arma muchos conjuntos de prueba sorteando casos del original con
reposición, y calcula la diferencia en cada uno:

```python
import random
random.seed(7)
# 200 fraudes: (lo detecta el viejo, lo detecta el nuevo)
casos = [(1, 1)]*172 + [(1, 0)]*8 + [(0, 1)]*14 + [(0, 0)]*6
difs = []
for _ in range(10_000):
    m = random.choices(casos, k=len(casos))
    difs.append(100 * sum(b - a for a, b in m) / len(m))
difs.sort()
print(difs[250], difs[9749])   # -1.5 7.5
```

El intervalo va de perder 1,5 puntos a ganar 7,5 (ejecutado en Python 3, sin bibliotecas). Los datos son compatibles con
que el nuevo sea algo peor. No prueban que sean iguales: faltan casos para saberlo.

Sirve para casi cualquier métrica, también las que no tienen fórmula simple, porque solo exige recalcularla en cada
sorteo. Cuesta cómputo y no corrige una prueba mal elegida: si faltan los fraudes de un país, todas las muestras
sorteadas los van a omitir.

## Filas del mismo cliente no son casos independientes

Si un cliente tiene cinco fraudes parecidos, el modelo tiende a encontrar los cinco o a perder los cinco. Hay
menos información que en cinco casos sueltos. Bouthillier y otros lo dicen en general: con errores
correlacionados «the degrees of freedom are smaller and the distribution is wider».

En una prueba propia con 200 fraudes de 40 clientes y 90 % de exhaustividad, el intervalo fue de 85,5 a 94 % sorteando
filas y de 81,5 a 97 % sorteando clientes completos. La receta: cinco fraudes por cliente; 34 clientes con todos
detectados, dos con ninguno, dos con tres y dos con dos; 10.000 sorteos y semilla 7.

La regla práctica es sortear la unidad que se repite: el cliente, el dispositivo, el día. Es la misma que se
usa para [partir los datos](../Aprendizaje/generalizacion.md) (lectura de la base).

## Entrenar de nuevo también mueve el número

Los intervalos de arriba dejan al modelo fijo. Contestan si **este** modelo es mejor que **aquel**. Otra pregunta es
si la **receta** es mejor: una variable nueva o un algoritmo distinto. Ahí el número también cambia por la partición
de los datos, la semilla y la búsqueda de hiperparámetros.

Bouthillier y otros simularon la decisión de elegir una receta con una sola corrida de cada una. Fue la peor de las
opciones que compararon: cerca de 10 % de falsos positivos y 75 % de mejoras reales no detectadas. Recomiendan variar
a la vez tantas fuentes de azar como se pueda y estimar qué tan seguido A le gana a B. Sus casos son de imágenes,
texto y una tarea de biología, así que las cifras no se trasladan tal cual a tablas.

Para una tabla chica, repetir el entrenamiento con diez semillas y particiones es barato. Si A gana en seis de diez, no
hay mucho que celebrar (lectura de la base).

## Cuándo el margen miente

- **Se eligió al ganador entre muchos.** Probar 30 variantes contra la misma prueba y quedarse con la mejor infla su número. El margen de esa sola no lo refleja. Son [comparaciones múltiples](../../Datos/Estadistica/significancia.md#comparaciones-múltiples); la salida es elegir con validación y guardar la prueba para el final.
- **El mundo cambió.** El intervalo supone que lo que viene se parece a la prueba. No cubre la [deriva](../Operacion-de-modelos/monitoreo-de-modelos.md).
- **La etiqueta está mal.** Más casos con la misma etiqueta equivocada achican el margen alrededor de un número falso.
- **Se busca en cada segmento.** Los grupos chicos dan márgenes enormes, y con muchos grupos alguno sale mal por azar. Se trata en [medición por segmentos](medicion-por-segmentos.md).

## Qué hacer con una mejora dudosa

La decisión depende de lo que cuesta cambiar (criterio de la base):

1. **El intervalo no incluye el cero y la mejora importa para el negocio**: seguí con la [promoción](../Operacion-de-modelos/registro-y-promocion.md).
2. **Incluye el cero y el modelo nuevo es más caro o más complejo**: quedate con el viejo.
3. **Incluye el cero y el nuevo es más simple**: la pregunta pasa a ser si se descarta un empeoramiento grave. Fijá antes cuánto se tolera perder y mirá el extremo malo del intervalo. En el ejemplo, 1,5 puntos.
4. **La decisión vale mucho**: juntá más positivos, o corré los dos modelos en paralelo sobre casos nuevos.

Que una diferencia sea distinguible del ruido no la hace importante. Con millones de casos, una mejora de
0,1 puntos se distingue y puede no pagar el cambio.

> [!NOTE] Sin fuente todavía: el intervalo propio del área ROC y el *bootstrap* por grupos, que acá se apoya en una simulación y en la cita sobre errores correlacionados.
