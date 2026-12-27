---
resumen: >-
  Una variable es correcta en el tiempo cuando cada ejemplo de entrenamiento usa solo lo que el sistema
  sabía en el instante de predecir, y cuando producción calcula ese mismo valor de la misma manera.
estado: vigente
estabilidad: estable
fuentes:
  - "Feast, Point-in-time joins: https://docs.feast.dev/getting-started/concepts/point-in-time-joins"
  - "Feast, Overview: https://docs.feast.dev/getting-started/concepts/overview"
  - "Polyzotis y otros, Data Validation for Machine Learning (MLSys 2019), secciones de desvío y distancias; autores de Google: https://proceedings.mlsys.org/paper_files/paper/2019/file/928f1160e52192e3e0017fb63ab65391-Paper.pdf"
  - "Zinkevich, Rules of ML, reglas 5, 10, 29 a 33 y 37: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Breck y otros, The ML Test Score (2017), prueba Monitor 3: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "van Santen y De Oliveira (Xebia, consultora), You still don't need a feature store, introducción: https://xebia.com/blog/you-still-don-t-need-a-feature-store/"
  - "Machine-learning/.investigacion/variables-y-operacion.md (sección 2)"
aliases: [point-in-time join, point-in-time correctness, unión por instante, as-of join, training-serving skew, desvío entre entrenar y servir, feature store, almacén de variables, time travel]
creado: 2026-12-26
revisado: 2026-12-27
---

# Variables correctas en el tiempo

Una variable es correcta en el tiempo cuando cada ejemplo de entrenamiento usa solo lo que el sistema
sabía en el instante de predecir, y cuando producción calcula ese mismo valor de la misma manera.

Son dos problemas y se arreglan por separado. El primero es del pasado: reconstruir qué se sabía el 10 de
marzo. El segundo es del presente: que el servicio calcule el atraso con la misma cuenta que usó el
entrenamiento. Los dos dan modelos que andan bien en las pruebas y mal en producción.

## La tabla de hoy contesta con el futuro

Polyzotis y otros, de Google, dan un ejemplo de publicidad. Una variable es la cantidad de clics de un aviso.
Al mostrarlo tenía pocos. Semanas después se arma el entrenamiento consultando la misma base, y el conteo trae
también los clics que llegaron en el medio. Lo llaman *time travel*. Cualquier columna que se actualiza en
su lugar tiene el problema: saldo, estado, categoría.

Hace falta guardar la historia, con una fila por cambio. Y cada fila necesita **dos fechas**:

- `t_hecho`: cuándo pasó.
- `t_disponible`: cuándo lo supo el sistema.

La primera es el [tiempo de evento](../../Ingenieria-de-datos/Eventos/tiempo-de-evento.md). La segunda es la
que se olvida.

## La unión por instante, con dos relojes

Una *unión por instante* (*point-in-time join*) toma, para cada fila de predicción, el último valor conocido
hasta ese momento. El programa siguiente se corre tal cual:

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""
create table pred (cliente, t_pred);
create table atraso (cliente, t_hecho, t_disponible, cuotas);
insert into pred values
 ('ana','2026-03-10'), ('ana','2026-03-25'), ('beto','2026-03-10');
insert into atraso values
 ('ana','2026-02-28','2026-03-01',0),
 ('ana','2026-03-09','2026-03-12',2),
 ('ana','2026-03-09','2026-03-28',1),   -- corrección del mismo hecho
 ('ana','2026-03-20','2026-03-27',3),
 ('beto','2025-10-01','2025-10-02',4);
""")
consulta = """
select p.cliente, p.t_pred,
  (select a.cuotas from atraso a
    where a.cliente = p.cliente {filtro}
    order by a.t_hecho desc, a.t_disponible desc limit 1)
