# Roteiro de apresentação — Bank Marketing

Este roteiro explica, em linguagem simples, o estudo de classificação do notebook
`bank_marketing_classificacao_aulas.ipynb`. Ele foi pensado para apoiar uma
apresentação oral e responder às dúvidas mais comuns. Os números abaixo são os
resultados registrados no notebook; se ele for executado novamente com outra base
ou configuração, os valores podem mudar.

## 1. Mensagem principal

O estudo compara duas maneiras de estimar quais registros de uma campanha bancária
estão associados à adesão a um depósito a prazo:

- **Regressão Logística:** calcula uma probabilidade usando uma equação.
- **Árvore de Decisão:** faz perguntas em sequência e chega a uma regra ou grupo.

Na amostra de teste, a regressão logística ordenou melhor os casos por probabilidade
(ROC-AUC de **0,773**, contra **0,684** da árvore principal). Porém, não existe um
vencedor universal: o resultado também depende do tipo de erro que o banco considera
mais importante e do ponto de corte escolhido. O estudo é didático; não comprova
causalidade, lucro ou que os modelos estejam prontos para uso operacional.

## 2. Sugestão de abertura

> “Este trabalho usa dados históricos de campanhas de marketing de um banco português
> para estudar se um registro terminou ou não em adesão a um depósito a prazo. Primeiro
> verificamos a qualidade e o perfil dos dados. Depois treinamos dois modelos e os
> comparamos em registros que não foram usados no ajuste. A ideia é entender o que
> cada modelo faz e quais são suas limitações, não afirmar que uma característica
> causa a adesão.”

## 3. O que foi analisado

A base completa contém **45.211 registros** e **17 colunas**, relativos a campanhas
entre maio de 2008 e novembro de 2010. Cada linha representa um registro da campanha;
sem um identificador confiável, não podemos afirmar que cada linha corresponde a
uma pessoa diferente.

O resultado que queremos estimar é a coluna `y`:

- `yes`: houve adesão ao depósito a prazo — **5.289 registros (11,7%)**.
- `no`: não houve adesão — **39.922 registros (88,3%)**.

As demais colunas descrevem, por exemplo, idade, ocupação, escolaridade, saldo,
empréstimos, mês e resultado de campanhas anteriores. O valor `unknown` significa
que aquela informação não era conhecida na base; não é a mesma coisa que uma célula
vazia.

### Por que essa proporção importa?

As classes são desequilibradas: há muito mais registros sem adesão do que com adesão.
Por isso, um modelo que simplesmente previsse “não aderiu” para todos teria quase
**88,3% de acurácia**, mas encontraria **zero** dos registros que aderiram. Essa é a
razão para não avaliar o modelo apenas pela acurácia.

## 4. Qualidade e exploração dos dados

Antes de modelar, o notebook verifica tipos de dados, valores ausentes, categorias,
valores incompatíveis, duplicatas e possíveis valores extremos. Não foram
identificados nulos na base usada. `unknown` foi mantido como categoria e não foi
tratado como valor ausente.

Um valor extremo é um sinal para investigar, não uma prova de erro. Por exemplo,
saldo e duração de contato têm distribuições bastante assimétricas. O código
`pdays = -1` indica que não houve contato em campanha anterior; não deve ser lido
como “menos um dia”.

As comparações exploratórias ajudam a conhecer os dados, mas não provam que uma
variável cause adesão. Uma diferença entre grupos pode estar relacionada a outros
fatores ou às características específicas desta base histórica.

## 5. Como o teste foi separado

O notebook separa os registros em:

- **Treino:** 36.168 registros (80%), usados para ajustar os modelos e definir
  procedimentos.
- **Teste:** 9.043 registros (20%), reservados para avaliar previsões em registros
  que o modelo não usou no ajuste.

A proporção de adesão foi mantida semelhante nos dois conjuntos, em torno de 11,7%.
Foi usada uma divisão aleatória reproduzível. Isso é uma avaliação didática dentro
da mesma base — não garante o mesmo desempenho em outro banco, período ou população.

Uma variável importante foi deliberadamente excluída: `duration`, a duração da
ligação. Ela só é conhecida depois da conversa e, portanto, não estaria disponível
para decidir a quem contatar antes da ligação. Usá-la nesse cenário poderia dar ao
modelo uma informação que só aparece depois do resultado.

## 6. Os dois modelos em linguagem simples

### Regressão Logística

Apesar do nome, é usada para estimar a probabilidade de um resultado binário, como
“aderiu” ou “não aderiu”. Ela combina as informações disponíveis em uma equação e
transforma o resultado em uma probabilidade entre 0 e 1.

Por exemplo, uma previsão de 20% significa que o modelo atribuiu 20% de probabilidade
à adesão para aquele registro. Não significa que a adesão esteja garantida, nem que
20% seja o aumento causado por uma variável.

