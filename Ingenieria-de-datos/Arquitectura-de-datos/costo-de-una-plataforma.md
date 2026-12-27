---
resumen: >-
  El costo de una plataforma de datos se entiende cuando se lo divide por algo que alguien usa, como
  un tablero servido o un millón de eventos, y se separa lo que gastan las consultas de lo que se
  paga sin que nadie lo use.
estado: vigente
estabilidad: semi
fuentes:
  - "Snowflake, QUERY_ATTRIBUTION_HISTORY, notas de uso; leído el 2026-12-26: https://docs.snowflake.com/en/sql-reference/account-usage/query_attribution_history"
  - "Vuppalapati y otros, Building an Elastic Query Engine on Disaggregated Storage (NSDI 2020), abstract e introducción; con autores de Snowflake: https://www.usenix.org/system/files/nsdi20-paper-vuppalapati.pdf"
  - "Uber, Efficiently Managing the Supply and Demand on Uber's Big Data Platform (2021); leído solo por extracto, sin usar sus cifras: https://www.uber.com/us/en/blog/supply-demand-big-data-platform/"
  - "Fowler, UtilityVsStrategicDichotomy, fragmentos: https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html"
  - "Heinemeier Hansson, We have left the cloud; testimonio que no trata de datos: https://world.hey.com/dhh/we-have-left-the-cloud-251760fb"
  - "Ingenieria-de-datos/.investigacion/arquitectura-de-datos.md (sección 5)"
  - "Ingenieria-de-datos/.investigacion/fundamentos-y-posicion-contraria.md (sección 4.4)"
aliases: [costo de la plataforma de datos, FinOps de datos, costo por consulta, cómputo ocioso, idle]
creado: 2026-12-26
revisado: 2026-12-27
---

# Costo de una plataforma

El costo de una plataforma de datos se entiende cuando se lo divide por algo que alguien usa, como
un tablero servido o un millón de eventos, y se separa lo que gastan las consultas de lo que se
paga sin que nadie lo use.

La factura total sube cuando el negocio crece y también cuando algo se rompe. Para distinguirlo hace
falta un [costo unitario](../../Cloud/FinOps/costo-unitario.md), cuya fórmula está en Cloud. Acá
importa lo particular de los datos: muchos equipos comparten el mismo cómputo, y una consulta mal
escrita puede costar lo mismo que mil buenas.

## El modelo de cobro dice dónde ahorrar

**Por tiempo encendido.** Se paga mientras el cómputo está prendido, trabaje o no. La palanca es
apagarlo, achicarlo o juntar cargas. Aunque se cobre por segundo, cada arranque puede tener un mínimo.
Los de cada producto están en la ficha de
[motores analíticos](../../Datos/Modelado-y-almacenamiento/motores-analiticos.md).

Por ejemplo, un tablero lanza una consulta de 5 segundos cada 5 minutos, todo el día, y cada arranque se
cobra como mínimo un minuto. Son 288 consultas:

| Estrategia | Tiempo cobrado por día |
|---|---|
| Trabajo real | 24 minutos |
| Apagar al terminar, con mínimo de un minuto | 4,8 horas |
| Dejarlo prendido | 24 horas |

Apagar baja a la quinta parte, y aun así se paga doce veces el trabajo. Optimizar la consulta de 5
segundos a 2 no cambia lo que se cobra. Sumar esa carga a un cómputo que ya está prendido sí lo baja.

**Por bytes leídos.** Se paga lo que la consulta recorre. La palanca es leer menos: elegir columnas,
[particionar y ordenar](../Tablas-abiertas/mantenimiento-de-tablas.md) la tabla. Pedir pocas filas con
`LIMIT` no siempre baja el cobro, porque la tabla se puede leer igual. También hay mínimos. Si cada consulta
paga al menos 10 MB, un millón de consultas de 200 KB lee 0,2 TB y se cobra como 10 TB, cincuenta veces
más.

Particionar y podar ayuda en los dos modelos. Guardar resultados también, si la carga se repite, y
suele repetirse ([requisitos](requisitos-de-una-plataforma.md)).

## La atribución deja un resto que hay que repartir

Atribuir es decir de quién es cada gasto. Los motores lo dan por consulta, pero no lo cubren todo. La
vista de Snowflake que lo reporta «doesn't include warehouse idle time», y deja afuera las consultas de
unos 100 ms o menos, la transferencia y el almacenamiento. No descuenta todo el tiempo sin uso: los
huecos entre consultas de un mismo minuto se reparten entre ellas. Queda fuera el tiempo anterior a la
primera consulta, el posterior a la última y los minutos sin consultas.

