# Uma palavra para testar uma regra de negociação: o retreinamento

_Uma previsão pode ser treinada uma única vez no histórico de treino, ou treinada de novo em intervalos fixos numa janela que desliza adiante. O que cada escolha testa e por que o retreinamento nunca deve ver o histórico usado para julgá-lo._

Os mercados mudam. Uma previsão treinada num trecho do histórico pode precisar aprender de novo com o passar do tempo, ou pode ser melhor deixá-la como está. Qual das duas é uma escolha, e ela precisa ser feita antes de se conhecer o resultado.

## O que significa

Retreinar é ajustar uma previsão de novo à medida que o tempo passa. No software que construímos há duas formas de construir. Estática: cada previsão é treinada uma vez, em todo o histórico de treino. Dinâmica: é treinada em todo o histórico de treino e depois treinada de novo a cada intervalo de revisão, num trecho tão longo quanto o de treino, deslizado adiante.

## Por que importa

Uma previsão estática testa se algo aprendido uma vez continua funcionando. Uma dinâmica testa se uma forma de aprender continua funcionando enquanto o mercado muda. Elas respondem a perguntas diferentes, e uma regra que só parece boa de um dos dois jeitos já diz algo sobre si mesma.

## Como manter honesto

Cada retreinamento só pode usar o histórico até o momento em que é feito, nunca nada depois: o contrário é antecipação. O intervalo de revisão e o tamanho da janela são configurações da regra, escolhidas antes de se conhecer o resultado, e enfrentam as mesmas execuções sem informação que qualquer outra configuração.

## Onde se encaixa entre as outras verificações

Retreinar muda como uma regra é construída, não como ela é julgada: uma sobrevivente continua enfrentando um histórico que nunca viu, held e por último reserve, e o papel antes de qualquer ordem real.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Qualquer pessoa pode ver as operações ao vivo, com gráficos e sem cadastro: https://ultimate-trading-system.com/demo

A palavra anterior, a operação ao vivo: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-a-operação-ao-vivo-12-11

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
