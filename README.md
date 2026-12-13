# COFINFAD: Customer Analytics and Behavioral Analysis

A customer-level analysis of demographic profiles, transaction activity, product engagement, satisfaction indicators, customer value and churn-related scores, supported by an interactive Power BI report.

## Project Overview

This project examines customer and transaction data for **48,723 customers** and more than **3.1 million transactions** recorded in 2023.

The Python analysis covers data validation and preparation, exploratory analysis of customer characteristics and financial behavior, and four statistical hypotheses concerning transaction volume, transaction types, weekday and weekend activity, and the relationship between app logins and a supplied churn-probability score.

A Power BI report presents the main descriptive indicators, customer segments, transaction patterns, satisfaction measures and hypothesis-test results across seven interactive pages.

Python is used for data preparation and statistical analysis, while Power BI provides an interactive way to explore the prepared data and review the findings.

**The analysis is descriptive and associational:** it does not develop or validate a churn-prediction model and does not establish causal relationships.

## Project Objectives

- Examine the demographic and socioeconomic profile of the customer base.
- Describe transaction frequency, amounts, monetary volume, transaction types and activity over time.
- Review product ownership and indicators of digital engagement.
- Explore customer satisfaction, app feedback, support activity and missing feedback information.
- Examine the supplied churn-probability and customer-lifetime-value indicators, while documenting their measurement limitations.
- Test four predefined hypotheses using statistical procedures suited to the structure of the data.
- Present the prepared data and analytical results in an interactive Power BI report.

## Dataset Description

The analysis uses two source tables from the COFINFAD dataset.

| Source table | Observations | Columns | Description |
|---|---:|---:|---|
| `customers.csv` | 48,723 | 54 | One row per customer, including demographic information, income bracket, product ownership, engagement, satisfaction, support, churn-probability and customer-value fields. |
| `transactions.csv` | 3,159,157 | 7 | Transaction-level records containing customer ID, date, amount and transaction type, together with the other source fields in the file. |

The transaction records cover **4 January 2023 to 29 December 2023**.

The customer table contains 48,723 unique customer IDs. Every transaction is linked to an ID in the customer table, and every customer has at least one transaction in the observation period.

During preparation, the customer table is expanded for the Power BI export. The final exported tables have the following dimensions:

| Power BI export | Rows | Columns |
|---|---:|---:|
| `Customers.csv` | 48,723 | 55 |
| `Transactions.csv` | 3,159,157 | 7 |
| `Hypothesis_Results.csv` | 4 | 9 |

The data include demographic and socioeconomic attributes, banking-product indicators, transaction counts and amounts, transaction dates and types, app engagement, satisfaction and feedback fields, support indicators, a supplied churn-probability score, and customer lifetime value (CLV).

Monetary values are represented in Colombian pesos (COP), as indicated by the analysis.

The original customer and transaction CSV files are not included in this repository. They should be stored locally in the `data/` directory or in another location configured in the Notebook.

## Tools and Technologies

| Area | Tools |
|---|---|
| Programming and analysis environment | Python, Jupyter Notebook |
| Data manipulation | pandas |
| Numerical computing | NumPy |
| Data visualization | Matplotlib, Seaborn |
| Statistical analysis | SciPy, statsmodels |
| Business intelligence | Microsoft Power BI Desktop |
| Dashboard calculations | DAX (Data Analysis Expressions) |

The Python standard library is also used for file paths, combinations of variables and export operations. No machine-learning framework is used.

## Data Preparation

The Notebook reads the two CSV files, inspects their dimensions, data types and descriptive statistics, converts transaction dates to datetime values, and checks for missing or invalid dates.

It then examines missingness, categorical values, numeric ranges, customer identifiers and the relationship between the customer and transaction tables.

Several data-quality decisions affect how the results should be interpreted.

### Data Quality Checks and Preparation Decisions

