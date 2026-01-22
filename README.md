# energy-consumption-forecasting
Hourly Energy Consumption Forecasting using XGBoost for Grid Operations Support

## Project Overview
This project focuses on forecasting hourly energy consumption using Machine Learning (XGBoost) to support **Grid Operations** and **Operational Planning**. By analyzing historical data from PJM Interconnection, the model identifies peak demand hours and seasonal trends, enabling better decision-making for energy distribution.

## Objectives
* **Analyze** historical energy consumption patterns (Time-series analysis).
* **Build** a robust forecasting model using XGBoost Regressor.
* **Simulate** operational scenarios (e.g., Extreme Heatwaves) to assess grid stability.

## Technologies Used
* **Language:** Python 3.12.12 
* **Libraries:** Pandas, XGBoost, Scikit-learn, Matplotlib, Seaborn.
* **Tools:** Google Colab, Jupyter Notebook.

## Project Structure
```text
├── data/               # Dataset (PJME_hourly.csv)
├── notebooks/          # Jupyter Notebooks for Analysis & Modeling
├── models/             # Trained XGBoost Model (.json)
└── reports/            # Final Presentation & Figures
