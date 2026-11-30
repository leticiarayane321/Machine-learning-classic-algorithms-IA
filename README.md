# Machine Learning — Algoritmos Clássicos

## Sobre o Projeto

Projeto acadêmico desenvolvido na disciplina de Inteligência Artificial da Universidade Federal do Rio Grande do Norte (UFRN), com foco na aplicação de algoritmos clássicos de Aprendizado de Máquina (Machine Learning) em problemas de regressão, classificação e aprendizado não supervisionado.

O projeto utiliza dois conjuntos de dados distintos para explorar técnicas de análise de dados, preparação de dados, modelagem preditiva, redução de dimensionalidade, agrupamento e avaliação de modelos.

## Objetivos

- Realizar análise exploratória e pré-processamento de dados.
- Aplicar e comparar diferentes algoritmos de Aprendizado de Máquina.
- Desenvolver modelos de regressão e classificação.
- Explorar técnicas de aprendizado não supervisionado para identificação de padrões.
- Aplicar métodos de redução de dimensionalidade.
- Avaliar o desempenho dos modelos por meio de métricas apropriadas.
- Visualizar e interpretar os resultados obtidos.

## Abordagens de Machine Learning

### 1. Regressão — California Housing

Aplicação de modelos de regressão ao conjunto de dados California Housing, com o objetivo de estimar valores medianos de imóveis a partir de características habitacionais e demográficas.

**Algoritmos utilizados:**
- Regressão Linear (Linear Regression)
- Árvore de Decisão (Decision Tree Regressor)
- Random Forest Regressor
- XGBoost Regressor
- Regressão por Vetores de Suporte (SVR)
- Rede Neural MLP (Multi-Layer Perceptron)

**Métricas de avaliação:**
- MAE (Erro Absoluto Médio)
- MSE (Erro Quadrático Médio)
- RMSE (Raiz do Erro Quadrático Médio)
- R² (Coeficiente de Determinação)

### 2. Classificação — Dados Acadêmicos da UFRN

Aplicação de modelos de classificação utilizando dados públicos acadêmicos da UFRN, referentes ao período 2019.2, para análise e previsão da situação final dos estudantes a partir de indicadores acadêmicos iniciais.

**Classes analisadas:**
- Aprovado
- Reprovado
- Evasão

**Algoritmos utilizados:**
- Regressão Logística (Logistic Regression)
- Árvore de Decisão (Decision Tree Classifier)
- Random Forest Classifier
- XGBoost Classifier
- Support Vector Classifier (SVC)
- Rede Neural MLP (Multi-Layer Perceptron)

**Métricas de avaliação:**
- Acurácia (Accuracy)
- Precisão (Precision)
- Revocação (Recall)
- F1-Score
- ROC-AUC

### 3. Aprendizado Não Supervisionado

Aplicação de técnicas de aprendizado não supervisionado nos dois conjuntos de dados, buscando identificar padrões, estruturas e agrupamentos, sem depender diretamente de rótulos para a formação dos grupos.

**Técnicas utilizadas:**
- PCA (Análise de Componentes Principais)
- K-Means
- DBSCAN

**Métricas de avaliação:**
- Silhouette Score
- Índice Calinski-Harabasz
- Índice Davies-Bouldin
- Adjusted Rand Index (ARI)
- Normalized Mutual Information (NMI)

## Estrutura do Repositório

```text
Machine-learning-classic-algorithms-IA/
│
├── README.md
│
├── classificacao_e_clustering_ufrn.ipynb
│
└── regressao_california_housing.ipynb
```

## Tecnologias e Ferramentas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook
- Google Colab

## Contexto Acadêmico

**Disciplina:** Inteligência Artificial  
**Instituição:** Universidade Federal do Rio Grande do Norte (UFRN)

---

Projeto acadêmico voltado à implementação, análise e comparação de algoritmos clássicos de Aprendizado de Máquina.
