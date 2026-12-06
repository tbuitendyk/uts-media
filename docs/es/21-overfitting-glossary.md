# Una palabra para poner a prueba una regla de trading: el sobreajuste

_El sobreajuste ocurre cuando una regla aprende el ruido del historial con el que se construyó en lugar de algo que se repite. Se ve mejor justo donde se hizo y falla en otra parte. Cómo detectarlo._

Cada tramo de historial de mercado tiene sus accidentes: una racha de días que casualmente fue en una dirección, un patrón que se cumplió unas cuantas veces y nunca más. Una regla puede aprender esos accidentes como si fueran leyes.

## Qué significa

El sobreajuste ocurre cuando una regla se ajusta tanto al historial concreto con el que se construyó que captura su ruido en lugar de algo que se repite. Cuantos más ajustes tiene una regla, y cuantos más prueba una búsqueda, más fácil es ajustar el ruido a la perfección.

## Por qué importa

Una regla sobreajustada se ve mejor justo donde se hizo y en ningún otro sitio. Su backtest puede ser precioso y su futuro pobre, porque los accidentes que aprendió no vuelven. Es la razón más común por la que un backtest decepciona.

## Cómo detectarlo

Compare la regla con la misma búsqueda ejecutada con señales que no llevan información: si la suerte sola puntúa más o menos igual, la regla no aprendió nada. Júzguela en historial que nunca vio, abierto solo después de tomar todas las decisiones. Mire sus vecinos: una regla que solo funciona en un ajuste exacto suele estar ajustando ruido. Prefiera la más simple de dos reglas que rinden parecido.

## Dónde encaja entre las demás comprobaciones

Casi todas las demás comprobaciones existen para atraparlo: las ejecuciones sin información miden qué tan bien se puede ajustar el ruido, held y reserve ponen a prueba en historial que el ajuste nunca tocó, y las formas más simples muestran si la regla supera algo sencillo.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

La palabra anterior, el sesgo de anticipación: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-sesgo-de-anticipación-12-05

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
