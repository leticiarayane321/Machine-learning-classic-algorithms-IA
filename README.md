# Machine Learning: Regression, Classification and Clustering

## About the Project

Academic project developed for the Artificial Intelligence course, exploring classical Machine Learning algorithms through regression, classification, and unsupervised learning techniques.

The project investigates different approaches to data analysis, predictive modeling, dimensionality reduction, clustering, and model evaluation using real-world datasets.

## Objectives

- Explore and preprocess datasets.
- Apply supervised learning algorithms for regression and classification.
- Investigate unsupervised learning techniques for pattern identification and clustering.
- Compare models using appropriate evaluation metrics.
- Visualize and interpret experimental results.

## Machine Learning Approaches

### 1. Regression

Dataset: California Housing

Algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor
- Support Vector Regression (SVR)
- Multi-Layer Perceptron (MLP)

Evaluation metrics:
- MAE
- MSE
- RMSE
- R²

### 2. Classification

Dataset: Public academic enrollment data from UFRN — 2019.2

Algorithms:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier
- Support Vector Classifier (SVC)
- Multi-Layer Perceptron (MLP)

The classification task investigates academic performance and student status, including Approved, Failed, and Dropout categories.

Evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

### 3. Unsupervised Learning

Techniques applied to both datasets:

- Principal Component Analysis (PCA)
- K-Means
- DBSCAN

Evaluation metrics:
- Silhouette Score
- Calinski-Harabasz Index
- Davies-Bouldin Index

Additional evaluation for clustering:
- Adjusted Rand Index (ARI)
- Normalized Mutual Information (NMI)

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── datasets/
│   └── README.md
└── notebooks/
    ├── README.md
    ├── regressao_california_housing.ipynb
    └── classificacao_e_clustering_ufrn.ipynb
```

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Google Colab / Jupyter Notebook

## Academic Context

Course: DCA3606 — Artificial Intelligence  
Institution: Universidade Federal do Rio Grande do Norte (UFRN)

## Authors

Academic project developed as part of the Artificial Intelligence course.
