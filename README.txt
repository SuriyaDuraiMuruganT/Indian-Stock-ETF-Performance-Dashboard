# Indian Stock & ETF Performance Dashboard

An end-to-end data pipeline analyzing Indian stock and ETF price data — from raw NSE exports through PostgreSQL transformation to an interactive Power BI dashboard.

![Dashboard Screenshot](screenshots/dashboard_overview.png)

## Overview

This project analyzes one year of daily trading data (Jul 2025 – Jul 2026) for a mix of large-cap stocks, a small-cap stock, and index/commodity ETFs:

- **TCS** (IT, large-cap)
- **RELIANCE** (Energy/Conglomerate, large-cap)
- **CUPID** (Healthcare/Pharma, small-cap)
- **NIFTYBEES** (Nifty 50 Index ETF)
- **GOLDBEES** (Gold Commodity ETF)

The goal was to build a real ETL → analysis → visualization pipeline, not just import a clean CSV into Power BI — including handling messy real-world source data, writing non-trivial SQL, and deriving genuine financial insights (returns, moving averages, volatility, drawdown, CAGR).

## Tech Stack

- **PostgreSQL** — data staging, cleaning, and analysis (window functions, CTEs)
- **pgAdmin** — database management and CSV import
- **Power BI Desktop** — data modeling, DAX measures, interactive dashboard
- **Data source:** NSE India historical data (per-symbol daily OHLC exports)

## Pipeline

1. **Raw data ingestion** — Daily price data downloaded per symbol from NSE, imported into a `TEXT`-typed staging table (`stock_prices_staging`) to safely handle Indian-format comma-separated numbers (e.g. `32,11,699`) and non-standard date strings (`24-Jul-2026`).
2. **Cleaning & casting** — `REPLACE()` strips commas, `TO_DATE()` parses the date format, values are cast into a properly typed `stock_prices_raw` table.
3. **Dimension table** — `symbol_reference` holds company name, sector, and asset type per symbol, connected via a one-to-many relationship (star-schema pattern) rather than repeating metadata on every price row.
4. **Analysis layer (SQL)** — Window functions and CTEs compute:
   - Daily returns (`LAG()`)
   - 20-day and 50-day moving averages (`ROWS BETWEEN ... PRECEDING`)
   - Volatility ranking across symbols (`STDDEV` + `RANK()` inside a two-stage CTE)
   - NULL handling (`COALESCE`) for the first trading day of each symbol
5. **Power BI model** — SQL queries loaded directly as tables (via `Value.NativeQuery`), keeping data transformation in SQL and visualization/business logic in Power BI.
6. **DAX measures** — CAGR, Running Max, Drawdown %, Average Daily Return, and Total Trading Days, layered on top of the SQL output.

See [`sql/01_schema_and_load.sql`](sql/01_schema_and_load.sql), [`sql/02_analysis_queries.sql`](sql/02_analysis_queries.sql), and [`sql/03_powerbi_dax_measures.txt`](sql/03_powerbi_dax_measures.txt) for full code.

## Dashboard

The dashboard is fully interactive — a symbol slicer drives every visual:

- **Price & Moving Averages** — daily close price with 20-day and 50-day moving averages
- **Volatility by Symbol** — standard deviation of daily returns, ranked
- **Daily Return Trend** — day-by-day % price change
- **Drawdown from Peak** — "underwater curve" showing % decline from each symbol's running peak price
- **CAGR, Average Daily Return, Total Trading Days** — key KPI cards

## Key Insights

- **TCS** showed a steady, sustained decline over the year — a CAGR of **-26.79%** and a drawdown that gradually worsened to **~-40%** without recovering, consistent with a prolonged downtrend rather than a single shock.
- **CUPID**, despite ending the year with a strongly positive **+42.68% CAGR**, experienced a drawdown of nearly **-90%** from its peak at one point — a stark reminder that headline returns can hide extreme intra-year risk. This is a clear example of why CAGR alone is an incomplete risk picture.
- **NIFTYBEES** (a diversified index ETF) had the lowest volatility of all five instruments, consistent with basic diversification theory — spreading exposure across 50 stocks smooths out individual stock-level swings.

## Challenges Solved

- **Locale-specific number formatting** — NSE exports use Indian-style digit grouping (lakh/crore) that breaks native numeric parsing; solved via a `TEXT`-staged load with `REPLACE()` cleaning before casting.
- **Non-standard date formats** — handled with an explicit `TO_DATE()` format mask (`DD-Mon-YYYY`).
- **Cross-filtering not reaching a visual** — traced a Power BI bug where one chart wasn't responding to the slicer despite a correct data model; root cause was a per-visual "Edit Interactions" setting silently blocking that specific chart.
- **Floating-point display noise** — a DAX measure occasionally displayed values like `0.1699999999999998` instead of `0.17`; resolved via explicit decimal formatting rather than relying on `ROUND()` alone.

## Repository Structure

```
├── README.md
├── sql/
│   ├── 01_schema_and_load.sql       -- staging, cleaning, casting, symbol_reference
│   ├── 02_analysis_queries.sql      -- LAG, moving averages, volatility CTE, NULL handling
│   └── 03_powerbi_dax_measures.txt  -- CAGR, Running Max, Drawdown %, KPI measures
├── screenshots/
│   └── dashboard_overview.png
└── Indian_Stock_ETF_Dashboard.pbix
```

## Notes

This project uses real NSE historical data but is intended for **learning and portfolio purposes only** — it is not investment advice.
