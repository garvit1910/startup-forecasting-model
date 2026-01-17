# Startup Forecasting Model

A machine learning model that predicts startup potential across Indian districts using a Random Forest Regressor trained on Uttar Pradesh data.

## Overview

This project identifies Tier-2 and Tier-3 districts in India with high potential for startup incubators by analyzing:
- Number of colleges
- MSME (Micro, Small and Medium Enterprises) count
- Population density
- Literacy rate

## Project Structure

```
├── src/                    # Source code
│   └── india_tiered_incubator_potential.py
├── notebooks/              # Jupyter notebooks
│   └── meity.ipynb
├── data/                   # Input datasets
│   ├── india_data.csv
│   ├── up_data.csv
│   └── up_newdata.csv
├── output/                 # Model predictions
│   ├── predicted_startup_potential_india.csv
│   ├── india_tier2_tier3_ranked.csv
│   └── feature_importance.csv
└── visualizations/         # Charts and graphs
    ├── feature_importance.png
    └── top_tier2_tier3_districts.png
```

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- gspread (optional, for Google Sheets integration)
- oauth2client (optional, for Google Sheets integration)

## Usage

```bash
# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Run the model
python src/india_tiered_incubator_potential.py
```

## Model Details

- **Algorithm:** Random Forest Regressor
- **Training Data:** 43 districts from Uttar Pradesh
- **Target Variable:** Number of recognized startups (DPIIT)
- **Features:** Colleges, MSMEs, Population, Literacy Rate

## Tier Classification

Districts are classified based on population density and MSME count:
- **Tier-1:** High population density (>2000) and high MSME (>40000)
- **Tier-2:** Medium population density (500-2000) or medium MSME (10000-40000)
- **Tier-3:** Lower population density and MSME count