O notebook começa com as variáveis definidas para o estudo e faz uma seleção
exploratória por significância estatística, avaliando categorias como grupos. O
modelo logístico final manteve **10 variáveis explicativas**. Essa seleção ajuda a
ensinar inferência; não garante que o conjunto escolhido seja o melhor para prever
novos dados.

### Árvore de Decisão

A árvore funciona como um fluxograma: faz uma pergunta, segue um ramo e continua
até chegar a uma folha. A folha fornece a proporção de adesões observada entre os
registros que chegaram até ela.

A árvore principal foi limitada a **3 níveis de divisão e 8 folhas** para ser mais
simples de explicar. A configuração foi definida antes de comparar o resultado no
teste. O notebook também mostra uma árvore livre, que chega a ajustar perfeitamente
o treino, mas perde desempenho no teste — um exemplo de **superajuste**: decorar
detalhes dos dados conhecidos em vez de capturar padrões que se repetem.

## 7. Como entender os indicadores

Uma previsão depende de um **ponto de corte**. Se a probabilidade prevista for igual
ou maior que o corte, o registro é classificado como “aderente”; se for menor, como
“não aderente”. Alterar o corte muda os tipos de erro.

| Indicador | Explicação simples |
|---|---|
| **Acurácia** | Percentual de previsões corretas no total. Pode ser enganosa quando uma classe é muito mais comum. |
| **Sensibilidade** | Entre quem realmente aderiu, quantos foram identificados pelo modelo. |
| **Especificidade** | Entre quem realmente não aderiu, quantos foram corretamente classificados. |
| **Falso positivo (FP)** | O modelo prevê adesão, mas o registro não aderiu. Pode representar um contato sem conversão observada. |
| **Falso negativo (FN)** | O modelo prevê não adesão, mas o registro aderiu. É uma oportunidade não identificada. |
| **ROC-AUC** | Mede quão bem o modelo tende a dar notas maiores aos aderentes do que aos não aderentes, sem fixar um único corte. 0,5 equivale ao nível de ordenação aleatória; quanto maior, melhor a ordenação. |

Na matriz de confusão, as linhas são o resultado real e as colunas são a previsão.
Os dois erros não têm necessariamente o mesmo custo para o negócio.

## 8. Resultados no conjunto de teste

### Com o mesmo corte de 0,5

| Modelo | Acurácia | Sensibilidade | Especificidade | ROC-AUC |
|---|---:|---:|---:|---:|
| Regressão Logística | 89,35% | 18,24% | 98,77% | 0,773 |
| Árvore de Decisão | 89,28% | 17,96% | 98,74% | 0,684 |

Com o corte padrão de 0,5, os dois modelos têm acurácia próxima de 89%, mas
identificam menos de um em cada cinco registros que aderiram. A alta acurácia não
deve ser confundida com boa identificação de aderentes.

### Com os cortes definidos no treino

| Modelo | Corte usado | Acurácia | Sensibilidade | Especificidade | ROC-AUC | FP | FN |
|---|---:|---:|---:|---:|---:|---:|---:|
| Regressão Logística | 0,1368 | 80,37% | 56,90% | 83,48% | 0,773 | 1.319 | 456 |
| Árvore de Decisão | 0,1170 | 88,81% | 25,05% | 97,26% | 0,684 | 219 | 793 |

O corte logístico foi calculado no treino para equilibrar sensibilidade e
especificidade segundo o procedimento didático do notebook. O corte da árvore foi
definido pela taxa basal de adesão no treino. Como os cortes foram obtidos por
critérios diferentes, esta tabela não é uma comparação perfeitamente equivalente
de política de negócio.

O que se observa:

- Com seu corte definido no treino, a logística encontra mais aderentes
  (**sensibilidade de 56,90%**), mas também produz mais falsos positivos.
- A árvore principal classifica corretamente mais não aderentes
  (**especificidade de 97,26%**) e tem menos falsos positivos, mas deixa passar mais
  aderentes.
- A ROC-AUC da logística foi maior nesta amostra de teste (**0,773 contra 0,684**).
  Isso mostra melhor ordenação observada, mas não é um teste estatístico de
  superioridade nem garantia de desempenho futuro.

Os cortes são escolhas de classificação, não probabilidades de lucro. Sem custos
reais de contato e de oportunidades perdidas, o estudo não pode dizer qual corte é
economicamente ideal.

## 9. Exemplo de previsão individual

O notebook também percorre um registro real do conjunto de teste para ilustrar o
processo. Para esse registro, a regressão logística estimou **1,35%** de
probabilidade e a árvore **4,09%**. Ambos ficaram abaixo dos respectivos cortes
definidos no treino, então ambos previram “não aderente”.

Na árvore, o caminho passou por perguntas sobre o resultado de campanha anterior,
idade e tipo de contato até chegar a uma folha. Esse exemplo explica como se chega
a uma previsão; não é garantia de que o registro não tenha aderido.

## 10. Conclusão que pode ser apresentada

