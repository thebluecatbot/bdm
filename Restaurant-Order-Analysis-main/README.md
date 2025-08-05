# Revenue Analytics — Hyderabad Family Restaurant

**Self project (Dec ’23 → Feb ’24)** • **13-month POS dataset**
**Tools:** Python, Pandas, Power BI

> Clean ingestion → tidy model → actionable dashboards. Focus: revenue, margin, mix, and promo levers for a family restaurant in Hyderabad.

---

## 1) Overview

This repo analyzes 13 months of POS transactions to surface growth and margin levers, then operationalizes them via simple playbooks you can track in Power BI.

**Headline findings (from this project):**

* **Week2 contribution:** **28.7%** of revenue.
* **Concentration:** **Top 75 items ≈ 80%** of sales (classic Pareto).
* **Category economics:** **Drinks margin 50–55%** (key upsell lever).
* **Actions shipped:** trim low-yield SKUs, push combos/upsells, launch **Monday** promos.

---

## 2) Repository structure

```
.
├── README.md
├── requirements.txt
├── config/
│   └── settings.yaml                 # paths, timezone, category mappings
├── data/
│   ├── raw/                          # drop your POS exports here (csv/xlsx)
│   └── processed/                    # parquet/csv outputs from pipeline
├── notebooks/
│   ├── 01_explore.ipynb              # sanity checks & EDA
│   ├── 02_item_pareto.ipynb          # top-N, item mix, tails
│   └── 03_weekday_week2.ipynb        # daypart/weekday/week-of-month analysis
├── src/
│   ├── ingest.py                     # read, normalize, de-dup
│   ├── transform.py                  # feature engineering, margins, calendar
│   ├── quality.py                    # data checks (pandera)
│   ├── metrics.py                    # reusable KPIs
│   └── utils.py
└── powerbi/
    ├── Restaurant_Analytics.pbix     # dashboards
    └── measures_dax.md               # DAX definitions (text)
```

---

## 3) Data model (minimum fields)

**`transactions` (row = line item):**

* `txn_id`, `invoice_no`, `txn_ts` (local Asia/Kolkata), `order_type` (dine-in/delivery/takeaway),
* `sku_id`, `sku_name`, `category`, `qty`, `unit_price`, `discount`,
* `gross_sales`, `net_sales`, `cost` (per line),
* `server_id` (optional), `channel`, `outlet_id`.

**Derived columns** (created in `transform.py`):
`date`, `year`, `month`, `week_of_year`, **`week_of_month`**, `dow_name`, `hour`, `aov`, `item_count`, `margin_amt (= net_sales - cost)`, `margin_pct`.

*Note on “Week2”:* computed as `week_of_month == 2`, using ISO weeks within each calendar month.

---

## 4) Quick start

```bash
# 1) Setup
python -m venv .venv && source .venv/bin/activate  # (Windows: .venv\Scripts\activate)
pip install -r requirements.txt

# 2) Configure paths & mappings
cp config/settings.example.yaml config/settings.yaml
# edit data paths, timezone=Asia/Kolkata, category_map (ensure drinks category is mapped)

# 3) Run pipeline
python -m src.ingest       # writes data/processed/ingested.parquet
python -m src.transform    # writes data/processed/facts.parquet + dims
python -m src.quality      # runs schema & sanity checks

# 4) Open dashboards
# powerbi/Restaurant_Analytics.pbix → set data source to data/processed/
```

**Python requirements (excerpt):**

```
pandas>=2.0
pyarrow
pandera
python-dateutil
numpy
```

---

## 5) KPIs & definitions

* **Sales (₹):** `SUM(net_sales)`
* **COGS (₹):** `SUM(cost)`
* **Gross Margin (₹):** `SUM(net_sales - cost)`
* **GM%:** `DIVIDE([Gross Margin], [Sales])`
* **Bills:** `DISTINCTCOUNT(invoice_no)`
* **AOV:** `DIVIDE([Sales], [Bills])`
* **Items/Bill:** `DIVIDE(SUM(qty), [Bills])`
* **Top-N Share:** `% of sales from top N items by sales`

