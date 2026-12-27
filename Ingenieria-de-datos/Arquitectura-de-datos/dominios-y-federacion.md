---
resumen: >-
  Federar los datos es repartir su responsabilidad entre las áreas que los conocen, con reglas
  comunes y una plataforma compartida; data mesh es la propuesta más conocida, y la evidencia sobre
  sus resultados es escasa.
estado: vigente
estabilidad: semi
fuentes:
  - "Dehghani, Data Mesh Principles and Logical Architecture (2020), introducción y primeros principios; resto por fragmentos: https://martinfowler.com/articles/data-mesh-principles.html"
  - "Dehghani, How to Move Beyond a Monolithic Data Lake to a Distributed Data Mesh (2019), fragmentos: https://martinfowler.com/articles/data-monolith-to-mesh.html"
  - "Bode y otros, Towards Avoiding the Data Mess (arXiv 2302.01713v4), secciones 4.1 y 4.3; varios autores de IBM: https://arxiv.org/pdf/2302.01713"
  - "Goedegebuure y otros, Data Mesh: A Systematic Gray Literature Review (arXiv 2304.01062v3), abstract, introducción y preocupaciones: https://arxiv.org/pdf/2304.01062"
  - "Estudio de diez grandes empresas suizas, Informing Science, abstract: https://www.informingscience.org/Publications/5509"
  - "Thoughtworks, The state of data mesh in 2026; consultora que lo vende: https://www.thoughtworks.com/insights/blog/data-strategy/the-state-of-data-mesh-in-2026-from-hype-to-hard-won-maturity"
  - "Ingenieria-de-datos/.investigacion/arquitectura-de-datos.md (sección 4)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.6)"
aliases: [data mesh, malla de datos, producto de datos, data product, gobierno federado, propiedad por dominio]
creado: 2026-12-26
revisado: 2026-12-27
---

# Dominios y federación

Federar los datos es repartir su responsabilidad entre las áreas que los conocen, con reglas
comunes y una plataforma compartida; data mesh es la propuesta más conocida, y la evidencia sobre
sus resultados es escasa.

El problema que ataca es una cola. Un equipo central recibe datos de sistemas que no maneja y pedidos de
áreas que no conoce. Cada cambio pasa por él, y arregla a ciegas errores que otro produjo. Dehghani
describió ese modo de falla en 2019 y propuso cortar por dominio en lugar de por etapa del pipeline. En
2020 lo resumió así: el corte sigue «the seams of organizational units». Un dominio es un área del negocio
con su vocabulario, como pagos o logística.

## Los cuatro principios se sostienen entre sí

Data mesh reúne «domain-oriented decentralized data ownership and architecture, data as a product,
self-serve data infrastructure as a platform, and federated computational governance». Alcanza a los
datos analíticos.

1. **Propiedad por dominio.** El área que produce el dato responde por él también para el análisis.
2. **Dato como producto.** Lo publica pensando en quien lo usa.
3. **Plataforma autoservicio.** Un equipo común da almacenamiento, ejecución y permisos, para que cada
   dominio no arme los suyos. Es la misma idea de
   [plataforma como producto](../../Platform-Engineering/Plataforma-interna/plataforma-como-producto.md).
4. **Gobierno federado y computacional.** Los dominios acuerdan pocas reglas comunes, y la plataforma
   las hace cumplir con código.

Para Dehghani son «collectively necessary and sufficient». El motivo se ve sacando uno (lectura de
la base). Sin el tercero, cada área contrata su propia infraestructura. Sin el cuarto, «cliente»
significa cosas distintas en cada tabla y nada se puede cruzar.

## Un producto de datos tiene dueño, contrato y consumidor

Un producto de datos junta tres cosas: el código que lo genera y lo sirve, los datos con sus
metadatos, y la infraestructura que lo ejecuta. Dehghani pide que se pueda encontrar y direccionar,
que sea confiable, que se explique solo, que se combine con otros y que sea seguro.

La diferencia con una tabla publicada es lo que se promete. El siguiente es un ejemplo de esta base:

| Campo | Envíos entregados |
|---|---|
| Dueño | el equipo de logística, con un canal que atiende |
| Qué es una fila | un envío entregado; las devoluciones van en otro producto |
| Frescura | el 99 % de las entregas, visibles en menos de una hora |
| Cambios | una columna se retira con 60 días de aviso |
| Consumidores | facturación y atención al cliente |

La promesa se escribe y se comprueba con un [contrato de datos](../Pipelines/contrato-de-datos.md).
El número de frescura se opera como en [confiabilidad de datos](../Pipelines/confiabilidad-de-datos.md).
La definición del negocio se registra como [metadato](../../Datos/Gobierno-y-calidad/metadatos-y-linaje.md).

