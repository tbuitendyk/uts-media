# Una palabra para poner a prueba una regla de trading: el marco temporal

_Un marco temporal es la duración de las velas que lee una regla: una hora, cuatro horas, un día. Leer varios a la vez puede ayudar a una regla, y también dejar entrar el futuro sin que se note. Cómo mantenerlo honesto._

El mismo mercado se ve distinto hora a hora y día a día. Una regla puede leer una sola vista, o varias a la vez.

## Qué significa

Un marco temporal es la duración de las velas que lee una regla: una hora, cuatro horas, un día. Cada vela resume su tramo de tiempo en unos pocos precios, como dónde abrió, su máximo y su mínimo, y dónde cerró. Una regla puede leer más de un marco temporal del mismo mercado, por ejemplo las velas horarias para el momento y las diarias para la dirección.

## Por qué importa

Cada marco temporal de más es otra entrada, y cada entrada de más da a una búsqueda más maneras de ajustarse al pasado por casualidad. Hay además una segunda trampa: una vela más larga solo se conoce cuando ha cerrado. Una regla que lee la vela diaria de hoy a mediodía está leyendo precios que aún no habían ocurrido. Un backtest que lo permite parece mucho mejor que cualquier cosa que se hubiera podido operar.

## Cómo usarla

Elija los marcos temporales antes de la búsqueda, por una razón que pueda decir. Deje que la regla lea solo velas cerradas: a mediodía, la última vela diaria que puede ver es la de ayer. Después juzgue la regla en historial que nunca vio, y frente a la misma regla con un solo marco temporal. Si los marcos de más no se ganan ahí su lugar, déjelos fuera.

## Dónde encaja entre las demás comprobaciones

Como un activo de comparación, amplía la búsqueda, así que las ejecuciones sin información, held y reserve y las formas más simples de operar el mismo tramo importan más, no menos.

## Dónde lo usamos

Ultimate Trading System, el software que construimos, busca en años de historial horario de mercado, y se pueden aplicar tres marcos temporales a la vez a una regla. Cada regla encontrada así se juzga igualmente en historial que nunca vio. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

La palabra anterior, el activo de comparación: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-activo-de-comparación-12-01

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
