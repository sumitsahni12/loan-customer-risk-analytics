# Hypothesis Testing Results

## 1. Objective

The objective of hypothesis testing is to investigate whether applicant characteristics have statistically significant relationships with loan repayment difficulties.

The target variable is:

- TARGET = 0: Loan Repaid
- TARGET = 1: Payment Difficulties

## 2. Statistical Testing Methodology

The following statistical tests are relevant to the analysis, depending on variable types and assumptions.

| Statistical Test | Purpose |
|---|---|
| Independent Samples T-test | Compare means between two independent groups |
| Z-test | Test differences in proportions or means under suitable assumptions |
| ANOVA | Compare means across three or more groups |
| Chi-square Test | Investigate associations between categorical variables |
| F-test | Compare variances or assess model-level significance, depending on context |

Only tests actually executed in the hypothesis testing notebook should be included as completed tests.

## 3. Hypotheses

### Hypothesis 1: Applicant Income vs Loan Default

Null Hypothesis (H0):

There is no significant difference in mean applicant income between applicants who repaid loans and applicants who experienced payment difficulties.

Alternative Hypothesis (H1):

There is a significant difference in mean applicant income between the two groups.

### Hypothesis 2: Applicant Age vs Loan Default

Null Hypothesis (H0):

There is no significant difference in mean applicant age between the two repayment groups.

Alternative Hypothesis (H1):

There is a significant difference in mean applicant age between the two repayment groups.

### Hypothesis 3: External Credit Scores vs Loan Default

Null Hypothesis (H0):

There is no significant difference in mean external credit scores between the two repayment groups.

Alternative Hypothesis (H1):

There is a significant difference in mean external credit scores between the two repayment groups.

### Hypothesis 4: Categorical Applicant Characteristics

Null Hypothesis (H0):

The selected categorical applicant characteristic is independent of loan repayment status.

Alternative Hypothesis (H1):

The selected categorical applicant characteristic is associated with loan repayment status.

## 4. Significance Level

The significance level used for hypothesis testing is:

Alpha = 0.05

Decision criteria:

- If p-value < 0.05: Reject the null hypothesis.
- If p-value >= 0.05: Fail to reject the null hypothesis.

## 5. Hypothesis Testing Results

Record actual outputs from Notebook 09 in this table.

| Test | Variable | Test Statistic | P-value | Decision |
|---|---|---|---|---|
| T-test | Applicant Income | Update from notebook | Update from notebook | Update |
| T-test | Applicant Age | Update from notebook | Update from notebook | Update |
| T-test | External Credit Score | Update from notebook | Update from notebook | Update |
| Chi-square | Selected categorical feature | Update from notebook | Update from notebook | Update |

## 6. Interpretation

A statistically significant p-value indicates evidence against the null hypothesis under the assumptions of the selected test.

However, statistical significance does not necessarily indicate a strong or causal relationship.

Effect sizes, confidence intervals, sample size, assumptions, and practical business relevance should also be considered.

## 7. Conclusion

Hypothesis testing complements exploratory data analysis by providing statistical evidence about differences and associations in applicant repayment behaviour.

Final conclusions should be based on the actual test results generated in Notebook 09.

