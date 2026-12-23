# Al Noor Hospitality Group - FP&A, Internal Audit and UAE Tax Suite

A portfolio project modelling a three-hotel Dubai hospitality group: 2,681 ledger transactions across 24 months, monthly operational KPIs, a driver-based budget, six automated audit tests, and a three-page Power BI dashboard.

The dataset is synthetic: it was built for this self-directed portfolio project for a fictional three-hotel group, and no client data is in it.

## Business problem

A hotel group wants to know three things at year end: did we make the profit we planned, why not, and is anything leaking. This project answers all three from the raw ledger rather than from a summary someone prepared by hand.

## The data

| Table | Rows | What it holds |
|---|---:|---|
| `dim_properties` | 3 | Hotel name, city, room count |
| `dim_coa_usali12` | 37 | Chart of accounts mapped to USALI 12 departments, cost behaviour, VAT category |
| `fact_gl_transactions` | 2,681 | One row per transaction, January 2025 to December 2026 |
| `fact_operational_kpis` | 72 | Monthly rooms sold, F&B covers, electricity, water, waste, FTE hours |
| `fact_budget` | 1,332 | FY2026 budget by month x property x account, base/upside/downside |
| `fact_budget_kpis` | 36 | Budget drivers: rooms sold, ADR, occupancy, F&B covers, average check |

Six realistic anomalies were planted deliberately, so the audit tests have something to find.

## SQL scripts (SQLite)

The repository holds 26 SQL scripts, numbered 01 to 26. They are the working scripts as written, not tidied up afterwards.

| Scripts | What they do |
|---|---|
| 01-07 | SQL foundations: data quality checks, mapping the chart of accounts to USALI 12, the monthly P&L, and year-over-year and rolling calculations with window functions |
| 08-11 | The VAT TRN test: counting claims, then listing the flagged rows |
| 12-17 | The six audit tests: duplicates, split purchase orders, weekend journals, cut-off, VAT TRN, utility usage and cost per kWh |
| 18-19 | The two core views: the USALI monthly P&L by property and month, and the audit exceptions view that the six tests feed |
| 20-26 | Budget variance, rate and volume decomposition, the GOP bridge, Corporate Tax, VAT 201, model integrity checks, and the executive summary |

Scripts 18 and 19 build the two views everything else rests on. Both views are already present inside `Al_Noor_Hospitality_Suite.db`, so you can also read them straight from the database with `SELECT * FROM vw_usali_monthly_pl;` or `SELECT * FROM vw_audit_exceptions;`.

## The six audit tests

1. **Duplicate invoices** - same vendor, same invoice number, more than one date.
2. **Split purchase orders** - two orders each just below the AED 50,000 approval limit, raised within 48 hours, together above it.
3. **Weekend manual journals** - round amounts above AED 25,000 posted on a Saturday or Sunday.
4. **Cut-off** - December invoices posted in January.
5. **Input VAT and TRN** - 5% VAT claims without a valid 15-digit Tax Registration Number.
6. **Utility anomaly** - electricity per occupied room above 200% of the property average.

24 exceptions, AED 940,339 of value under review. Each one is flagged for review, not confirmed: a query flags, a person verifies.

## Results

- FY2026 revenue **AED 114.85m**, 1.8% below budget.
- FY2026 GOP **AED 32.52m (28.3% of revenue)**, AED 2.75m (-7.8%) below budget.
- Rooms revenue variance **AED -1.28m**, split 21% rate and 79% volume - an occupancy problem, not a pricing one.
- Corporate Tax for FY2026 **AED 1.81m**; net VAT payable **AED 3.27m**.
- Utility finding: usage tripled at one property for three months while recorded cost stayed flat - unrecorded cost or a metering fault.

## Power BI dashboard

1. **P&L Trend** - revenue, GOP and GOP margin month by month, with a property matrix and slicer.
2. **Budget vs Actual** - budget and actual revenue by property, variance and variance percentage, and a matrix by USALI department.
3. **Audit Exceptions** - exception count and total value under review, breakdown by test, and a detail table of every flagged row.

## Tools

SQLite (DB Browser) for the data model, SQL views and audit tests; Power BI with a star schema and DAX measures for the dashboard; Excel for the driver-based budget and the rate-volume model.

## Reproducing it

1. Open `Al_Noor_Hospitality_Suite.db` in DB Browser for SQLite - it already holds every table and view, so nothing needs rebuilding.
2. Or rebuild from scratch: import the four CSVs into a new database and run the scripts in numeric order, 01 to 26.
3. Open `Al_Noor_FPA_Model.pbix` for the finished dashboard, or read `Al_Noor_Dashboard.pdf` for the exported pages.
4. `AlNoorBudgetModel.xlsx` holds the driver-based budget and the rate-versus-volume model that reproduces the SQL result to the dirham.

## CV line

> Built an end-to-end FP&A and internal audit model for a three-hotel Dubai group in SQL, Power BI and Excel: USALI 12 monthly P&L, driver-based budget with rate/volume variance decomposition, and six automated audit tests over 100% of transactions that surfaced 24 exceptions worth AED 940k under review.
