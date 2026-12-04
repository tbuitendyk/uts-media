# Uma palavra para testar uma regra de negociação: o livro em papel

_Um livro em papel roda uma regra para a frente com preços novos, sem dinheiro em risco, pelo mesmo caminho que as ordens reais seguiriam. O que ele mostra e nenhum backtest mostra, e o que não mostra._

Um backtest olha para trás. Por mais cuidadoso que seja, roda sobre preços que já eram conhecidos quando a regra foi feita. Mais cedo ou mais tarde, uma regra precisa enfrentar preços que ainda não existiam.

## O que significa

Um livro em papel roda uma regra escolhida para a frente, com preços novos à medida que chegam, e registra as ordens que ela teria dado e o que teria resultado delas, sem dinheiro em risco. É o passo entre uma regra que passou nos testes no histórico e uma regra que opera com dinheiro real.

## Por que importa

Algumas coisas só aparecem para a frente: o atraso entre um sinal e uma ordem, o preço realmente disponível naquele momento, os custos e o simples fato de que o futuro não é o passado. Um livro em papel é o primeiro olhar honesto para isso. Ele só funciona se rodar pelo mesmo caminho que as ordens reais seguiriam, com os mesmos sinais, o mesmo tempo e os mesmos custos; uma execução em papel que pega um atalho mede o atalho.

## Como usar

Congele a regra antes de o livro em papel começar e não a mude enquanto ele roda. Decida antes por quanto tempo ele roda e com o que vai compará-lo. Mantenha o livro em papel no mesmo caminho das ordens reais, para que a única diferença seja se o dinheiro se move. Trate um trecho curto e bom com a mesma desconfiança de um backtest curto e bom: algumas semanas em papel provam muito pouco.

## Onde entra entre as outras verificações

Ele vem por último, depois que as execuções sem informação, held e reserve e as formas mais simples disseram o que tinham a dizer, e depois que a configuração foi congelada com as suas provas. Ele testa o que o histórico não consegue: a regra diante de preços que nunca viu, em tempo real.

## Onde usamos isso

No Ultimate Trading System, o software que construímos, Paper Books é o quarto de cinco passos: uma regra com sinal verde roda para a frente em papel, pelo mesmo caminho que o dinheiro real segue. Ordens reais só começam quando você as liga. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

A palavra anterior, a varredura: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-varredura-12-03

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