from pred p order by p.cliente, p.t_pred"""
casos = {
 "último valor":  "",
 "por hecho":     "and a.t_hecho <= p.t_pred",
 "por instante":  "and a.t_hecho <= p.t_pred and a.t_disponible <= p.t_pred",
 "con plazo":     """and a.t_hecho <= p.t_pred and a.t_disponible <= p.t_pred
                     and a.t_hecho >= date(p.t_pred, '-90 days')""",
}
for nombre, filtro in casos.items():
    print(nombre, [f[2] for f in db.execute(consulta.format(filtro=filtro))])
```

La salida, corrida con Python 3.13 y su SQLite:

| Filtro | Ana 10-03 | Ana 25-03 | Beto 10-03 | Qué hizo |
|---|---|---|---|---|
| Último valor | 3 | 3 | 4 | trajo un atraso que todavía no había ocurrido |
| Por hecho | 1 | 3 | 4 | trajo hechos pasados que nadie había cargado |
| Por instante | 0 | 2 | 4 | lo que el sistema sabía |
| Con plazo de 90 días | 0 | 2 | vacío | descartó el dato viejo de Beto |

La segunda fila es la trampa. El 10 de marzo Ana ya se había atrasado el 9, y el filtro por fecha del hecho
parece correcto. Pero ese atraso se cargó el 12 y se corrigió el 28. El modelo entrenado con el 1 aprende de
un dato que producción nunca tuvo a tiempo.

El ejemplo usa días para que se lea fácil. Con datos reales van fecha y hora: si no, un atraso cargado a la
tarde cuenta como sabido en la predicción de la mañana.

> [!WARNING]
> Una herramienta que promete «unión por instante» puede mirar un solo reloj. Feast, un almacén de variables, lo
> documenta: «By default, point-in-time joins only constrain the feature's event timestamp». Un valor cargado
> o corregido después puede volver igual. El filtro por fecha de creación existe y hay que pedirlo. Descarta las filas
> sin esa fecha, y solo sirve si ella refleja cuándo el valor estuvo disponible. No todos los almacenes lo soportan
> ([ficha](../Operacion-de-modelos/herramientas-de-machine-learning.md)).

El **plazo** (TTL) limita cuánto se mira hacia atrás. Se cuenta desde el instante de cada fila, no desde hoy. Sin
plazo, un dato de hace dos años pasa por actual. Con plazo, la fila queda sin valor y la trata la regla de
[faltantes](construccion-de-variables.md).

## Si nadie guardó cuándo llegó el dato

Muchas tablas solo tienen la fecha del hecho. Las salidas, de mejor a peor (lectura de la base):

1. Reconstruir la llegada desde el [log de eventos](../../Ingenieria-de-datos/Eventos/log-de-eventos.md) o la
   [captura de cambios](../../Ingenieria-de-datos/Eventos/captura-de-cambios.md), si conservan esa época.
2. Medir la demora típica hoy y correr el corte: si el 99 % llega en 3 días, usar hechos de hasta 3 días antes.
   Es una aproximación, y el 1 % restante se cuela.
3. Empezar a guardar `t_disponible` desde ahora y entrenar solo con lo nuevo.

Un [reproceso](../../Ingenieria-de-datos/Pipelines/reproceso-de-datos.md) puede arruinarlo. Si reescribe la
historia con la fecha de carga de hoy, los ejemplos viejos quedan vacíos. Si conserva la fecha original con el
valor corregido, vuelve la fuga. Hay que guardar la corrección como fila nueva.

Volver a una versión anterior de la tabla tampoco reemplaza la unión. Una versión reproduce la tabla entera en
**una** fecha; el entrenamiento necesita un instante distinto por fila.

## El mismo cliente, dos valores

El segundo problema es el **desvío entre entrenar y servir** (*training-serving skew*). Las fuentes no lo
definen igual:

> [!IMPORTANT]
> Zinkevich lo define por el resultado: «a difference between performance during training and performance during
> serving». Polyzotis y otros y Breck y otros lo definen por los datos: la entrada del modelo difiere entre los
> dos momentos. Acá se usa el segundo sentido, porque se puede comprobar fila por fila sin esperar la etiqueta.

Polyzotis y otros separan tres clases. En el desvío *de variable*, el mismo ejemplo tiene distinto valor. En el
*de distribución*, las filas de entrenamiento se eligieron mal. En el *de servicio*, solo recibe etiqueta lo que
el modelo decidió mostrar; ese lo trata [reentrenamiento](../Operacion-de-modelos/reentrenamiento.md).

La causa habitual es tener dos códigos: una consulta por lotes para entrenar y una función rápida para
responder. El caso publicado es de Google Play: unas variables faltaban siempre en los registros de producción y
estaban siempre en el entrenamiento. Corregirlo subió un 2 % la tasa de instalación desde la página principal,
medido en un experimento. Es el caso de un solo equipo.

## Registrar lo servido y compararlo

La defensa más directa es la regla 29 de Zinkevich: guardar las variables que se usaron al responder y entrenar
con ese registro. Lo registrado es correcto en el tiempo por construcción. Tiene dos costos: hay que
esperar a juntar historia, y una variable nueva no tiene pasado (lectura de la base).

Si no se puede para todo, alcanza una muestra para el control:

1. Guardá, con un identificador, las variables de una fracción de los pedidos reales.
2. Recalculá esas mismas filas con el código de entrenamiento, al instante de cada pedido.
3. Compará valor por valor. Breck y otros piden igualdad exacta.
4. Contá qué variables difieren y en cuántos ejemplos. Si las tres peores comparten origen, empezá por ahí.

La regla 32 ataca la causa: usar el mismo código en los dos lados y evitar dos lenguajes. Para ubicar una caída,
la regla 37 compara escalones. Una caída grande entre los datos reservados y los del día siguiente puede indicar
variables muy sensibles al tiempo. Si empeora entre el día siguiente y producción, es probable un error de
ingeniería.

## Cuándo hace falta un almacén de variables

Un *almacén de variables* (*feature store*) guarda cada definición como código y la sirve por dos puertas: una
histórica, que hace la unión por instante para entrenar, y una en línea, que devuelve el último valor con poca
demora. Un proceso copia de la primera a la segunda. Se gana una sola definición compartida. Se paga otro
sistema, con dos bases que tienen que coincidir.

> [!IMPORTANT]
> van Santen y De Oliveira, de la consultora Xebia, sostienen que esos problemas tienen solución sin un almacén
> dedicado, y uno de ellos cuenta seis meses rehaciendo uno sobredimensionado. La documentación de Feast
> presenta justamente esos problemas como el motivo para usarlo. No se encontró un estudio que compare.

El criterio de la base: con predicción por lote alcanza una tabla con historia, dos fechas y el registro de lo
servido. El almacén empieza a justificarse cuando se juntan tres condiciones: respuesta en línea, variables que
dependen de la historia y varios modelos que las comparten. Las opciones están en la [ficha de
herramientas](../Operacion-de-modelos/herramientas-de-machine-learning.md).

La clasificación de las fugas, incluidas las que no dependen del tiempo, está en [fuga de
datos](../Aprendizaje/fuga-de-datos.md).