Un ejemplo inventado, con 6.000 USD de cómputo en un mes:

| | Atribuido | Parte del resto | Total |
|---|---|---|---|
| Comercial | 2.400 | 1.292 | 3.692 |
| Finanzas | 1.500 | 808 | 2.308 |
| **Suma** | **3.900** | **2.100** | **6.000** |

El resto, 2.100 USD, es el 35 % de la factura. Repartirlo en proporción al uso es una regla posible, y
conviene escribirla, porque le cobra más a quien más consulta aunque el tiempo ocioso lo cause otro. Si
Comercial sirvió 71.000 aperturas de tablero en el mes, cada una costó unos 5 centavos de dólar.

Lo primero que muestra la tabla es que un tercio del gasto no se arregla mirando consultas. Mostrar o
cobrar esos montos a cada área es
[showback o chargeback](../../Cloud/FinOps/showback-y-chargeback.md).

## Separar cómputo y almacenamiento también se paga

Guardar en un servicio y calcular en otro permite apagar el cómputo sin perder datos. A cambio, los datos
viajan por la red. Un estudio de NSDI 2020, con autores de Snowflake, cuenta que los sistemas de
almacenamiento persistente existentes «fall short of providing the necessary latency and throughput
performance» para los datos intermedios, los que se escriben en medio de una consulta. Tuvieron que
construir uno efímero propio, con caché.

Hay una consecuencia para dimensionar: el volumen intermedio «has little or no correlation with the
amount of persistent data read». Una tabla chica puede generar un
[shuffle](../Procesamiento/ejecucion-distribuida.md) enorme, que es el intercambio de datos entre
máquinas. Se mide en la ejecución, no en la tabla.

## Palancas, de la más barata a la más cara

El orden es una recomendación de esta base:

1. **Apagar lo que nadie lee.** Listá tablas sin lecturas y pipelines cuya salida nadie consulta. Uber
   describe ese trabajo en su plataforma, con un dueño obligatorio para cada carga y confirmaciones
   periódicas antes de borrar.
2. **Bajar la frecuencia.** Una carga cada 15 minutos que se mira una vez por día puede correr una vez.
3. **Poner topes.** Límite de bytes por consulta, presupuesto por equipo y corte por tiempo.
4. **Ajustar las consultas caras.** Pocas suelen concentrar el gasto.
5. **Vencer versiones viejas.** Los snapshots, las versiones anteriores de una tabla, ocupan lugar. Antes
   hay que mirar qué ventana necesita la [recuperación](migracion-y-recuperacion.md).
6. **Cambiar de motor o de plataforma.** Suma una migración, así que va al final.

## Comprar o construir

Fowler separa los sistemas utilitarios, donde alcanza con un paquete, de los estratégicos, donde la
diferencia justifica construir. Casi toda la plataforma es utilitaria para quien no vende datos
(lectura de la base). El costo a comparar incluye a la gente que opera, además de la licencia.

Los casos públicos de ahorro sirven poco para decidir. 37signals dijo que dejar la nube le ahorraría al
menos 1,5 millones de dólares por año, sobre un gasto de 3,2 millones y con cargas estables. No es una
plataforma de datos, lo cuenta quien tomó la decisión, y el mismo autor concede que con carga muy variable
alquilar tiene sentido.

## Ahorros que salen caros

- **Se optimiza la consulta y el gasto era ocioso.** Se diagnostica restando lo atribuido a lo
  facturado. La resta es aproximada: suma las consultas cortas sin atribuir y omite los huecos ya repartidos.
- **Se borra lo que se usa una vez por año.** Una ventana de seis meses sin lecturas no ve el cierre
  anual. Conviene preguntarle al dueño y archivar antes de borrar.
- **Sube el total y nadie sabe por qué.** Falta la unidad. Se grafican el costo y las unidades por
  separado, por equipo.
- **Cobrar frena el uso bueno.** Un área deja de consultar para no gastar. Se ve en la caída de
  lecturas después de empezar a cobrar.

Se confunden el precio de lista con el costo total, y el costo por consulta con el costo por unidad
de valor: una consulta barata que nadie necesita es gasto puro.

Para aplicarlo, conviene empezar por la documentación de atribución del motor propio y buscar qué deja
afuera.
