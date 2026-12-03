# Una palabra para poner a prueba una regla de trading: el barrido

_Un barrido prueba una regla con muchos ajustes a la vez. Cuantos más ajustes prueba, mejor parece el mejor solo por azar. Para qué sirve un barrido y cómo juzgar lo que encuentra._

Toda regla de trading tiene ajustes: qué tan larga es una ventana, qué tan grande un umbral, cuándo salir. Probar un ajuste cada vez es lento. Un barrido prueba miles.

## Qué significa

Un barrido ejecuta la misma regla con muchas combinaciones de sus ajustes, sobre el mismo historial, y ordena lo que sale. Así se hace una búsqueda de reglas a escala: en lugar de adivinar un ajuste, se ve cómo se comporta la regla en todo el rango.

## Por qué importa

Cuantos más ajustes prueba un barrido, mejor parece su mejor resultado, incluso cuando no hay nada que encontrar. Entre miles de intentos, algunos se ajustarán bien al pasado solo por azar. Por eso lo más alto del ranking de un barrido no es una prueba por sí mismo; es el lugar donde empezar a hacer preguntas.

## Cómo usarla

Antes de confiar en el mejor ajuste, ejecute el mismo barrido con entradas que no llevan información y mire qué tan bueno parece ahí su mejor resultado. Compare el mejor resultado real con eso, no con cero. Mire también los vecinos del mejor ajuste: un resultado que solo se sostiene en un ajuste exacto y se desmorona al lado tiene más probabilidades de ser suerte. Después juzgue a las supervivientes en historial que el barrido nunca tocó.

## Dónde encaja entre las demás comprobaciones

El barrido es donde ocurre la búsqueda, así que todas las demás comprobaciones existen por él: las ejecuciones sin información miden su suerte, la disposición sellada mantiene held y reserve fuera de su alcance, y las formas más simples muestran si sus ganadoras superan algo sencillo.

## Dónde lo usamos

En Ultimate Trading System, el software que construimos, Construct barre miles de ajustes en tres etapas, y cada etapa escribe un conjunto de registros que lee la siguiente. Cada ejecución se repite con votos que no llevan información, así que el tablero muestra qué tan bueno parece "nada" antes de juzgar cualquier cosa frente a ello. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

La palabra anterior, el marco temporal: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-el-marco-temporal-12-02

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
