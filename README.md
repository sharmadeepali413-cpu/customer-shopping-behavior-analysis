# 🛍️ Customer Shopping Behavior Analysis – Python, SQL & Power BI

A complete **end-to-end data analytics project** built with **Python, MySQL and Power BI**. It covers data cleaning and exploration in Python, data loading into MySQL, **20 real-world SQL business questions** on revenue, customers, discounts and products, and a **two-page Power BI dashboard** connected directly to the MySQL database.

![Dashboard overview](Dashboard.png)

---

## 📌 Project Overview

This project shows how a retail business can understand its customers. I cleaned the shopping data in Python, stored it in a MySQL database, wrote SQL queries to answer business questions, and built a Power BI dashboard that anyone can use to explore the results.

**Goal:** Practice the complete analytics workflow (Python → SQL → Power BI) and find which customers, products and seasons bring the most revenue, and whether discounts and subscriptions change how much customers spend.

### Workflow

```
Raw CSV (3,900 rows)
      │
      ▼
Python  →  clean + explore (Pandas, Matplotlib, Seaborn)
      │
      ▼
MySQL   →  database `customer_behavior`, table `customer`
      │
      ├──►  20 SQL business queries
      │
      ▼
Power BI →  connects to MySQL → 2-page dashboard
```

---

## 🛠️ Tools & Technologies

| Tool | Use |
|------|-----|
| Python (Pandas, NumPy) | Data loading, cleaning, missing values, new columns |
| Matplotlib & Seaborn | 10 charts for exploratory data analysis |
| SQLAlchemy & PyMySQL | Loading the cleaned data from Python into MySQL |
| MySQL / MySQL Workbench | Database creation & 20 SQL queries |
| Power BI Desktop | Dashboard, DAX measures, slicers |
| Jupyter Notebook & GitHub | Analysis notebook & version control |

---

## 🗂️ Dataset

**Source:** Customer Shopping Behavior dataset (Kaggle)

**Database name:** `customer_behavior`  |  **Table:** `customer`

| Item | Detail |
|------|--------|
| Rows | 3,900 (one purchase per row) |
| Columns | 18 |
| Missing values | 37 in `Review Rating` (filled in Python) |

### Columns

| Group | Columns |
|-------|---------|
| Customer | Customer ID, Age, Gender, Location, Subscription Status |
| Purchase | Item Purchased, Category, Purchase Amount (USD), Size, Color, Season |
| Behavior | Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method |

> ⚠️ This is a **practice dataset** from Kaggle. It does not belong to any real company or person.

---

## 📁 Repository Structure

```
customer-shopping-behavior-analysis/
│
├── README.md
├── data/
│   └── customer_shopping_behavior.csv      # raw dataset
├── python/
│   └── Customer_Shopping_Behavior.ipynb    # cleaning, charts, load into MySQL
├── sql/
│   └── Customer_Behavior_Analysis.sql      # 20 business queries
├── powerbi/
│   └── Customer_Behavior_Dashboard.pbix    # 2-page dashboard
├── docs/
│   └── Customer_Shopping_Behavior_Project_Documentation.pdf
└── images/                                 # dashboard screenshots & charts
```

---

## ▶️ How to Run This Project

1. Install **Python 3.9+**, **MySQL Server 8.0+**, **MySQL Workbench**, **Power BI Desktop** and **Jupyter Notebook**.
2. Install the Python libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy pymysql jupyter
   ```
3. In MySQL Workbench, create the database:
   ```sql
   CREATE DATABASE IF NOT EXISTS customer_behavior;
   ```
4. Open `python/Customer_Shopping_Behavior.ipynb` and run it from top to bottom. Enter your own MySQL password when asked (it is never saved in the code). The notebook cleans the data and creates the `customer` table.
5. Open `sql/Customer_Behavior_Analysis.sql` in MySQL Workbench and run the queries one by one (skip the `create database` line if the database already exists).
6. Open `powerbi/Customer_Behavior_Dashboard.pbix` in Power BI Desktop. If asked, point the MySQL connection to your server (`localhost:3306`, database `customer_behavior`) and click **Refresh**.

---

## 🐍 Python – Data Cleaning & Exploration

- Checked the data with `info()`, `describe()` and `isnull().sum()`.
- Filled the **37 missing Review Ratings** with the **median rating of the same category**.
- Renamed all columns to lowercase with underscores (for example, `Review Rating` → `review_rating`).
- Created **`age_group`** (4 equal-size groups: Young_Adult, Adult, Middle_aged, Senior) and **`purchase_frequency_days`**.
- Checked that `promo_code_used` repeats `discount_applied` and dropped it.
- Loaded the cleaned data into MySQL with SQLAlchemy and PyMySQL.

### 📊 Charts

| | |
|---|---|
| ![Age distribution](images/chart-01-age-distribution.png) | ![Revenue by category](images/chart-02-revenue-by-category.png) |
| ![Gender share](images/chart-03-gender-share.png) | ![Revenue by age group](images/chart-04-revenue-by-age-group.png) |
| ![Top 10 products](images/chart-05-top-10-products.png) | ![Rating by category](images/chart-06-rating-by-category.png) |
| ![Category and season heatmap](images/chart-07-category-season-heatmap.png) | ![Payment methods](images/chart-08-payment-methods.png) |
| ![Discount vs spend](images/chart-09-discount-vs-spend.png) | ![Revenue by season](images/chart-10-revenue-by-season.png) |

---

## ❓ SQL Business Questions Solved (20)

### 💰 Revenue & Sales
1. Compare total revenue of male and female customers
2. Revenue by age group
3. Revenue by category and its share of total revenue
4. Top 10 products by revenue
5. Revenue by season
6. Top 5 locations by revenue
7. Revenue by payment method

### 👥 Customers & Segments
8. Classify customers as New (1–5), Returning (6–20) or Loyal (21+) based on previous purchases
9. Compare subscription status of customers with more than 5 previous purchases
10. Average spend by purchase frequency

### 🏷️ Discounts & Subscriptions
11. How many discount users spent at or above the overall average purchase?
12. Top 10 of those customers by spend
13. Top 5 products by percentage of purchases made with a discount
14. Discount vs no discount: average spend and number of orders
15. Subscribers vs non-subscribers: customers, average spend and total revenue

### 📦 Products & Ratings
16. Top 5 products by average review rating
17. Top 3 most purchased products in each category
18. Average rating and revenue by category
19. Top-selling product (by revenue) in each season

### 🚚 Shipping
20. Average purchase amount for every shipping type

---

## 💡 SQL Concepts Used

- `GROUP BY` and aggregate functions (`SUM`, `AVG`, `COUNT`, `ROUND`)
- Subqueries
- `CASE` statements
- CTEs (`WITH`)
- Window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`)
- `ORDER BY` with tie-breakers, `LIMIT`

