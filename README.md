# Task 6 - Sales Trend Analysis (SQLite)

## 📌 Overview
This project analyzes sales trends using an SQLite database created from a custom dataset (`orders.csv`).  
The analysis calculates:
- Monthly Revenue
- Monthly Order Volume
- Top 3 Months by Revenue

---

## 📂 Files in this Repository
- **orders.csv** → Custom dataset with order details
- **sales.db** → SQLite database containing the `orders` table (generated from orders.csv)
- **task6_sales_trend.sql** → SQL queries to generate monthly trends and top months
- **monthly_revenue.csv** → Query output showing monthly revenue & order volume
- **top3_months.csv** → Query output showing the top 3 months by revenue

---

## ⚙️ Dataset Structure
`orders.csv` contains:
| Column      | Description |
|-------------|-------------|
| `order_id`  | Unique order identifier |
| `order_date`| Date of the order (YYYY-MM-DD) |
| `amount`    | Order amount in currency |
| `product_id`| Product identifier |

---

## ▶️ How to Run the Analysis

### 1. Using Google Colab (Recommended)
1. Upload `orders.csv` to Colab
2. Run:
   ```python
   import pandas as pd, sqlite3

   # Load CSV
   df = pd.read_csv('orders.csv')

   # Create SQLite DB
   conn = sqlite3.connect('sales.db')
   df.to_sql('orders', conn, if_exists='replace', index=False)

   # Run query
   query = """
   SELECT
     strftime('%Y-%m-01', order_date) AS month_start,
     strftime('%Y-%m', order_date)    AS year_month,
     SUM(COALESCE(amount,0))          AS monthly_revenue,
     COUNT(DISTINCT order_id)         AS order_volume
   FROM orders
   GROUP BY strftime('%Y', order_date), strftime('%m', order_date)
   ORDER BY strftime('%Y', order_date), strftime('%m', order_date);
   """
   monthly = pd.read_sql(query, conn)
   print(monthly)
