# Revenue Analytics — Hyderabad Family Restaurant

**13-month POS dataset** • **One Jupyter notebook**
**Tools:** Python, Pandas, Power BI

> Clean POS → tidy facts → actionable dashboards.
> Key findings from this dataset: **Week-2 = 28.7%** of revenue; **Top-75 SKUs ≈ 80%** of sales; **Drinks GM% ≈ 50–55%**.
> **Note:** Data is confidential. The repo ships **no raw data**.

---

## What this project does

* **Ingestion & cleaning** of POS exports into a consistent table (invoice line items).
* **Feature engineering** (calendar fields, margins, category mapping).
* **KPI computation** for Sales, GM%, AOV, Items/Bill, Pareto concentration.
* **Insights**: week-of-month patterns, menu mix, and category economics.
* **Power BI views** for Exec, Menu Mix, Day/Week, and Promotions.

---

## Repo layout (minimal)

```
.
├─ README.md
├─ Revenue_Analytics_POS.ipynb     # the only notebook: ingest → transform → metrics → exports
├─ powerbi/
│  └─ Restaurant_Analytics_template.pbit   # optional template; connect to your exports
└─ .gitignore                       # ignores any /data folder by default
```

> **No data in Git.** Keep your files local (e.g., `./data/raw/*.csv`); the notebook writes processed outputs to `./data/processed/` for Power BI to consume.

---

## Quick start

1. **Environment**

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -U pip
pip install pandas numpy pyarrow python-dateutil
```

2. **Place your POS exports**
   Create `./data/raw/` and drop CSV/XLSX files there (confidential; not tracked).

3. **Run the notebook**
   Open **Revenue\_Analytics\_POS.ipynb** and execute top→bottom:

* `01 Load & Normalize`
* `02 Feature Engineering`
* `03 KPIs & Findings`
* `04 Export for Power BI`

4. **Open Power BI**
   Use `powerbi/Restaurant_Analytics_template.pbit` (optional) → set the data source to `./data/processed/`.

---

## Expected input schema (per line item)

Minimum columns:

* `invoice_no`, `txn_ts` (local time), `sku_id`, `sku_name`, `category`, `qty`, `unit_price`, `discount`, `cost`
  Optional: `order_type`, `channel`, `server_id`, `outlet_id`.

The notebook includes adapters for common POS export quirks (header casing, date formats, returns as negative rows).

---

## Features engineered

* **Calendar:** `date`, `year`, `month`, `dow_name`, `week_of_year`, **week\_of\_month**
  (Week-of-month computed via day+weekday math; Week-2 is the second full/partial week of each month.)
* **Economics:** `gross_sales`, `net_sales`, `margin_amt`, `margin_pct`
* **Per-bill:** `aov`, `item_count` (aggregated when exporting for BI)

---

## KPIs (definitions)

* **Sales (₹):** `SUM(net_sales)`
* **COGS (₹):** `SUM(cost)`
* **Gross Margin (₹):** `SUM(net_sales - cost)`
* **GM%:** `Gross Margin / Sales`
* **Bills:** `DISTINCTCOUNT(invoice_no)`
* **AOV:** `Sales / Bills`
* **Top-N Share:** % of sales from top-N SKUs (by sales)

**Power BI DAX **

```DAX
Sales := SUM(Facts[net_sales])
Gross Margin := SUMX(Facts, Facts[net_sales] - Facts[cost])
GM % := DIVIDE([Gross Margin], [Sales])
Bills := DISTINCTCOUNT(Facts[invoice_no])
AOV := DIVIDE([Sales], [Bills])
Week of Month :=
VAR D = DAY(Facts[date])
VAR Offset = WEEKDAY(DATE(YEAR(Facts[date]), MONTH(Facts[date]), 1), 2) - 1
RETURN INT( (D + Offset) / 7 ) + 1
```

---

## Dashboards (suggested)

1. **Executive:** Sales, GM%, Bills, AOV; **Week-2 vs others**; 13-month trend.
2. **Menu Mix:** Pareto curve; **Top-75 share**; long-tail SKUs; price vs margin.
3. **Day/Week:** Weekday × hour heatmap; Monday vs weekend deltas.
4. **Category Economics:** Drinks vs Food margins (shows **50–55%** for drinks).
5. **Promotions:** promo uptake, net lift, guardrails on GM%.

---

## Reproducing key findings (in-notebook)

* **Week-2 contribution:** compute `SUM(Sales where week_of_month=2) / SUM(Sales)` → \~**28.7%** on this dataset.
* **Concentration:** rank SKUs by sales; cumulative share at N=75 → **≈80%**.
* **Drinks margins:** filter `category="Drinks"` → median GM% **≈50–55%**.

---

## Quality checks (built-in)

* Non-negative prices and costs; `qty > 0` unless return.
* Duplicate detection on (`invoice_no`,`sku_id`,`txn_ts`).
* Margin identity: `net_sales ≈ unit_price*qty - discount`; `margin_amt = net_sales - cost`.
* Missing-rate report with thresholds.

---

## Exports (for BI)

The notebook writes:

* `./data/processed/facts.parquet` (line-item facts)
* `./data/processed/facts_for_bi.csv` (aggregated for quick Power BI import)

---

## Confidentiality & data handling

* **No raw data is committed.** `.gitignore` excludes `/data/**`.
* Notebook saves only to your local `./data/` folder.
* Optional **synthetic** export cell is included so the PBIX template can open without revealing real numbers.
* Remove/obfuscate any PII fields before analysis.

---


> Dataset is **confidential**; this repository contains **no proprietary data**.
