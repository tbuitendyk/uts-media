# Uma palavra para testar uma regra de negociação: a execução sem informação

_Uma execução sem informação repete toda a busca com votos que não carregam informação, para mostrar quão bom parece o "nada" no mesmo histórico. O que é e por que toda regra deve ser julgada contra ela._

Um backtest bonito prova menos do que parece, porque uma busca que testa regras suficientes sempre encontra uma que parece boa. A pergunta é quão bom parece o "nada".

## O que significa

Uma execução sem informação repete exatamente a mesma busca, sobre exatamente o mesmo histórico, mas com votos que não carregam informação sobre o mercado. O que ela encontrar, encontrou por acaso. Os seus melhores resultados mostram quão boa uma regra pode parecer quando não há nada para encontrar.

## Por que importa

Uma busca entre milhares de ajustes é uma máquina de achar o acidente mais bonito. Sem uma referência, não há como saber se a pontuação de uma regra é alta ou só tão alta quanto a sorte faz as coisas parecerem naquele trecho. A execução sem informação fornece essa referência, feita pela mesma busca, com os mesmos dados e os mesmos custos.

## Como usar

Rode a busca várias vezes sem informação nos votos e guarde a faixa dos melhores resultados que ela produz. Depois compare a pontuação de uma regra real com essa faixa, não com zero. Uma regra que não supera a melhor das execuções sem informação ainda não mostrou nada, por melhor que pareça o seu número.

## Onde entra entre as outras verificações

Vem cedo: depois que o padrão plantado mostrou que a busca enxerga, e antes de qualquer regra ser julgada em histórico que nunca viu (retido e depois reserva) ou contra as formas mais simples de negociar o mesmo trecho.

## Onde usamos isso

O Ultimate Trading System, o software que construímos, repete cada execução com votos que não carregam informação, para que o painel mostre quão bom parece o "nada" antes de qualquer coisa ser julgada contra ele. Não há nenhuma IA em nada do que roda, e as mesmas entradas dão sempre a mesma resposta. O teste gratuito não precisa de conta em nenhuma corretora. O trabalho roda em uma máquina sua; nada fica hospedado: https://ultimate-trading-system.com

Quão bom parece o "nada", com mais detalhe: https://telegra.ph/Quão-bom-parece-o-nada-Por-que-razão-um-backtest-precisa-de-uma-referência-sem-informação-11-20

A palavra anterior, o retido: https://telegra.ph/Uma-palavra-para-testar-uma-regra-de-negociação-o-retido-11-28

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
