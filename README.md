# Consumer Lending Risk Analytics

## Project Overview

Consumer Lending Risk Analytics is a data analytics project focused on understanding customer credit behaviour and identifying factors associated with loan repayment difficulties.

The project analyzes applicant information, financial characteristics, external credit scores, and historical loan application behaviour to generate meaningful business insights for lending institutions.

The objective is to support better credit risk assessment, responsible lending decisions, and data-driven risk management strategies.

## Business Objectives

- Understand loan repayment and default patterns.
- Identify customer characteristics associated with payment difficulties.
- Analyze applicant income, credit amounts, age, and employment information.
- Investigate previous loan application behaviour.
- Identify relationships between financial indicators and repayment outcomes.
- Perform statistical hypothesis testing.
- Develop actionable business recommendations for lending institutions.

## Dataset Description

The project uses three datasets:

| Dataset | Description |
|---|---|
| `credit_risk_applicants.csv` | Applicant demographic, financial, and credit information |
| `credit_risk_previous_loans.csv` | Historical loan application and repayment-related information |
| `credit_risk_metadata.csv` | Dataset variable descriptions and metadata |

**Target Variable:**

- `TARGET = 0`: Applicant repaid the loan.
- `TARGET = 1`: Applicant experienced payment difficulties.

Note: Dataset files are excluded from this public repository to avoid uploading large data files. Obtain the datasets from their authorized source before running the notebooks.

## Project Workflow

The project follows an end-to-end data analytics workflow.

| Notebook | Analysis |
|---|---|
| 01 | Data Understanding |
| 02 | Data Cleaning |
| 03 | Feature Engineering |
| 04 | Univariate EDA |
| 05 | Bivariate EDA |
| 06 | Multivariate EDA |
| 07 | Previous Loan Analysis |
| 08 | Correlation Analysis |
| 09 | Hypothesis Testing |
| 10 | Missing Value Treatment, Outlier Detection and Anomaly Treatment |
| 11 | Final Business Insights and Recommendations |

## Technologies and Tools

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Machine Learning Utilities:** Scikit-learn
- **Query Language:** SQL
- **Development Environment:** Jupyter Notebook, VS Code
- **Version Control:** Git and GitHub

## Repository Structure

```text
loan-customer-risk-analytics/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_univariate_eda.ipynb
│   ├── 05_bivariate_eda.ipynb
│   ├── 06_multivariate_eda.ipynb
│   ├── 07_previous_loan_analysis.ipynb
│   ├── 08_correlation_analysis.ipynb
│   ├── 09_hypothesis_testing.ipynb
│   ├── 10_missing_value_treatment_and_outlier_detection.ipynb
│   └── 11_final_business_insights.ipynb
│
├── presentation/
│   └── credit_risk_insights.pptx
│
├── reports/
│   ├── business_recommendations.md
│   ├── eda_findings.md
│   └── hypothesis_test_results.md
│
├── sql/
│   └── credit_risk_analysis.sql
│
├── visuals/
│   ├── univariate/
│   ├── bivariate/
│   ├── multivariate/
│   └── previous_loan/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Key Analysis Performed

### 1. Data Understanding and Cleaning
- Dataset structure and data types.
- Missing value identification.
- Duplicate record checks.
- Data quality validation.

### 2. Feature Engineering
- Creation of meaningful applicant-level features.
- Financial ratios and employment-related features.
- Previous loan history aggregation.

### 3. Exploratory Data Analysis
- Univariate analysis.
- Bivariate analysis.
- Multivariate analysis.
- Distribution and relationship analysis.

### 4. Previous Loan Analysis
- Previous application status analysis.
- Approved and refused application patterns.
- Historical borrowing behaviour.

### 5. Correlation and Hypothesis Testing
- Correlation analysis of selected variables.
- Statistical hypothesis testing.
- Investigation of relationships between applicant features and repayment outcomes.

### 6. Missing Values and Outlier Treatment
- Missing value analysis and treatment.
- Outlier detection using statistical methods.
- Anomaly investigation.
- Outlier indicator creation and validation.

### 7. Business Insights
- Customer risk pattern analysis.
- Financial risk indicators.
- External credit score analysis.
- Business recommendations for lending institutions.

## Business Value

The analysis can help lending institutions:

- Understand customer repayment behaviour.
- Identify potential risk indicators.
- Improve applicant affordability assessment.
- Evaluate historical borrowing patterns.
- Strengthen credit risk monitoring.
- Support more informed lending decisions.

## How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/sumitsahni12/loan-customer-risk-analytics.git
```

### Step 2: Navigate to the project folder

```bash
cd loan-customer-risk-analytics
```

### Step 3: Create a virtual environment

```bash
python -m venv venv
```

### Step 4: Activate the environment

Windows:

```bash
venv\Scripts\activate
```

### Step 5: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Obtain the datasets

Download the required datasets from their authorized source and place them in the directory structure expected by the notebooks.

### Step 7: Run the notebooks

Open the project in VS Code or Jupyter Notebook and execute the notebooks in sequence.

## Future Enhancements

- Real-time credit risk monitoring.
- Apache Kafka for event streaming.
- Apache Spark Structured Streaming for large-scale data processing.
- Interactive business intelligence dashboards.
- Integration of predictive credit risk models.

## Author

**Sumit Sahni**

GitHub: https://github.com/sumitsahni12

---

*This project demonstrates an end-to-end consumer lending analytics workflow, from data preparation and statistical analysis to business insights and recommendations.*
