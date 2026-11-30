# Loan Default Prediction using Alternative Data

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![ML](https://img.shields.io/badge/ML-Binary%20classification-red)
![License](https://img.shields.io/badge/License-MIT-green)

Predicting whether a loan applicant will default by combining traditional credit data with **behavioural and alternative signals**: instalment payment habits, defaults in the applicant's social circle, regional ratings and how recently personal details changed. The final models are deployed in the **[Default Risk Prediction App](https://github.com/lazziemapfurira/Loan-default-prediction-app)** ([live demo](https://loan-default-prediction-using-alternative-data.streamlit.app/)).

## Business problem
Lenders take on significant risk when they approve loans for applicants with limited credit history. A model that uses alternative data can help them:
- assess applicants who would otherwise be declined for lack of a credit file
- reduce losses from defaults
- lend responsibly, with an explanation for every decision

## Data
[Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk) (Kaggle): application data plus previous applications and instalment payment history.

## Approach
1. **Exploratory and bivariate analysis** of default rates across applicant characteristics
2. **Feature engineering**, including:
   - *Repayment behaviour*: counts of early, late and partial instalment payments
   - *Previous applications*: refused and unused offers, requested versus granted credit
   - *Affordability ratios*: annuity to credit, credit to income, annuity to income, children to income
   - *Social circle*: defaults observed among the applicant's contacts at 30 and 60 days
   - *External scores*: mean and weighted external credit-bureau scores
   - *Stability signals*: years since phone, registration or ID details last changed; region and city ratings
   - *Combined categories*: gender × suite, education × occupation, relationship × education
3. **Modelling**: gradient-boosting models compared on ROC AUC
4. **Explainability**: SHAP values to show which features drive each prediction
5. **Deployment**: a Streamlit app serving the top two models

## Results

| Model | ROC AUC |
|---|---|
| **LightGBM** | **0.88** |
| CatBoost | 0.87 |
| XGBoost | 0.86 |

LightGBM and XGBoost were selected for deployment. On the hold-out set, LightGBM reached 90.7% accuracy and 89.8% precision on defaulters, catching 51% of actual defaults. Lowering the decision threshold would catch more defaulters at the cost of more false alarms.

<img src="https://raw.githubusercontent.com/lazziemapfurira/Loan-default-prediction-app/master/images/cm.png" width="420" alt="LightGBM confusion matrix">

## Tech stack
Python · pandas · NumPy · LightGBM · XGBoost · CatBoost · SHAP · Matplotlib · Seaborn · Streamlit

## Limitations and next steps
- Tune the decision threshold to the lender's relative cost of missed defaults compared with declined good customers.
- Calibrate probabilities so scores read as expected default rates.
- Test fairness across gender and age groups before using the model in a real lending process.

## Author
**Lazarus Mapfurira**: Data Analyst, Harare · [GitHub](https://github.com/lazziemapfurira) · [LinkedIn](https://www.linkedin.com/in/lazarusmapfurira10/)

Licensed under the [MIT License](LICENSE).
