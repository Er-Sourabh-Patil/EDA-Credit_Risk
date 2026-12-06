# Consumer Lending Risk Insights Through Data-Driven Analytics

**Platform:** Databricks  
**Project Type:** Exploratory Data Analysis (EDA) and Statistical Hypothesis Testing  
**Domain:** Banking, Consumer Lending and Credit Risk

This project uses **Databricks notebooks, PySpark/Python and Databricks SQL** to explore consumer lending data, identify factors associated with loan payment difficulties, and translate analytical findings into business recommendations.

---

## 1. Business Problem

Consumer finance companies need to assess whether applicants are likely to repay their loans. Approving high-risk applicants can increase financial losses, while rejecting creditworthy applicants can result in lost business.

The objective of this project is to analyse applicant profiles and previous loan histories to understand patterns associated with loan default and support data-driven lending decisions.

## 2. Project Objectives

- Understand customer demographics and loan characteristics.
- Identify applicant attributes associated with payment difficulties.
- Compare defaulters and non-defaulters.
- Analyse the relationship between previous loan history and current default.
- Validate selected observations using statistical hypothesis tests.
- Recommend practical improvements to credit-risk assessment.

> This project focuses on analytics and statistical testing. It does not build a production-ready loan-default prediction model. Observed relationships should not be interpreted as proof of causation.

## 3. Dataset Description

The case study defines three CSV datasets:

| Dataset | Description |
|---|---|
| `credit_risk_applicants.csv` | Current loan applicants, including demographic, financial, employment and credit-score information |
| `credit_risk_previous_loans.csv` | Previous loan applications and contract status for the same customers |
| `credit_risk_metadata.csv` | Data dictionary describing the variables |

### Important columns

**Applicant data**

- `SK_ID_CURR` – customer identifier and join key.
- `TARGET` – `1` indicates payment difficulties; `0` indicates repayment on time.
- `CODE_GENDER` – applicant gender.
- `DAYS_BIRTH` – age represented in negative days.
- `DAYS_EMPLOYED` – employment duration represented in days.
- `AMT_INCOME_TOTAL` – applicant income.
- `AMT_CREDIT` – requested credit amount.
- `AMT_ANNUITY` – loan annuity.
- `NAME_EDUCATION_TYPE`, `NAME_FAMILY_STATUS` – applicant characteristics.
- `OCCUPATION_TYPE`, `NAME_HOUSING_TYPE` – occupation and housing information.
- `EXT_SOURCE_1`, `EXT_SOURCE_2`, `EXT_SOURCE_3` – external credit-score indicators.

**Previous loan data**

- `SK_ID_CURR` – customer identifier.
- `NAME_CONTRACT_STATUS` – previous application status.
- `AMT_CREDIT`, `AMT_APPLICATION` – previous credit and applied amounts.
- `AMT_DOWN_PAYMENT` – down payment.
- `CNT_PAYMENT` – number of instalments.
- `NAME_CASH_LOAN_PURPOSE` – loan purpose.
- `DAYS_DECISION` – time since the previous application decision.

## 4. Databricks Environment and Data Access

The notebooks are designed to run in a Databricks workspace. The project uses the following Volume path for raw input data:

```text
/Volumes/eda_consumer_credit_risk/data/raw/
```

Place the three CSV files in this directory and confirm that the filenames match the paths used in the notebooks.

The project uses Databricks notebooks for Python-based analysis and a separate notebook for SQL-based analysis. The SQL notebook uses Databricks-specific functionality such as `read_files()` and temporary views.

**Before running:** Ensure that the catalog, schema, Volume and permissions exist in your Databricks workspace. If your workspace uses a different catalog or Volume path, update the paths in the notebooks.

## 5. Project Workflow

### Step 1 – Data Understanding

- Read the applicant, previous-loan and metadata CSV files.
- Inspect dataset dimensions, columns and data types.
- Review sample records and descriptive statistics.
- Examine target distribution and missing values.
- Identify unusual or invalid values.

### Step 2 – Data Cleaning and Preparation

The main analysis includes these preparation steps:

| Column / Feature | Treatment |
|---|---|
| `DAYS_EMPLOYED` | Replaced the placeholder value `365243` with missing (`NaN`) |
| `DAYS_BIRTH` | Converted negative days into age in years (`AGE_YEARS`) |
| `DAYS_EMPLOYED` | Converted valid negative day values into employment years (`YEARS_EMPLOYED`) |
| `CODE_GENDER` | Replaced the invalid `XNA` category with missing values |
| `AMT_INCOME_TOTAL` | Created `INCOME_CAPPED` by capping values at the 99th percentile for visual analysis |

### Step 3 – Exploratory Data Analysis

**Univariate analysis**
- Income distribution
- Credit amount distribution
- Annuity distribution
- Applicant age
- Education categories

**Bivariate analysis**
- Default rate by gender and education
- Default rate by age groups
- Income and credit amount comparisons
- Occupation and housing categories
- External credit scores

**Multivariate and correlation analysis**
- Relationships between income, credit amount and default.
- Relationships between age, occupation and default.
- Correlations between numerical variables and the target.

### Step 4 – Previous Loan History Analysis

The previous-loan data is connected to applicant data using `SK_ID_CURR`.

The analysis creates customer-level features including:

- `PREV_REFUSED` – indicates whether a customer had at least one previous refused application.
- `PREV_COUNT` – number of previous loan applications.

