# Uma palavra para testar uma regra de negociação: o conjunto de registros

_Um conjunto de registros guarda o resultado de uma etapa junto com o nome do conjunto de onde veio, de modo que qualquer resultado pode ser rastreado até os preços e os ajustes que o produziram. O que isso traz._

Um número sem história é difícil de confiar. Não se sabe que preços o produziram, que ajustes, nem de que etapa anterior ele depende.

## O que significa

Um conjunto de registros é o resultado de uma etapa do trabalho, guardado junto com o nome do conjunto de registros de onde saiu. A primeira etapa lê preços; a seguinte lê o conjunto da primeira; e assim por diante. Cada um aponta para o anterior, até chegar aos preços e aos ajustes.

## Por que importa

A pesquisa sobre regras de negociação tem muitas etapas, e as etapas são rodadas de novo. Sem uma cadeia de registros é fácil comparar um resultado de uma rodada com uma entrada de outra, ou esquecer em que histórico uma regra foi escolhida. Com a cadeia, um resultado pode ser rastreado e calculado de novo, e um erro numa etapa inicial aparece em tudo o que foi construído sobre ela.

## Como usar

Guarde o resultado de cada etapa e escreva nele o nome do que leu. Nunca sobrescreva um conjunto de registros: faça um novo. Quando um resultado surpreender, percorra a cadeia para trás antes de acreditar nele: que preços, que ajustes, que conjunto anterior. Se faltar um elo, o resultado ainda não é evidência.

## Onde entra entre as outras verificações

É o que mantém as outras juntas. As execuções sem informação, o padrão plantado, o retido, a reserva e as formas mais simples produzem conjuntos de registros, e o greenlight congela a cadeia por trás de uma regra aprovada.

## Onde usamos isso

O Ultimate Trading System, o software que construímos, roda o Construct em três etapas, e cada etapa escreve um conjunto de registros que a seguinte lê. Cada conjunto nomeia aquele de onde veio, então um resultado pode ser rastreado até os preços e os ajustes que o produziram. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

A palavra anterior, a execução sem informação: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-execução-sem-informação-11-29

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