| Area | Finding or issue | Treatment |
|---|---|---|
| Transaction duplicates | The audit found 102 excess exact duplicate rows, affecting 43 customers. | Retained because the source does not contain a unique transaction identifier, so these records cannot be distinguished reliably from legitimate repeated operations. |
| Customer-level transaction metrics | Source customer-level transaction metrics required validation. | `average_transaction_value` and `total_transaction_volume` were reconstructed from transaction records and merged by `customer_id`. |
| Activity measures | Some source activity fields have undocumented definitions or inconsistent customer-level assignments. | Active days, active months and averages per active day or month were calculated from transaction dates. Source fields were retained for traceability but not treated as verified measures. |
| Product count | The source `active_products` field does not consistently match the sum of product-ownership indicators. | Product count was calculated from the five product-ownership indicators. |
| Missing values | Missing values occur in complaint topics, feature requests and credit-utilization fields. | Missing values were retained and not automatically interpreted as zero or as evidence that no complaint or request existed. |
| Extreme values | Some customers have high transaction counts, amounts and total volumes. | Values were reviewed against transaction-level records and were not removed solely because they exceeded a percentile threshold. |
| Variable interpretation | Some satisfaction, engagement, churn and CLV fields have undocumented definitions or measurement periods. | These variables were used descriptively, with their limitations documented in the Notebook. |

The final customer-level analytical table contains **48,723 records and 50 variables**. Separate prepared tables are created for the Power BI report.

## Exploratory Data Analysis

The exploratory analysis is organized around customer characteristics, financial behavior, product ownership, digital engagement, satisfaction and customer-value indicators.

### Customer Profile and Segmentation

The Notebook examines age, gender, location, income bracket, occupation, education, marital status, household size, acquisition channel and customer segment.

The age field contains only six distinct values: **29, 30, 44, 45, 59 and 60**. Several categorical distributions are unusually balanced. These features may reflect the dataset's construction or sampling design; the available files do not establish their origin.

Geographic comparisons are also affected by differences in customer counts across cities.

### Transaction Activity and Financial Behavior

The analysis reviews transaction counts, amounts, monetary volume, transaction types, daily and monthly patterns, and customer-level transaction mixes.

| Transaction type | Share of transaction count | Share of monetary volume |
|---|---:|---:|
| Transfer | 45.39% | 48.52% |
| Payment | 30.72% | 32.39% |
| Withdrawal | 14.45% | 12.03% |
| Deposit | 9.44% | 7.06% |
| **Transfer + Payment** | **100%** | **100%** |

Transfers and payments account for 76.11% of transaction counts and 80.91% of monetary volume. Transaction amounts are right-skewed across all four transaction types.

Monthly transaction counts are relatively stable, while monetary volume is highest in:

| Month | Approximate transaction volume |
|---|---:|
| June | COP 1.306 trillion |
| August | COP 1.327 trillion |

With only one year of observations, these peaks are not treated as evidence of recurring seasonality.

The most frequent transaction type and the type contributing the largest monetary volume do not always coincide at customer level.

### Product Ownership and Digital Engagement

The five product indicators are used to calculate product breadth.

