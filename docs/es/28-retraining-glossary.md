# Una palabra para poner a prueba una regla de trading: el reentrenamiento

_Un pronóstico se puede entrenar una sola vez con el historial de entrenamiento, o volver a entrenar a intervalos fijos en una ventana que se desliza hacia adelante. Qué pone a prueba cada opción y por qué el reentrenamiento nunca debe ver el historial con que se le juzga._

Los mercados cambian. Un pronóstico entrenado en un tramo de historial puede necesitar aprender de nuevo con el paso del tiempo, o puede ser mejor dejarlo como está. Cuál de las dos es una decisión, y hay que tomarla antes de conocer el resultado.

## Qué significa

Reentrenar es volver a ajustar un pronóstico a medida que pasa el tiempo. En el software que construimos hay dos formas de construir. Estática: cada pronóstico se entrena una vez, con todo el historial de entrenamiento. Dinámica: se entrena con todo el historial de entrenamiento y después se vuelve a entrenar en cada intervalo de revisión, en un tramo tan largo como el de entrenamiento, deslizado hacia adelante.

## Por qué importa

Un pronóstico estático pone a prueba si algo aprendido una vez sigue funcionando. Uno dinámico pone a prueba si una forma de aprender sigue funcionando mientras el mercado cambia. Responden a preguntas distintas, y una regla que solo se ve bien de una de las dos maneras ya dice algo de sí misma.

## Cómo mantenerlo honesto

Cada reentrenamiento solo puede usar el historial hasta el momento en que se hace, nunca nada posterior: lo contrario es anticipación. El intervalo de revisión y la longitud de la ventana son ajustes de la regla, elegidos antes de conocer el resultado, y se enfrentan a las mismas ejecuciones sin información que cualquier otro ajuste.

## Dónde encaja entre las demás comprobaciones

Reentrenar cambia cómo se construye una regla, no cómo se la juzga: una superviviente sigue enfrentándose a historial que nunca vio, held y por último reserve, y al papel antes de cualquier orden real.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

Cualquiera puede ver sus operaciones en vivo, con gráficos y sin registrarse: https://ultimate-trading-system.com/demo

La palabra anterior, la operación en vivo: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-la-operación-en-vivo-12-11

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
