# Por que importa que "as mesmas entradas deem a mesma resposta" na pesquisa de trading

_Um backtest que não dá o mesmo resultado duas vezes não é uma medição. Por que a reprodutibilidade vem antes de qualquer outro teste, e como chegar a ela._

Você roda um backtest na segunda e ele diz que uma regra funciona. Roda de novo na sexta, com o que acredita serem as mesmas configurações, e os números mudaram. Não muito, só o suficiente para você já não saber em qual acreditar. Quase todo mundo dá de ombros e fica com o melhor. Esse dar de ombros é onde muita pesquisa de trading sai do trilho sem ninguém perceber.

## Um resultado que não se repete não é um resultado

Todo teste que vale a pena fazer numa regra é uma comparação. Compara-se a regra com o que escolhas ao acaso teriam feito nos mesmos preços, com um histórico que ela nunca viu, com um jeito mais simples de operar o mesmo trecho. Uma comparação só significa algo se os dois lados forem medidos do mesmo jeito. Se a própria medição muda de uma execução para outra, não dá para saber se uma diferença vem da regra ou da mudança.

Por isso a reprodutibilidade não é um capricho para depois. Ela vem primeiro, porque todos os outros testes se apoiam nela.

## De onde vem a mudança

As causas de sempre são sem graça, e é por isso que passam despercebidas:

- **Dados que mudam sem aviso.** O fornecedor corrige um candle, preenche uma lacuna, ajusta um desdobramento, ou um download para um dia antes. O mesmo script sobre "os mesmos" dados já roda sobre outros dados.
- **Acaso sem semente fixa.** Embaralhamentos, divisões aleatórias, treinos com começos aleatórios. Cada execução sorteia números diferentes se eles não forem fixados.
- **Configurações que ninguém escreveu.** Um padrão que mudou numa atualização de biblioteca, um parâmetro mexido numa célula e nunca salvo, uma suposição de taxa que só existe na cabeça de alguém.
- **Chamadas externas durante a execução.** Tudo o que pede resposta a um serviço enquanto o teste roda pode responder diferente amanhã.
- **Ordem escondida.** Um código que percorre arquivos ou dicionários na ordem em que o sistema entrega pode dar somas um pouco diferentes.

## Como é uma pesquisa reprodutível

- Guarde os preços exatos que o teste usou, ou uma impressão digital deles, ao lado do resultado.
- Fixe cada semente aleatória e anote.
- Escreva cada configuração na saída, inclusive os padrões que você não tocou.
- Deixe a execução autossuficiente: nada é baixado nem consultado fora enquanto ela trabalha.
- Faça cada etapa registrar qual saída anterior leu, para que qualquer número possa ser rastreado até os preços e configurações que o geraram.
- Antes de confiar num resultado novo, rode duas vezes. Se as duas execuções discordarem, pare e descubra por quê antes de olhar se a regra presta.

Nada disso transforma uma regra ruim em uma boa. Torna a pergunta "esta regra presta?" respondível.

## Como construímos para isso

O Ultimate Trading System, o software que construímos, foi feito em torno disso. Treino, pontuação, simulação e execução são aritmética simples sobre dados de mercado, sem chamar nada de fora enquanto roda, e as mesmas entradas dão a mesma resposta todas as vezes. Cada conjunto de registros nomeia aquele de onde veio, então um resultado pode ser rastreado até os preços e as configurações que o produziram, e um Sinal verde é um retrato fixo da configuração, dos conjuntos de registros por trás dela e da versão em que foi comprovada. O teste gratuito roda Construir e Livros em papel com dados públicos, em uma máquina sua: https://ultimate-trading-system.com

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
