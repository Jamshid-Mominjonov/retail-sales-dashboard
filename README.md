# Retail Sales Analytics Dashboard

Power BI dashboard analyzing **3 million retail sales records** (2023–2026) across 14 regions of Uzbekistan.

> **Personal project on a synthetic (demo) dataset.** The numbers describe the dataset, not the real Uzbek market.

![Dashboard](images/dashboard.png)

## Tools

**Python** (pandas, NumPy) · **SQL** (SQLite) · **Power BI** · **DAX**

## Data

The source is a SQLite database with three tables:

| Table | Rows | Description |
|---|---|---|
| `sotuvlar` (sales) | 3,000,000 | One row per sale: date, region, category, brand, product, quantity, price, discount, revenue, cost, profit, order status, sales channel, payment type, customer type, rating |
| `hududlar` (regions) | 14 | Region name, code, population (millions) |
| `kategoriyalar` (categories) | 6 | Category name and description |

Column and value names are in Uzbek (e.g. `umumiy_summa` = total amount, `foyda` = profit, `viloyat` = region, `xarid_usuli` = sales channel).

## Process

### 1. Extract (SQL)
Connected to the SQLite database from Python, explored the tables with SQL queries (`sqlite_master`, `SELECT ... LIMIT`), and loaded them into pandas.

### 2. Clean and validate (Python)
| Issue | Rows affected | Action |
|---|---|---|
| Missing discount | 1,799,901 (60%) | Filled with 0, meaning no discount |
| Missing sales manager | 960,090 | Filled with "Nomalum" (unknown) so sales are not lost |
| Missing customer rating | 1,488,529 | Left empty so the average rating is not distorted |
| Comment column, mostly empty | 2,156,598 | Dropped, not needed for analysis |
| Dates stored as text | all rows | Converted to datetime |
| Missing delivery date | 413,181 | Checked against order status: 360,067 are cancelled or pending orders (expected); 53,114 delivered or returned orders have no date (data quality issue) |

The cleaned tables were exported to CSV for Power BI.

### 3. Model (Power BI)
Star schema: the `sotuvlar` fact table is linked to the `hududlar` and `kategoriyalar` dimension tables.

DAX measures:
```DAX
Daromad (Revenue)            = SUM(sotuvlar[umumiy_summa])
Foyda (Profit)               = SUM(sotuvlar[foyda])
Buyurtmalar (Orders)         = DISTINCTCOUNT(sotuvlar[buyurtma_raqami])
O'rtacha chek (AOV)          = DIVIDE([Daromad], [Buyurtmalar])
Foyda marjasi (Margin)       = DIVIDE([Foyda], [Daromad])
Jon boshiga daromad          = DIVIDE([Daromad], SUM(hududlar[aholi_soni_mln]) * 1000000)
```

### 4. Visualize
KPI cards, top brands, sales channel share, category revenue, yearly revenue and top 10 products.

## Key metrics

| Metric | Value |
|---|---|
| Revenue | 19 trillion UZS |
| Profit | 3.27 trillion UZS |
| Profit margin | 17.55% |
| Average order value | 6.22 million UZS |

## Findings

- **Electronics and home appliances generate ~80% of revenue** (8.0T + 6.8T UZS), so the business depends heavily on two categories.
- **Online channels together bring ~50% of revenue** (online store 24.9%, Telegram bot 14.9%, marketplaces 10.0%), more than physical retail stores (45.2%).
- **Apple is the top brand** (4.1T UZS); **iPhone 15 Pro is the top product** (2.0T UZS).
- **Revenue was stable in 2023–2025** (~5.2T UZS per year). 2026 is an incomplete year.
- **Data anomaly:** revenue is spread almost evenly across all 14 regions regardless of population, so revenue per capita simply mirrors population size. This is a sign of synthetic data, so it is documented here instead of being reported as a market insight.

## Limitations

- Revenue includes all order statuses, including cancelled (7%) and returned (4%) orders. A next step is to report revenue for delivered orders only.
- The dataset has no customer ID, so the number of unique customers cannot be measured.

## Files

| Path | Content |
|---|---|
| `sales_db.ipynb` | Data exploration and cleaning (Python, SQL) |
| `clean/hududlar.csv`, `clean/kategoriyalar.csv` | Cleaned dimension tables |
| `clean/sotuvlar_sample.csv` | 1,000-row sample of the sales table (the full file is ~760 MB) |
| `powerbi/` | Power BI template (`.pbit`) |
| `images/dashboard.png` | Dashboard screenshot |

The full database (~1 GB) is not included because of GitHub's file size limits.

## Author

**Jamshid Mominjonov**: junior data analyst
