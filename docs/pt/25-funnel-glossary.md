# Uma palavra para testar uma regra de negociação: o funil

_O funil é uma série fixa de passos que reduz milhares de configurações testadas a uma regra, em vez de escolher a primeira linha. O que cada passo pergunta e por que o histórico guardado para julgar não participa._

Uma varredura dá preço a milhares de configurações, e sempre há uma no topo. A primeira linha é a que mais provavelmente está ali por sorte.

## O que significa

O funil é um percurso fixo pelos resultados de uma varredura que termina numa regra: faixas e valores das configurações que vale a pena manter, e as configurações que combinam com eles. Ele troca a escolha da melhor linha por uma série de perguntas feitas sempre na mesma ordem.

## Por que importa

A melhor de meio milhão de tentativas parece boa mesmo quando não há nada ali. Uma regra construída a partir de várias perguntas é mais difícil de enganar do que um único vencedor, e como a mesma regra pode ser rodada em execuções sem informação, dá para ver se ela também encontra algo lá.

## O que pergunta

Qual botão muda o resultado e que forma a mudança tem. Se dois botões importam juntos. Se o resultado se mantém em outro lugar. Se as boas configurações têm boas vizinhas. Quão feio foi o percurso. Um valor conta como real só quando poucas execuções sem informação rendem igual, e a tela mostra com que frequência uma previsão sem informação nenhuma passaria pela mesma barra.

## Onde se encaixa entre as outras verificações

Cada número que o funil usa vem da janela de teste. O histórico guardado para julgar não é usado para escolher nada, então a regra que sai ainda tem pela frente um exame honesto. O que o funil registra inclui cada passo dado e desfeito.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

A palavra anterior, a configuração: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-configuração-12-08

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