| Indicator | Result |
|---|---:|
| Customers with savings accounts | 78.93% |
| Customers with credit cards | 62.52% |
| Product count vs. app login frequency (Spearman's ρ) | Approximately −0.005 |
| Product count vs. feature-usage diversity (Spearman's ρ) | 0.670 |

Most customers hold two or three product types.

Product count has almost no monotonic association with app login frequency, but is positively associated with feature-usage diversity.

The measurement periods and definitions of the engagement fields are not documented, so they are not interpreted as monthly or annual rates.

### Satisfaction, Support and Feedback

The analysis reviews satisfaction fields, app-store ratings, feedback sentiment, support tickets, complaint topics and feature requests.

`app_store_rating` maps perfectly to `feedback_sentiment` in this dataset, so the two are not treated as independent indicators.

| Field | Missing observations | Share of customers |
|---|---:|---:|
| `complaint_topics` | 24,346 | 49.97% |
| `feature_requests` | 16,115 | 33.07% |
| `credit_utilization_ratio` | 18,263 | — |

The scales and construction of several satisfaction fields are not fully documented. Standard NPS categories are therefore not inferred from the supplied `nps_score`.

### Churn-Related Score and Customer Lifetime Value

The supplied `churn_probability` field is treated as a dataset-provided score. Its underlying model, target definition, prediction horizon and calibration are unknown, so it is not considered verified customer attrition.

CLV is strongly right-skewed: the top 10% of customers account for **55.75% of the supplied total CLV**.

The CLV calculation method is undocumented, so the measure is not interpreted as verified profit or revenue.

A four-group risk–value segmentation uses sample medians and is intended for descriptive comparison, not as a validated operational classification.

## Statistical Analysis and Hypothesis Testing

Four customer-level hypotheses are tested at a significance level of **α = 0.05**.

The four primary p-values are adjusted together using the **Holm procedure**. The six post-hoc comparisons for H2 are adjusted separately as a second family. The Notebook does not apply a single global correction across both families.

### Primary Hypothesis Tests

| Hypothesis | Research question | Statistical method | Sample |
|---|---|---|---:|
| H1 | Does transaction volume differ across the four income brackets? | Kruskal–Wallis H-test; epsilon-squared effect size | 48,723 |
| H2 | Do customer-level median transaction amounts differ across Deposit, Withdrawal, Payment and Transfer? | Friedman test; six paired Wilcoxon signed-rank post-hoc tests with Holm adjustment; Kendall's W | 36,346 customers with all four types |
| H3 | Do customer-level median transaction amounts differ between weekdays and weekends? | Exact two-sided Sign Test on paired customer medians | 48,259 paired customers; 48,257 non-tied pairs |
| H4 | Is app login frequency monotonically associated with the supplied churn-probability score? | Two-sided Spearman rank correlation | 48,723 |

### Hypothesis Test Results

| Hypothesis | Test statistic | Raw p-value | Holm-adjusted primary p-value | Effect size | Conclusion |
|---|---|---:|---:|---:|---|
| H1 | H = 4.2868; df = 3 | 0.2321 | 0.2321 | ε² = 0.00002641 | Not statistically significant. The null hypothesis is not rejected; the result does not establish that the group distributions are identical. |
| H2 | Q = 38.7305 | 1.979 × 10⁻⁸ | 3.959 × 10⁻⁸ | Kendall's W = 0.00035520 | Statistically significant differences were detected, but the overall effect size is negligible. |
| H3 | 29,152 positive and 19,105 negative differences | < 0.001 | < 0.001 | Sign effect size = 0.2082 | Weekday medians were higher for a larger share of customers. The test rejects the null hypothesis. |
| H4 | ρ = −0.279452 | < 0.001 | < 0.001 | Spearman's ρ = −0.279452 | A statistically significant negative association was found between app login frequency and the supplied churn-probability score. |

### H2: Post-hoc Pairwise Comparisons

For H2, the ordering of customer-level median transaction amounts was:

**Deposit > Withdrawal > Payment > Transfer**

All six pairwise comparisons remained statistically significant after their separate Holm adjustment.

| Pairwise comparison | Holm-adjusted p-value |
|---|---:|
| Deposit – Withdrawal | 0.003934 |
| Deposit – Payment | 3.215 × 10⁻¹⁶ |
| Deposit – Transfer | 8.781 × 10⁻³⁴ |
| Withdrawal – Payment | 2.172 × 10⁻¹⁰ |
| Withdrawal – Transfer | 1.251 × 10⁻²² |
| Payment – Transfer | 1.825 × 10⁻⁴ |

The very small Kendall's W is important: statistical significance does not imply a substantial difference in practical terms.

### H3: Weekday vs. Weekend Transaction Amounts

The Sign Test was performed on paired customer-level median transaction amounts.

| Indicator | Result |
|---|---:|
| Paired customers | 48,259 |
| Non-tied pairs | 48,257 |
| Positive differences | 29,152 |
| Negative differences | 19,105 |
| Positive differences among non-tied pairs | 60.41% |
| 95% confidence interval | [0.5997, 0.6085] |
| Sign effect size | 0.2082 |
| Median paired difference | COP 93,975 |
| Holm-adjusted p-value | < 0.001 |

Weekday medians were higher for a larger share of customers. This is a paired-sample difference, not a causal effect of the day of the week.

### H4: App Login Frequency and Churn-Probability Score

Spearman's rank correlation was used to examine the monotonic association between app login frequency and the supplied churn-probability score.

| Indicator | Result |
|---|---:|
| Number of customers | 48,723 |
| Spearman's ρ | −0.279452 |
| Holm-adjusted p-value | < 0.001 |

A negative association was found: higher app login frequency tends to be associated with a lower supplied churn-probability score. This does not demonstrate that app use reduces actual customer attrition.

### Statistical Interpretation

The H3 and H4 p-values are displayed as `< 0.001` because the stored floating-point results underflow to zero in the Notebook output. They should not be interpreted as mathematically exact zero probabilities.

Overall, **three of the four primary hypotheses remain statistically significant after Holm adjustment**. H1 is not significant.

All findings are limited to the available sample and the 2023 observation period. The tests establish neither causation nor predictive performance.

## Key Findings

- Transfers and payments account for **76.11% of transaction count** and **80.91% of transaction volume**.
- Monthly transaction counts are relatively stable, while monetary volume peaks in June and August. The single-year observation window does not support a seasonal interpretation.
- Product count is positively associated with feature-usage diversity (Spearman's ρ = 0.670), but has virtually no association with app login frequency (ρ approximately −0.005).
- The top 10% of customers account for **55.75% of the supplied CLV total**. The CLV calculation is undocumented and should not be equated with verified profit or revenue.
- H1 finds no statistically significant transaction-volume difference across income brackets.
- H2 detects differences between transaction types, although Kendall's W indicates a negligible overall effect.
- H3 finds higher weekday customer-level median transaction amounts for 60.41% of non-tied customers.
- H4 finds a negative association between app login frequency and the supplied churn-probability score (ρ = −0.279452). This is not evidence of a causal reduction in actual churn.

## Power BI Dashboard

The Power BI report contains **seven interactive pages**. It uses prepared customer, transaction and hypothesis-result tables exported by the Notebook.

The report includes slicers and interactive visuals for exploring customer groups, transaction periods and the supplied behavioral indicators.

| Page | Title | Purpose and main content |
|---|---|---|
| 1 | Executive Overview | High-level view of customer and transaction totals, transaction volume, average CLV, churn-probability and satisfaction indicators. Includes transaction-type composition, monthly transaction volume, customer-segment and risk–value distributions, with date, acquisition-channel and customer-segment filters. |
| 2 | Customer Profile & Segmentation | Customer demographics and segmentation. Includes age, gender, income bracket, acquisition channel, customer-segment distribution, customer age summaries, product count and customer tenure. |
| 3 | Transaction Analytics | Transaction activity over time and by day of week, transaction type and weekend/weekday status. Includes transaction counts, unique transacting customers, average transactions per customer, median and average transaction values, and total transaction volume. |
| 4 | Churn & Customer Engagement | Distribution of the supplied churn-probability score and churn quartiles, alongside app logins, feature-usage diversity, failed transactions and support-ticket indicators. Filters include customer segment, acquisition channel and churn groups. |
| 5 | Customer Value & Risk | Customer lifetime value and the four risk–value segments. Includes total, average and median CLV, high-value and high-risk customer counts and shares, and CLV contribution by segment. |
| 6 | Customer Satisfaction | Satisfaction-score and NPS-related indicators, feedback sentiment and app-store ratings. Includes average and median satisfaction, negative NPS share, customer distributions and segment/acquisition filters. |
| 7 | Statistical Findings | Summary of H1–H4, test names, raw and Holm-adjusted p-values, null-hypothesis decisions and short interpretations. |

### Power BI Measures

The report model references measures including:

- `Total Customers`
- `Total Transactions`
- `Total Transaction Volume`
- `Average Transaction Value`
- `Median Transaction Value`
- `Average Customer Lifetime Value`
- `Median Customer Lifetime Value`
- `Average Churn Probability`
- `Average App Logins`
- `Average Satisfaction Score`
- `Average NPS Score`
- `High Risk Customers`
- `High Value Customers`
- `Customer CLV Contribution Share`


These are presented as report-model measures; their individual DAX expressions are not reproduced in this documentation.

**Power BI report:** [`COFINFAD_Dashboard.pbix`](power_bi/COFINFAD_Dashboard.pbix)

## Dashboard Screenshots

The following screenshots provide an overview of all seven pages of the interactive Power BI dashboard.

### 1. Executive Overview

![Executive Overview](power_bi/screenshots/01_Executive_Overview.png)

### 2. Customer Analysis

![Customer Analysis](power_bi/screenshots/02_Customer_Analysis.png)

### 3. Transaction Analysis

![Transaction Analysis](power_bi/screenshots/03_Transaction_Analysis.png)

### 4. Customer Segmentation

![Customer Segmentation](power_bi/screenshots/04_Customer_Segmentation.png)

### 5. Customer Satisfaction

![Customer Satisfaction](power_bi/screenshots/05_Customer_Satisfaction.png)

### 6. Churn Analysis

![Churn Analysis](power_bi/screenshots/06_Churn_Analysis.png)

### 7. Final Insights

![Final Insights](power_bi/screenshots/07_Final_Insights.png)

## Repository Structure

The public GitHub repository contains the Notebook, Power BI report, dashboard screenshots, dependency list and this documentation.

```text
COFINFAD-Customer-Analytics/
│
├── README.md
│
├── notebooks/
│   └── COFINFAD_Analysis.ipynb
│
├── power_bi/
│   ├── COFINFAD_Dashboard.pbix
│   │
│   └── screenshots/Ы
│       ├── 01_Executive_Overview.png
│       ├── 02_Customer_Analysis.png
│       ├── 03_Transaction_Analysis.png
│       ├── 04_Customer_Segmentation.png
│       ├── 05_Customer_Satisfaction.png
│       ├── 06_Churn_Analysis.png
│       └── 07_Final_Insights.png
│
└── requirements.txt
```

The following directories are used locally but are not included in the public repository:

| Local directory | Contents | Purpose |
|---|---|---|
| `data/` | `customers.csv`, `transactions.csv` | Original source data used as Notebook input. |
| `powerbi_export/` | `Customers.csv`, `Transactions.csv`, `Hypothesis_Results.csv` | Prepared tables generated by the Notebook for Power BI. |

The original customer and transaction CSV files are not committed to the repository. The `powerbi_export/` directory is generated when the final export cell in the Notebook is run.

## How to Run the Project

### Requirements

- Python environment.
- Jupyter Notebook or JupyterLab.
- The Python packages listed in `requirements.txt`.
- Microsoft Power BI Desktop to open the `.pbix` report.

### Install Dependencies

Clone or download the repository and install the required packages:

```bash
pip install -r requirements.txt
```

### Run the Python Analysis

1. Obtain the original `customers.csv` and `transactions.csv` files from the dataset provider.
2. Place both files in the local `data/` directory, or change `DATA_DIR` in the first data-loading section of the Notebook to the directory containing the files.
3. Open the repository directory in a terminal.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/COFINFAD_Analysis.ipynb`.
6. Run the cells in order.

The Notebook validates the input files, prepares the analytical tables, performs the exploratory and statistical analyses, and exports the Power BI tables to `powerbi_export/`.

The default input paths are:

```text
data/customers.csv
data/transactions.csv
```

### Open the Power BI Report

Open `power_bi/COFINFAD_Dashboard.pbix` in Microsoft Power BI Desktop.

The report contains the seven pages described above. If you intend to refresh it using newly generated CSV exports, check the report's data-source settings and update the paths to the corresponding files in `powerbi_export/` as required by your local setup.

## Data Source and License

The source dataset used in this project is **COFINFAD: Colombian Fintech Financial Analytics Dataset**, published on Mendeley Data on **6 June 2025 (Version 1)**.

### Dataset Citation

Muñoz Guerrero, L. E., Ceballos, Y. F., & Trejos Rojas, L. D. (2025). *COFINFAD: Colombian Fintech Financial Analytics Dataset* (Version 1). Mendeley Data.

https://doi.org/10.17632/mhb4zn3258.1

**Dataset license: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).**

This license permits sharing and adaptation of the dataset, including for commercial purposes, provided that appropriate credit is given, a link to the license is supplied, and changes are indicated. The dataset record and its license are available on [Mendeley Data](https://data.mendeley.com/datasets/mhb4zn3258/1).

The original customer and transaction CSV files are not included in this repository. The analysis uses prepared and derived variables based on the source dataset. Any redistribution of the original data or adapted dataset should retain the required attribution and comply with the CC BY 4.0 terms.

The CC BY 4.0 license applies to the dataset as identified in its Mendeley Data record. It does **not** automatically determine the license for the original Python Notebook, Power BI report, DAX measures, or other project materials created for this analysis. No separate license is currently specified for these project materials.