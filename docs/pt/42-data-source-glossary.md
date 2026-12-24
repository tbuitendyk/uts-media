# Uma palavra para testar uma regra de negociação: a fonte de dados

_A fonte de dados é de onde vem o histórico de preços de um teste. Por que a mesma regra pode parecer diferente em duas fontes, como verificar uma e por que um resultado deve nomear a sua fonte até os preços._

Todo teste de uma regra de negociação se apoia num histórico de preços. Antes de perguntar se a regra é boa, vale perguntar de onde vem esse histórico.

## O que significa

A fonte de dados é o lugar de onde saem os preços: os registros públicos de uma corretora, o feed de um intermediário, o arquivo de um fornecedor. Duas fontes do mesmo mercado quase nunca são idênticas. Podem diferir nas horas que cobrem, em trechos que faltam, em como um pico repentino foi registrado e no próprio mercado, porque a mesma moeda é negociada a preços um pouco diferentes em corretoras diferentes.

## Por que importa

Uma regra encontra o que estiver no seu histórico, incluindo as manias de uma fonte. Uma lacuna que foi preenchida, um pico que nunca aconteceu onde você negocia, um trecho que a fonte simplesmente não tem: cada um pode fazer uma regra parecer melhor ou pior do que é. Se você não sabe dizer que fonte produziu um resultado, não consegue verificá-lo, nem saber se ele vai se manter no mercado para onde irão as suas ordens.

## Como usar

Teste com o histórico do mercado em que vai negociar, de uma fonte que você consiga nomear. Procure lacunas e picos estranhos antes de olhar qualquer resultado. Guarde a fonte junto com o resultado, para que qualquer pessoa possa voltar aos mesmos preços e obter a mesma resposta.

## Onde fica entre as outras verificações

Fica antes de todas. Cada passo seguinte, dos votos que não carregam informação ao histórico que a regra nunca viu, held e por último reserve, vale o que valem os preços por baixo. No software que construímos, cada conjunto de registros nomeia aquele de onde veio, de modo que um resultado pode ser rastreado até os preços e as configurações que o produziram.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, a chave da corretora: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-chave-da-corretora-12-23

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
