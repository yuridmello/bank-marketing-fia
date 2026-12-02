# Bank Marketing: classificação de adesão a depósito a prazo

Projeto didático de Machine Learning supervisionado que compara **Regressão Logística** e **Árvore de Decisão** para estimar a adesão de clientes a campanhas de marketing bancário. O notebook reúne explicações conceituais, análise exploratória, treinamento, avaliação, gráficos e conclusões calculadas a partir dos resultados.

## Dados

É utilizada a versão completa local **Bank Marketing** do [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing): [bank-full.csv](data/bank-full.csv), com **45.211 registros e 17 colunas**. A variável-alvo `y` indica adesão: `no = 0` e `yes = 1`. Na base, 5.289 registros representam adesão, aproximadamente **11,7%**.

Os dados descrevem campanhas telefônicas de uma instituição bancária portuguesa, entre maio de 2008 e novembro de 2010. A versão usada não é a amostra `bank.csv` nem o conjunto `bank-additional-full.csv`. Não há download automático ou geração de dados fictícios.

A descrição original das variáveis e a referência bibliográfica foram preservadas em [bank-names.txt](data/bank-names.txt).

## Estrutura

```text
bank+marketing/
├── .github/                         # Instruções existentes preservadas
├── notebooks/
│   └── bank_marketing_classificacao.ipynb
├── data/
│   ├── bank-full.csv
│   └── bank-names.txt
├── README.md
├── requirements.txt
└── .gitignore
```

O material principal é [bank_marketing_classificacao.ipynb](notebooks/bank_marketing_classificacao.ipynb). Seu **Resumo Executivo** aparece somente no notebook, logo após o título.

## Metodologia

1. **EDA:** dimensões, tipos, nulos, duplicatas, cardinalidade, valores `unknown`, distribuição do alvo, outliers, taxas de conversão e correlações.
2. **Divisão:** 80% para treino e 20% para teste, com estratificação pelo alvo e `random_state=42`.
3. **Pré-processamento:** `Pipeline` e `ColumnTransformer`, com imputação e One-Hot Encoding ajustados apenas no treino. A Regressão Logística também padroniza as variáveis numéricas.
4. **Modelagem:** Regressão Logística e Árvore de Decisão. A árvore controlada é selecionada em uma busca pequena com validação cruzada estratificada apenas no treino; uma árvore inicial ilustra o risco de overfitting.
5. **Avaliação:** Accuracy, Precision, Recall, F1-score, ROC-AUC, matrizes de confusão, Classification Reports e curvas ROC e Precision-Recall no mesmo teste.
6. **Interpretação:** coeficientes e odds ratios da Regressão Logística, visualização e importância das variáveis da árvore.
7. **Threshold:** probabilidades fora da dobra da Regressão Logística, calculadas somente no treino, ilustram o compromisso entre Precision, Recall e quantidade de contatos.

Matplotlib e Seaborn produzem os gráficos, incluindo a comparação estática das métricas. Não é necessário Plotly.

### Decisões importantes

- `duration` é analisada na EDA, mas **excluída dos modelos**, pois a duração da chamada só é conhecida após o contato.
- `unknown` permanece como categoria explícita; `pdays = -1` mantém seu significado de ausência de contato anterior.
- Não há remoção automática de outliers ou duplicatas.
- O teste não é utilizado para selecionar hiperparâmetros, ajustar transformações ou escolher thresholds.
- As conclusões não são pré-preenchidas: elas refletem os resultados da execução.

## Requisitos

- **Python 3.11 ou superior**.
- Dependências de [requirements.txt](requirements.txt).
- JupyterLab ou VS Code com as extensões Python e Jupyter.

As dependências diretas têm faixas de versões compatíveis, não um lockfile completo. O notebook apresenta as versões efetivamente carregadas; resultados podem variar ligeiramente entre versões e plataformas.

## Instalação

Execute na raiz do projeto. Em ambientes corporativos, utilize o índice Artifactory autorizado já configurado, sem inserir credenciais nos arquivos do projeto.

### Windows — PowerShell

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Linux ou macOS

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Verifique que o interpretador escolhido atende ao requisito Python 3.11+. Não é necessário ativar o ambiente para usar os comandos acima.

## Execução

### VS Code

