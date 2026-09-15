# Classical Machine Learning

A structured collection of **Classical Machine Learning** implementations and practical projects covering supervised and unsupervised learning.

This repository documents my progression through core machine learning algorithms, from regression and classification to clustering, dimensionality reduction, and anomaly detection. Each notebook focuses on applying an algorithm to a practical dataset while following a consistent machine learning workflow.

## Overview

The repository covers:

* Supervised Learning

  * Regression
  * Classification
* Unsupervised Learning

  * Clustering
  * Dimensionality Reduction
  * Anomaly Detection
* machine learning projects
* Model evaluation and comparison
* Hyperparameter tuning and cross-validation where appropriate

## Repository Structure

```text
Classical-Machine-Learning/
│
├── Supervised Learning/
│   ├── Classification/
│   │   ├── Decision Trees/
│   │   ├── KNN/
│   │   ├── Logistic Regression/
│   │   ├── Naive Bayes/
│   │   ├── Random Forest/
│   │   ├── SVM/
│   │   └── XGBoost/
│   │
│   └── Regression/
│
└── Unsupervised Learning/
    ├── Anomaly Detection/
    ├── Clustering/
    │   ├── DBSCAN/
    │   ├── GMM/
    │   └── KMeans/
    │
    └── Dimensionality Reduction/
```

## Supervised Learning

### Regression

| Algorithm             | Project                         |
| --------------------- | ------------------------------- |
| Linear Regression     | USA Housing Price Prediction    |
| Polynomial Regression | USA Housing Price Prediction    |
| Ridge Regression      | USA Housing Price Prediction    |
| Lasso Regression      | USA Housing Price Prediction    |
| Model Comparison      | Comparison of Regression Models |

### Classification

| Algorithm           | Projects                                                       |
| ------------------- | -------------------------------------------------------------- |
| Decision Trees      | Apple Quality Classification, Football Match Winner Prediction |
| KNN                 | Iris Classification, Customer Churn Prediction                 |
| Logistic Regression | Breast Cancer Detection, Customer Purchase Prediction          |
| Naive Bayes         | Iris Classification, Wine Classification                       |
| Random Forest       | Football Match Winner Prediction, Heart Disease Classification |
| SVM                 | Breast Cancer Detection, Loan Approval Prediction              |
| XGBoost             | Breast Cancer Detection, Credit Card Fraud Detection           |

## Unsupervised Learning

### Clustering

| Algorithm                | Project                                          |
| ------------------------ | ------------------------------------------------ |
| K-Means                  | Iris Clustering, Wholesale Customer Segmentation |
| Gaussian Mixture Model   | Gaussian Mixture Model Clustering                |
| DBSCAN                   | Density-Based Clustering                         |
| K-Means vs GMM vs DBSCAN | Non-Linear Data Clustering Comparison            |

### Dimensionality Reduction

| Technique | Project                                               |
| --------- | ----------------------------------------------------- |
| PCA       | PCA-Based Dimensionality Reduction and Classification |

### Anomaly Detection

| Algorithm        | Project                                 |
| ---------------- | --------------------------------------- |
| Isolation Forest | Anomaly Detection with Isolation Forest |

## Machine Learning Workflow

The notebooks generally follow a practical workflow:

1. Load and inspect the dataset
2. Perform data cleaning and preprocessing
3. Explore the data where appropriate
4. Prepare features and targets
5. Apply the machine learning algorithm
6. Train the model
7. Evaluate the results using appropriate metrics
8. Visualize results where useful
9. Tune or compare models where appropriate
10. Draw conclusions from the results

The exact workflow varies depending on the algorithm and problem.

## Technologies

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

## Datasets

The notebooks in this repository use publicly available datasets for experimentation and demonstration. Large datasets are not included in the repository to keep the repository lightweight and easy to clone. Dataset sources and download instructions are provided where required

## Purpose

This repository is primarily a **learning and portfolio project** documenting my practical understanding of Classical Machine Learning.

The goal is not simply to implement algorithms, but to understand when and how different machine learning techniques can be applied to real datasets.

## Learning Progression

This repository represents the Classical Machine Learning stage of my broader AI Engineering journey.

```text
Python & Data Analysis
        ↓
Classical Machine Learning
        ↓
Deep Learning
        ↓
Transformers & Embeddings
        ↓
LLMs
        ↓
RAG & AI Agents
        ↓
Production AI Engineering
```

## Author

**Muhammad Faizan Asim**

Aspiring AI Engineer focused on Machine Learning, AI systems, automation, and practical AI applications.

GitHub: [muhammadfaizanasim22865](https://github.com/muhammadfaizanasim22865)

## License

This repository contains educational implementations and datasets from various sources.

Code written for this repository can be used under the terms of the repository's license. Dataset licensing and attribution requirements remain subject to the original dataset sources.
