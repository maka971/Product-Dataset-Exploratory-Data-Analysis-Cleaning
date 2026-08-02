<div align="center">

# 🛍️ Product Dataset — Exploratory Data Analysis & Cleaning
### Python · Pandas · Matplotlib · Jupyter

**Cleaning, exploring, and extracting business insight from a 20-product e-commerce catalog — laying the groundwork for a content-based recommendation system.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mutyaba-sulah-525510203/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maka971)

</div>

---

## 📑 Table of Contents

- [📸 EDA Preview](#-eda-preview)
- [📌 Project Overview](#-project-overview)
- [📁 Repository Structure](#-repository-structure)
- [📊 Dataset Overview](#-dataset-overview)
- [🔍 Analysis Workflow](#-analysis-workflow)
- [💡 Key Findings](#-key-findings)
- [🏷️ Tag Frequency Analysis](#️-tag-frequency-analysis)
- [🛠️ Tech Stack](#️-tech-stack)
- [🚀 How to Run](#-how-to-run)
- [📈 Skills Demonstrated](#-skills-demonstrated)
- [🔮 Future Improvements](#-future-improvements)
- [👨‍💻 About the Author](#-about-the-author)

---

## 📸 EDA Preview

<div align="center">

| Product Count by Category | Average Price by Category |
|:---:|:---:|
| ![Product Count by Category](images/product-count-by-category.png) | ![Average Price by Category](images/avg-price-by-category.png) |

| Price Distribution | Rating Distribution |
|:---:|:---:|
| ![Price Distribution](images/price-distribution.png) | ![Rating Distribution](images/rating-distribution.png) |

</div>

> A quick look at the core visuals from the notebook before diving into the full analysis below.

---

## 📌 Project Overview

This project takes a raw 20-product e-commerce dataset and puts it through a full **EDA and data cleaning pipeline** — validating structure, checking for missing values, and analyzing pricing, ratings, categories, brands, and product tags. The goal was to surface product-level insights (pricing gaps, category performance, engagement signals) and prepare a clean, well-understood dataset that could feed into a **content-based recommendation system**.

### ✨ Project Highlights

- ✅ Verified the dataset is **fully clean** — zero missing values across all 11 columns
- 🏷️ Product portfolio spans **6 categories** with strong ratings across the board (avg **4.41⭐**)
- 💰 **Electronics** drives the highest revenue potential at **$246 avg price**, while **Groceries** drives the most customer engagement (review volume)
- 📉 **75% of products are budget-priced**, surfacing an opportunity to expand the mid-range offering
- 🔖 Parsed and counted **pipe-delimited product tags** to lay groundwork for content-based recommendations
- 📊 Produced **8+ visualizations** covering category, brand, price, and rating distributions

---

## 📁 Repository Structure

```
Product-Dataset-Exploratory-Data-Analysis-Cleaning/
│
├── 1-PRODUCT BEFORE.csv                  # Raw source dataset (20 products, 11 columns)
├── products_cleaned_and_definned.ipynb   # Full EDA & cleaning notebook
├── images/
│   ├── product-count-by-category.png
│   ├── avg-price-by-category.png
│   ├── price-distribution.png
│   └── rating-distribution.png
└── README.md
```

---

## 📊 Dataset Overview

| Property | Value |
|---|---|
| Total Products | 20 |
| Columns | 11 |
| Missing Values | 0 (fully clean) |
| Categories | 6 |
| Brands | 6 |
| Average Price | **$71.69** |
| Price Range | $3.49 – $599.99 |
| Average Rating | **4.4 / 5** (range: 4.2 – 4.6) |

<details>
<summary><strong>📋 Full column reference (click to expand)</strong></summary>

| Column | Type | Description |
|---|---|---|
| `product_id` | int | Unique product identifier |
| `product_name` | string | Name of the product |
| `brand` | string | Brand name (6 unique brands) |
| `category` | string | Product category (6 categories) |
| `sub_category` | string | More granular sub-category |
| `price` | float | Product price (USD) |
| `rating` | float | Average customer rating (1–5) |
| `review_count` | int | Number of customer reviews |
| `stock_status` | string | Stock availability status |
| `tags` | string | Pipe-delimited descriptive tags |
| `description` | string | Free-text product description |

</details>

---

## 🔍 Analysis Workflow

### 1. Data Loading & Structure Check
- Loaded the raw CSV and confirmed shape: **20 rows × 11 columns**
- Reviewed data types across all columns via `df.info()`

### 2. Missing Values Analysis
- Ran `df.isnull().sum()` across all columns — **confirmed zero missing values**, meaning no imputation or row-dropping was needed

### 3. Descriptive Statistics
- Generated full summary statistics (`df.describe(include='all')`) covering both numeric fields (price, rating, review count) and categorical fields (brand, category, tags)

### 4. Category & Brand Distribution

![Product Count by Category](images/product-count-by-category.png)
*Groceries and Electronics lead with 4 products each; Clothing, Home & Kitchen, Personal Care, and Sports & Outdoors each hold 3 — a reasonably balanced catalog across categories.*

- Repeated the same breakdown for `brand`, confirming a similarly even spread (FreshFarm and TechNova lead with 4 products each)

### 5. Price Analysis

![Price Distribution](images/price-distribution.png)
*Prices are heavily right-skewed — the vast majority of products sit under $100, with a small number of high-ticket Electronics items (like the $599.99 laptop) pulling the average up.*

- Min price: **$3.49** · Max price: **$599.99** · Average: **$71.69**

### 6. Rating Analysis

![Rating Distribution](images/rating-distribution.png)
*Ratings cluster tightly between 4.2 and 4.6 — every product in the catalog is well-reviewed, with no underperforming outliers.*

- Min rating: **4.2** · Max rating: **4.6** · Average: **4.4**

### 7. Top Reviewed Products
Sorted products by `review_count` to identify the most-engaged items — led by **Organic Whole Milk** (320 reviews) and **Smart LED TV 40-inch** (310 reviews).

### 8. Average Price by Category

![Average Price by Category](images/avg-price-by-category.png)
*Electronics commands a dramatically higher average price ($246.49) than every other category — Groceries sits at the opposite end at just $5.24, explaining why it drives volume/engagement rather than revenue per item.*

### 9. Tag Frequency Analysis
Parsed the pipe-delimited `tags` column (e.g. `milk|organic|dairy`) into individual tags and counted frequency to surface the most common product descriptors — see [Tag Frequency Analysis](#️-tag-frequency-analysis) below.

---

## 💡 Key Findings

### 🏷️ Category Mix
| Category | Product Count |
|---|---|
| Groceries | 4 |
| Electronics | 4 |
| Clothing | 3 |
| Home & Kitchen | 3 |
| Personal Care | 3 |
| Sports & Outdoors | 3 |

> **Insight:** The catalog is well-balanced across 6 categories, with no single category dominating — a healthy foundation for a diversified product recommendation engine.

### 💰 Average Price by Category
| Category | Average Price |
|---|---|
| Electronics | $246.49 |
| Home & Kitchen | $54.99 |
| Sports & Outdoors | $46.66 |
| Clothing | $25.99 |
| Personal Care | $14.66 |
| Groceries | $5.24 |

> **Insight:** Electronics drives the highest revenue potential per item, while Groceries — despite the lowest price point — drives the most customer engagement, evidenced by leading the review-count rankings.

### 🏆 Top 5 Most-Reviewed Products
| Product | Category | Reviews | Rating | Price |
|---|---|---|---|---|
| Organic Whole Milk | Groceries | 320 | 4.6 | $4.99 |
| Smart LED TV 40-inch | Electronics | 310 | 4.4 | $299.99 |
| Laptop 14-inch | Electronics | 275 | 4.5 | $599.99 |
| Running Shoes | Sports & Outdoors | 260 | 4.6 | $79.99 |
| Vacuum Cleaner | Home & Kitchen | 220 | 4.3 | $89.99 |

> **Insight:** High-frequency, everyday items (like milk) rival big-ticket electronics in review volume — repeat-purchase products build engagement momentum that premium items can't match on their own.

### 📉 Pricing Distribution
- **75% of products are budget-priced** (under ~$52.49, per the 75th percentile)
- Only a handful of high-ticket Electronics items pull the average price up to $71.69

> **Insight:** With three-quarters of the catalog sitting in the budget tier, there's a clear opportunity to expand the **mid-range offering** to grow average revenue per transaction without abandoning the budget-friendly core.

---

## 🏷️ Tag Frequency Analysis

The `tags` column was split on `|`, exploded into individual rows, and counted to reveal the most common product descriptors:

| Tag | Count | Tag | Count |
|---|---|---|---|
| clothing | 3 | portable | 1 |
| fitness | 3 | charging | 1 |
| electronics | 2 | vacuum | 1 |
| kitchen | 2 | warm | 1 |
| healthy | 2 | moisturizer | 1 |
| snack | 2 | cleaning | 1 |
| milk | 1 | home | 1 |
| hoodie | 1 | bread | 1 |
| yoga | 1 | bakery | 1 |
| exercise | 1 | battery | 1 |

> **Insight:** "Clothing" and "fitness" are the most repeated tags, hinting at where a content-based recommender would find the strongest similarity clusters. With only 20 products, tag overlap is naturally sparse — this analysis mainly validates the tagging structure ahead of scaling to a larger catalog.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core language |
| pandas | Data loading, cleaning, aggregation, tag parsing |
| Matplotlib | Bar charts and histograms for category, price, and rating distributions |
| Jupyter Notebook | Interactive analysis environment |

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/maka971/Product-Dataset-Exploratory-Data-Analysis-Cleaning.git
   cd Product-Dataset-Exploratory-Data-Analysis-Cleaning
   ```

2. **Install dependencies**
   ```bash
   pip install pandas matplotlib jupyter
   ```

3. **Launch the notebook**
   ```bash
   jupyter notebook products_cleaned_and_definned.ipynb
   ```

---

## 📈 Skills Demonstrated

- ✅ Dataset structure validation and missing-value auditing
- ✅ Descriptive statistics across mixed numeric/categorical data
- ✅ Category, brand, price, and rating distribution analysis
- ✅ Text parsing and frequency analysis on delimited tag data
- ✅ Data visualization (bar charts, histograms)
- ✅ Translating raw product data into pricing and engagement insights

---

## 🔮 Future Improvements

- 📈 Scale the analysis to a larger product catalog to get statistically meaningful tag-overlap clusters
- 🤝 Build out the content-based recommendation engine hinted at by the tags/description fields (e.g. TF-IDF + cosine similarity)
- 💵 Layer in a mid-range pricing strategy simulation based on the budget-tier gap identified
- 📊 Add a Power BI or Plotly dashboard version for interactive stakeholder exploration
- 🔄 Automate the cleaning pipeline into a reusable function/script for new product batches

---

## 👨‍💻 About the Author

**Sulah Mutyaba**
Data Analyst | Power BI Developer | SQL | Python

- 📧 sulahmutyaba@gmail.com
- 💼 LinkedIn: [linkedin.com/in/mutyaba-sulah-525510203](https://www.linkedin.com/in/mutyaba-sulah-525510203/)
- 💻 GitHub: [github.com/maka971](https://github.com/maka971)

*Open to Data Analyst, BI Analyst, and related opportunities.*

---

<div align="center">

*Built as part of a data analytics portfolio. Open to feedback and collaboration.*

</div>