1. Abra a pasta do projeto.
2. Abra [bank_marketing_classificacao.ipynb](notebooks/bank_marketing_classificacao.ipynb).
3. Selecione o kernel Python do ambiente `.venv`, com as dependências instaladas.
4. Use **Restart Kernel** e **Run All** para executar em ordem.
5. Salve o notebook para persistir tabelas, gráficos e conclusões.

### JupyterLab

No Windows:

```powershell
.\.venv\Scripts\python.exe -m jupyterlab
```

No Linux ou macOS:

```bash
.venv/bin/python -m jupyterlab
```

Abra o notebook e execute todas as células. O CSV é localizado a partir da raiz do projeto ou da pasta `notebooks`; não são utilizados caminhos absolutos pessoais.

### Execução automatizada

Com as dependências instaladas, no Windows:

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 --ExecutePreprocessor.kernel_name=python3 notebooks\bank_marketing_classificacao.ipynb
```

Use o executável equivalente do ambiente no Linux ou macOS. Para garantir que o kernel `python3` aponta para esse ambiente, registre-o localmente antes de executar:

```powershell
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name python3 --display-name "Bank Marketing"
```

## Resultados da execução

Resultados observados no teste estratificado, com threshold de 0,5 e sem `duration` nos preditores:

| Modelo | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0,8933 | 0,6655 | 0,1767 | 0,2793 | 0,7717 |
| Árvore de Decisão | 0,8931 | 0,6170 | 0,2268 | 0,3317 | 0,7298 |

A Regressão Logística apresentou maior ROC-AUC e Precision; a árvore apresentou maior Recall e F1. O Recall de ambos é limitado no threshold inicial. As diferenças não comprovam superioridade estatística nem substituem a análise dos custos de campanha.

A seção **Conclusão** apresenta as métricas calculadas durante a execução e interpreta os resultados. Se alguma dependência faltar, o erro será explícito; não há instalação automática nem substituição silenciosa de resultados.

### Validação realizada

O notebook foi executado do início ao fim em um kernel Jupyter novo com Python 3.14.0: **18 células de código sem erros e 11 figuras salvas**. Foram verificados os resultados das métricas, a separação treino/teste, as estatísticas de pré-processamento aprendidas no treino, os caminhos relativos nas duas pastas suportadas e a integridade dos arquivos de dados.

Os comandos alternativos de JupyterLab e nbconvert acima exigem instalar as dependências de interface; não foram utilizados nesta execução.

## Limitações

- A base é histórica e de uma única instituição; não há garantia de generalização.
- A avaliação aleatória não substitui validação temporal ou divisão por cliente.
- A exclusão de `duration` não garante que todas as outras informações da campanha estarão disponíveis antes do contato.
- Classes desbalanceadas exigem observar métricas além de Accuracy.
- Coeficientes, correlações e importâncias descrevem **associações, não causalidade**.
- Uma única amostra de teste não demonstra superioridade estatística; não são apresentados intervalos de confiança não calculados.
- Antes de produção, é necessário avaliar custos de erros, calibração, disponibilidade das variáveis, qualidade dos dados e drift.

## Cobertura das aulas e assuntos para evolução futura

**Resumo da comparação:** o notebook cobre o fluxo principal de classificação, mas não todos os assuntos das duas aulas. As lacunas mais relevantes são a inferência e a seleção de variáveis na Regressão Logística, além da entropia e da demonstração dos critérios de divisão da Árvore de Decisão. Há também assuntos presentes de forma parcial ou implícita, que podem receber explicações e exemplos adicionais.

### Materiais e critério de revisão

Foram lidas as 47 páginas de **RL** e as 42 páginas de **AD**, localizadas na pasta `Scripts` fornecida:

- **RL:** [Regressao_Logistica.pdf](<../MIS/001 - Formações/Ciência de Dados - FIA Business School/Projeto Final FIA/Scripts/10- Regressão Logistica/1- Fundamentos/Regressao_Logistica.pdf>).
- **AD:** [Arvore_Decisao.pdf](<../MIS/001 - Formações/Ciência de Dados - FIA Business School/Projeto Final FIA/Scripts/11- Árvore de Decisão/1- Fundamentos/Arvore_Decisao.pdf>).

A comparação considera as explicações e o código de todas as células do [notebook](notebooks/bank_marketing_classificacao.ipynb). As páginas abaixo são as páginas dos PDFs. **Ausente** indica falta de explicação ou demonstração específica; **Parcial** indica uma base já existente, com a complementação descrita na tabela. Uma operação realizada internamente pela biblioteca não equivale, por si só, a uma explicação didática.

**Já abordados:** EDA e qualidade dos dados; análise bivariada de categorias; resposta binária; função logística, odds e log-odds; modelo com múltiplas explicativas e categorias de referência; coeficientes e odds ratios; treino/teste e prevenção de leakage; estrutura da árvore, Gini e probabilidades nas folhas; controle de profundidade e mínimo por folha; diagnóstico de overfitting; matrizes de confusão, métricas e curvas ROC; comparação dos modelos e discussão dos custos de FP/FN. Esses assuntos aparecem principalmente nas seções 7 a 15 e não são tratados como ausentes.

### Regressão Logística

| Assunto da aula | Cobertura atual | O que abordar futuramente | Referência |
|---|---|---|---|
| Transição da regressão linear para a logística e modelo com uma explicativa | Parcial: a seção 10 apresenta a função logística, mas não o contraste com uma reta nem um ajuste univariado. | Explicar por que uma reta pode produzir valores fora de `[0, 1]` e ilustrar uma curva logística ajustada com uma variável numérica. | RL, pp. 13–18 |
| Estimação por máxima verossimilhança | Ausente. | Explicar a estimação iterativa, a diferença para mínimos quadrados e para os resíduos/R² da regressão linear; distinguir verossimilhança de verossimilhança penalizada pela L2 usada no projeto. | RL, pp. 17–18 |
| Significância dos coeficientes e intervalos de confiança das odds ratios | Ausente: a seção 13.1 explicita que não calcula p-valores ou intervalos. | Em uma análise inferencial separada, apresentar hipóteses sobre os coeficientes, p-valores, intervalos de 95% e gráfico de odds ratios com referência em 1. Não interpretar magnitude como significância. | RL, pp. 19, 27–30 |
| Seleção de variáveis por significância e avaliação conjunta de dummies | Ausente: o modelo mantém os preditores, exceto `duration`, retirada por disponibilidade temporal. | Demonstrar a retirada e o reajuste de variáveis por p-valor, avaliando conjuntamente as dummies de uma variável categórica, sem excluir isoladamente uma categoria só por não ser significativa. | RL, pp. 29, 33 |
| Análise bivariada de variáveis quantitativas por classe do alvo | Ausente: existem histogramas gerais e correlações, não distribuições numéricas separadas por `y`. | Comparar distribuições e estatísticas de idade, saldo e contatos entre aderentes e não aderentes, sem transformar diferenças descritivas em causalidade. | RL, p. 26 |
| Odds ratios para incrementos na unidade original | Parcial: a seção 13.1 interpreta as numéricas por um desvio-padrão do treino. | Traduzir o efeito para incrementos de negócio, como 10 anos de idade: para um incremento `Δx`, usar `exp(β × Δx / escala_do_treino)` quando o coeficiente foi ajustado após padronização. | RL, pp. 19, 31 |
| Corte que maximiza sensibilidade + especificidade | Ausente: a seção 15 compara thresholds ilustrativos por Precision, Recall e F1. | Calcular e ilustrar o índice de Youden, `J = sensibilidade + especificidade − 1`, usando probabilidades fora da dobra somente no treino. Tratar esse corte como referência estatística, não como ótimo universal de custo. | RL, p. 40 |

### Árvore de Decisão

| Assunto da aula | Cobertura atual | O que abordar futuramente | Referência |
|---|---|---|---|
| Entropia como critério de impureza | Ausente: a seção 11 utiliza somente Gini. | Explicar a entropia e comparar as divisões obtidas por Gini e entropia em um exemplo; uma comparação de modelos deve usar CV no treino. | AD, p. 23 |
| Impureza ponderada, escolha da melhor divisão e construção recursiva | Parcial: existem fórmula de Gini e regras da árvore, mas não o cálculo das divisões candidatas. | Calcular Gini dos filhos, ponderar pelo tamanho dos grupos e demonstrar a redução de impureza; comparar thresholds candidatos e explicar a repetição do procedimento em cada nó. | AD, pp. 19–22, 26 |
| Redução mínima de impureza para aceitar uma divisão | Ausente: `min_samples_split=40` limita amostras, não a redução de impureza. | Explicar e experimentar `min_impurity_decrease`, distinguindo-o de `min_samples_split` e `min_samples_leaf`; selecionar configurações somente no treino. | AD, p. 29 |
| Efeito isolado da profundidade e do mínimo por folha | Parcial: há busca conjunta em grade e comparação entre árvore inicial e controlada. | Mostrar curvas de desempenho de treino/CV por profundidade e uma tabela de mínimo por folha, número de folhas e desempenho, evidenciando também o risco de restringir demais a árvore. | AD, pp. 30–31 |
| Taxa basal do evento como threshold da árvore | Ausente: a árvore é avaliada com corte de 0,5; a análise de thresholds é apenas da logística. | Avaliar a prevalência estimada no treino como corte ilustrativo da árvore e comparar seus erros com os do corte padrão, por CV. Não assumir que a taxa basal é o melhor corte operacional. | AD, pp. 32, 38 |
| Regras completas até as folhas | Parcial: a seção 13.2 exibe três níveis e explica a primeira decisão, mas não detalha um caminho completo. | Percorrer um caminho até uma folha real e descrever as condições, quantidade de casos, proporção de adesão e decisão; não confundir nós cortados na figura com folhas finais. | AD, pp. 16–17, 27, 37, 40 |

### Complementações de avaliação e uso

| Assunto da aula | Cobertura atual | O que abordar futuramente | Referência |
|---|---|---|---|
| Sensibilidade e especificidade por threshold | Parcial/implícita: Recall da classe positiva já mede sensibilidade; Recall de `Não aderiu` no Classification Report já mede especificidade, mas não recebe esse nome. | Explicitar `sensibilidade = TP/(TP+FN)` e `especificidade = TN/(TN+FP) = 1−FPR`; acrescentar seu trade-off à análise de thresholds no treino. | RL, pp. 38–41; AD, pp. 32, 38 |
| Interpretação probabilística da ROC-AUC | Parcial: a métrica é explicada como discriminação/ordenação, sem exemplo de pares. | Explicar a AUC como a probabilidade de um positivo receber escore maior que um negativo escolhido ao acaso, contando metade dos empates. Diferenciá-la de acurácia e calibração. | RL, p. 41 |
| Exemplo de predição individual e decisão | Parcial: são calculadas probabilidades para o teste, mas não há exemplo explicado de um perfil individual. | Demonstrar a entrada de um perfil compatível com o esquema, sua probabilidade, odds e classificação conforme o corte; na árvore, relacionar a previsão ao caminho completo. Reutilizar o pipeline ajustado, sem novo `fit`. | RL, pp. 20, 43; AD, pp. 17, 40 |

### Orientações para implementar o backlog

1. Priorizar a análise numérica por classe, a explicitação de especificidade, os exemplos individuais e os cálculos de Gini/entropia; depois, complementar os estudos de thresholds e complexidade.
2. Tratar inferência e seleção por p-valores como estudo separado do modelo preditivo regularizado. A aula usa `statsmodels.Logit`; os coeficientes da `LogisticRegression` atual não fornecem os p-valores clássicos desse ajuste. Seleção por significância não garante melhor predição e seus intervalos/p-valores exigem cautela após seleção.
3. Preservar pipelines, `random_state=42` e o teste final. Escolhas de variáveis, hiperparâmetros e thresholds devem ocorrer apenas no treino/CV, mesmo quando o material didático ilustra curvas no teste.
4. As exclusões de ausentes e atípicos dos cases das aulas não são uma etapa faltante obrigatória: esta base já é auditada e preserva extremos com justificativa. Da mesma forma, o corte pela taxa basal é uma heurística a avaliar, não uma recomendação automática.

Esta seção registra pendências de estudo; não implementa novos modelos nem altera os resultados do notebook. A revisão é de cobertura didática, não uma nova execução ou comprovação de superioridade estatística.

## Referência

Moro, S.; Laureano, R.; Cortez, P. (2011). *Using Data Mining for Bank Direct Marketing: An Application of the CRISP-DM Methodology*. In Proceedings of the European Simulation and Modelling Conference — ESM'2011, pp. 117–121. EUROSIS. [Texto de referência](http://hdl.handle.net/1822/14838).