> “Neste estudo, a regressão logística teve a maior ROC-AUC no teste, indicando
> melhor capacidade observada de ordenar os registros por probabilidade de adesão.
> A escolha do ponto de corte, porém, muda o equilíbrio entre identificar aderentes
> e evitar contatos sem adesão. A árvore é mais fácil de explicar como sequência de
> regras, mas teve menor ROC-AUC nesta amostra. Não existe uma decisão de negócio
> automática: precisamos saber quanto custa cada tipo de erro e confirmar quais
> informações estão disponíveis antes do contato.”

## 11. Perguntas que podem surgir

### “A acurácia da logística é quase 90%. Isso significa que ela é muito boa?”

Não necessariamente. Como 88,3% dos registros não aderiram, prever “não” para quase
todos já produz uma acurácia alta. Com corte 0,5, a logística identificou somente
18,24% dos aderentes. Por isso, precisamos olhar também sensibilidade,
especificidade, a matriz de confusão e o objetivo do negócio.

### “Por que a sensibilidade aumentou quando o corte caiu?”

Com um corte menor, mais registros são classificados como possíveis aderentes. Isso
ajuda a encontrar mais aderentes verdadeiros, mas também pode aumentar os falsos
positivos. É uma troca entre erros, não uma melhoria gratuita.

### “Qual modelo é o melhor?”

Na ROC-AUC observada no teste, a regressão logística foi superior à árvore principal
(0,773 contra 0,684). Para uma decisão prática, também importam o custo dos erros,
a explicabilidade desejada, a estabilidade em outros períodos e a disponibilidade
das variáveis. A diferença observada não prova superioridade estatística.

### “ROC-AUC de 0,773 quer dizer que o modelo acerta 77,3%?”

Não. A AUC não é porcentagem de acertos. Ela resume a capacidade de ordenar um
registro que aderiu acima de um que não aderiu, considerando diferentes cortes.
Para saber os acertos em uma decisão concreta, é preciso fixar um corte e examinar
as demais métricas.

### “A regressão logística mostra o que causa a adesão?”

Não. Ela mostra associações estimadas nos dados, condicionadas às demais variáveis
do modelo. Um resultado associado à adesão não prova causa e não significa que
alterar essa característica mudaria o comportamento do cliente.

### “Por que excluir a duração da ligação?”

Porque ela só é conhecida depois da ligação. O objetivo é estimar a adesão antes do
contato; usar uma informação posterior poderia tornar a avaliação artificialmente
otimista e não serviria para decidir quem contatar.

### “Os dados são de clientes únicos?”

Não sabemos. A unidade disponível é o registro da campanha, e o arquivo não oferece
um identificador confiável para confirmar clientes únicos. Podem existir contatos
relacionados, o que também limita algumas hipóteses estatísticas.

### “Já podemos usar o modelo em uma campanha real?”

O notebook não demonstra isso. Antes de qualquer uso, seria preciso validar o
desempenho em dados mais recentes, confirmar que as informações usadas estão
disponíveis no momento da decisão, considerar os custos dos erros, revisar
privacidade e regras aplicáveis, e monitorar os resultados ao longo do tempo.

### “O que significa superajuste?”

É quando o modelo aprende detalhes específicos dos exemplos de treino, inclusive
ruído, e por isso parece excelente nesses dados, mas falha em dados novos. A árvore
livre ilustra o problema: AUC de treino **1,000**, mas AUC de teste **0,614**.

## 12. Limitações para mencionar

- Os dados são históricos e de um único banco; outras épocas ou populações podem
  apresentar padrões diferentes.
- A divisão treino/teste é uma única divisão aleatória, não uma validação temporal
  ou externa.
- Registros potencialmente relacionados podem reduzir a independência das
  observações.
- A seleção da logística e os cortes são exploratórios; os cortes do treino podem
  parecer melhores no próprio treino do que em novos dados.
- A comparação não inclui teste estatístico entre modelos nem intervalos de
  incerteza para as métricas.
- Nenhum custo financeiro foi fornecido; não se calcula lucro nem corte ótimo de
  negócio.
- Associação estatística não demonstra causa, e a análise não comprova prontidão
  operacional.

## 13. Glossário rápido

- **Alvo:** resultado que queremos estimar; aqui, adesão (`y`).
- **Preditor/variável explicativa:** informação usada pelo modelo para estimar o
  alvo, como idade, saldo ou mês.
- **Treino:** parte dos dados usada para ajustar o modelo.
- **Teste:** parte reservada para avaliar previsões em registros não usados no
  ajuste.
- **Probabilidade prevista:** estimativa do modelo para um registro; não é certeza.
- **Ponto de corte:** limite usado para converter uma probabilidade em uma classe.
- **Dummy:** representação numérica de uma categoria para que o modelo consiga
  utilizá-la.
- **Odds ratio (razão de chances):** compara as chances estimadas entre grupos,
  mantendo as demais variáveis do modelo constantes; não é aumento direto da
  probabilidade e não prova causalidade.
- **Significância estatística:** critério para avaliar compatibilidade dos dados
  com uma hipótese do modelo; não mede importância prática nem prova causalidade.
