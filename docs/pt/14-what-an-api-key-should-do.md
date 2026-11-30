# O que uma chave de API de corretora deveria e não deveria poder fazer

_Qualquer programa que negocia por você guarda uma chave da sua conta na corretora. O que essa chave pode fazer decide o que pode dar errado. Um guia curto para limitá-la._

Qualquer programa que envia ordens por você, seja um script seu, um robô ou uma plataforma de negociação, precisa de uma chave da sua conta na corretora. Quase todo mundo cria essa chave uma vez, marca as caixas que fazem o programa funcionar, cola e nunca mais olha. Essa chave passa a ser a peça mais importante de toda a montagem, porque o que ela pode fazer define o limite do que pode dar errado.

## Três perguntas para cada chave

**O que ela pode fazer?** Muitas corretoras dividem as permissões de uma chave em grupos: ler saldos e histórico, negociar e tirar dinheiro (saques e transferências). Um programa que negocia precisa dos dois primeiros. Nunca precisa do terceiro. Uma chave que pode sacar transforma qualquer erro, vazamento ou notebook roubado em um caminho para o dinheiro sair da sua conta. Uma chave que só negocia também pode causar estrago, mas o dinheiro fica onde está, e você pode revogá-la e fechar as posições.

**De onde ela pode ser usada?** Muitas corretoras deixam prender uma chave a endereços de rede fixos, para que seja recusada de qualquer outro lugar. Se o programa roda em uma máquina com endereço estável, prenda a chave a ela. Uma cópia da chave passa a valer muito menos para quem a copiou.

**Quem pode lê-la?** Uma chave é uma senha que não expira sozinha. Conte os lugares onde ela vive: um arquivo de configuração, um backup, um chat onde você a mandou para si mesmo, um servidor da empresa cujo software a usa. Cada cópia é um caminho de vazamento. Quanto menos lugares puderem lê-la em texto claro, melhor.

## Hábitos que vêm daí

- Uma chave por programa e por finalidade. Se uma vazar, você revoga uma só e sabe exatamente o que ela tocava.
- Uma chave só de leitura para tudo o que só lê: painéis, ferramentas de imposto, análise. Ela não precisa de mais nada.
- Nunca permissão de saque em uma chave de negociação. Se o programa pedir, pergunte por quê.
- Confira o que uma chave pode fazer depois de criá-la, não só na hora de criar. Uma caixa é marcada por engano, e as configurações mudam.
- Revogue as chaves que você não usa mais. Uma chave esquecida em uma máquina velha continua sendo uma chave.
- Proteja a própria conta na corretora com um app autenticador, para que ninguém com apenas a sua senha consiga criar uma chave nova.

## Conferir, não confiar

A melhor regra é a que o software confere por você, não a que você precisa lembrar. Um programa pode perguntar à corretora o que uma chave pode fazer antes de usá-la, e se recusar a rodar com uma que tenha permissão para tirar dinheiro. Assim, uma caixa marcada errado em uma página de configurações vira uma mensagem de erro, não um risco que você carrega sem saber.

É assim que o Ultimate Trading System, o software que construímos, trata as chaves. A sua máquina de negociação pergunta à corretora o que cada chave pode fazer e recusa a que possa sacar ou transferir dinheiro, então as chaves que ela guarda podem negociar, mas não tirar dinheiro. As chaves ficam trancadas no seu navegador com a chave da sua própria máquina de negociação; o servidor só as repassa, não guarda nada e não conseguiria lê-las nem se tentasse. O motor de negociação roda em uma máquina que você escolhe e se conecta para fora; nada nunca se conecta a ele. O teste gratuito não precisa de conta em nenhuma corretora, porque Construir e Livros em papel funcionam com dados públicos, e ele roda em uma máquina sua: https://ultimate-trading-system.com

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
