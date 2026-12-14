# Uma palavra para testar uma regra de negociação: a taxa

_Cada operação paga uma taxa, e uma regra que opera com frequência a paga com frequência. Por que não negociar, que dá zero depois da taxa, é uma linha que toda regra precisa superar, e por que a taxa entra no teste e não depois dele._

Um backtest sem taxas mostra o que uma regra ganharia num mundo onde negociar é de graça. Esse mundo não existe, e as regras que parecem melhores nele costumam ser as que mais negociam.

## O que significa

A taxa é o que cada operação custa. No software que construímos ela é uma das configurações de toda regra de negociação, ao lado de quem toma a decisão, quanto acordo é preciso, como a posição abre e por quanto tempo é mantida, o stop e o take profit.

## Por que importa

Vantagens pequenas e regras muito ativas são as primeiras a cair quando as taxas são contadas. Uma regra que acerta um pouco mais que o acaso, mas negocia toda hora, pode perder dinheiro só com as taxas. Por isso uma previsão que parece boa e uma regra que ganha dinheiro são duas descobertas diferentes.

## Como é contada

Não negociar dá zero depois da taxa: é uma linha fixa que toda regra precisa superar, ao lado da linha móvel da mesma regra rodada com votos que não carregam informação. A taxa é contada onde quer que se conte dinheiro. A primeira etapa de uma busca não dá preço a nada, nem taxa, nem entrada, nem stop, porque só pergunta se algo prevê; a taxa entra onde as configurações recebem preço.

## Onde se encaixa entre as outras verificações

A taxa transforma uma previsão em dinheiro. Tudo o que vem depois continua valendo: um histórico que a regra nunca viu, held e por último reserve, e o papel antes de qualquer ordem real, onde se pagam taxas e execuções reais.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, a banda: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-banda-12-13

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
