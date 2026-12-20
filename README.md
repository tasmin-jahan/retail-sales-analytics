
# Retail Sales Analytics

A retail business intelligence project using real-world transactional data to analyze sales performance, market contribution, product trends, and unusual trading patterns through statistical analysis and machine learning.

## Features

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Sales KPI calculation
- Monthly sales and growth analysis
- Geographic sales distribution
- Product performance analysis
- Multidimensional sales aggregation
- Isolation Forest anomaly detection

## Results

| Metric | Value |
|---|---:|
| Original transaction records | 541,909 |
| Processed transaction records | 500,045 |
| Gross sales | £10.00M |
| Distinct invoices | 19,141 |
| Average invoice value | £522.66 |
| Highest monthly sales | £1.50M |
| UK sales contribution | 84.1% |
| Unusual trading days flagged | 12/78 |

## Dataset

[UCI Online Retail Dataset](https://doi.org/10.24432/C5BW33)

The dataset contains historical transactions from a UK-based online retailer. The analysis covers December 2010 through November 2011.

## Tech Stack

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Getting Started

Install dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl jupyter
```

Launch the notebook:

```bash
jupyter notebook Retail_Sales_Performance_Analysis.ipynb
```

The dataset is downloaded automatically when the notebook is executed.

## Limitations

The results represent one retailer over a single annual cycle. Anomaly detection identifies unusual trading patterns for investigation rather than confirmed errors or fraudulent transactions.

## Dataset Reference

Chen, D. (2015). Online Retail [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

## Author

Tasmin Jahan
