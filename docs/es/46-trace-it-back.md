# "Rastrearlo hasta el origen: un resultado de trading vale lo que vale el registro de dónde salió"

_Un backtest que no puede reproducir con exactitud es una afirmación, no una prueba. Qué se pierde en la práctica, un hábito sencillo para conservarlo y por qué así se descubre una regla que alguien cambió sin decirlo._

Hace meses hizo un backtest y el resultado pintaba bien. Hoy quiere repetirlo, enseñárselo a alguien o entender por qué las operaciones en vivo se ven distintas. Abre la carpeta y encuentra tres archivos de precios, dos versiones del script y un archivo de ajustes que se editó después. ¿Cuáles produjeron aquel resultado? Si no puede decirlo, el resultado ya no es una prueba. Es el recuerdo de un número.

## Un resultado que no se puede reproducir es una afirmación

Una prueba es algo que otra persona, o usted mismo más adelante, puede comprobar. Un resultado de backtest solo se comprueba ejecutando lo mismo sobre los mismos datos y obteniendo la misma respuesta. Si alguna parte queda en duda, cada decisión que se apoye en ese resultado hereda la duda, y nadie sabe cuánta.

Esto importa más de lo que parece, porque los resultados son frágiles. Un cambio pequeño en los datos o en un ajuste puede convertir un buen resultado en uno corriente. Sin registro, no hay forma de saber si la regla dejó de funcionar o si simplemente ya no está ejecutando la regla que probó.

## Lo que se pierde en la práctica

- **Los precios.** Qué archivo, de qué fuente, descargado cuándo. Los datos se corrigen, se amplían y se vuelven a descargar, y un mismo nombre puede esconder contenidos distintos.
- **Los ajustes.** Cada parámetro, umbral y supuesto de costes, también los que quedaron en su valor por defecto.
- **El código.** Qué versión del script se ejecutó. Una corrección posterior cambia todos los resultados que vienen después.
- **El paso anterior.** Muchos resultados se apoyan en otro previo: una lista corta elegida en una primera búsqueda, un filtro ajustado en una primera pasada. Si esa salida anterior se pierde, el resultado no se puede reconstruir.
- **Lo descartado.** Las variantes que se probaron y se dejaron. Un resultado elegido entre muchos vale menos que uno probado solo, y solo el registro de los demás muestra cuántos hubo.

## Un hábito sencillo

No hacen falta herramientas especiales, solo una regla que se cumpla siempre.

- **Cada resultado lleva una nota de sus entradas.** El archivo de datos y su fecha, los ajustes, la versión del código.
- **Cada resultado nombra el resultado del que salió.** Si se construyó sobre un paso anterior, apunta a la salida guardada de ese paso, que a su vez apunta a sus entradas, hasta llegar a los precios.
- **Un resultado se congela una vez juzgado.** Cuando decide que es lo bastante bueno para actuar, ya no se edita. Una regla cambiada es un resultado nuevo, con su propio registro, que se juzga de nuevo.
- **Mismas entradas, misma respuesta.** Si ejecutar lo mismo dos veces puede dar dos respuestas, arregle eso primero. Hasta entonces, el resto del registro significa poco.

## Por qué compensa

El registro responde a la pregunta que más importa después: ¿qué probó exactamente? Cuando una regla en vivo se comporta distinto de su backtest, el primer sospechoso es que no sean la misma regla. Se tocó un ajuste, cambiaron los datos, se añadió un filtro después de la prueba. Con registro, compara las dos y lo ve enseguida. Sin él, puede pasar semanas culpando al mercado de un cambio que hizo usted.

También le mantiene honesto frente a la suerte. Un resultado rastreado hasta sus entradas muestra cómo se encontró, incluidos cuántos intentos hubo antes.

## Cómo lo hacemos

Ultimate Trading System, el software que construimos, lleva ese registro por usted. Cada conjunto de registros nombra aquel del que salió, de modo que un resultado se puede rastrear hasta los precios y los ajustes que lo produjeron. Un Greenlight es una instantánea fija: la configuración, los conjuntos de registros que la respaldan y la versión en la que se demostró. En lo que se ejecuta no hay IA: las mismas entradas dan la misma respuesta.

Cualquiera puede ver las operaciones en vivo, con gráficos, en la demo y sin registrarse: https://ultimate-trading-system.com/demo. Se muestran tal como son, las buenas y las malas, como registro y no como promesa. La prueba gratuita se ejecuta en una máquina suya y no necesita cuenta en ningún exchange.

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
