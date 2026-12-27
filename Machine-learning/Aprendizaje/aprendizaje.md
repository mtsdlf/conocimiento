---
resumen: >-
  Aprendizaje es la parte de machine learning que ajusta una función a partir de ejemplos y busca
  que acierte en casos que no vio, sin memorizar los que sí vio.
estado: vigente
estabilidad: estable
fuentes:
  - "James y otros, An Introduction to Statistical Learning with Python (ISLP), secciones 2.2, 5.1, 6.2, 8.2 y 10.6 a 10.8: https://hastie.su.domains/ISLP/ISLP_website.pdf.download.html"
  - "Goodfellow, Bengio y Courville, Deep Learning, cap. 5, pasajes: https://www.deeplearningbook.org/contents/ml.html"
  - "Cawley y Talbot, On Over-fitting in Model Selection (JMLR 2010), abstract y conclusiones: https://jmlr.org/papers/volume11/cawley10a/cawley10a.pdf"
  - "Machine-learning/.investigacion/aprendizaje.md"
aliases: [entrenamiento de modelos, entrenar un modelo, model training, aprendizaje estadístico]
creado: 2026-12-26
revisado: 2026-12-27
---

# Aprendizaje

Aprendizaje es la parte de machine learning que ajusta una función a partir de ejemplos y busca que
acierte en casos que no vio, sin memorizar los que sí vio.

La vertical recibe una tabla. Cada fila es un **ejemplo**, cada columna de entrada es una
**variable** (*feature*) y una columna especial trae la **etiqueta**, la respuesta conocida. Entrega
un modelo: una función con los números internos ya ajustados. Cómo se arman las columnas lo trata
[Variables](../Variables/variables.md); si el modelo sirve para decidir, [Medición de
modelos](../Medicion-de-modelos/medicion-de-modelos.md).

## Ajustar es fácil; acertar en lo nuevo es el problema

Una tabla de búsqueda que guarda cada cliente pasado con su resultado no se equivoca nunca sobre
esos clientes. Sobre uno nuevo no sabe nada. *Deep Learning* lo plantea así: «The central challenge
in machine learning is that our algorithm must perform well on new, previously unseen inputs». A esa
capacidad la llama generalización.

De ahí salen las cuatro decisiones de todo entrenamiento (el corte es de esta base):

1. **Qué error se quiere achicar.** Es la función de pérdida, y un algoritmo de optimización mueve los parámetros para bajarla. Lo explica [Pérdida y optimización](perdida-y-optimizacion.md).
2. **Qué forma puede tener la función.** Una suma ponderada, una serie de cortes o una red. Lo compara [Familias de modelos](familias-de-modelos.md).
3. **Cuánta libertad se le da.** Con poca, no capta el patrón; con mucha, copia el ruido. Lo trata [Generalización](generalizacion.md).
4. **Con qué filas se comprueba.** Tienen que ser filas que el modelo no usó, y separadas como se va a usar en producción. También está en [Generalización](generalizacion.md).

```mermaid
flowchart LR
  T[(Ejemplos con etiqueta)] -->|se separan en| E[Entrenamiento]
  T -->|se separan en| V[Validación]
  T -->|se guardan aparte como| P[Prueba]
  E -->|ajusta los parámetros de| M[Modelo]
  M -->|se compara en| V
  V -->|elige familia e hiperparámetros de| M
  P -->|mide una vez al| F[Modelo elegido]
  M -->|se congela como| F
```

La flecha que vuelve de validación al modelo explica por qué hacen falta tres partes y no dos. Quien
elige mirando un conjunto también se ajusta a él. Cawley y Talbot (2010) muestran que ese
sobreajuste es «often of comparable magnitude to differences in performance between learning
algorithms».

## Parámetros, hiperparámetros y modelo

