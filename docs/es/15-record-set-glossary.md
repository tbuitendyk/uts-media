# Una palabra para poner a prueba una regla de trading: el conjunto de registros

_Un conjunto de registros guarda el resultado de un paso junto con el nombre del conjunto del que salió, de modo que cualquier resultado se puede rastrear hasta los precios y los ajustes que lo produjeron. Lo que eso aporta._

Un número sin historia es difícil de creer. No se sabe qué precios lo produjeron, qué ajustes ni de qué paso anterior depende.

## Qué significa

Un conjunto de registros es el resultado de un paso del trabajo, guardado junto con el nombre del conjunto de registros del que salió. El primer paso lee precios; el siguiente lee el conjunto del primero; y así sucesivamente. Cada uno apunta al anterior, hasta llegar a los precios y los ajustes.

## Por qué importa

La investigación sobre reglas de trading tiene muchos pasos, y los pasos se vuelven a ejecutar. Sin una cadena de registros es fácil comparar un resultado de una ejecución con una entrada de otra, u olvidar en qué historial se eligió una regla. Con la cadena, un resultado se puede rastrear y volver a calcular, y un error en un paso temprano aparece en todo lo que se construyó sobre él.

## Cómo usarla

Guarde el resultado de cada paso y escriba en él el nombre de lo que leyó. Nunca sobrescriba un conjunto de registros: haga uno nuevo. Cuando un resultado sorprenda, recorra la cadena hacia atrás antes de creerlo: qué precios, qué ajustes, qué conjunto anterior. Si falta un eslabón, el resultado todavía no es evidencia.

## Dónde encaja entre las demás comprobaciones

Es lo que mantiene unidas a las demás. Las ejecuciones sin información, el patrón plantado, el retenido, la reserva y las formas más simples producen conjuntos de registros, y el greenlight congela la cadena que respalda a una regla aprobada.

## Dónde lo usamos

Ultimate Trading System, el software que construimos, ejecuta Construct en tres etapas, y cada etapa escribe un conjunto de registros que lee la siguiente. Cada conjunto nombra aquel del que salió, así que un resultado se puede rastrear hasta los precios y los ajustes que lo produjeron. No hay ninguna IA en nada de lo que funciona, y las mismas entradas dan la misma respuesta cada vez. La prueba gratuita no necesita cuenta en ningún exchange. El trabajo se ejecuta en una máquina suya; no hay nada alojado: https://ultimate-trading-system.com

La palabra anterior, la ejecución sin información: https://telegra.ph/Una-palabra-para-poner-a-prueba-una-regla-de-trading-la-ejecución-sin-información-11-29

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
