
# 🧠 Exploratory Data Analysis (EDA) on Retail Sales Data

## 📋 Project Overview
This project performs an **Exploratory Data Analysis (EDA)** on a retail sales dataset to uncover patterns, trends, and business insights that can help drive data-driven decisions.  
The analysis focuses on understanding **sales performance**, **customer behavior**, and **product trends** over time.

---

## 🎯 Objectives
- Perform data cleaning and transformation on raw retail data  
- Generate descriptive statistics (mean, median, std, etc.)  
- Explore sales trends over time using time-series analysis  
- Analyze customer segments and top-performing products  
- Visualize patterns using bar charts, line plots, and heatmaps  
- Provide actionable business recommendations based on insights  

---

## 🧰 Tools & Libraries Used
- **Python**  
- **pandas**, **numpy** → Data manipulation and aggregation  
- **matplotlib**, **seaborn** → Data visualization  
- **statsmodels** → Time series decomposition (optional)  
- **Jupyter Notebook / Google Colab** → Analysis environment  

---

## 📂 Dataset Description
The dataset contains retail sales transactions with attributes such as:
| Column | Description |
|--------|--------------|
| Invoice ID | Unique identifier for each transaction |
| Date | Date of purchase |
| Product | Product name |
| Category | Product category |
| Quantity | Quantity sold |
| Unit Price | Price per unit |
| Sales | Total sales amount |
| Discount | Discount applied |
| Profit | Profit per transaction |
| Customer ID | Unique customer identifier |
| Region | Sales region |

*(You can update this table based on your actual dataset columns.)*

---

## 🔍 Analysis Workflow

### 1️⃣ Data Loading and Cleaning
- Loaded dataset using pandas and inspected missing values, duplicates, and outliers  
- Standardized column names and converted date columns to datetime format  
- Created derived columns like **month**, **year**, and **day of week** for time analysis  

### 2️⃣ Descriptive Statistics
- Computed basic metrics such as mean, median, and standard deviation for numeric columns  
- Identified top products and regions by total sales and profit  

### 3️⃣ Time Series Analysis
- Aggregated sales by **month** and **year**  
- Visualized monthly sales trends using line plots  
- Conducted seasonal decomposition to observe trends and seasonality  

### 4️⃣ Customer and Product Analysis
- Performed RFM (Recency, Frequency, Monetary) analysis to identify high-value customers  
- Determined top-selling products and product categories  
- Applied Pareto (80/20) principle to find revenue-contributing products  

### 5️⃣ Visualization
- **Bar Charts** → Top products, categories, and regions  
- **Line Plots** → Monthly and seasonal sales trends  
- **Heatmaps** → Correlation between sales, discount, and profit  
- **Scatter Plots** → Relationship between discount and profit  

---

## 📈 Sample Insights
- Sales show seasonal spikes during **festive months (October–December)**  
- **Top 20% of products contribute nearly 70% of total revenue**  
- High discounts (>25%) tend to reduce profit margins significantly  
- **Region A** shows consistently higher sales, while **Region B** lags — needs targeted promotions  

*(Replace the placeholders with actual insights from your analysis.)*

---

## 💡 Recommendations
- Optimize **inventory** for high-demand months and top-selling products  
- Adjust **discount strategies** to protect profit margins  
- Focus **marketing campaigns** on top-performing regions and customer segments  
- Implement **loyalty programs** for high-frequency customers  

---

## 📊 Example Visuals
You can include images from your analysis here, for example:
```
![Monthly Sales Trend](images/monthly_sales_trend.png)
![Top Products by Sales](images/top_products_sales.png)
![Correlation Heatmap](images/correlation_heatmap.png)
```

---

## 🏁 Outcome
This project demonstrates the ability to perform end-to-end data cleaning, exploratory analysis, and visualization to extract **business insights** from retail data.  
It showcases analytical thinking, data storytelling, and proficiency with Python’s data science libraries.

---

## 🏷️ Keywords
`EDA`, `Retail Analytics`, `pandas`, `matplotlib`, `seaborn`, `Data Visualization`, `Python`, `Business Insights`, `Time Series`, `Customer Analysis`

---

## 👨‍💻 Author
**Aryan Singh**  
*Data Analyst | Data Science Enthusiast*  
📧 [Your Email] | 🌐 [Your LinkedIn/GitHub links]

---
