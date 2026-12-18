# Uma palavra para testar uma regra de negociação: o histórico

_O histórico é o registro de preços passados em que uma regra é procurada e julgada. Por que um mesmo trecho nunca deve fazer dois trabalhos, de onde vem o nosso, e por que o mesmo histórico deve sempre dar a mesma resposta._

Todo backtest é uma afirmação sobre o histórico. Antes de perguntar o que uma regra fez, vale perguntar qual histórico, e para que ele já foi usado.

## O que significa

O histórico é o registro de preços passados em que uma regra é procurada e julgada. No software que fazemos, é histórico hora a hora: dos dados públicos da Binance, KuCoin e Kraken, da Alpaca com a sua própria chave da Alpaca, e da OANDA pela sua plataforma de negociação.

## Por que importa

O histórico só pode responder a uma pergunta uma vez. Um trecho usado para escolher uma regra não pode também julgá-la, porque a regra foi escolhida por ir bem ali. Por isso o histórico é dividido em quatro partes antes de começar: treino, teste, retido e reserva. O histórico que julga uma regra nunca é o que a escolheu.

## Como usar

Fixe de onde vem o histórico e como ele é dividido antes de começar, e deixe as duas coisas anotadas junto ao resultado. Rode a mesma regra duas vezes sobre o mesmo histórico e a resposta deve ser a mesma; se não for, ninguém consegue conferir o resultado, nem você.

## Onde fica entre as outras verificações

O histórico é a matéria de cada verificação: as execuções sem informação são pontuadas sobre ele, o retido e a reserva são trechos dele, e as quatro formas mais simples de negociar são medidas sobre o mesmo trecho. O papel e a negociação ao vivo acrescentam depois um histórico que nenhum backtest poderia ter visto.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, a sobrevivente: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-sobrevivente-12-17

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
