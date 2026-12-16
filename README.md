
# Automatidata – NYC Taxi Fare Analysis

## Project Overview

This project was completed as part of the **Google Advanced Data Analytics Professional Certificate – Course 3: The Power of Statistics**.

The objective is to analyse New York City Taxi & Limousine Commission (NYC TLC) trip data and investigate whether average taxi fare amounts differ between customers paying by credit card and cash.

The project applies Python, Exploratory Data Analysis (EDA), descriptive statistics, hypothesis testing and business analysis.

## Business Objective

Determine whether there is a statistically significant difference in average taxi fare amounts between credit card and cash transactions.

## Dataset

- Dataset: NYC Yellow Taxi Trip Data
- Year: 2017
- Original records: 22,699
- Analysis records: 22,532
- Analysis focus: Credit card and cash transactions

## Tools & Technologies

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Statistical Analysis
- Exploratory Data Analysis (EDA)
- Hypothesis Testing

## Project Workflow

1. Data loading and inspection
2. Data quality checks
3. Exploratory Data Analysis
4. Descriptive statistical analysis
5. Payment method distribution analysis
6. Fare distribution and outlier investigation
7. Hypothesis testing using Welch's independent samples t-test
8. Confidence interval calculation
9. Sensitivity analysis
10. Business recommendations

## Key Findings

| Metric | Credit Card | Cash |
|---|---:|---:|
| Average Fare | $13.43 | $12.21 |
| Median Fare | $9.50 | $9.00 |
| Transactions | 15,265 | 7,267 |

- Average fare difference: $1.22
- T-statistic: 6.8668
- P-value: 6.80 × 10⁻¹²
- Significance level: 0.05

## Hypothesis Testing

**Null Hypothesis (H0):** There is no statistically significant difference in average fare amounts between credit card and cash transactions.

**Alternative Hypothesis (H1):** There is a statistically significant difference in average fare amounts between credit card and cash transactions.

The Welch's independent samples t-test produced a p-value significantly below 0.05.

Therefore, the null hypothesis was rejected.

The results indicate a statistically significant difference in average fare amounts between the two payment groups.

## Sensitivity Analysis

A sensitivity analysis was conducted after excluding four records with zero or negative fare amounts.

The results remained consistent:

- Credit card average: $13.43
- Cash average: $12.22
- P-value: 6.57 × 10⁻¹²

This supports the robustness of the statistical findings to this cleaning decision.

## Business Recommendations

1. Investigate customer payment preferences and transaction patterns.
2. Examine whether trip distance and journey characteristics explain fare differences.
3. Monitor payment method trends to understand customer behaviour.
4. Explore additional factors influencing taxi fare amounts.

**Note:** The analysis identifies an association between payment method and fare amounts; it does not establish causation.

## Project Structure

```text
automatidata-nyc-taxi-fare-analysis/
│
├── Automatidata_NYC_Taxi_Fare_Analysis.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Download the NYC Yellow Taxi dataset.
4. Update the dataset file path in the notebook.
5. Open and run the Jupyter Notebook.

## Author

**Shubham Katre**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

[GitHub Profile](https://github.com/shubhamuol)
