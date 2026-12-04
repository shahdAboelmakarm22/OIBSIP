# 📈 EDA on Retail Sales Data
**Oasis Infobyte SIP: Data Analytics · Level 1 · Task 1**

## Objective
Run an Exploratory Data Analysis (EDA) on a retail sales dataset to find sales patterns and customer behaviour trends, then turn them into business recommendations.

## Dataset
[Retail Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset): 1,000 transactions (Jan 2023 – Jan 2024) with date, customer ID, gender, age, product category, quantity, unit price and total amount. A copy is in `data/`.

## Tech Stack
Python · pandas · NumPy · matplotlib · seaborn · Jupyter Notebook

## What's Inside
| Step | Details |
|---|---|
| Initial inspection | shape, dtypes, null & duplicate checks, date conversion |
| Descriptive statistics | mean, median, mode, std, min, max for all numeric columns |
| Time series | monthly & quarterly revenue line charts, monthly revenue by category |
| Demographics | gender breakdown, age-group distribution, average spend by age & gender |
| Product analysis | top 10 best-selling products, revenue by category, age × category heatmap |
| Correlation | heatmap of numerical variables |
| Extra insight | Pareto / revenue-concentration curve + revenue by weekday |
| Conclusion | 4 actionable business recommendations |

## Key Findings
- **Price tier drives revenue:** Price per Unit correlates **0.85** with Total Amount, while Quantity correlates only 0.37.
- **20% of transactions (≥ $1,000) produce ~63% of revenue.**
- **May** is the best month and **September** the weakest. **Q3** is the low quarter.
- **Younger customers spend more per order** (18-25: ≈ $500 vs 56-64: ≈ $412). Category preference shifts from Beauty (18-25) to Clothing (26-35) to Electronics (36+).

## Recommendations
1. VIP / loyalty programme and bundles for high-value (≥ $1,000) orders
2. Targeted late-summer campaign to soften the Q3 dip
3. Age-personalised category marketing
4. Mid-week (Thursday) promotions; extra Saturday staffing

## Screenshots
| | |
|---|---|
| ![Sales trends](images/02_sales_trends.png) | ![Demographics](images/04_demographics.png) |
| ![Products](images/05_products.png) | ![Pareto](images/08_pareto_weekday.png) |

## How to Run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook EDA_Retail_Sales.ipynb
```
