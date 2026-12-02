# Uma palavra para testar uma regra de negociação: o prazo gráfico

_Um prazo gráfico é a duração dos candles que uma regra lê: uma hora, quatro horas, um dia. Ler vários ao mesmo tempo pode ajudar uma regra, e também deixar o futuro entrar sem que se perceba. Como manter isso honesto._

O mesmo mercado parece diferente hora a hora e dia a dia. Uma regra pode ler uma só visão, ou várias ao mesmo tempo.

## O que significa

Um prazo gráfico é a duração dos candles que uma regra lê: uma hora, quatro horas, um dia. Cada candle resume o seu trecho de tempo em poucos preços, como onde abriu, a máxima e a mínima, e onde fechou. Uma regra pode ler mais de um prazo gráfico do mesmo mercado, por exemplo os candles de uma hora para o momento e os diários para a direção.

## Por que importa

Cada prazo gráfico a mais é outra entrada, e cada entrada a mais dá a uma busca mais maneiras de se ajustar ao passado por acaso. Há ainda uma segunda armadilha: um candle mais longo só é conhecido depois que fecha. Uma regra que lê o candle diário de hoje ao meio-dia está lendo preços que ainda não tinham acontecido. Um backtest que permite isso parece muito melhor do que qualquer coisa que se poderia ter negociado.

## Como usar

Escolha os prazos gráficos antes da busca, por um motivo que você consiga dizer. Deixe a regra ler só candles fechados: ao meio-dia, o último candle diário que ela pode ver é o de ontem. Depois julgue a regra em um histórico que ela nunca viu, e contra a mesma regra com um só prazo gráfico. Se os prazos a mais não merecerem o lugar ali, deixe-os de fora.

## Onde entra entre as outras verificações

Como um ativo de comparação, ele amplia a busca, então as execuções sem informação, held e reserve e as formas mais simples de negociar o mesmo trecho importam mais, não menos.

## Onde usamos isso

O Ultimate Trading System, o software que construímos, procura em anos de histórico de mercado hora a hora, e três prazos gráficos podem ser aplicados ao mesmo tempo a uma regra. Toda regra encontrada assim ainda é julgada em um histórico que nunca viu. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

A palavra anterior, o ativo de comparação: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-ativo-de-comparação-12-01

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
