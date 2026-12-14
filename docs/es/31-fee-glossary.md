# Una palabra para poner a prueba una regla de trading: la comisión

_Cada operación paga una comisión, y una regla que opera a menudo la paga a menudo. Por qué no operar, que da cero después de la comisión, es una línea que toda regla tiene que superar, y por qué la comisión va dentro de la prueba y no después._

Un backtest sin comisiones muestra lo que una regla ganaría en un mundo donde operar es gratis. Ese mundo no existe, y las reglas que mejor se ven en él suelen ser las que más operan.

## Qué significa

La comisión es lo que cuesta cada operación. En el software que construimos es uno de los ajustes de cada regla de trading, junto a quién toma la decisión, cuánto acuerdo hace falta, cómo se abre una posición y cuánto tiempo se mantiene, el stop y el take profit.

## Por qué importa

Las ventajas pequeñas y las reglas muy activas son las primeras en caer cuando se cuentan las comisiones. Una regla que acierta un poco más que el azar pero opera cada hora puede perder dinero solo con las comisiones. Por eso un pronóstico que se ve bien y una regla que gana dinero son dos hallazgos distintos.

## Cómo se cuenta

No operar da cero después de la comisión: es una línea fija que toda regla tiene que superar, junto a la línea móvil de la misma regla ejecutada con votos que no llevan información. La comisión se cuenta allí donde se cuenta dinero. La primera etapa de una búsqueda no pone precio a nada, ni comisión, ni entrada, ni stop, porque solo pregunta si algo pronostica; la comisión entra donde se ponen precios a los ajustes.

## Dónde encaja entre las demás comprobaciones

La comisión convierte un pronóstico en dinero. Todo lo que viene después sigue valiendo: historial que la regla nunca vio, held y por último reserve, y el papel antes de cualquier orden real, donde se pagan comisiones y ejecuciones reales.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, cada ejecución se repite con votos que no llevan información, y después una superviviente se enfrenta a historial que nunca vio, held y por último reserve, medida frente a cuatro formas más simples de operar el mismo tramo. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

Cualquiera puede ver sus operaciones en vivo, con gráficos y sin registrarse: https://ultimate-trading-system.com/demo

La palabra anterior, la banda: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-la-banda-12-13

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
