# Automatidata – NYC Taxi Fare Analysis

## Project Overview

This project was completed as part of the **Google Advanced Data Analytics Professional Certificate – Course 3: The Power of Statistics**.

The objective was to analyse New York City Taxi & Limousine Commission (NYC TLC) trip data and investigate whether average taxi fare amounts differ between customers paying by credit card and cash.

The project applies Exploratory Data Analysis (EDA), descriptive statistics, hypothesis testing, and business analysis using Python.

## Business Objective

Determine whether there is a statistically significant difference in average taxi fare amounts between credit card and cash transactions.

## Tools & Technologies

- Python
- Pandas
- NumPy
- SciPy
- Jupyter Notebook
- Statistical Analysis
- Exploratory Data Analysis (EDA)
- Hypothesis Testing
- A/B Testing

## Project Workflow

1. **Data Loading:** Imported and explored the NYC taxi dataset using Pandas.
2. **Exploratory Data Analysis:** Examined descriptive statistics and fare distributions.
3. **Group Comparison:** Compared average fares for credit card and cash transactions.
4. **Hypothesis Testing:** Performed an independent two-sample t-test using SciPy.
5. **Business Insights:** Interpreted the results and developed recommendations.

## Hypothesis Testing

**Null Hypothesis (H₀):** There is no difference in average fare amounts between credit card and cash customers.

**Alternative Hypothesis (H₁):** There is a difference in average fare amounts between credit card and cash customers.

**Significance Level:** 0.05

### Statistical Results

| Metric | Result |
|---|---:|
| Credit Card Average Fare | $13.43 |
| Cash Average Fare | $12.21 |
| Average Fare Difference | $1.22 |
| T-statistic | 6.8668 |
| P-value | 6.797 × 10⁻¹² |

### Conclusion

The null hypothesis was rejected because the p-value was significantly lower than the 0.05 significance level.

The analysis found a statistically significant difference in average fare amounts between credit card and cash transactions. Credit card customers had a higher average fare in the sample.

## Key Business Insights

- Credit card transactions had a higher average fare than cash transactions.
- The observed average fare difference was approximately $1.22 per trip.
- Convenient cashless payment options could be worth investigating as a business strategy.

## Important Assumption

For this educational A/B testing exercise, customers were assumed to have been randomly assigned to credit card and cash payment groups. In real-world taxi operations, customers generally choose their own payment method.

## Repository Contents

- `Activity_Course 4 Automatidata project lab.ipynb` – Python analysis and hypothesis testing.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project documentation.

## Key Learning Outcomes

- Applied descriptive statistics to real-world data.
- Performed EDA using Pandas.
- Formulated null and alternative hypotheses.
- Conducted independent two-sample t-tests using SciPy.
- Interpreted statistical significance.
- Converted analytical findings into business insights.

## Author

**Shubham Katre**

GitHub: [shubhamuol](https://github.com/shubhamuol)

**Project:** Google Advanced Data Analytics Professional Certificate – Coursera
