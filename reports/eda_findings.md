# Exploratory Data Analysis (EDA) Findings

## 1. Project Overview

This report presents the exploratory data analysis performed for the Consumer Lending Risk Analytics project.

The objective is to understand applicant financial profiles, identify patterns associated with loan repayment difficulties, and generate insights that can support better credit risk management.

## 2. Dataset Overview

The applicant dataset contains:

- Total applicants: 307,511
- Total features after feature engineering: 139
- Unique applicant IDs: 307,511
- Duplicate applicant IDs: 0

### Target Variable Distribution

| Target | Description | Applicants |
|---|---|---:|
| 0 | Loan Repaid | 282,686 |
| 1 | Payment Difficulties | 24,825 |

The dataset contains an imbalanced target variable, with a significantly smaller proportion of applicants experiencing payment difficulties.

## 3. Univariate Analysis

Univariate analysis was performed to understand the distribution of individual variables.

Key variables analyzed:

- AMT_INCOME_TOTAL
- AMT_CREDIT
- AMT_ANNUITY
- AMT_GOODS_PRICE
- AGE_YEARS
- EMPLOYMENT_YEARS
- EXT_SOURCE_1
- EXT_SOURCE_2
- EXT_SOURCE_3

Histograms, distribution plots, and boxplots were used to investigate distributions, skewness, and unusual observations.

## 4. Bivariate Analysis

Bivariate analysis explored relationships between applicant characteristics and loan repayment status.

Key comparisons included:

- Age vs TARGET
- Income vs TARGET
- Credit amount vs TARGET
- Employment experience vs TARGET
- External credit scores vs TARGET

These comparisons help investigate how applicant characteristics differ between repayment groups.

## 5. Multivariate Analysis

Multivariate analysis examined multiple applicant characteristics together.

The analysis explored:

- Age and income patterns.
- Financial characteristics and repayment status.
- External credit scores and applicant risk.
- Relationships among selected numerical features.

This provides a broader view of applicant financial profiles.

## 6. Previous Loan Analysis

Historical loan application information was analyzed using applicant identifiers.

Features investigated included:

- TOTAL_PREVIOUS_APPLICATIONS
- TOTAL_APPROVED
- TOTAL_REFUSED
- PREVIOUS_REFUSAL_RATE
- AVG_PREVIOUS_CREDIT
- AVG_PREVIOUS_APPLICATION

This analysis helps evaluate whether historical borrowing behaviour provides useful information about current repayment outcomes.

## 7. Correlation Analysis

Correlation analysis was performed on selected numerical variables.

The objective was to identify positive and negative associations between financial variables, credit scores, and loan repayment status.

Correlation indicates association, not causation.

## 8. Hypothesis Testing

Statistical hypothesis testing was performed to investigate selected relationships between applicant characteristics and repayment outcomes.

The detailed testing methodology and results are documented in `hypothesis_test_results.md`.

## 9. Missing Value and Outlier Analysis

Missing value analysis, treatment, outlier detection, and anomaly investigation were performed in one combined notebook.

The work included:

- Missing value counts and percentages.
- Missing value indicators.
- Numerical and categorical missing value treatment.
- IQR-based outlier detection.
- Employment anomaly investigation.
- Outlier indicator creation.
- Data quality validation.

## 10. Key Analytical Observations

1. The target variable is imbalanced, requiring care when interpreting default-related patterns.
2. Financial variables provide important information for applicant affordability analysis.
3. External credit scores offer additional creditworthiness indicators.
4. Previous loan application behaviour provides historical context.
5. Missing values and unusual observations require appropriate investigation before drawing conclusions.

## 11. Conclusion

The EDA process provides a structured understanding of applicant characteristics, financial information, and historical loan application behaviour.

These findings form the foundation for statistical testing, business interpretation, and credit risk management recommendations.

