# Portuguese Football League Match Probability Predictions ⚽📊

## Overview
This repository contains a complete end-to-end data science pipeline designed to predict match outcomes and probabilities for the Portuguese Football League. By leveraging historical match data and custom-engineered features, this project utilizes machine learning to forecast the likelihood of home wins, away wins, and draws.

## 📂 Project Structure

The repository is organized to follow a clean, reproducible data science workflow:

*   **`dataset/`**
    *   `dataset.csv`: The core tabular dataset containing historical match data, statistics, and results.
*   **`notebooks/`**
    *   `1_load_and_clean.py`: Python script dedicated to data ingestion, handling missing values, standardizing formats, and preprocessing the raw data.
    *   `2_feature_engineering.py`: Script for generating advanced predictive features (e.g., team form, rolling averages, head-to-head statistics, and goal differentials).
    *   `final_project.ipynb`: The main Jupyter Notebook containing Exploratory Data Analysis (EDA), model training, hyperparameter tuning, and the final probability evaluations.
*   **`report.pdf`**: A comprehensive project report detailing the methodology, statistical analysis, model selection, and final conclusions.

## 🛠️ Tech Stack
*   **Language:** Python
*   **Data Processing:** Pandas, NumPy
*   **Machine Learning:** Scikit-Learn (or equivalent models used in the notebook)
*   **Environment:** Jupyter Notebook

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Ramyad20/football-pt-league-prob-predictions.git](https://github.com/Ramyad20/football-pt-league-prob-predictions.git)
   cd football-pt-league-prob-predictions
