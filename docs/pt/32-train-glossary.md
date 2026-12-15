# Uma palavra para testar uma regra de negociação: o treino

_O treino é a primeira parte do histórico, aquela com que se constrói uma regra. Por que é a parte em que menos se deve confiar, e por que a pontuação de uma regra ali não diz quase nada sobre a regra._

Toda regra de negociação é construída a partir de algum trecho do histórico. A pergunta que importa nunca é o quanto ela se ajusta a esse trecho, mas como se sai em um histórico que nunca viu.

## O que significa

O treino é o trecho do histórico com que se constrói uma regra. No software que fazemos, o histórico é dividido em quatro partes antes de começar: treino, teste, retido e reserva. No treino, as previsões aprendem o que procurar. Nada é julgado ali.

## Por que importa

Uma regra sempre parece boa no histórico com que foi construída: é ali que ela foi feita para encaixar. Uma pontuação alta no treino é o que uma busca produz, não o que ela encontra. Até uma regra construída sobre puro ruído pode parecer brilhante ali. Por isso a pontuação de uma regra no treino não diz quase nada sobre a regra.

## Como usar

Fixe as quatro partes antes de começar, em ordem de tempo, e nunca as mova para acomodar um resultado. Construa no treino, compare ajustes no teste e depois julgue as sobreviventes uma vez no retido. Leia a pontuação do treino só para ver que a construção funcionou, nunca como evidência.

## Onde fica entre as outras verificações

É a primeira das quatro partes do histórico: treino, teste, retido, reserva. Cada parte depois dela é histórico que as escolhas anteriores nunca tocaram. Ao lado de cada resultado ficam as execuções sem informação e quatro formas mais simples de negociar o mesmo trecho.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, a taxa: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-taxa-12-14

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
