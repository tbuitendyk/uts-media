# Una palabra para poner a prueba una regla de trading: la fuente de datos

_La fuente de datos es de dónde viene el historial de precios de una prueba. Por qué la misma regla puede verse distinta con dos fuentes, cómo revisar una y por qué un resultado debería nombrar su fuente hasta los precios._

Toda prueba de una regla de trading descansa sobre un historial de precios. Antes de preguntar si la regla es buena, conviene preguntar de dónde viene ese historial.

## Qué significa

La fuente de datos es el lugar del que salen los precios: los registros públicos de un exchange, el feed de un bróker, el archivo de un proveedor. Dos fuentes del mismo mercado casi nunca son idénticas. Pueden diferir en las horas que cubren, en tramos que faltan, en cómo se registró un pico repentino y en el propio mercado, porque la misma moneda cotiza a precios algo distintos en distintos exchanges.

## Por qué importa

Una regla encuentra lo que haya en su historial, incluidas las rarezas de una fuente. Un hueco que se rellenó, un pico que nunca ocurrió donde usted opera, un tramo que la fuente simplemente no tiene: cada uno puede hacer que una regla parezca mejor o peor de lo que es. Si no puede decir qué fuente produjo un resultado, no puede comprobarlo, ni saber si se sostendrá en el mercado al que irán sus órdenes.

## Cómo usarla

Pruebe con el historial del mercado en el que va a operar, de una fuente que pueda nombrar. Busque huecos y picos extraños antes de mirar cualquier resultado. Guarde la fuente junto al resultado, para que cualquiera pueda volver a los mismos precios y obtener la misma respuesta.

## Dónde se sitúa entre las demás comprobaciones

Va antes que todas. Cada paso posterior, desde los votos que no llevan información hasta el historial que la regla nunca vio, held y por último reserve, vale lo que valgan los precios de debajo. En el software que construimos, cada conjunto de registros nombra aquel del que vino, de modo que un resultado puede rastrearse hasta los precios y los ajustes que lo produjeron.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

Cualquiera puede ver sus operaciones en vivo, con gráficos y sin registrarse: https://ultimate-trading-system.com/demo

La palabra anterior, la clave del exchange: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-la-clave-del-exchange-12-23

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
