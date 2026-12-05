# Una palabra para poner a prueba una regla de trading: el sesgo de anticipación

_El sesgo de anticipación aparece cuando un backtest deja que una regla use información que todavía no existía en el momento de actuar. Hace que una regla parezca mucho mejor que cualquier cosa que se hubiera podido operar. Cómo se cuela y cómo dejarlo fuera._

El error más halagador de un backtest es también uno de los más fáciles de cometer: dejar que una regla sepa algo que no podía saber.

## Qué significa

El sesgo de anticipación es cualquier forma en que un backtest deja que una regla use información posterior al momento en que actuó. Una regla que compra en la apertura usando el cierre de ese día, una señal calculada sobre una vela que aún no había terminado, un filtro construido con todo el historial incluida su parte futura: cada uno deja que el mañana se filtre en el hoy.

## Por qué importa

Una regla con sesgo de anticipación no es una regla que nadie hubiera podido operar. Su backtest puede parecer extraordinario, y fallará en cuanto se encuentre con precios reales, porque la información en la que se apoyaba simplemente no está en tiempo real. Peor aún, rara vez parece un fallo: los números están limpios, solo que son demasiado buenos.

## Cómo usarla

Pregunte por cada entrada: en el momento en que la regla actúa, ¿ya se sabía esto? Use solo velas cerradas. Calcule todo lo que se ajusta con datos, como una escala, un umbral o un ajuste elegido, solo con historial anterior al momento en que se usa. Desconfíe sobre todo cuando un resultado es inusualmente suave. Una ejecución en papel con precios nuevos detectará lo que el backtest no vio, otra razón más para hacerla.

## Dónde encaja entre las demás comprobaciones

Es la comprobación que está debajo de todas las demás: las ejecuciones sin información, held y reserve y las formas más simples solo significan algo si ninguna regla, real o aleatoria, podía ver el futuro. La disposición sellada ayuda al mantener tramos enteros del historial fuera de alcance mientras se elige una regla.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, la disposición sellada divide el historial en cuatro partes, train, test, held y reserve, de modo que el historial que juzga una regla nunca es el que la eligió, y una superviviente se enfrenta a historial que nunca vio. Después, Paper Books la pone en marcha en papel, por el mismo camino que sigue el dinero real. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

La palabra anterior, el libro en papel: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-libro-en-papel-12-04

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
