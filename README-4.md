# Glow by the Numbers: what makes a Sephora product a bestseller?

MADSC102 Unlocking the Power of Big Data, Final Exam (Term 1)
Aya Abdalla · EU Business School Munich · Platform: **Microsoft Fabric**

An end-to-end analytics project in Microsoft Fabric. It covers ingestion, PySpark cleaning, Delta tables, SQL analysis, notebook exploration and a Power BI dashboard. Two bonus parts are included: an automated Data Factory pipeline and a PySpark MLlib model.

**Live dashboard:** [Glow by the Numbers (Power BI)](https://app.fabric.microsoft.com/groups/me/reports/c1da743f-2845-4754-9bc6-7ef0da96a299). The report lives in my Fabric workspace and has to be shared with you before you can open it. Screenshots: [`dashboard.png`](dashboard.png) and [`pipeline_run.png`](pipeline_run.png).

---

## Business question

Sephora sells thousands of products across makeup, skincare, fragrance and hair. Which ones become bestsellers, and why? I measure "bestseller" with *loves* (customers saving a product). I look at price, brand, product claims and review behavior. I also check one risk: reviews from customers who got the product for free.

## Data

- **Source:** [Sephora Products and Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) on Kaggle (scraped from Sephora.com in March 2023). License **CC BY 4.0**.
- **Files:** `product_info.csv` (8,494 products, all categories) plus 5 review files (1,044,434 raw reviews of skincare products).
- **Ingestion method:** Option B, Kaggle CSV uploaded into the Fabric Lakehouse.

## Architecture (medallion)

```
Kaggle CSVs ──► Lakehouse Files ──► BRONZE (raw Delta) ──► SILVER (clean Delta) ──► GOLD (metrics Delta)
                                                                                    │
                                     SQL analysis · EDA notebook · MLlib model ◄────┤
                                                                                    ▼
                                                                      Power BI dashboard (Direct Lake)

Data Factory pipeline pl_sephora_daily_refresh (daily 06:00):
Ingest_Bronze ──► Clean_Silver ──► Build_Gold ──► Score_ML_Hits
```

All tables are Delta tables in the Lakehouse `sephora_lakehouse`.

| Layer | Tables | What happens |
|---|---|---|
| Bronze | `bronze_products`, `bronze_reviews` | CSVs loaded as text with `_ingested_at` and `_source_file`; reviews load incrementally (Structured Streaming with a checkpoint, so only new files are read) |
| Silver | `silver_products`, `silver_reviews` | Types fixed, text trimmed, broken rows and duplicates removed, new feature columns |
| Gold | `gold_product_metrics`, `gold_brand_metrics`, `gold_review_words`, `gold_word_signals`, `gold_yearly_trends` | Aggregated, business-ready tables for SQL and Power BI |
| ML | `gold_ml_metrics`, `gold_ml_feature_importance`, `gold_hit_predictions` | Model results and a hit probability for every product |

## Notebooks

| # | Notebook | Purpose |
|---|---|---|
| 01 | [`01_ingest_bronze`](01_ingest_bronze.ipynb) | Read the uploaded CSVs with Spark (multi-line, quoted review text) and save them as Bronze Delta tables; reviews are ingested incrementally with Structured Streaming |
| 02 | [`02_clean_silver`](02_clean_silver.ipynb) | PySpark cleaning: cast types, trim and standardize text, drop rows with missing IDs or invalid ratings (outside 1–5) or prices, remove 1,031 duplicate reviews, add `is_clean`, `is_vegan`, `is_fragrance_free`, `ingredient_count`, `price_band`, `review_year`. Result: 1,043,403 clean reviews |
| 03 | [`03_build_gold`](03_build_gold.ipynb) | Build product, brand and yearly metrics, the words that separate unhappy from happy reviews (lift), and the `is_hit` label (top 25% of products by loves) |
| 04 | [`04_sql_analysis`](04_sql_analysis.ipynb) | 6 Spark SQL queries, each followed by a written finding (see below) |
| 05 | [`05_eda`](05_eda.ipynb) | PySpark exploration: dataset size, summary statistics, missing values, rating positivity bias, price/rating/popularity correlations, skin types, review volume over time |
| 06 | [`06_ml_hit_predictor`](06_ml_hit_predictor.ipynb) | Bonus: MLlib classifier that predicts bestsellers |

### SQL analysis (04)

1. **Price band vs popularity:** products, average loves, rating and share of hits per price band
2. **Gifted-review bias:** reviews that mention a free or gifted product compared with all other reviews
3. **Product claims:** do "Clean at Sephora", "Vegan" and "Fragrance Free" get more loves or better ratings?
4. **Brand ranking:** brands with at least 10 products and 1,000 reviews, ranked with `RANK() OVER (...)`
5. **Skin type:** products loved by oily skin but not by dry skin, and the other way round
6. **Yearly trend:** review volume, rating, recommendation rate and gifted share per year

## Dashboard

Power BI report **"Glow by the Numbers"**, built on the Lakehouse semantic model.

- Headline with the main finding, plus KPI cards: 8,494 products, 4.19 average rating, 1.04M reviews, 16.8% gifted reviews in 2023
- Filters: **Price band** and **Category** slicers. They filter the product KPIs, chart ① and chart ②. Charts ③ and ④ are built from all reviews and are labelled "unfiltered"
- Four storyline charts: ① price, ② brand, ③ returns language in negative reviews, ④ gifted reviews over time
- A "What this means for Sephora" panel with recommendations

![Dashboard](dashboard.png)

## Key findings

- Products **under $25 get about 2.4× more loves** than products over $100.
- **Sephora Collection** is the most-loved brand (12.5M loves), ahead of Fenty Beauty. 92% of those loves (11.5M) come from its products under $25, which links the brand win directly to the price finding.
- 1–2★ reviews keep mentioning **returning, breakouts and "overpriced"**.
- **Gifted reviews grew from almost 0% to 1 in 6 reviews** (2016 → 2023), and they rate higher (4.57★ vs 4.27★). Ratings are being inflated.

## Bonus 1: automated pipeline

The Fabric Data Factory pipeline `pl_sephora_daily_refresh` chains the notebooks with on-success dependencies:
`Ingest_Bronze → Clean_Silver → Build_Gold → Score_ML_Hits`. It runs every day at 06:00 (Brussels time). The last test run succeeded on all four steps in about 7.5 minutes.

![Pipeline run](pipeline_run.png)

## Bonus 2: machine learning (PySpark MLlib)

Can we predict whether a product becomes a hit (top 25% by loves) **using only what Sephora knows before launch**? The features are price, brand size and price level, category, claims and availability flags. Loves, ratings and review counts are excluded to avoid leakage.

Pipeline: `StringIndexer → OneHotEncoder → VectorAssembler → LogisticRegression / RandomForestClassifier`, with an 80/20 train/test split (seed 42).

| Model | AUC | Accuracy | Precision (hit) | Recall (hit) |
|---|---|---|---|---|
| **Random forest** | **0.801** | **0.788** | **0.702** | 0.188 |
| Logistic regression | 0.786 | 0.780 | 0.567 | 0.303 |
| Baseline (always "not a hit") | 0.500 | 0.763 | – | – |

The top drivers are the Makeup category, the online-only flag (which lowers the chance), brand price level and product price. The model also lists **hidden gems**: products it scores like a hit that aren't one yet.

## How to reproduce

1. Create a Lakehouse `sephora_lakehouse` in Microsoft Fabric.
2. Download the dataset from Kaggle and upload the CSVs to the Lakehouse **Files** section.
3. Import the six `.ipynb` notebooks and attach `sephora_lakehouse` as the default lakehouse.
4. Run 01 → 06 in order, or create a pipeline with the four Notebook activities shown above.
5. Build a Power BI report on the Lakehouse semantic model (the layout is in the dashboard screenshot).

## Repository contents

```
README.md
01–06_*.ipynb   Fabric notebooks, in run order
dashboard.png, pipeline_run.png   screenshots
Sephora_Fabric_Walkthrough.pptx   3-slide walkthrough
```

## Credits and AI use

- Data: Sephora Products and Skincare Reviews, Kaggle, CC BY 4.0.
- AI disclosure: I used Claude (Anthropic) for support with code, dashboard design and documentation, as allowed for this exam. The project design, analysis choices and interpretation are my own.
