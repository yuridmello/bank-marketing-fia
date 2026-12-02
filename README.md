# Bank Marketing: classificação de adesão a depósito a prazo

O notebook principal do projeto é [bank_marketing_classificacao_aulas.ipynb](notebooks/bank_marketing_classificacao_aulas.ipynb). Ele compara **Regressão Logística** e **Árvore de Decisão** para estimar a adesão a depósitos a prazo em campanhas de marketing bancário e relaciona cada etapa aos materiais das aulas FIA/Labdata.

## Resumo executivo

- Na amostra de teste, a regressão logística ordenou melhor os casos por probabilidade de adesão: **ROC-AUC de 0,7730**, contra **0,6840** da árvore principal.
- Os cortes definidos no treino aumentaram a proporção de aderentes identificados pelos dois modelos, mas também aumentaram o número de contatos sem adesão previstos como positivos.
- A base é histórica e de um único banco. Os resultados são didáticos: não demonstram superioridade estatística, efeito causal ou retorno financeiro.

O notebook gera seu próprio **Resumo executivo** na seção 12, após a conclusão comparativa.

## Dados

É utilizada a versão completa local **Bank Marketing** do [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/222/bank+marketing): [bank-full.csv](data/bank-full.csv), com **45.211 registros e 17 colunas**. A variável-alvo `y` indica adesão: `no = 0` e `yes = 1`. Na base, 5.289 registros representam adesão, aproximadamente **11,7%**.

Os dados descrevem campanhas telefônicas de uma instituição bancária portuguesa entre maio de 2008 e novembro de 2010. Cada linha é um registro de campanha, não necessariamente um cliente único: o CSV não contém um identificador de cliente.

A descrição original das variáveis e a referência bibliográfica foram preservadas em [bank-names.txt](data/bank-names.txt).

## Estrutura

```text
bank+marketing/
├── .github/                         # Instruções existentes preservadas
├── notebooks/
│   ├── bank_marketing_classificacao_aulas.ipynb
│   └── Apresentação.md
├── data/
│   ├── bank-full.csv
│   └── bank-names.txt
├── README.md
├── requirements.txt
└── .gitignore
```

O [roteiro de apresentação](notebooks/Apresenta%C3%A7%C3%A3o.md) resume o estudo para uma exposição oral.

## Metodologia

1. **Qualidade e EDA:** verifica tipos, nulos, duplicatas, cardinalidade, domínios e extremos; compara distribuições numéricas e taxas de adesão por categoria. `unknown` permanece como categoria explícita e `pdays = -1` indica ausência de contato anterior. Nulos ou valores incompatíveis interrompem a execução; não há imputação nem remoção automática de duplicatas ou extremos.
2. **Treino e teste:** divisão estratificada de 80%/20%, com `random_state=42`. A variável `duration` fica fora dos dois modelos porque só é conhecida após a ligação. As dummies são definidas com as categorias do treino e uma referência por variável; na logística, idade, saldo e `pdays` são expressos em unidades de 10 anos, 1.000 euros e 100 dias, respectivamente.
3. **Regressão Logística:** compara uma reta e uma curva logística em um exemplo univariado. Ajusta o modelo múltiplo por máxima verossimilhança com `statsmodels.Logit`, apresenta odds ratios e intervalos de 95% e demonstra a seleção exploratória por significância a 5%, avaliando dummies da mesma variável em bloco.
4. **Árvore de Decisão:** a árvore principal usa `DecisionTreeClassifier` com Gini, profundidade máxima 3 e mínimo de 20 registros por folha, definidos antes da avaliação. O notebook calcula a redução de impureza em divisões candidatas, compara Gini e entropia e mostra o efeito de variar profundidade, tamanho mínimo das folhas e ganho mínimo de impureza. A árvore livre e as variações servem ao diagnóstico, não à seleção pelo teste.
5. **Pontos de corte:** a logística usa o corte que maximiza sensibilidade + especificidade no próprio treino. A árvore usa como corte a taxa de adesão do treino. Não há validação cruzada ou divisão interna para escolher os cortes.
6. **Avaliação e interpretação:** no mesmo teste, compara o corte comum de 0,5 e os cortes definidos no treino usando acurácia, sensibilidade, especificidade, matrizes de confusão e ROC-AUC. Uma previsão individual ilustra a equação logística e o caminho completo até uma folha da árvore, sem reajustar os modelos.

