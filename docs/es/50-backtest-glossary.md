# Una palabra para poner a prueba una regla de trading: el backtest

_Un backtest pasa una regla de trading por precios pasados para ver qué habría hecho. Qué puede mostrar, qué no, y por qué un buen backtest es el comienzo de las preguntas y no la respuesta._

Casi toda idea de trading se juzga primero con un backtest. Es una herramienta útil, y es fácil creerle demasiado.

## Qué significa

Un backtest pasa una regla de trading por precios históricos, llamada a llamada, como si hubiera operado entonces, y suma lo que habría pasado: las operaciones, las comisiones, el resultado. Responde a una sola pregunta: ¿qué habría hecho esta regla exacta en este historial exacto?

## Por qué importa

Un backtest no puede decir qué hará la regla después. Describe el pasado sobre el que se pasó, y ese pasado suele ser el mismo del que se eligió la regla. Pruebe suficientes reglas y algún backtest parecerá excelente solo por azar. Un backtest también puede estar mal sin que se note: un precio que la regla aún no podía conocer, una comisión olvidada, un tramo de historial que falta. Un buen número de un backtest es una afirmación por comprobar, no un hallazgo.

## Cómo usarlo

Trate un backtest como la primera pregunta, no la última. Repita el mismo trabajo con votos que no llevan información y vea qué tan buena parece la mejor de ellas. Juzgue la regla con historial que nunca vio, no con el que la eligió. Ponga el resultado junto a formas más simples de operar el mismo tramo. Guarde registro de los datos, los ajustes y la versión que lo produjeron, para que el backtest pueda repetirse y dar la misma respuesta.

## Dónde se sitúa entre las demás comprobaciones

Es donde empieza cada una de las demás. Las ejecuciones sin información preguntan si el backtest supera a nada; el historial que la regla nunca vio, held y por último reserve, pregunta si se sostiene donde no se tomó ninguna decisión; cuatro formas más simples de operar el mismo tramo preguntan si supera a algo fácil. El papel lleva después la regla hacia adelante, adonde ningún backtest llega.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

Cualquiera puede ver sus operaciones en vivo, con gráficos y sin registrarse: https://ultimate-trading-system.com/demo

La palabra anterior, el drawdown: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-drawdown-12-30

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