## Qué muestran los estudios

> [!IMPORTANT]
> **A favor.** Dehghani y Thoughtworks, la consultora que empleó a Dehghani y vende la propuesta,
> sostienen que repartir la propiedad destraba el valor a escala. La consultora aclara que «a data mesh
> implementation is a multi-year journey».
>
> **Lo observado.** Quince entrevistas (noviembre de 2022 a enero de 2023, varios autores de IBM) ponen
> el gobierno federado como el reto principal. Le sigue el traspaso de la responsabilidad: las áreas lo
> reciben como trabajo extra y «they didn't see any value in it». Un entrevistado dice que «the
> warehouse from yesterday is now called a mesh».
>
> **Una mezcla.** Un estudio de diez grandes empresas suizas encontró que todas adoptan principios,
> en distinto grado. A la vez, «data governance continues to be increasingly centralized» y la propiedad
> casi no se movió (según su abstract).

Una revisión de 114 artículos de la industria muestra mucho interés y poca investigación académica.
Entre las preocupaciones que recoge están la duplicación de datos y de esfuerzo, y la falta de
ingenieros con experiencia.

Lo que se puede decir es que la evidencia es delgada. Ninguna fuente leída mide si mejora el tiempo
de entrega, el costo o la calidad. Tampoco alcanza para decir que fracasó.

## Medir la cola antes de reorganizar

Un ejemplo inventado. Un equipo central revisa los 40 pedidos que cerró en un trimestre:

| Qué frenó el pedido | Pedidos | Espera mediana |
|---|---|---|
| Entender qué significa el dato | 22 | 15 días |
| Falta de manos en el equipo | 10 | 12 días |
| Permisos | 8 | 6 días |

Más de la mitad espera conocimiento que está en otra área. Ahí un dueño en el dominio acorta la espera.
Si los 22 hubieran caído en permisos, faltaría
[autoservicio](../../Platform-Engineering/Plataforma-interna/self-service.md), y reorganizar no lo
arreglaría. Si casi no hay espera, no hay problema que federar.

## Copias y acuerdos lentos: cuándo no conviene federar

Se gana que quien conoce el dato lo arregle en el origen. Se paga con copias, con perfiles escasos
repartidos y con acuerdos lentos. Thoughtworks señala que el freno del gobierno federado es alinear a
las partes: antes de automatizar una política hay que haberla acordado.

No conviene (inferencia de esta base; ninguna fuente revisada por pares lo formula así):

- cuando hay un solo equipo de datos y nadie lo espera;
- cuando los dominios no tienen ingenieros ni les cuenta como trabajo propio;
- cuando no hay plataforma común que use cada área;
- cuando nadie tiene autoridad para fijar las reglas compartidas.

Hay un paso intermedio: elegir dos o tres conjuntos de datos muy usados, darles dueño en el área y
contrato, y dejar el resto centralizado. Si en unos meses los dueños atienden y los consumidores
dejaron de preguntarle al equipo central, se suma otro. Thoughtworks también recomienda «start small».

## Dominios de fachada y otros modos de fallar

- **Se cambió el nombre.** Sistemas reetiqueta a sus equipos como «dominio de facturación» sin que
  nadie del negocio responda. Se detecta preguntando quién decide qué cuenta como factura.
- **Un producto por pedido.** Cada tablero pide el suyo y reaparece la proliferación de tablas. Se detecta
  contando los productos con un consumidor o ninguno.
- **La plataforma perfecta primero.** Pasa un año sin que ninguna área publique.
- **El mismo cliente con tres claves.** Los productos no se cruzan, porque nadie acordó los
  [datos maestros](../../Datos/Gobierno-y-calidad/datos-maestros.md).

Data mesh se confunde con darle un depósito de archivos a cada equipo, que reparte el almacenamiento y no
la responsabilidad. También con los [microservicios](../../Arquitectura/Estilos/microservicios.md):
comparten el corte por dominio, pero uno trata datos para analizar y el otro, la aplicación. En los dos
casos la forma del sistema termina copiando la de la organización, como dice la [ley de
Conway](../../Platform-Engineering/Organizacion-de-equipos/ley-de-conway.md). El reparto de dueños y
cuidadores, aun sin federar, está en [Gobierno y
calidad](../../Datos/Gobierno-y-calidad/gobierno-y-calidad.md).

El artículo de Dehghani de 2020 muestra cómo cada principio tapa un problema que crea otro; como
contraste sirve la sección 4.3 de Bode y otros. El libro *Data Mesh* no se leyó.
