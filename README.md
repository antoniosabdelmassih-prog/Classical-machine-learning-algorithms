# Classical Machine Learning Algorithms

A team-based academic project exploring the mathematical foundations, implementation, training, and evaluation of classical machine learning algorithms.

The project covers regression, binary classification, multiclass classification, and Support Vector Machines (SVM), combining implementations from scratch with comparisons against established Scikit-learn models.

## Project Overview

The assignment is organized into six main parts and additional bonus tasks.

### Part A — Data and Toolkit
- Dataset loading and preprocessing.
- Training, validation, and test splitting.
- Evaluation metrics and their mathematical foundations.
- Understanding data leakage and the importance of using training data for preprocessing statistics.

### Part B — Linear Regression
- Linear Regression using the Normal Equation.
- Batch Gradient Descent.
- Feature scaling and its effect on optimization.
- Stochastic and Mini-batch Gradient Descent.
- Ridge Regression and L2 regularization.
- Comparison between custom implementations and Scikit-learn.

### Part C — Logistic Regression
- Logistic Regression and gradient derivation.
- Binary classification.
- Decision boundaries and data separability.
- Comparison with Scikit-learn.
- Interpreting model weights in original feature coordinates.

### Part D — Softmax Classifier
- Numerically stable Softmax implementation.
- Cross-entropy loss and gradient derivation.
- Mini-batch training and model selection.
- Regularization experiments.
- Comparison with Scikit-learn.
- Classification error analysis.
- Relationship between binary Softmax and Logistic Regression.
- Decision-region visualization using the Iris dataset.

### Part E — Support Vector Machines (SVM)
- Hinge loss and subgradient optimization.
- Linear SVM implementation.
- Comparison with Scikit-learn SVC.
- Multiclass hinge loss.
- Comparison between SVM and Softmax classification.
- Linear, Polynomial, and RBF kernels.
- Hyperparameter analysis using C and gamma.
- GridSearchCV with stratified 5-fold cross-validation.

### Part F — Comparison and Synthesis
- Mathematical comparison of four loss functions:
  - Squared loss
  - Logistic loss
  - Softmax cross-entropy
  - Hinge loss
- Derivation of score gradients.
- Model selection and practical conclusions.
- Computational complexity analysis.

## Bonus Tasks

### Class Imbalance
- Investigating the effect of imbalanced datasets.
- Comparing model performance with and without class weighting.
- Evaluating precision and recall trade-offs.

### Simplified SMO
- Implementing a simplified Sequential Minimal Optimization (SMO) algorithm.
- Optimizing pairs of dual variables.
- Checking optimization constraints.
- Comparing results with Scikit-learn's RBF SVC.

## Datasets

The project uses four datasets from Scikit-learn:

| Dataset | Main Application |
|---|---|
| Diabetes | Regression |
| Breast Cancer Wisconsin | Binary Classification |
| Digits | Multiclass Classification |
| Iris | Multiclass Classification and Decision Regions |

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
classical-machine-learning-algorithms
