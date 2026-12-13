# Uma palavra para testar uma regra de negociação: a banda

_A banda é o menor movimento que conta. Uma previsão diz sobe, desce ou um movimento pequeno demais para importar, e é pontuada pelo que o mercado fez depois. Por que uma previsão de três respostas precisa superar uma em três._

Na maioria das horas o mercado mal se mexe. Uma previsão que só diz "sobe" ou "desce" é obrigada a chutar em horas que não têm nada que valha a pena negociar.

## O que significa

A banda é o tamanho de movimento que conta. No software que construímos, uma previsão é pontuada pelo que o ativo negociado fez depois da decisão: subiu, desceu, ou se moveu pouco demais para contar, o movimento contra a banda. Onde, em vez disso, são treinados níveis de take profit, é subida quando o preço sobe essa distância antes de cair essa distância, descida no caso contrário, e ficar de fora quando nenhuma das duas chega antes da saída.

## Por que importa

Com três respostas, não saber nada já pontua 33,3%: uma em três. Uma previsão que acerta um terço das vezes não aprendeu nada, por melhor que isso soe. A banda também impede que movimentos minúsculos, que a taxa engoliria, contem como acertos.

## Como é julgada

Duas linhas ficam ao lado de cada resultado. A fixa: não saber nada pontua 33,3% entre desce, fora e sobe, e não negociar dá zero depois da taxa. A móvel: a mesma previsão pontuada em execuções sem informação. Para passar são precisas as duas, e depois um histórico que nunca viu.

## Onde se encaixa entre as outras verificações

A banda decide o que se prevê; tudo o que vem depois decide se a previsão é real: execuções sem informação, held e por último reserve, e o papel antes de qualquer ordem real.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, o retreinamento: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-retreinamento-12-12

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
