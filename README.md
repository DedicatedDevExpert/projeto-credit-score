# Credit Score: pré-processamento e análise exploratória

Preparação de uma base de clientes para a futura modelagem de **Credit Score** (`Low`, `Average`, `High`). Projeto acadêmico do curso Profissão: Cientista de Dados (Módulo 17).

> Esta etapa cobre a preparação dos dados. Nenhum modelo preditivo foi treinado ainda.

## Objetivo

Limpar, analisar e transformar os dados para que possam ser usados em um modelo de classificação de crédito.

## Dados

A base tem **164 registros e 8 colunas**.

| Coluna | Descrição |
|---|---|
| `Age` | Idade |
| `Income` | Renda anual |
| `Gender` | Gênero |
| `Education` | Escolaridade |
| `Marital Status` | Estado civil |
| `Number of Children` | Número de filhos |
| `Home Ownership` | Moradia própria ou alugada |
| `Credit Score` | Variável-alvo |

## Etapas

1. **Tratamento:** conversão de tipos, análise de valores ausentes, duplicados e categorias.
2. **Análise exploratória:** estatísticas descritivas, outliers (IQR), análises univariada e bivariada.
3. **Correlação:** antes e depois da codificação das variáveis categóricas.
4. **Codificação:** ordinal para o score e colunas binárias (dummies) para as demais categorias.
5. **Divisão:** 80% treino e 20% teste, estratificada, com `random_state=42`.
6. **Balanceamento:** `RandomOverSampler` somente no treino.

## Decisões técnicas

- **Idades ausentes (34 registros, 20,7%):** preenchidas com a mediana. Para a modelagem, a mediana é calculada somente no treino e aplicada ao teste, o que evita vazamento de dados.
- **Outliers:** os cinco clientes com 3 filhos foram mantidos, pois são valores plausíveis.
- **Duplicados:** 45 linhas repetidas foram mantidas, já que a base não tem identificador de cliente.

## Principais resultados

Os resultados descrevem associações nesta amostra e **não indicam causa e efeito**.

- 68,9% dos clientes têm score `High`, 22,0% `Average` e 9,1% `Low`.
- Entre quem tem casa própria, 98,2% têm score `High`; entre quem mora de aluguel, 7,5%.
- Casa própria (0,85) e renda (0,74) têm as maiores correlações com o score.
- O treino passou de 131 para 270 registros após o balanceamento, com 90 por classe.

## Limitações

- A base é pequena e a classe `Low` tem poucos exemplos.
- 12 das 33 linhas de teste são idênticas a linhas do treino, o que pode tornar uma avaliação futura otimista.
- O oversampling repete registros e pode favorecer o overfitting.
- O uso de gênero em decisões de crédito exige cuidado, pelo risco de discriminação.

## Tecnologias

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, scikit-learn e imbalanced-learn.

## Como executar

```bash
git clone https://github.com/SEU-USUARIO/credit-score-preprocessamento.git
cd credit-score-preprocessamento
pip install pandas numpy matplotlib seaborn plotly scikit-learn imbalanced-learn jupyter
jupyter notebook Profissao_Cientista_de_Dados_M17_Projeto.ipynb
```

Coloque o arquivo `CREDIT_SCORE_PROJETO_PARTE1.csv` (separado por `;`) na mesma pasta do notebook. Caso ele não esteja no repositório, é necessário obtê-lo com o material do curso.

No Google Colab, o notebook procura o arquivo em `MyDrive/credit_score/`.

## Próximos passos

- Treinar e comparar modelos de classificação.
- Comparar os resultados com e sem duplicados.
- Avaliar o desempenho por classe (precisão, recall e F1).

## Autor

**Marcos**
