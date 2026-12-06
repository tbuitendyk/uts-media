# Uma palavra para testar uma regra de negociação: o sobreajuste

_O sobreajuste acontece quando uma regra aprende o ruído do histórico em que foi construída em vez de algo que se repete. Ela parece melhor exatamente onde foi feita e falha em outros lugares. Como identificá-lo._

Todo trecho de histórico de mercado tem os seus acidentes: uma sequência de dias que por acaso foi numa direção, um padrão que se repetiu algumas vezes e nunca mais. Uma regra pode aprender esses acidentes como se fossem leis.

## O que significa

O sobreajuste acontece quando uma regra se ajusta tanto ao histórico específico em que foi construída que captura o seu ruído em vez de algo que se repete. Quanto mais ajustes uma regra tem, e quanto mais deles uma busca testa, mais fácil fica ajustar o ruído com perfeição.

## Por que importa

Uma regra sobreajustada parece melhor exatamente onde foi feita e em nenhum outro lugar. O backtest dela pode ser lindo e o futuro, fraco, porque os acidentes que ela aprendeu não voltam. É o motivo mais comum de um backtest decepcionar.

## Como identificar

Compare a regra com a mesma busca rodada com sinais que não carregam informação: se a sorte sozinha pontua mais ou menos igual, a regra não aprendeu nada. Julgue-a em um histórico que ela nunca viu, aberto só depois de todas as escolhas feitas. Olhe os vizinhos: uma regra que só funciona num ajuste exato geralmente está ajustando ruído. Prefira a mais simples entre duas regras que rendem parecido.

## Onde entra entre as outras verificações

Quase todas as outras verificações existem para pegá-lo: as execuções sem informação medem o quanto o ruído pode ser ajustado, held e reserve testam em um histórico que o ajuste nunca tocou, e as formas mais simples mostram se a regra supera algo comum.

## Onde usamos isso

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

A palavra anterior, o viés de antecipação: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-viés-de-antecipação-12-05

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
