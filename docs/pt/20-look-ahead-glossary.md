# Uma palavra para testar uma regra de negociação: o viés de antecipação

_O viés de antecipação aparece quando um backtest deixa uma regra usar informação que ainda não existia no momento em que ela agiu. Faz uma regra parecer muito melhor do que qualquer coisa que se poderia ter negociado. Como ele entra e como mantê-lo de fora._

O erro mais lisonjeiro de um backtest é também um dos mais fáceis de cometer: deixar uma regra saber algo que ela não podia saber.

## O que significa

O viés de antecipação é qualquer forma pela qual um backtest deixa uma regra usar informação posterior ao momento em que ela agiu. Uma regra que compra na abertura usando o fechamento daquele dia, um sinal calculado sobre um candle que ainda não tinha terminado, um filtro construído com todo o histórico, incluindo a parte futura: cada um deixa o amanhã vazar para o hoje.

## Por que importa

Uma regra com viés de antecipação não é uma regra que alguém poderia ter negociado. O backtest dela pode parecer extraordinário, e ela vai falhar assim que encontrar preços reais, porque a informação em que se apoiava simplesmente não existe em tempo real. Pior: raramente parece um erro; os números estão limpos, só que bons demais.

## Como usar

Pergunte sobre cada entrada: no momento em que a regra age, isso já era conhecido? Use só candles fechados. Calcule tudo o que é ajustado com dados, como uma escala, um limite ou um ajuste escolhido, só com o histórico anterior ao momento em que é usado. Desconfie sobretudo quando um resultado é suave demais. Uma execução em papel com preços novos vai pegar o que o backtest deixou passar, mais um motivo para fazê-la.

## Onde entra entre as outras verificações

É a verificação que está por baixo de todas as outras: as execuções sem informação, held e reserve e as formas mais simples só significam algo se nenhuma regra, real ou aleatória, podia ver o futuro. O arranjo selado ajuda ao manter trechos inteiros do histórico fora de alcance enquanto uma regra é escolhida.

## Onde usamos isso

No Ultimate Trading System, o software que construímos, o arranjo selado divide o histórico em quatro partes, train, test, held e reserve, de modo que o histórico que julga uma regra nunca é o que a escolheu, e uma sobrevivente enfrenta um histórico que nunca viu. Depois, Paper Books a roda em papel, pelo mesmo caminho que o dinheiro real segue. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

A palavra anterior, o livro em papel: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-livro-em-papel-12-04

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
