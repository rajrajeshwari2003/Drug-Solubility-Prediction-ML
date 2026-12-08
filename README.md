# 💊 Drug Solubility Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-yellow?logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

This project focuses on predicting the solubility of chemical compounds using Machine Learning regression algorithms.

Drug solubility is an important property in pharmaceutical research. This project uses molecular descriptors as input features to predict the solubility value (`logS`) of chemical compounds.

Two regression algorithms, Linear Regression and Random Forest Regression, are implemented and compared to evaluate their predictive performance.

## 🎯 Project Objectives

- Understand and explore a drug solubility dataset.
- Prepare data for Machine Learning.
- Train regression models using Scikit-learn.
- Predict chemical compound solubility.
- Evaluate and compare model performance.
- Visualize actual and predicted values.

## 📂 Dataset Description

The dataset contains **1,144 records and 5 columns**.

### Input Features

| Feature | Description |
|---|---|
| MolLogP | Molecular lipophilicity descriptor |
| MolWt | Molecular weight |
| NumRotatableBonds | Number of rotatable bonds |
| AromaticProportion | Proportion of aromatic atoms |

### Target Variable

`logS` – Experimental aqueous solubility value.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Data Loading
Loaded the dataset using Pandas.

### 2. Data Preparation
- Separated independent variables (X) and dependent variable (y).
- Selected `logS` as the target variable.
- Used the remaining molecular descriptors as input features.

### 3. Train-Test Split
Split the dataset into:
- 80% Training Data
- 20% Testing Data

Used `train_test_split()` with `random_state=100`.

### 4. Model Building

Implemented two Machine Learning regression algorithms:

**Linear Regression**
- Trained using Scikit-learn.
- Generated predictions for training and testing datasets.

**Random Forest Regression**
- Implemented using `RandomForestRegressor`.
- Used `max_depth=2` and `random_state=100`.
- Generated training and testing predictions.

### 5. Model Evaluation

Evaluated both models using:

- Mean Squared Error (MSE)
- R² Score

### 6. Data Visualization

Used Matplotlib to visualize experimental versus predicted solubility values for the Linear Regression training predictions.

## 📊 Model Performance & Comparison

The following results were obtained from the experiment:

| Evaluation Metric | Linear Regression | Random Forest |
|---|---:|---:|
| Training MSE | 1.0075 | 1.0282 |
| Training R² | 0.7645 | 0.7597 |
| Testing MSE | 1.0207 | 1.4077 |
| Testing R² | **0.7892** | 0.7092 |

### 🏆 Best Performing Model

Linear Regression performed better than Random Forest in this experiment.

- Achieved a testing R² score of **0.7892**.
- Obtained a testing MSE of **1.0207**.
- Outperformed Random Forest on both testing metrics.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Understanding regression-based Machine Learning.
- Loading and preparing datasets using Pandas.
- Separating input features and target variables.
- Training and testing Machine Learning models.
- Implementing Linear Regression and Random Forest.
- Evaluating models using MSE and R².
- Comparing model performance.
- Visualizing model predictions using Matplotlib.

## 🚀 Future Improvements

- Perform detailed Exploratory Data Analysis (EDA).
- Experiment with additional regression algorithms.
- Apply hyperparameter tuning.
- Explore feature importance.
- Improve prediction performance.
- Build an interactive application for solubility prediction.

## 📁 Project Structure

```text
Drug-Solubility-Prediction/
│
├── Drug_Solubility_Prediction.ipynb
├── delaney_solubility_with_descriptors.csv
├── README.md
└── requirements.txt
```

## 💻 Installation & Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

### Step 3: Run Jupyter Notebook

```bash
jupyter notebook
```

Open `Drug_Solubility_Prediction.ipynb` and execute the cells.

## 👩‍💻 Author

**Rajrajeshwari H Khatawate**

B.E. Computer Science | 2026

Interested in Data Science, Machine Learning, AI/ML and Generative AI.

- GitHub: https://github.com/rajrajeshwari2003
- LinkedIn: https://www.linkedin.com/in/rajrajeshwari-khatawate-/

---

⭐ If you find this project interesting, feel free to explore the repository!
