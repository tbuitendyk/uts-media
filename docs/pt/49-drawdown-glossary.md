# Uma palavra para testar uma regra de negociação: o drawdown

_O drawdown é quanto uma conta cai desde o seu último pico antes de se recuperar. Por que o de um backtest costuma ser o menor que você vai ver, por que a duração importa tanto quanto a profundidade e como lê-lo antes de confiar numa regra._

Um resultado diz onde uma regra terminou. O drawdown diz como foi chegar lá.

## O que significa

O drawdown é a queda de um pico de uma conta até um fundo posterior, antes de um novo pico. O mais fundo costuma ser chamado de drawdown máximo. Ele tem duas medidas: quanto caiu e quanto tempo levou para voltar.

## Por que importa

O drawdown de um backtest costuma ser o menor que você vai ver. O histórico que escolheu a regra é o histórico ao qual ela melhor se ajusta, então o pior trecho ali a favorece. Em preços novos, o pior trecho tende a ser mais fundo e mais longo. E um drawdown longo é difícil de aguentar mesmo raso: meses de uma regra indo pior do que não fazer nada levam a pará-la, muitas vezes logo antes de se recuperar, ou a mantê-la muito depois de ela ter parado de funcionar.

## Como usar

Leia o drawdown antes do retorno, em profundidade e em duração. Pergunte como se sai, no mesmo histórico, uma regra que não sabe nada: os votos que não carregam informação também têm drawdowns, e o pior trecho de uma regra diz mais ao lado do deles. Espere um mais fundo no histórico que a regra nunca viu, e decida de antemão quanta profundidade e quanta duração aceitaria antes de negociar, não enquanto acontece.

## Onde fica entre as outras verificações

É lido ao lado de cada resultado, não depois. As execuções sem informação mostram que drawdowns o "nada" tem no mesmo histórico; o histórico que a regra nunca viu, held e por último reserve, mostra um drawdown ao qual a regra não pôde se ajustar; e quatro formas mais simples de negociar o mesmo trecho mostram que quedas o próprio mercado distribuiu. O papel mostra depois o primeiro drawdown que acontece em tempo real.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, o regime de mercado: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-regime-de-mercado-12-29

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
