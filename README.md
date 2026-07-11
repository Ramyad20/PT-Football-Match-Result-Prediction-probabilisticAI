# Probabilistic PT League Football Predictions ⚽📊

**Authors:** Pedro Silva, Ramyad Raadi  
**Institution:** University of Coimbra, Faculty of Science and Technologies (LIACD / AI & Data Science)

## 📌 Overview
This project implements an end-to-end probabilistic classification system for predicting match outcomes (Home Win, Draw, Away Win) in the Portuguese Football League. Moving beyond simple deterministic accuracy, this system focuses on generating **well-calibrated probabilities**, rigorously evaluating uncertainty using **Split Conformal Prediction**, and translating these probabilities into actionable sports betting strategies via **Utility Theory**.

## 📂 Project Structure

* **`1_load_and_clean.py`**
    * Data ingestion script that processes historical data from `football-data.co.uk`.
    * Handles missing values, standardizes team names, and strictly prevents data leakage by dropping post-match statistics (like `hg` and `ag`) prior to modeling.
* **`2_feature_engineering.py`**
    * Feature generation script that computes advanced historical metrics (e.g., 5-game rolling points, goals scored/conceded).
    * Calculates Head-to-Head (H2H) dominance and discretizes continuous variables (creating features like `joint_attack` and `odds_favorite`) for use in Graphical Models.
* **`final_project.ipynb`**
    * The core analysis notebook containing Exploratory Data Analysis (EDA).
    * Constructs Bayesian Networks (both manual expert-driven and auto data-driven via `HillClimbSearch`).
    * Trains baseline ML algorithms (Naive Bayes, Logistic Regression, SVC) with hyperparameter tuning via `Optuna`.
    * Applies Conformal Prediction (`crepes`) to generate set-valued outputs with 90% marginal coverage guarantees.
    * Simulates Decision Theory betting strategies (evaluating Expected Value and Risk-Aware Reject/Abstain options).
* **`report.pdf`**
    * A comprehensive technical paper detailing the problem formulation, D-separation analysis, Macro Expected Calibration Error (ECE) metrics, and final strategy evaluations.

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Data Processing:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (Pipelines, Calibration, LR, SVC, NB)
* **Probabilistic Graphical Models:** `pgmpy` (Bayesian Networks, Variable Elimination)
* **Hyperparameter Optimization:** `optuna`
* **Uncertainty Quantification:** `crepes` (Conformal Prediction wrappers)
* **Visualization:** `matplotlib`, `seaborn`, `networkx`

## 📊 Methodology Highlights

1.  **Strict Temporal Splitting:** Ensures model robustness by utilizing sequential chronological splits (Train: 2006-2021 | Validation: 2022 | Test: 2023-Present) to account for the stationary nature of football performance data.
2.  **Bayesian Networks:** Explores conditional independencies via D-separation to evaluate the causal relationships between team form, attack strength, and match outcomes.
3.  **Model Calibration:** Prevents blind overconfidence. Output probabilities are rigorously calibrated and evaluated using Macro ECE, Global Brier Scores, and Reliability Diagrams.
4.  **Conformal Prediction & Utility Theory:** Integrates a risk-aware "Reject Option," allowing the system to abstain from betting or defer to the bookmaker's implied probabilities when operating under high predictive uncertainty.

## 🚀 How to Run

1. **Clone the repository & install dependencies:**
   Ensure you have all the libraries listed in the Tech Stack installed (e.g., `pip install pgmpy optuna crepes scikit-learn pandas`).
2. **Run the Data Pipeline:**
   Execute the preprocessing and feature engineering scripts to prepare the dataset:
   ```bash
   python 1_load_and_clean.py
   python 2_feature_engineering.py
