# 🧠 Mental Health Tracker

A machine learning project that analyzes mental and substance use disorder data across countries and years, and predicts the share of disease burden attributable to mental disorders using regression models.

## 📌 Project Overview

The project combines historical mental health datasets, preprocesses the data, and compares multiple regression algorithms using hyperparameter tuning and performance metrics.

The target variable represents the percentage of total disability-adjusted life years (DALYs) attributable to mental disorders. This is a population-level prediction project, not an individual mental health diagnostic tool.

## ✨ Key Features

- Integration of two mental health datasets
- Data preprocessing and categorical encoding
- 80:20 training and testing split
- Comparison of five regression algorithms
- Hyperparameter tuning using GridSearchCV
- Five-fold cross-validation
- Model evaluation using MSE, RMSE and R²

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub Actions

## 📂 Project Structure

```text
Mental-Health-Tracker/
├── .github/
│   └── workflows/
│       └── python-package.yml
├── .gitignore
├── Mental Health Tracker .py
├── Mental Health Tracker.ipynb
├── mental and substance use as share of disease.csv
├── prevalence by mental and substance use disorder.csv
└── README.md
```

## 📊 Dataset

The project uses two historical datasets covering 1990–2019.

### 1. Mental and Substance Use as Share of Disease

Contains country-wise and year-wise data on the percentage of DALYs attributable to mental disorders.

### 2. Prevalence by Mental and Substance Use Disorder

Contains age-standardized prevalence percentages for:

- Schizophrenia
- Bipolar disorder
- Eating disorders
- Anxiety disorders
- Drug use disorders
- Depressive disorders
- Alcohol use disorders

**Target variable:** Mental disorders as a percentage of total DALYs.

## 🤖 Machine Learning Models

| Algorithm | Hyperparameter tuning |
|---|---|
| Linear Regression | Default parameters |
| Ridge Regression | Alpha |
| Lasso Regression | Alpha |
| Support Vector Regression | C, kernel |
| Random Forest Regression | Number of estimators |

GridSearchCV uses five-fold cross-validation with negative mean squared error as its scoring function. The script selects the final estimator based on the lowest training RMSE among the tuned models.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Mental-Health-Tracker.git
cd Mental-Health-Tracker
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

### 4. Run the project

For the Python script:

```bash
python "Mental Health Tracker .py"
```

Alternatively, open the notebook:

```bash
jupyter notebook "Mental Health Tracker.ipynb"
```

The Python script currently loads the datasets from remote GitHub URLs, so an internet connection is required.

## 📈 Model Evaluation

The selected model is evaluated separately on training and testing data using:

- **MSE:** Mean squared prediction error.
- **RMSE:** Square root of mean squared error.
- **R² Score:** Measures how well the model explains variation in the target variable.

The script prints the metrics for both datasets after execution.

## 🔄 CI/CD

The repository includes a GitHub Actions workflow configured for Python 3.9, 3.10 and 3.11, with Flake8 linting and a pytest step.

## 🔮 Future Improvements

- Load the included CSV files locally.
- Add a `requirements.txt` file.
- Select models using cross-validation scores rather than training RMSE.
- Add feature importance and visualizations.
- Build an interactive Streamlit dashboard.
- Add automated unit tests.

## 📜 Disclaimer

This project is intended for educational and research purposes. Its predictions should not be used for clinical diagnosis or individual medical decisions.