**Example – customer segments with a CTE:**

```sql
WITH customer_type AS (
    SELECT customer_id, previous_purchases,
           CASE
               WHEN previous_purchases BETWEEN 1 AND 5  THEN 'New'
               WHEN previous_purchases BETWEEN 6 AND 20 THEN 'Returning'
               ELSE 'Loyal'
           END AS customer_segment
    FROM customer
)
SELECT customer_segment, COUNT(*) AS number_of_customers
FROM customer_type
GROUP BY customer_segment
ORDER BY number_of_customers DESC;
```

---

## 📈 Power BI Dashboard

The dashboard connects **directly to the MySQL database** (`localhost:3306`, database `customer_behavior`).

![MySQL to Power BI connection](images/mysql-powerbi-connection.png)

### Page 1 – Overview

![Overview page](images/dashboard-overview.png)

- **KPI cards:** Total Customers (3,900), Total Revenue (233,081), Avg Purchase Amount ($59.76), Avg Review Rating (3.75)
- **Charts:** customers by subscription status, revenue by gender, revenue by category, revenue by age group, top 10 products
- **Slicers:** subscription status, gender, category, shipping type, payment method

### Page 2 – Customer Segments & Discounts

![Segments and discounts page](images/dashboard-segments-discounts.png)

- **KPI cards:** Loyal Customers (2,339), Loyal Revenue % (59.91%), Discount Orders % (43%), Avg Spend With Discount ($59.28)
- **Charts:** customers by segment, revenue by segment, discount vs no-discount spend, discount use and subscribers in each segment
- **Slicers:** gender, season, category

---

## 🔎 Key Findings

| Area | Finding |
|------|---------|
| Revenue | Total revenue is **$233,081**; average purchase is **$59.76** |
| Category | **Clothing** brings the most revenue (**44.73%**); with Accessories about **77%** |
| Gender | **68%** of customers are male; average spend per purchase is almost the same for both genders |
| Loyalty | **Loyal customers** are about **60%** of customers and bring **59.91%** of revenue |
| Discounts | Discounts **do not increase spending**: $59.28 with a discount vs $60.13 without |
| Subscription | Subscribers are **27%** of customers and spend about the same as non-subscribers ($59.49 vs $59.87) |
| Season | **Fall** is the best season ($60,018); **Summer** is the lowest ($55,777) |

### Business Recommendations

1. **Focus marketing on Clothing and Accessories** – they bring most of the revenue.
2. **Reach more female customers** – only 32% of customers, but they spend as much per purchase.
3. **Reward loyal customers and invite them to subscribe** – they bring about 60% of revenue.
4. **Review the discount strategy** – discounts do not raise the purchase amount, so test other offers.
5. **Plan stock and campaigns by season** – Fall brings the most revenue.

---

## 🔍 Key Learnings

- Cleaning data and handling missing values with Pandas
- Connecting Python and Power BI to a MySQL database
- Writing multi-step SQL queries with CTEs and window functions
- Building DAX measures, a calculated column and an interactive dashboard
- Turning data into simple business recommendations

---

## ⚠️ Limitations

- This is a practice dataset; most averages are close to $60 and the numeric columns have almost no correlation.
- The data has no dates and no cost or profit, so trends over time and profit cannot be analyzed.

---

## 🚀 Future Improvements

- Add a dataset **with dates** to study monthly trends and use DAX time intelligence
- Publish the dashboard to **Power BI Service**
- Add **RFM analysis** for more detailed customer segments
- Add indexes and check query performance

---

## 📄 Documentation

A full project write-up is in [`docs/Customer_Shopping_Behavior_Project_Documentation.pdf`](docs/Customer_Shopping_Behavior_Project_Documentation.pdf).

---

## 👩‍💻 Author

**Deepali Sharma**

Aspiring Data Analyst | SQL • Advanced Excel • Power BI • Python

🔗 LinkedIn: [linkedin.com/in/deepali-sharma-689731340](https://www.linkedin.com/in/deepali-sharma-689731340/)

💻 GitHub: [github.com/sharmadeepali413-cpu](https://github.com/sharmadeepali413-cpu)

⭐ If you like this project, please give it a star!
