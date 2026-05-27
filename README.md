##🛍️ Product Dataset — Exploratory Data Analysis & Cleaning

A beginner-friendly EDA project analyzing a structured e-commerce product dataset across multiple categories, brands, prices, and ratings.

## 📁 Project Files

| File | Description |
|------|-------------|
| `1-PRODUCT_BEFORE.csv` | Raw product dataset (20 products, 11 columns) |
| `products_cleaned_and_definned.ipynb` | Jupyter Notebook with full EDA and cleaning steps |

## 📊 Dataset Overview

The dataset contains **20 products** across **6 categories** from **6 brands**, with the following columns:

| Column | Type | Description |
|--------|------|-------------|
| `product_id` | int | Unique product identifier |
| `product_name` | string | Name of the product |
| `brand` | string | Brand name |
| `category` | string | Main product category |
| `sub_category` | string | Sub-category within the main category |
| `price` | float | Product price (USD) |
| `rating` | float | Customer rating (out of 5) |
| `review_count` | int | Number of customer reviews |
| `stock_status` | string | Availability status |
| `tags` | string | Pipe-separated tags (e.g. `milk\|organic\|dairy`) |
| `description` | string | Short product description |

### Categories
`Groceries` · `Electronics` · `Clothing` · `Home & Kitchen` · `Personal Care` · `Sports & Outdoors`

### Brands
`FreshFarm` · `TechNova` · `UrbanWear` · `HomeEase` · `PureCare` · `ActivePro`

---

## 🔍 What's in the Notebook

The notebook walks through the following steps:

1. **Dataset Loading & Overview** — shape, column types, data info
2. **Missing Values Analysis** — checking for nulls across all columns
3. **Descriptive Statistics** — summary stats for numeric and categorical columns
4. **Category Distribution** — bar chart of product count per category
5. **Brand Distribution** — bar chart of product count per brand
6. **Price Analysis** — min, max, average price + histogram
7. **Rating Analysis** — min, max, average rating + histogram
8. **Top Reviewed Products** — top 10 products ranked by review count
9. **Average Price by Category** — grouped bar chart
10. **Tag Analysis** — most frequent tags across all products

---

## 💡 Key Findings

- ✅ Dataset is **clean with no missing values**
- ⭐ Average product rating: **4.41 / 5.0** (range: 4.2 – 4.6)
- 💰 Average product price: **$71.69** (range: $3.49 – $599.99)
- 📦 **75% of products are budget-priced** — potential opportunity to expand the mid-range offering
- 🖥️ **Electronics** drives the highest revenue potential (~$246 average price)
- 🛒 **Groceries** drives the most customer engagement by review volume
- 🏷️ Tags like `fitness`, `clothing`, and `snack` are most frequent — useful for content-based recommendation systems

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/maka971-repo-name.git
   cd your-repo-name
   ```

2. Install dependencies:
   ```bash
   pip install pandas matplotlib jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook products_cleaned_and_definned.ipynb
   ```

---

## 🛠️ Tools & Libraries

- Python 3.x
- [pandas](https://pandas.pydata.org/) — data loading and manipulation
- [matplotlib](https://matplotlib.org/) — data visualization
- Jupyter Notebook — interactive analysis environment


## 📌 Use Cases

This dataset and analysis can serve as a foundation for:
- Product recommendation systems (content-based filtering using tags & descriptions)
- Price segmentation and category benchmarking
- Customer review trend analysis
- E-commerce dashboard prototypes

##👤 Author
##sulahmutyaba@gmail.com
