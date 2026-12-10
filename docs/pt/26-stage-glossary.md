# Uma palavra para testar uma regra de negociação: a etapa

_Uma busca por regras de negociação pode correr em etapas: primeiro classificar o que prevê alguma coisa, depois treinar mais só para o melhor, e por fim dar preço às configurações de negociação como simples aritmética. Por que cada etapa é medida contra execuções sem informação e nomeia a anterior._

Testar cada ideia com cada configuração de negociação ao mesmo tempo custa demais e esconde de onde veio um resultado. Dividir o trabalho em etapas mantém cada passo pequeno e cada pergunta separada.

## O que significa

Uma etapa é um passo da busca, com a sua própria pergunta. No software que construímos há três. A primeira treina o primeiro tipo de previsão em cada fatia das medições, guarda cada voto emitido e classifica as unidades por uma regra fixa: em quão poucas das suas próprias execuções sem informação os votos preveem tão bem. Ainda nada tem preço: nem taxa, nem entrada, nem stop. A segunda leva adiante as melhores linhas e treina um segundo tipo de previsão só para elas. A terceira não treina nada: dá preço a blocos de configurações de negociação a partir dos votos guardados, como aritmética, na janela de teste e na janela reservada, cada uma ao lado das suas execuções sem informação.

## Por que importa

Cada etapa faz uma só pergunta, então um bom resultado pode ser rastreado até onde apareceu. Uma previsão que só parece boa quando taxas e stops entram é uma descoberta diferente de uma que prevê bem antes de qualquer negociação, e as etapas mantêm as duas separadas.

## Como as etapas se mantêm honestas

Cada etapa é medida contra as suas próprias execuções sem informação, não contra o zero. Cada etapa grava um conjunto de registros que nomeia o anterior, e uma etapa recusa um pai inacabado, gravado por uma versão incompatível ou que já não bate com as horas que guardou. Assim, um resultado sempre vem com a cadeia que o produziu.

## Onde se encaixa entre as outras verificações

É nas etapas que as regras são encontradas. O que elas encontram ainda precisa passar pelo funil, depois por um histórico que nunca viu, held e por último reserve, antes do papel e só então das ordens reais.

## Onde usamos

No Ultimate Trading System, o software que construímos, cada execução é repetida com votos que não carregam informação, e depois uma sobrevivente enfrenta um histórico que nunca viu, held e por último reserve, medida contra quatro formas mais simples de negociar o mesmo trecho. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

A palavra anterior, o funil: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-funil-12-09

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
