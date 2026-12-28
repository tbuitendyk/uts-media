# "Rastrear até a origem: um resultado de trading vale o registro de onde ele veio"

_Um backtest que você não consegue reproduzir com exatidão é uma afirmação, não uma evidência. O que se perde na prática, um hábito simples para guardar isso e por que é assim que se descobre uma regra alterada sem aviso._

Meses atrás você rodou um backtest e o resultado parecia bom. Hoje quer rodá-lo de novo, mostrá-lo a alguém ou entender por que as operações ao vivo parecem diferentes. Abre a pasta e encontra três arquivos de preços, duas versões do script e um arquivo de configurações editado depois. Quais deles produziram aquele resultado? Se você não sabe dizer, o resultado deixou de ser evidência. É a lembrança de um número.

## Um resultado que não se reproduz é uma afirmação

Evidência é algo que outra pessoa, ou você mesmo mais tarde, consegue conferir. Um resultado de backtest só se confere rodando a mesma coisa sobre os mesmos dados e obtendo a mesma resposta. Se qualquer parte fica incerta, cada decisão apoiada nesse resultado herda a dúvida, e ninguém sabe o tamanho dela.

Isso pesa mais do que parece, porque os resultados são frágeis. Uma mudança pequena nos dados ou numa configuração pode transformar um bom resultado num resultado comum. Sem registro, não dá para saber se a regra parou de funcionar ou se você simplesmente já não está rodando a regra que testou.

## O que se perde na prática

- **Os preços.** Qual arquivo, de qual fonte, baixado quando. Dados são corrigidos, ampliados e baixados de novo, e o mesmo nome pode esconder conteúdos diferentes.
- **As configurações.** Cada parâmetro, limite e suposição de custo, inclusive os que ficaram no valor padrão.
- **O código.** Qual versão do script rodou. Uma correção posterior muda todos os resultados que vêm depois dela.
- **O passo anterior.** Muitos resultados se apoiam num anterior: uma lista curta escolhida numa primeira busca, um filtro ajustado numa primeira passada. Se essa saída anterior se perde, o resultado não pode ser reconstruído.
- **O que foi descartado.** As variantes testadas e deixadas de lado. Um resultado escolhido entre muitos vale menos do que um testado sozinho, e só o registro dos outros mostra quantos foram.

## Um hábito simples

Não é preciso ferramenta especial, só uma regra seguida sempre.

- **Todo resultado leva uma nota das suas entradas.** O arquivo de dados e a data dele, as configurações, a versão do código.
- **Todo resultado nomeia o resultado de onde veio.** Se foi construído sobre um passo anterior, aponta para a saída guardada desse passo, que aponta para as próprias entradas, até chegar aos preços.
- **Um resultado é congelado depois de julgado.** Quando você decide que ele é bom o bastante para agir, ele não é mais editado. Uma regra alterada é um resultado novo, com registro próprio, julgado outra vez.
- **Mesmas entradas, mesma resposta.** Se rodar a mesma coisa duas vezes pode dar duas respostas, conserte isso primeiro. Até lá, o resto do registro diz pouco.

## Por que compensa

O registro responde à pergunta que mais importa depois: o que exatamente você testou? Quando uma regra ao vivo se comporta diferente do backtest, o primeiro suspeito é que as duas não sejam a mesma regra. Uma configuração foi mexida, os dados mudaram, um filtro foi acrescentado depois do teste. Com registro, você compara as duas e vê na hora. Sem ele, pode passar semanas culpando o mercado por uma mudança que você mesmo fez.

Ele também mantém você honesto diante da sorte. Um resultado rastreado até as entradas mostra como foi encontrado, inclusive quantas tentativas vieram antes.

## Como fazemos

O Ultimate Trading System, o software que construímos, guarda esse registro por você. Cada conjunto de registros nomeia aquele de onde veio, de modo que um resultado pode ser rastreado até os preços e as configurações que o produziram. Um Greenlight é um retrato fixo: a configuração, os conjuntos de registros por trás dela e a versão em que foi comprovada. No que roda não há IA: as mesmas entradas dão a mesma resposta.

Qualquer pessoa pode acompanhar as operações ao vivo, com gráficos, na demo e sem cadastro: https://ultimate-trading-system.com/demo. Elas aparecem como são, as boas e as ruins, como registro e não como promessa. O teste gratuito roda numa máquina sua e não precisa de conta em corretora.

Isto é software, não é aconselhamento financeiro. Negociar envolve um risco de perda considerável, e passar nestes testes não garante resultados futuros.

---

From [Ultimate Trading System](https://ultimate-trading-system.com/?ref=github-pt): find a trading rule, prove it isn't luck, run it forward. No AI anywhere in what runs.
