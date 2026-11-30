# Lo que una clave API de un exchange debería y no debería poder hacer

_Cualquier programa que opera por usted guarda una clave de su cuenta en el exchange. Lo que esa clave puede hacer decide lo que puede salir mal. Una guía breve para acotarla._

Cualquier programa que envía órdenes por usted, sea un script propio, un bot o una plataforma de trading, necesita una clave de su cuenta en el exchange. Casi todo el mundo crea esa clave una vez, marca las casillas que hagan funcionar el programa, la pega y no vuelve a mirarla. Esa clave pasa a ser la pieza más importante de todo el montaje, porque lo que se le permite hacer marca el límite de lo que puede salir mal.

## Tres preguntas para cada clave

**¿Qué puede hacer?** Muchos exchanges dividen los permisos de una clave en grupos: leer saldos e historial, operar y sacar dinero (retiros y transferencias). Un programa que opera necesita los dos primeros. Nunca necesita el tercero. Una clave que puede retirar convierte cualquier error, filtración o portátil robado en una vía para que el dinero salga de su cuenta. Una clave que solo puede operar también puede hacer daño, pero el dinero se queda donde está, y usted puede revocarla y cerrar las posiciones.

**¿Desde dónde se puede usar?** Muchos exchanges permiten atar una clave a direcciones de red fijas, de modo que se rechace desde cualquier otro sitio. Si el programa corre en una máquina con una dirección estable, ate la clave a ella. Una copia de la clave sirve entonces de mucho menos a quien la copió.

**¿Quién puede leerla?** Una clave es una contraseña que no caduca sola. Cuente los sitios donde vive: un archivo de configuración, una copia de seguridad, un chat donde se la mandó a sí mismo, un servidor de la empresa cuyo software la usa. Cada copia es una vía de fuga. Cuantos menos sitios puedan leerla en claro, mejor.

## Hábitos que se siguen de ahí

- Una clave por programa y por propósito. Si una se filtra, revoca una sola y sabe exactamente qué tocaba.
- Una clave de solo lectura para todo lo que solo lee: paneles, herramientas de impuestos, análisis. No necesita más.
- Nunca un permiso de retiro en una clave para operar. Si el programa lo pide, pregunte por qué.
- Compruebe lo que puede hacer una clave después de crearla, no solo al crearla. Una casilla se marca por error, y los ajustes cambian.
- Revoque las claves que ya no usa. Una clave olvidada en una máquina vieja sigue siendo una clave.
- Proteja la propia cuenta del exchange con una app de autenticación, para que nadie con solo su contraseña pueda crear una clave nueva.

## Comprobar, no confiar

La mejor regla es la que el software comprueba por usted, no la que usted tiene que recordar. Un programa puede preguntar al exchange qué puede hacer una clave antes de usarla, y negarse a funcionar con una que tenga permiso para sacar dinero. Así, una casilla mal marcada en una página de ajustes se convierte en un mensaje de error, no en un riesgo que usted lleva sin saberlo.

Así trata las claves Ultimate Trading System, el software que construimos. Su máquina de trading pregunta al exchange qué puede hacer cada clave y rechaza la que pueda retirar o transferir dinero, de modo que las claves que guarda pueden operar pero no sacar dinero. Las claves quedan cifradas en su navegador con la clave de su propia máquina de trading; el servidor solo las hace pasar, no guarda nada y no podría leerlas aunque lo intentara. El motor de trading corre en una máquina que usted elige y se conecta hacia fuera; nada se conecta nunca a él. La prueba gratuita no necesita cuenta en ningún exchange, porque Construir y Libros en papel funcionan con datos públicos, y se ejecuta en una máquina suya: https://ultimate-trading-system.com

Esto es software, no es asesoramiento financiero. Operar conlleva un riesgo de pérdida considerable, y superar estas pruebas no garantiza resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-es): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
