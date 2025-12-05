# 🛒 Amazon Electronics Insights

## Overview
Analysis of Amazon electronics dataset to explore **pricing trends, discounts, ratings, popularity, and product categories**.  
Covers **data cleaning, missing value handling, feature engineering, logical filters, and group-based analysis**.

---

## 1️⃣ Data Loading & Inspection
- Imported `pandas` and `numpy`.  
- Loaded dataset: `amazon_products_dataset.csv`.  
- Checked first & last rows with `df.head()` & `df.tail()`.  
- Dataset shape: `(2000, 7)`  
- Columns: `title, brand, category, actual_price, discount_price, rating, rating_count`  
- No duplicates found, some missing values handled in the next step.

---

## 2️⃣ Data Cleaning
- Missing values:
  - `category` (2), `actual_price` (2), `discount_price` (1), `rating` (4), `rating_count` (4)  
- Imputation strategy:
  - Numeric columns → filled with **mean**  
  - `category` → filled with **mode**  
- Reset index and ensured correct **data types** for all numeric columns.  

---

## 3️⃣ Exploratory Analysis

### 🔹 Top Products & Brands
- Top 5 most expensive products identified by `actual_price`.  
- Brand with most products: **Boat** (214 products).  

### 🔹 Category Insights
- Average price by category:
  - Laptop → 40,822  
  - Camera → 40,352  
  - Monitor → 39,949  
  - Tablet → 39,898  
- Highest discounted category: Laptop → avg. `discount_price` 38,279.  

---

## 4️⃣ Feature Engineering

### 🔹 New Columns
- `discount_percentage` = (discount_price / actual_price) × 100  
- `discount_percent` = ((actual_price - discount_price) / actual_price) × 100  
- `price_category` → Budget / MidRang / Premium based on `actual_price`  
- `popularity_score` = rating × log(rating_count + 1)  

### 🔹 Logical Filters
- Top 10 products by `popularity_score`.  
- Premium products with `discount_percent > 40%`.  
- Products containing "Bluetooth" in the title → 415 products.

---

## 5️⃣ Grouping & Aggregation Insights
- Average discount by brand:
  - Highest: Apple → 12.72%  
- Average popularity by price category:
  - Budget → 38.14  
- Highest avg discount by category:
  - Laptop → 38,279  

---

## 6️⃣ Tools & Libraries
- Python 3.x  
- pandas, numpy  

---

## 💡 Key Insights
- **Premium products** often have the largest discounts.  
- **Popularity score** highlights high-rated and highly-reviewed products.  
- Brand-wise analysis shows **Boat, Samsung, and Apple** dominate in product count and discounts.  
- Category analysis helps in **pricing strategy, inventory planning, and discount optimization**.

---

## 📊 Suggested Visualizations
- Price distribution by category  
- Discount % vs popularity score scatter plot  
- Top brands by average discount  
- Products with highest popularity score
