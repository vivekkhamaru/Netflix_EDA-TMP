# Exploratory Data Analysis of Netflix Watch Behaviour

## Problem Statement
Understand how users of a Netflix-like streaming platform watch, engage and churn, and turn the findings into business actions.

## Approach
1. Data quality checks
2. Feature engineering (monthly watch time, engagement index, tenure cohorts, watch intensity)
3. Univariate, bivariate, multivariate and tenure (cohort) analysis
4. Statistical tests (chi-square, Mann-Whitney U, Bonferroni correction) and churn models (logistic regression, random forest)
5. Business recommendations

## Summary of Findings
- Churn rate is **19.9%** (9,964 of 50,000 users).
- **No feature meaningfully explains churn:** no test is significant after correction, and both models score an AUC of about 0.50.
- **48%** of users have not logged in for over 30 days, and another **26.9%** for 15-30 days.
- Watch behaviour is very similar across plans, devices, countries, age groups and tenure.
- Each subscription plan appears at all three monthly fees, a data quality issue.

## Recommendations
1. Fix billing data so each plan and price can be traced.
2. Collect cancellation dates and reasons, watch history over time, price changes and support issues.
3. A/B test a re-activation campaign for users away for more than 14 days.
4. A/B test recommendation changes and measure completion and retention.

## Dataset
`netflix_user_behavior_dataset.csv`: simulated data, 50,000 users, 20 columns.

## Repository Structure
```
Exploratory_Data_Analysis_of_Netflix_Watch_Behaviour_TMP/
├── README.md
├── Exploratory_Data_Analysis_of_Netflix_Watch_Behaviour.ipynb
├── Exploratory_Data_Analysis_of_Netflix_Watch_Behaviour.pptx  (or .pdf)
└── netflix_user_behavior_dataset.csv
```

## How to Run
**Google Colab:** upload the notebook, choose Runtime > Run all, and upload the CSV when asked.

**Jupyter:** keep the CSV in the same folder, then run:
```
pip install numpy pandas matplotlib seaborn scipy scikit-learn
jupyter notebook Exploratory_Data_Analysis_of_Netflix_Watch_Behaviour.ipynb
```

## Limitations
The data is a single snapshot without timestamps, and the meaning of `churned` is not defined. Segment thresholds are analyst assumptions.