**Example DAX (Power BI):**

```DAX
Sales := SUM(Facts[net_sales])
Gross Margin := SUMX(Facts, Facts[net_sales] - Facts[cost])
GM % := DIVIDE([Gross Margin], [Sales])
Bills := DISTINCTCOUNT(Facts[invoice_no])
AOV := DIVIDE([Sales], [Bills])
Week of Month :=
VAR Day = DAY(Facts[date])
RETURN INT( (Day + WEEKDAY(DATE(YEAR(Facts[date]), MONTH(Facts[date]), 1), 2) - 1) / 7 ) + 1
```

---

## 6) Dashboards (Power BI)

1. **Executive** — Sales, GM%, Bills, AOV; **Week2 vs other weeks**; trend with YoY/rolling.
2. **Menu Mix** — Pareto curve, **Top 75** contribution, long-tail items, price vs. margin scatter.
3. **Day/Week** — Weekday heatmap, hour-of-day, **Monday promo** tracker (pre/post).
4. **Category Economics** — Drinks vs. Food margin bands (shows **50–55%** for drinks).
5. **Promotions** — Offer uptake, cannibalization, net lift, guardrails (AOV, GM%).

---

## 7) Analytic methods

* **Data cleaning:** timezone to IST, de-duplication by (`invoice_no`,`sku_id`,`txn_ts`), negative rows for returns, null cost handling.
* **Calendar logic:** `week_of_month`, `dow_name`, trading hours filter.
* **Pareto:** rank items by sales; compute cumulative share → report N @ 80% and plot.
* **Margin bands:** bucket items by `margin_pct` (e.g., <30, 30–40, 40–50, 50–60, 60%+).
* **Promo evaluation:** pre/post windows with synthetic control (match on weekday/seasonality), KPIs: sales lift, GM lift, AOV, item/bill.
* **Quality checks (pandera):** non-negative prices, `qty > 0`, `margin_amt = net_sales - cost`, missing-rate thresholds, duplicate invoice detection.

---

## 8) Action playbooks (operationalized)

* **Trim low-yield SKUs:** identify items with <0.2% sales & GM% < 35% for 3+ months → de-list or re-price.
* **Push combos/upsells:** anchor entrée + **high-margin drinks**; add POS prompts; target attach rate ↑.
* **Monday promos:** price-fence slow day; monitor net lift (avoid trading down from weekends), cap discount where **GM% stays ≥ target**.

**Tracking tables:**

* `promo_calendar` (promo\_id, start\_date, end\_date, rules)
* `sku_flags` (is\_upsell, is\_combo, is\_candidate\_trim)

---

## 9) Reproducing the key findings

Run:

```bash
python -m src.metrics --pareto_top_n 75 --week_of_month 2 --category "Drinks"
```

Outputs:

* Share of sales from **top 75 items** and the 80% threshold.
* Sales contribution of **Week2** (should align near **28.7%** for this dataset).
* **Drinks GM%** distribution (expect mode \~ **50–55%**).

---

## 10) Data privacy

All examples assume **anonymized** data (hash IDs, remove PII, round timestamps to minute, mask invoice\_no if needed).

---

## 11) Limitations & next steps

* Single-outlet POS; extend to multi-outlet mix & capacity constraints.
* Add inventory/recipe (BOM) joins for **true** COGS rather than line-level estimates.
* Introduce cohorting for new menu items and promo fatigue modeling.

---

## 12) Maintainers

* Owner: *Your Name* — analytics & dashboarding
* Contact: your.email\@domain

---

### Appendix — `settings.yaml` (example)

```yaml
timezone: "Asia/Kolkata"
paths:
  raw_dir: "data/raw"
  processed_dir: "data/processed"
categories:
  drinks: ["Tea", "Coffee", "Juice", "Soft Drink"]
  food:   ["Starter", "Main", "Biriyani", "Bread", "Dessert"]
thresholds:
  low_yield_sales_share: 0.002     # 0.2%
  low_margin_pct: 0.35
promo_eval:
  pre_days: 35
  post_days: 35
  weekdays_only: true
```

