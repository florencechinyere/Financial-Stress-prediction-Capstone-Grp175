
# Financial Stress Prediction Using Mobile Money Data

##1 Project Overview

This project used six months of mobile-money transaction history to predict customers who may experience liquidity stress within the next 30 days.

*The goal is to identify early behavioural indicators of potential financial hardship and support proactive customer assistance.

This is a supervised binary classification problem.

## 2. Business Problem

Can mobile-money transaction patterns reveal early signs of financial hardship?

The model predicts:

- 0: No liquidity stress
- 1: Liquidity stress

The primary model output is the probability that a customer will experience liquidity stress within the next 30 days.

## 3. Dataset Overview

- Training records: 40,000
- Test records: 30,000
- Original training predictors: 182
- Engineered features: 16
- Final model predictors: 198
- Target class distribution:
  - Class 0: 85%
  - Class 1: 15%

The dataset contains customer demographics, transaction activity, account balances, and mobile-money usage patterns.

## 4. Data Preparation and Feature Engineering

The project involved:

- Data quality checks
- Exploratory data analysis
- Distribution and outlier analysis
- Categorical and numerical feature identification
- Feature engineering
- Model preprocessing

Sixteen features were engineered across three groups:

1. Balance behaviour
2. Incoming and outgoing transaction behaviour
3. Net cashflow behaviour

The engineered features capture changes between recent and historical customer activity.

## 5. Model Development

Several classification algorithms were evaluated:

- Logistic Regression
- Random Forest
- Decision Tree
- HistGradientBoosting

HistGradientBoosting achieved the strongest performance among the evaluated models.

Hyperparameter tuning was performed using RandomizedSearchCV with stratified five-fold cross-validation.

SMOTE was not applied. The original class distribution was retained.

## 6. Model Evaluation

Final tuned cross-validation results:

| Metric | Result |
|---|---:|
| Log Loss | 0.26477 |
| ROC-AUC | 0.89453 |
| Log Loss standard deviation | 0.00304 |
| ROC-AUC standard deviation | 0.00343 |

The evaluation metric prioritises Log Loss (60%) and ROC-AUC (40%).

The model's probability estimates are therefore retained as the primary prediction output.

## 7. Risk Threshold

A provisional threshold of 0.30 was selected for operational risk flagging.

- Probability >= 0.30: At or above the provisional action threshold.
- Probability < 0.30: Below the provisional action threshold.

This threshold is separate from the probability-based model evaluation metric.

It should be reviewed against the costs of missed cases and unnecessary interventions before operational deployment.

## 8. Streamlit Application

The project includes an interactive Streamlit application.

Application capabilities:

- Upload customer transaction data in CSV format.
- Validate required input features.
- Recreate the 16 engineered features.
- Load the saved machine-learning model.
- Generate customer-level stress probabilities.
- Apply the provisional risk threshold.
- Display prediction results.
- Download predictions as a CSV file.

## 9. Project Structure

```text
Financial Stress/
│
├── App.py
├── requirements.txt
├── README.md
├── Financial Stress (Capstone Project).ipynb
│
└── artifacts/
    ├── financial_stress_model.joblib
    ├── feature_columns.joblib
    └── risk_threshold.joblib
```

## 10. How to Run the Application

### Install dependencies

```bash
python -m pip install -r requirements.txt
```

### Launch Streamlit

```bash
python -m streamlit run App.py
```

The application will open in your browser.

## 11. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Joblib
- Matplotlib
- Seaborn
- Jupyter Notebook

## 12. Limitations

- Cross-validation performance may be optimistic because feature and model selection were performed using the same labelled training dataset.
- The separate test dataset has no supplied target labels, so independent test performance could not be calculated.
- The dataset documentation does not fully establish the target-label generation and temporal alignment. Temporal leakage therefore cannot be completely ruled out.
- The 0.30 threshold is provisional and requires business validation.
- Model predictions indicate estimated risk, not confirmed financial hardship.
- Predictive feature importance does not establish causation.

## 13. Conclusion

The project demonstrates how historical mobile-money behaviour can be used to estimate the probability of future liquidity stress.



The final HistGradientBoosting model achieved a cross-validation Log Loss of 0.26477 and ROC-AUC of 0.89453.

The Streamlit application makes the model accessible for interactive customer-level risk prediction.
Team
Group leader: Emmanuel Junior Emmanuel
Team member: Obute  Florence Chinyere, Monsurat Olanike Akinleye


Group 175 – We Learn, Build, and Grow Together.

