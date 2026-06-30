# Statistics in AI & Data Analysis

Lab solutions for the *Statistics in Artificial Intelligence and Data Analysis*
course at AGH University of Science and Technology. The labs build up from
classical statistics to modern predictive modelling, model interpretability and
AutoML, implemented as interactive [marimo](https://marimo.io) notebooks.

## Labs

| Lab | Topic |
|-----|-------|
| `lab1`  | Statistics refresher |
| `lab2`  | Linear regression |
| `lab3`  | Generalized linear models (GLM) |
| `lab4`  | Feature selection for linear models |
| `lab5`  | Non-linear predictive models |
| `lab6`  | Decision trees — implemented from scratch |
| `lab7`  | Tree interpretation, random forests and BART |
| `lab8`  | Boosting methods (XGBoost, LightGBM, CatBoost) |
| `lab9`  | Graphical models — Bayesian networks, Markov random fields, factor graphs |
| `lab10` | Model interpretability — LIME and SHAP |
| `lab11` | Hyperparameter optimization and AutoML — Optuna and FLAML |

The `data/` folder holds the small datasets used across the labs.

## Stack

- **Python ≥ 3.14**, managed with [`uv`](https://docs.astral.sh/uv/)
- **marimo** — reactive notebooks
- **scikit-learn**, **statsmodels**, **XGBoost**, **LightGBM**, **CatBoost**
- **pgmpy** — probabilistic graphical models
- **SHAP**, **LIME** — interpretability
- **Optuna**, **FLAML** — hyperparameter optimization / AutoML
- **pandas**, **NumPy**, **SciPy**

## Setup

```bash
uv sync
```

## Running a notebook

```bash
uv run marimo edit lab_files/lab1/lab1.py
```

To run a notebook non-interactively as an app:

```bash
uv run marimo run lab_files/lab1/lab1.py
```
