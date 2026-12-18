# Una palabra para poner a prueba una regla de trading: el historial

_El historial es el registro de precios pasados en el que se busca y se juzga una regla. Por qué un mismo tramo nunca debe hacer dos trabajos, de dónde viene el nuestro, y por qué el mismo historial debe dar siempre la misma respuesta._

Todo backtest es una afirmación sobre el historial. Antes de preguntar qué hizo una regla, conviene preguntar qué historial, y para qué se ha usado ya.

## Qué significa

El historial es el registro de precios pasados en el que se busca y se juzga una regla. En el software que hacemos, es historial hora a hora: de los datos públicos de Binance, KuCoin y Kraken, de Alpaca con su propia clave de Alpaca, y de OANDA a través de su plataforma de trading.

## Por qué importa

El historial solo puede responder una pregunta una vez. Un tramo que se usó para elegir una regla no puede también juzgarla, porque la regla se eligió por irle bien ahí. Por eso el historial se divide en cuatro partes antes de empezar: entrenamiento, prueba, retenido y reserva. El historial que juzga una regla nunca es el que la eligió.

## Cómo usarlo

Fije de dónde viene el historial y cómo se divide antes de empezar, y deje ambas cosas anotadas junto al resultado. Pase la misma regla dos veces por el mismo historial y debería obtener la misma respuesta; si no es así, nadie puede comprobar el resultado, usted incluido.

## Dónde se sitúa entre las demás comprobaciones

El historial es de lo que está hecha cada comprobación: las ejecuciones sin información se puntúan sobre él, el retenido y la reserva son tramos suyos, y las cuatro formas más simples de operar se miden sobre el mismo tramo. El papel y el trading en vivo añaden después un historial que ningún backtest pudo haber visto.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

Cualquiera puede ver sus operaciones en vivo, con gráficos y sin registrarse: https://ultimate-trading-system.com/demo

La palabra anterior, la superviviente: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-la-superviviente-12-17

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
