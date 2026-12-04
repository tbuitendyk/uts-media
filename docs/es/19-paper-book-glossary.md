# Una palabra para poner a prueba una regla de trading: el libro en papel

_Un libro en papel ejecuta una regla hacia adelante con precios nuevos, sin dinero en juego, por el mismo camino que seguirían las órdenes reales. Lo que puede mostrar y ningún backtest puede, y lo que no._

Un backtest mira hacia atrás. Por cuidadoso que sea, se ejecuta sobre precios que ya se conocían cuando se hizo la regla. Tarde o temprano, una regla tiene que enfrentarse a precios que todavía no existían.

## Qué significa

Un libro en papel ejecuta una regla elegida hacia adelante, con precios nuevos a medida que llegan, y registra las órdenes que habría puesto y lo que habría resultado de ellas, sin dinero en juego. Es el paso entre una regla que superó sus pruebas en el historial y una regla que opera con dinero real.

## Por qué importa

Algunas cosas solo aparecen hacia adelante: el retraso entre una señal y una orden, el precio realmente disponible en ese momento, los costes y el simple hecho de que el futuro no es el pasado. Un libro en papel es la primera mirada honesta a todo eso. Solo funciona si va por el mismo camino que seguirían las órdenes reales, con las mismas señales, los mismos tiempos y los mismos costes; una ejecución en papel que toma un atajo mide el atajo.

## Cómo usarla

Congele la regla antes de que empiece el libro en papel y no la cambie mientras corre. Decida de antemano cuánto tiempo corre y con qué la va a comparar. Mantenga el libro en papel en el mismo camino que las órdenes reales, para que la única diferencia sea si se mueve dinero. Trate un tramo corto y bueno con la misma sospecha que un backtest corto y bueno: unas pocas semanas en papel prueban muy poco.

## Dónde encaja entre las demás comprobaciones

Va al final, después de que las ejecuciones sin información, held y reserve y las formas más simples hayan dicho lo suyo, y después de que la configuración se haya congelado con sus pruebas. Pone a prueba lo que el historial no puede: la regla frente a precios que nunca vio, en tiempo real.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, Paper Books es el cuarto de cinco pasos: una regla con luz verde corre hacia adelante en papel, por el mismo camino que sigue el dinero real. Las órdenes reales solo empiezan cuando usted las activa. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

La palabra anterior, el barrido: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-barrido-12-03

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
