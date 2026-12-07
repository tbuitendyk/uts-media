# Por qué importa que "las mismas entradas den la misma respuesta" en la investigación de trading

_Un backtest que no da el mismo resultado dos veces no es una medición. Por qué la reproducibilidad va antes que cualquier otra prueba, y cómo conseguirla._

Ejecuta un backtest el lunes y dice que una regla funciona. Lo vuelve a ejecutar el viernes, con lo que cree que son los mismos ajustes, y los números son otros. No muy distintos, solo lo bastante para que ya no sepa cuál creer. Casi todo el mundo se encoge de hombros y se queda con el mejor. Ese encogerse de hombros es donde mucha investigación de trading se tuerce sin hacer ruido.

## Un resultado que no se puede repetir no es un resultado

Toda prueba que vale la pena hacerle a una regla es una comparación. Se compara la regla con lo que habrían hecho decisiones al azar sobre los mismos precios, con un historial que nunca vio, con una forma más sencilla de operar el mismo tramo. Una comparación solo significa algo si los dos lados se miden igual. Si la propia medición se desplaza de una ejecución a otra, no hay forma de saber si una diferencia viene de la regla o del desplazamiento.

Por eso la reproducibilidad no es un detalle para más adelante. Va primero, porque todas las demás pruebas se apoyan en ella.

## De dónde viene el desplazamiento

Las causas habituales son aburridas, y por eso pasan desapercibidas:

- **Datos que cambian sin avisar.** El proveedor corrige una vela, rellena un hueco, ajusta un split, o una descarga se corta un día antes. El mismo script sobre "los mismos" datos ya trabaja con otros datos.
- **Azar sin semilla fija.** Barajados, divisiones aleatorias, entrenamientos con arranques aleatorios. Cada ejecución saca números distintos si no se fijan.
- **Ajustes que no quedan escritos.** Un valor por defecto que cambió con una actualización de una librería, un parámetro tocado en una celda y nunca guardado, una suposición sobre comisiones que solo existe en la cabeza de alguien.
- **Llamadas al exterior durante la ejecución.** Todo lo que pide una respuesta a un servicio mientras corre la prueba puede responder distinto mañana.
- **Orden oculto.** Un código que recorre archivos o diccionarios en el orden en que el sistema se los entrega puede dar sumas ligeramente distintas.

## Cómo es una investigación reproducible

- Guarde los precios exactos que usó una prueba, o una huella de ellos, junto al resultado.
- Fije cada semilla aleatoria y anótela.
- Escriba cada ajuste en la salida, también los valores por defecto que no tocó.
- Que la ejecución sea autónoma: nada se descarga ni se consulta fuera mientras trabaja.
- Que cada etapa deje escrito qué salida anterior leyó, para que cualquier número pueda rastrearse hasta los precios y ajustes que lo produjeron.
- Antes de fiarse de un resultado nuevo, ejecútelo dos veces. Si las dos ejecuciones no coinciden, pare y averigüe por qué antes de mirar si la regla sirve.

Nada de esto convierte una mala regla en una buena. Hace que la pregunta "¿sirve esta regla?" tenga respuesta.

## Cómo lo construimos

Ultimate Trading System, el software que construimos, está hecho en torno a esto. El entrenamiento, la puntuación, la simulación y la ejecución son aritmética simple sobre datos de mercado, sin llamar a nada externo mientras corre, y las mismas entradas dan la misma respuesta cada vez. Cada conjunto de registros nombra aquel del que salió, de modo que un resultado puede rastrearse hasta los precios y los ajustes que lo produjeron, y una Luz verde es una instantánea fija de la configuración, los conjuntos de registros que la respaldan y la versión con la que se comprobó. La prueba gratuita ejecuta Construir y Libros en papel con datos públicos, en una máquina suya: https://ultimate-trading-system.com

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
