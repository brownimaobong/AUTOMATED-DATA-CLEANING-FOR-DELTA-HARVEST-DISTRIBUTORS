# Delta Harvest Automated Sales and Inventory Reporting

Replacing manual weekly Excel reporting with an automated pipeline and a Power BI dashboard that refreshes every morning.

## Background

Delta Harvest Distributors Ltd is a fast-moving consumer goods (FMCG) distributor based in Asaba, Delta State. It supplies packaged foods, beverages and household items from three regional warehouses to about 150 supermarkets, mini-marts and open-market retailers in Delta, Edo and Anambra States.

## Problem

- Each warehouse exports a daily sales and inventory CSV from its POS system.
- Supplier deliveries are logged in a separate Excel workbook.
- Every Monday an analyst combines and cleans the files by hand, then rebuilds the Power BI report. This takes 1–2 days.
- Management receives the report on Wednesday, with data already 3–4 days old.
- Manual work has caused duplicate entries, mismatched SKU codes and inconsistent region labels ("Asaba", "asaba ", "ASB").

## Goals

- Cut the reporting cycle from days to minutes.
- Remove manual copy-paste errors.
- Refresh the dashboard automatically each morning.
- Show sales performance, stock levels and stockout risk by warehouse and product.

## Proposed Solution

```mermaid
flowchart LR
    A[Warehouse POS CSVs] --> C[Python ingestion and cleaning]
    B[Supplier delivery workbook] --> C
    C --> D[(SQL database)]
    C --> E[Rejected rows log]
    D --> F[Power BI dashboard]
```

| Stage | Proposed tool | Task |
|---|---|---|
| Collection | Shared folder or cloud storage | Receive daily files |
| Cleaning | Python (pandas) | Standardise, validate and remove duplicates |
| Storage | SQL Server or PostgreSQL | Keep history in one place |
| Scheduling | Task Scheduler or cron | Run the pipeline early each morning |
| Reporting | Power BI | Scheduled refresh, using a gateway if the database is on-premises |

## Data Cleaning Rules

- Trim spaces and standardise capitalisation.
- Map region variants to one label, for example "ASB" to "Asaba".
- Map each warehouse's product codes to a master SKU list.
- Detect duplicates using the transaction ID and warehouse.
- Log rows with unknown SKUs, missing values or invalid dates for review.
- Make reruns safe, so loading a file twice does not duplicate records.

## Data Model

- **Fact tables:** sales, daily inventory, supplier deliveries
- **Dimension tables:** date, product, warehouse, supplier, outlet

## Dashboard

| Page | Measures |
|---|---|
| Sales | Revenue and units by warehouse, product and period |
| Inventory | Stock on hand and days of cover |
| Stockout risk | Products likely to run out before resupply |
| Data health | Last refresh time, missing files and rejected rows |

**Days of cover** = stock on hand ÷ average daily units sold. A product is at risk when its days of cover is less than the supplier lead time plus a safety buffer.

## Success Criteria

- The dashboard shows the previous day's data each morning.
- No manual copying or editing is needed for a normal run.
- Dashboard totals match the warehouse source files.
- A missing or faulty file is flagged.

## Open Questions

- What columns do the POS exports and delivery workbook contain?
- Who maintains the master SKU list?
- What time must the dashboard be ready?
- Should supplier performance have its own dashboard page?
- Where will the database and files be hosted?

## Status

Planning. The solution above is a proposal and has not been built.
