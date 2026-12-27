---
resumen: >-
  Las variables son los datos con los que un modelo ve cada caso: columnas calculadas a partir de la
  historia, con lo que se sabía en el momento de predecir y con la misma cuenta al entrenar y al responder.
estado: vigente
estabilidad: estable
fuentes:
  - "Sculley y otros, Hidden Technical Debt in ML Systems (NeurIPS 2015); experiencia de Google: https://proceedings.neurips.cc/paper_files/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf"
  - "Zinkevich, Rules of ML, reglas 10, 11, 17, 22, 29 y 32; practicante de Google: https://developers.google.com/machine-learning/guides/rules-of-ml"
  - "Breck y otros, The ML Test Score (IEEE Big Data 2017), secciones II a VII; autores de Google: https://research.google.com/pubs/archive/aad9f93b86b7addfea4c419b9100c6cdd26cacea.pdf"
  - "Machine-learning/.investigacion/variables-y-operacion.md (secciones 0 a 2)"
aliases: [features, feature, atributos, predictores, ingeniería de variables]
creado: 2026-12-26
revisado: 2026-12-27
---

# Variables

Las variables son los datos con los que un modelo ve cada caso: columnas calculadas a partir de la
historia, con lo que se sabía en el momento de predecir y con la misma cuenta al entrenar y al responder.

Un modelo de abandono no recibe «la clienta Ana». Recibe una fila: 14 meses de antigüedad, 0 cuotas
atrasadas, 2 compras en 30 días, plan básico. Cada número de esa fila es una **variable** (*feature*). Lo
que terminó pasando con Ana es la **etiqueta**. La fila entera, con su etiqueta, es un **ejemplo**.

La vertical empieza en tablas y eventos ya cargados, tema de [Ingeniería de
datos](../../Ingenieria-de-datos/ingenieria-de-datos.md), y termina en esa fila. Cómo se ajusta el modelo a
las filas lo trata [Aprendizaje](../Aprendizaje/aprendizaje.md).

## Una fila lleva un cliente y un instante

El error de partida es pensar una fila por cliente. Hace falta una fila por cliente **y por momento de
predicción** (lectura de la base). «Ana al 10 de marzo» y «Ana al 25 de marzo» son dos ejemplos, con valores
distintos para las mismas columnas.

Del instante salen las dos preguntas de la vertical:

1. **¿Cómo se representa lo que se sabe?** Un rubro es un texto y muchos modelos piden números. Una fecha
   suelta dice poco; «días desde la última compra» dice más. Es la [construcción de
   variables](construccion-de-variables.md).
2. **¿Qué se sabía en ese instante?** Si al armar la fila de Ana al 10 de marzo se cuela un atraso cargado el
   12, el modelo aprende con un dato que nunca va a tener. Y si producción calcula el atraso con otra
   regla, recibe un número distinto del que aprendió. Son las [variables correctas en el
   tiempo](variables-correctas-en-el-tiempo.md).

```mermaid
flowchart LR
  H[(Historia con fechas)] -->|se corta en el instante y arma| E[Filas para entrenar]
  H -->|se consulta ahora y arma| S[Fila para responder]
  E -->|ajustan| M[Modelo]
  S -->|recibe un puntaje de| M
  S -.->|se registra y se compara con| E
```

La flecha punteada es el control que más se omite. Las dos filas salen de caminos de código distintos, y solo
se sabe que coinciden si alguien las compara.

## Una columna cuesta más que calcularla

Agregar una columna parece barato: es una expresión más en una consulta. Sculley y otros, desde la
experiencia de Google, describen por qué sale cara después. Las dependencias de código las muestra un
compilador o un gestor de paquetes. Las de datos, casi nadie las lista. Si otro equipo cambia cómo se calcula
una señal, el modelo la sigue recibiendo sin error y con otro significado.

A eso se suma que las entradas de un modelo no son independientes. Los autores lo llaman CACE, «Changing
Anything Changes Everything»: quitar o corregir una variable mueve el peso que el modelo les da a las otras.
Hasta una mejora de la señal puede empeorar al modelo que ya se había acomodado a la versión vieja.

De ahí salen las reglas de higiene que comparten Sculley y otros, Breck y otros y Zinkevich:

- Cada columna tiene dueño y una descripción de qué es y de dónde sale.
- El código que la calcula se prueba con casos escritos a mano, como cualquier función.
- La que no aporta se saca. Se prueba entrenando sin ella y mirando si algo empeora.
- La señal que produce otro equipo se consume con versión, o con un [contrato de
  datos](../../Ingenieria-de-datos/Pipelines/contrato-de-datos.md).

## Los errores en una variable no dan aviso

Un programa con un campo nulo suele fallar. Un modelo con relleno automático, o que acepta nulos, recibe el
hueco y contesta igual. Zinkevich lo llama falla silenciosa: la calidad baja de a poco, y a veces se descubre
que una tabla llevaba meses sin actualizarse. En su ejemplo, una columna que estaba completa en el 90 % de
los casos pasa a estarlo en el 60 %.

| Lo que se ve | Lo más probable | Dónde seguir |
|---|---|---|
| Resultado demasiado bueno en las pruebas | una columna trae información posterior al instante | [variables correctas en el tiempo](variables-correctas-en-el-tiempo.md) y [fuga de datos](../Aprendizaje/fuga-de-datos.md) |
| Bien en las pruebas y mal desde el primer día en producción | la variable se calcula distinto al responder | [variables correctas en el tiempo](variables-correctas-en-el-tiempo.md) |
| Bien al principio y peor de golpe | cambió el origen de una columna o dejó de llegar | [monitoreo de modelos](../Operacion-de-modelos/monitoreo-de-modelos.md) |
| Error al recibir un valor nuevo | una categoría que no estaba al entrenar | [construcción de variables](construccion-de-variables.md) |

La tabla es lectura de la base.

## Por dónde empezar con una tabla propia

El orden es lectura de la base; los dos primeros pasos se apoyan en Zinkevich, que recomienda partir de
variables observadas y aprovechar las reglas que ya existen.

1. Escribí las reglas que hoy usa la gente para decidir. Cada condición es una buena primera variable.
2. Sumá pocas columnas observadas, que alguien del negocio pueda explicar.
3. Para cada una, anotá cuándo queda disponible, no solo a qué fecha se refiere.
4. Comprobá que se puede calcular en el momento de responder, con el plazo que haya. Si no se puede, no
   entra.
5. Entrená, y recién ahí agregá de a una, midiendo si mejora más de lo que [explica el
   ruido](../Medicion-de-modelos/incertidumbre-de-una-metrica.md).

## Las dos notas de la vertical

- [Construcción de variables](construccion-de-variables.md): categorías, fechas, historia y faltantes, y por qué las transformaciones aprendidas son parte del modelo.
- [Variables correctas en el tiempo](variables-correctas-en-el-tiempo.md): la unión por instante con un ejemplo en SQL, el desvío entre entrenar y servir, y cuándo hace falta un almacén de variables.
