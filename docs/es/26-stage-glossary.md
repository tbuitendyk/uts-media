# Una palabra para poner a prueba una regla de trading: la etapa

_Una búsqueda de reglas de trading puede ir por etapas: primero clasificar lo que pronostica algo, después entrenar más solo para lo mejor, y al final poner precio a los ajustes de trading como simple aritmética. Por qué cada etapa se mide frente a ejecuciones sin información y nombra a la anterior._

Probar cada idea con cada ajuste de trading a la vez cuesta demasiado y esconde de dónde salió un resultado. Dividir el trabajo en etapas mantiene cada paso pequeño y cada pregunta separada.

## Qué significa

Una etapa es un paso de la búsqueda, con su propia pregunta. En el software que construimos hay tres. La primera entrena el primer tipo de pronóstico en cada porción de las mediciones, guarda cada voto que emiten y clasifica las unidades con una regla fija: en qué pocas de sus propias ejecuciones sin información los votos pronostican igual de bien. Todavía no se pone precio a nada: ni comisión, ni entrada, ni stop. La segunda lleva adelante las mejores filas y entrena un segundo tipo de pronóstico solo para ellas. La tercera no entrena nada: pone precio a bloques de ajustes de trading a partir de los votos guardados, como aritmética, en la ventana de prueba y en la ventana reservada, cada una junto a sus ejecuciones sin información.

## Por qué importa

Cada etapa hace una sola pregunta, así que un buen resultado se puede rastrear hasta donde apareció. Un pronóstico que solo se ve bien cuando se suman comisiones y stops es un hallazgo distinto de uno que pronostica bien antes de operar, y las etapas mantienen separados los dos.

## Cómo se mantienen honestas

Cada etapa se mide frente a sus propias ejecuciones sin información, no frente a cero. Cada etapa escribe un conjunto de registros que nombra el anterior, y una etapa rechaza un padre sin terminar, escrito por una versión incompatible o que ya no coincide con las horas que guardó. Así, un resultado siempre llega con la cadena que lo produjo.

## Dónde encaja entre las demás comprobaciones

En las etapas se encuentran las reglas. Lo que encuentran todavía tiene que pasar el embudo, después historial que nunca vio, held y por último reserve, antes del papel y solo entonces de las órdenes reales.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

La palabra anterior, el embudo: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-embudo-12-09

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
