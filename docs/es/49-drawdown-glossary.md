# Una palabra para poner a prueba una regla de trading: el drawdown

_El drawdown es cuánto cae una cuenta desde su último máximo antes de recuperarse. Por qué el de un backtest suele ser el más pequeño que verá, por qué la duración importa tanto como la profundidad y cómo leerlo antes de fiarse de una regla._

Un resultado dice dónde terminó una regla. El drawdown dice cómo fue llegar hasta ahí.

## Qué significa

El drawdown es la caída desde un máximo de una cuenta hasta un mínimo posterior, antes de alcanzar un nuevo máximo. El más profundo suele llamarse drawdown máximo. Tiene dos medidas: cuánto cayó y cuánto tardó en recuperarse.

## Por qué importa

El drawdown de un backtest suele ser el más pequeño que verá. El historial que eligió la regla es el historial al que mejor se ajusta, así que su peor tramo allí la favorece. Con precios nuevos, el peor tramo tiende a ser más profundo y más largo. Y un drawdown largo cuesta aguantarlo aunque sea poco profundo: meses de una regla haciéndolo peor que no hacer nada llevan a pararla, a menudo justo antes de que se recupere, o a mantenerla mucho después de que dejó de funcionar.

## Cómo usarlo

Lea el drawdown antes que el rendimiento, en profundidad y en duración. Pregunte cómo le va en el mismo historial a una regla que no sabe nada: los votos que no llevan información también tienen drawdowns, y el peor tramo de una regla dice más al lado del suyo. Espere uno más profundo en historial que la regla nunca vio, y decida de antemano cuánta profundidad y cuánta duración aceptaría antes de operar, no mientras ocurre.

## Dónde se sitúa entre las demás comprobaciones

Se lee junto a cada resultado, no después. Las ejecuciones sin información muestran qué drawdowns tiene «nada» en el mismo historial; el historial que la regla nunca vio, held y por último reserve, muestra un drawdown al que la regla no pudo ajustarse; y cuatro formas más simples de operar el mismo tramo muestran qué caídas repartió el propio mercado. El papel muestra después el primer drawdown que ocurre en tiempo real.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

Cualquiera puede ver sus operaciones en vivo, con gráficos y sin registrarse: https://ultimate-trading-system.com/demo

La palabra anterior, el régimen de mercado: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-régimen-de-mercado-12-29

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
