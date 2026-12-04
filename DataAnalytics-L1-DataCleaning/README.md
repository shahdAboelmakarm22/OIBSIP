# 🧹 Data Cleaning: Dirty Café Sales
**Oasis Infobyte SIP: Data Analytics · Level 1 · Task 3**

## Objective
Take a deliberately messy dataset and turn it, step by step, into a clean dataset ready for analysis, with every decision documented.

## Dataset
[Cafe Sales: Dirty Data for Cleaning Training (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training): 10,000 café transactions from 2023 containing missing values, `ERROR`/`UNKNOWN` placeholders, numbers stored as text and invalid dates. Raw file: `data/dirty_cafe_sales.csv`.

## Tech Stack
Python · pandas · NumPy · matplotlib · seaborn · Jupyter Notebook

## Cleaning Pipeline
| Step | What was done |
|---|---|
| **Data quality report** | nulls + placeholders per column, duplicates, dtype issues, value ranges |
| **Standardisation** | snake_case column names, trimmed/normalised text, `ERROR`/`UNKNOWN` → NaN |
| **Missing data** | price recovered from the menu; quantity/total/price derived from `total = qty × price`; item recovered from unique prices; `"Unknown"` for payment/location (mode imputation rejected, since it would make Digital Wallet look like 55% instead of 34%); rows deleted only when value or date was unrecoverable |
| **Duplicates** | 0 exact or ID duplicates; same-content rows with different IDs kept (normal repeat orders) |
| **Outliers** | IQR + Z-score. 259 IQR flags at £25 are all valid 5 × Salad orders, so they were **retained** |
| **Data types** | ID → string, quantity → int, money → float, date → datetime, text → category |
| **Validation** | assertions: no nulls, `total == qty × price` for every row, unique IDs, dates within 2023 |

## Before vs. After
| Metric | Before | After |
|---|---|---|
| Rows | 10,000 | 9,514 |
| Missing values (nulls + placeholders) | 10,082 | **0** |
| Duplicate rows | 0 | 0 |
| Columns with correct dtype | 0 / 8 | **8 / 8** |

## Screenshots
| | |
|---|---|
| ![Quality report](images/01_quality_report.png) | ![Mode vs Unknown](images/02_mode_vs_unknown.png) |
| ![Outliers](images/03_outliers_boxplots.png) | ![Before vs after](images/04_before_after.png) |

## Output
`cleaned_cafe_sales.csv`: the cleaned, validated dataset.

## How to Run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Data_Cleaning.ipynb
```