These features help compare current default rates across previous application-history groups.

### Step 5 – Statistical Hypothesis Testing

The analysis uses a significance level of **0.05**.

| Business question | Statistical test |
|---|---|
| Do defaulters and non-defaulters have different average incomes? | Welch's two-sample t-test |
| Is default associated with gender? | Chi-square test of independence |
| Is default associated with education? | Chi-square test of independence |
| Do customers with a previous rejection have a different default rate? | Two-proportion z-test |
| Is the observed default rate higher than the assumed benchmark? | One-proportion z-test |
| Does average income differ across education groups? | One-way ANOVA (F-test) |

Each test should be interpreted using its hypotheses, assumptions, test statistic, p-value and business conclusion.

**Benchmark note:** The notebook uses 6% as an assumed industry default-rate benchmark. The problem statement does not provide an industry benchmark, so 6% should not be presented as a verified industry statistic.

## 6. Key Findings

The notebooks report the following observed patterns:

| Area | Observation |
|---|---|
| Overall default rate | Approximately **8.07%** |
| Gender | Male applicants show a higher observed default rate than female applicants (**10.14% vs 7.00%**) |
| Education | Lower secondary applicants show approximately **10.93%**, compared with **1.83%** for academic degree applicants |
| Age | Observed default rate is approximately **11.44%** for applicants in their 20s and **4.92%** for applicants in their 60s |
| Occupation | Drivers, security staff and laborers appear among higher-default occupation groups in the SQL analysis |
| External scores | Lower external credit scores are associated with higher observed default rates |
| Previous rejection | Applicants with a previous refusal show approximately **10.32%** default compared with **6.98%** for those without a previous refusal |
| Income | The notebook's t-test does not identify income alone as a clear default indicator |
| Benchmark comparison | The observed 8.07% default rate is above the assumed 6% benchmark |

These are descriptive observations from the project analysis. Statistical significance, sample sizes and test assumptions should be considered before drawing business conclusions.

## 7. Business Recommendations

1. **Consider external credit scores:** Include external score indicators as important inputs in credit-risk assessment.
2. **Review previous loan history:** Give additional attention to applicants with previous rejected applications; do not automatically reject them based on this factor alone.
3. **Assess repayment affordability:** Consider requested credit and instalment obligations relative to applicant income.
4. **Consider employment stability:** Review employment history as one part of a broader applicant assessment.
5. **Monitor customer segments:** Use differences across age, education, occupation and housing groups to guide further investigation.
6. **Avoid single-variable decisions:** Combine multiple relevant indicators and balance default risk against the risk of rejecting creditworthy applicants.

## 8. Databricks SQL Analysis

The SQL notebook explores credit-risk questions using Databricks SQL. It includes:

- Loading CSV files with `read_files()`.
- Creating temporary views.
- Aggregating applicant and previous-loan information.
- Calculating default rates by customer segment.
- Joining applicant and previous-loan data.
- Using `GROUP BY`, `CASE WHEN`, `COUNT`, `SUM`, `AVG`, `MAX` and conditional aggregation.

This provides a SQL-based view of the same business problem alongside the Python EDA.

## 9. Repository Structure

```text
EDA-Credit_Risk/
│
├── credit_risk_applicant_data.ipynb
├── data_explore.ipynb
├── eda_analysis.ipynb
├── eda_credit_risk_sql.ipynb
└── README.md
```

## 10. How to Run in Databricks

1. Open your Databricks workspace.
2. Confirm that the catalog `eda_consumer_credit_risk`, schema `data` and Volume `raw` are available, or update the notebook paths to your own Volume.
3. Upload the three CSV datasets to:

   ```text
   /Volumes/eda_consumer_credit_risk/data/raw/
   ```

4. Import the project notebooks into your Databricks workspace.
5. Open and run the notebooks in this order:

   | Order | Notebook | Purpose |
   |---|---|---|
   | 1 | `credit_risk_applicant_data.ipynb` | Applicant data inspection |
   | 2 | `data_explore.ipynb` | Dataset exploration and data quality checks |
   | 3 | `eda_analysis.ipynb` | Main EDA and hypothesis testing |
   | 4 | `eda_credit_risk_sql.ipynb` | SQL-based credit-risk analysis |

6. Verify the input paths and execute the notebook cells.

> The SQL notebook uses Databricks-specific SQL functionality and should be run in a compatible Databricks environment.

## 11. Limitations

- The project focuses on EDA and hypothesis testing, not production model development.
- Correlation and statistical association do not prove causation.
- The 6% benchmark is an assumption for analysis, not a verified industry figure.
- Missing values, outliers and data transformations may influence results.
- Findings should be validated before being used in actual lending or credit approval decisions.

## 12. Tools and Technologies

- **Databricks** – cloud notebook and analytics platform.
- **Python** – data analysis.
- **Pandas and NumPy** – data manipulation and numerical operations.
- **Matplotlib** – data visualization.
- **SciPy** – statistical testing.
- **Databricks SQL** – querying and aggregating data.
- **Jupyter Notebooks** – analysis documentation and workflow.

## Author

**Sourabh Suresh Patil**

- GitHub: [Er-Sourabh-Patil](https://github.com/Er-Sourabh-Patil)
- Portfolio: [er-sourabh-patil.github.io/portfolio](https://er-sourabh-patil.github.io/portfolio/)

---

If you find this project useful, feel free to explore the notebooks and share your feedback.

