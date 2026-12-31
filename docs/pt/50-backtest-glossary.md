# Uma palavra para testar uma regra de negociação: o backtest

_Um backtest passa uma regra de negociação por preços passados para ver o que ela teria feito. O que ele pode mostrar, o que não pode, e por que um bom backtest é o começo das perguntas e não a resposta._

Quase toda ideia de trading é julgada primeiro por um backtest. É uma ferramenta útil, e é fácil acreditar demais nela.

## O que significa

Um backtest passa uma regra de negociação por preços históricos, chamada a chamada, como se ela estivesse operando naquela época, e soma o que teria acontecido: as operações, as taxas, o resultado. Ele responde a uma só pergunta: o que esta regra exata teria feito neste histórico exato?

## Por que importa

Um backtest não pode dizer o que a regra vai fazer depois. Ele descreve o passado em que foi rodado, e esse passado costuma ser o mesmo de onde a regra foi escolhida. Teste regras suficientes e algum backtest vai parecer excelente só por acaso. Um backtest também pode estar errado sem que se perceba: um preço que a regra ainda não podia conhecer, uma taxa esquecida, um trecho do histórico que falta. Um bom número de um backtest é uma afirmação a verificar, não uma descoberta.

## Como usar

Trate um backtest como a primeira pergunta, não a última. Repita o mesmo trabalho com votos que não carregam informação e veja quão boa parece a melhor delas. Julgue a regra com o histórico que ela nunca viu, não com o que a escolheu. Coloque o resultado ao lado de formas mais simples de negociar o mesmo trecho. Guarde o registro dos dados, das configurações e da versão que o produziram, para que o backtest possa ser rodado de novo e dar a mesma resposta.

## Onde fica entre as outras verificações

É onde cada uma das outras começa. As execuções sem informação perguntam se o backtest supera o nada; o histórico que a regra nunca viu, held e por último reserve, pergunta se ele se mantém onde nenhuma escolha foi feita; quatro formas mais simples de negociar o mesmo trecho perguntam se ele supera algo fácil. O papel leva depois a regra adiante, aonde nenhum backtest chega.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, o drawdown: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-drawdown-12-30

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
