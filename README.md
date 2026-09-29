# EDA on Retail Sales Data

End-to-end exploratory data analysis on a retail sales dataset — data cleaning, trend analysis, customer/product breakdowns, and visualization.

## Workflow

All analysis lives in `EDA_on_Retail_Sales_Data.ipynb`:

1. **Cleaning** — standardized column names, parsed dates, handled missing values & duplicates, derived year / month / day-of-week
2. **Descriptive stats** — distributions and modes across numeric and categorical columns
3. **Time series** — monthly sales trend + seasonal decomposition (statsmodels)
4. **Customer & product** — top products and regions by sales
5. **Visualization** — correlation heatmap, discount-vs-profit scatter, bar/line charts

## Tech

Python · pandas · numpy · matplotlib · seaborn · statsmodels (runs in Google Colab)

## How to run

Open the notebook in Colab, upload a retail-sales CSV when prompted, then run all cells.

## Note

The dataset is uploaded at runtime (not committed), so the notebook adapts to the columns in whatever CSV you provide. Example insights in the notebook are illustrative — plug in your own data for real findings.

## Author

**Aaryan Singh** — Data Analyst (SQL • Python • Power BI • Excel), Mumbai
💼 [LinkedIn](https://www.linkedin.com/in/aaryansingh-de) · 💻 [GitHub](https://github.com/Aryan787913)