O notebook inclui uma tabela de rastreabilidade com os tópicos e as páginas dos materiais das aulas. Os PDFs são referências didáticas e não são necessários para executar a análise.

## Requisitos

- **Python 3.11 ou superior**.
- Dependências de [requirements.txt](requirements.txt), mais **SciPy** e **statsmodels**, usados diretamente pelo notebook e não declarados nesse arquivo.
- JupyterLab ou VS Code com as extensões Python e Jupyter.

O notebook registra as versões das bibliotecas carregadas. As dependências não estão fixadas em um lockfile, e os resultados podem variar entre versões e plataformas.

## Instalação

Execute na raiz do projeto. Em ambientes corporativos, utilize o índice Artifactory autorizado já configurado, sem inserir credenciais nos arquivos do projeto.

### Windows — PowerShell

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt scipy statsmodels
```

### Linux ou macOS

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt scipy statsmodels
```

Verifique que o interpretador escolhido atende ao requisito Python 3.11+. Não é necessário ativar o ambiente para usar os comandos acima.

A célula **Ambiente e bibliotecas** contém um `%pip install statsmodels` que aponta para o Artifactory Michelin, mas importa `statsmodels` antes desse comando. Por isso, instale as dependências no ambiente escolhido antes de executar o notebook.

## Execução

### VS Code

1. Abra a pasta do projeto.
2. Abra [bank_marketing_classificacao_aulas.ipynb](notebooks/bank_marketing_classificacao_aulas.ipynb).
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

Com as dependências instaladas, registre o kernel do ambiente e execute o notebook. No Windows:

```powershell
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name python3 --display-name "Bank Marketing"
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 --ExecutePreprocessor.kernel_name=python3 notebooks\bank_marketing_classificacao_aulas.ipynb
```

No Linux ou macOS, use `.venv/bin/python` e o caminho `notebooks/bank_marketing_classificacao_aulas.ipynb`. A opção `--inplace` grava as saídas no próprio notebook.

## Resultados no teste

Resultados salvos no notebook para os **9.043 registros de teste**, sem `duration` nos preditores. FP são falsos positivos (contatos sem adesão previstos como positivos) e FN são falsos negativos (aderentes não identificados).

| Modelo | Corte | Acurácia | Sensibilidade | Especificidade | ROC-AUC | FP | FN |
|---|---:|---:|---:|---:|---:|---:|---:|
| Regressão Logística | 0,5000 | 89,35% | 18,24% | 98,77% | 0,7730 | 98 | 865 |
| Regressão Logística (corte do treino) | 0,1368 | 80,37% | 56,90% | 83,48% | 0,7730 | 1.319 | 456 |
| Árvore de Decisão | 0,5000 | 89,28% | 17,96% | 98,74% | 0,6840 | 101 | 868 |
| Árvore de Decisão (corte do treino) | 0,1170 | 88,81% | 25,05% | 97,26% | 0,6840 | 219 | 793 |

A mudança de corte não altera a ROC-AUC. No corte definido no treino, a logística identificou **56,90%** dos aderentes, contra **25,05%** da árvore, mas produziu mais falsos positivos (**1.319** contra **219**). A utilidade de cada corte depende dos custos dos dois tipos de erro, que não foram fornecidos.

## Limitações

- Um único teste aleatório não mede generalização temporal nem comprova que um modelo seja estatisticamente superior. Sem identificador de cliente, não é possível checar se contatos do mesmo cliente ficaram em conjuntos diferentes.
- Possíveis contatos repetidos limitam a hipótese de independência. P-valores e intervalos após seleção de variáveis são exploratórios, e as associações observadas não demonstram causalidade.
- Com apenas 11,7% de adesão, prever sempre `no` teria acurácia de cerca de 88,3%, mas não identificaria nenhum aderente.
- O corte logístico pode ser otimista por ter sido escolhido com os mesmos dados usados no ajuste. A taxa basal da árvore é uma heurística, não um corte ótimo de negócio.
- Antes de um uso operacional, é necessário verificar quais informações estão disponíveis no momento do contato, avaliar a calibração, validar em dados mais recentes e estimar os custos de FP e FN.

## Referência

Moro, S.; Laureano, R.; Cortez, P. (2011). *Using Data Mining for Bank Direct Marketing: An Application of the CRISP-DM Methodology*. In Proceedings of the European Simulation and Modelling Conference — ESM'2011, pp. 117–121. EUROSIS. [Texto de referência](http://hdl.handle.net/1822/14838).