- Los **parámetros** los encuentra el entrenamiento: los pesos de una regresión, los cortes de un árbol.
- Los **hiperparámetros** se fijan por fuera: cuántos árboles, qué profundidad, cuánta regularización. Se eligen comparando en validación.
- El **modelo** es el resultado de los dos sobre unos datos concretos. Con otros datos, el mismo código da otro modelo. Por eso se versionan juntos ([Reproducibilidad de modelos](../Operacion-de-modelos/reproducibilidad-de-modelos.md)).

Para quien viene de infraestructura, el código de entrenamiento se parece a un Dockerfile y el
modelo, a la imagen que sale. La diferencia es que acá los datos son parte del código fuente
(lectura de la base).

## Un orden que evita trabajo tirado

1. **Definí qué se sabe al momento de predecir.** Lo que no se va a saber no entra como variable.
2. **Separá los datos imitando el uso**, antes de mirar nada. Si se va a predecir el mes que viene, se prueba con el último mes.
3. **Medí la línea base:** la regla actual, el promedio o la clase más común.
4. **Entrená algo simple** y después un conjunto de árboles, con la misma partición.
5. **Compará la mejora con su ruido.** Si cabe en la variación entre pliegues, quedate con el simple.
6. **Usá el conjunto de prueba al final, una vez.**

Los pasos son criterio de la base; cada uno tiene su evidencia en la nota que lo desarrolla.

## Qué sospechar según lo que se ve

| Lo que se ve | Lo más probable | Dónde seguir |
|---|---|---|
| Error bajo en entrenamiento y alto en validación | sobreajuste | [Generalización](generalizacion.md) |
| Error alto en los dos | falta capacidad o faltan variables | [Generalización](generalizacion.md) y [Construcción de variables](../Variables/construccion-de-variables.md) |
| Resultado demasiado bueno | fuga | [Fuga de datos](fuga-de-datos.md) |
| Bien en prueba y mal en producción | partición que no imita el uso, fuga, desvío entre entrenar y servir, o deriva | [Fuga de datos](fuga-de-datos.md) y [Monitoreo de modelos](../Operacion-de-modelos/monitoreo-de-modelos.md) |
| La pérdida oscila o sube al entrenar | tasa de aprendizaje alta | [Pérdida y optimización](perdida-y-optimizacion.md) |
| El modelo complejo apenas le gana al simple | la diferencia puede ser ruido | [Familias de modelos](familias-de-modelos.md) e [Incertidumbre de una métrica](../Medicion-de-modelos/incertidumbre-de-una-metrica.md) |

La tabla es lectura de la base.

## Dos discusiones abiertas

- **Árboles o redes para tablas.** Los trabajos de 2021 y 2022 daban ganadores a los árboles; los más nuevos muestran un cuadro repartido según tamaño y tipo de partición. Las posiciones están en [Familias de modelos](familias-de-modelos.md).
- **Si más capacidad siempre termina empeorando.** El doble descenso muestra casos en que el error vuelve a bajar. Qué prueba y qué no, en [Generalización](generalizacion.md).

## Qué hay en cada nota

- [Pérdida y optimización](perdida-y-optimizacion.md): qué número se achica al entrenar y cómo se mueven los parámetros.
- [Generalización](generalizacion.md): sobreajuste, regularización, validación cruzada y las particiones temporal y por grupo.
- [Fuga de datos](fuga-de-datos.md): información que no va a estar al predecir y que infla los resultados.
- [Familias de modelos](familias-de-modelos.md): línea base, lineales, árboles, sus conjuntos y modelos fundacionales para tablas; con cuál empezar.
- [Redes neuronales](redes-neuronales.md): capas, retropropagación y cuándo se justifican.
- [Explicabilidad de modelos](explicabilidad-de-modelos.md): qué dice el reparto de una predicción entre variables y qué no prueba.

Para estudiar el campo en orden, los capítulos 2, 5, 6 y 8 de ISLP, de acceso libre, cubren casi
toda la vertical.
