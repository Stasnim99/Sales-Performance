# Sales Performance Dashboard

A sample Power BI report (`sales performance.pbix`) simulating a sales performance
dashboard for **Harvest Grove Foods**, a fictional poultry processor/distributor. All
data is synthetic and built for portfolio demonstration purposes only — customer names,
sales figures, and product details are not real.

## Where the data lives

The working copy of `sales performance.pbix` and its source CSVs live on an
**on-premises** company file server (a mapped network drive), not in cloud storage like
OneDrive or SharePoint. This GitHub repo is a snapshot of those files for 
portfolio/sharing purposes. If you want the report to refresh against live data rather
than the CSVs bundled here, you'd need network/VPN access to that on-prem share, and if
it were ever published to the Power BI Service, scheduled refresh would require an
**on-premises data gateway** pointed at that file location.

## How to open this report

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows
   only) — via the link or the Microsoft Store.
2. Download or clone this repo, keeping `sales performance.pbix` and the `data/` folder
   side by side in the same layout they're in here — the report's data source paths are
   relative to that structure.
3. Double-click `sales performance.pbix` to open it in Power BI Desktop.
4. If you see a "couldn't find file" / "file not found" warning for the source CSVs, go
   to **Home → Transform Data → Data Source Settings**, select each `data/*.csv` source,
   and click **Change Source** to repoint it at your local copy of the `data/` folder.
5. Click **Refresh** on the Home ribbon to load the CSV data into the report.
6. You'll land on the **Main Menu** page — click its tile to navigate to Executive
   Overview or Product Performance. Note that in the default editing view, navigation
   buttons need a **Ctrl+click** to activate (a plain click just selects the button for
   editing) — switch to **Reading View** (View ribbon, top right) if you want plain
   clicks to work like a normal viewer would experience.

## Contents

| File | Description |
|---|---|
| `sales performance.pbix` | The Power BI Desktop report — a navigation menu plus two dashboard pages, described below. |
| `data/Fact_Sales.csv` | Order-line fact table: one row per order line, with order date, customer, sales rep, product, quantity, list price, and discount percent. Drives all `Sales Amount`, `Gross Profit`, and margin calculations. |
| `data/Dim_Date.csv` | Date dimension — one row per calendar day, 2024-01-01 → 2026-06-30, with year, quarter, month, and weekend flags. Marked as the report's official date table, which powers the year-over-year and prior-period measures. |
| `data/Dim_Product.csv` | Product dimension — one row per product, with category, unit cost, list price, and unit of measure. Joins to the fact table on `ProductID`. |
| `data/Dim_Customer.csv` | Customer dimension — one row per customer, with customer type, region, state, and city. Joins to the fact table on `CustomerID`. |
| `data/Dim_SalesRep.csv` | Sales rep dimension — one row per rep, with region and hire date. Joins to the fact table on `SalesRepID`. |

## Report pages

### Main Menu
The landing page. It gives a one-click jump to each of the two views below (Executive
Overview, Product Performance).

### Executive Overview
![Executive Overview](screenshots/executive-overview.png)

Top-line sales performance. KPI cards across the top summarize Avg Order Value, Gross
Margin %, Sales YoY % (conditionally formatted green/red), Sales PM (prior month), Sales
PY (prior year), and total Sales Amount. Below that, a line chart compares Sales Amount
against Sales Past Year by month, and a "Top 10 Products" table ranks products by Sales
Amount, Gross Profit, and Gross Margin %. A combo chart at the bottom tracks Sales Amount
and Gross Margin % together by month. Slicers on the left filter everything by
ProductID, ProductName, and Category.

### Product Performance
![Product Performance](screenshots/product-performance.png)

Product- and category-level margin analysis. A scatter chart plots Cases Sold against
Gross Margin % per product, surfacing high-volume/low-margin items at a glance, next to
a "Products Sold & Margin Values" matrix broken out by Category → ProductName. Below
that, a combo chart compares Sales Amount and Gross Margin % across categories (Fresh
Poultry, Prepared & Value-Added, Frozen Poultry, Foodservice Bulk Packs, Deli & Portion
Control), alongside a "Discounts & Profits" table listing Cases Sold, UnitCost, Discount
Given, and Gross Profit per product. Slicers on the left filter by ProductID,
ProductName, and Category.

## How it works

- **Data source** — the report connects directly to the five CSVs in `data/` (Home → Get
  Data → Text/CSV in Power Query). There's no database or gateway involved when you're
  just working in Desktop; a gateway only comes into play if this gets published to the
  Power BI Service for scheduled refresh.
- **Data model** — `Fact_Sales.csv` is a star-schema fact table (one row per order line)
  joined to `Dim_Date`, `Dim_Product`, `Dim_Customer`, and `Dim_SalesRep` on their
  respective keys, all single-direction Dim → Fact. `Dim_Date` is marked as a date table,
  which is what unlocks the `Sales PY`/`Sales YoY %`/`Sales PM` time-intelligence
  measures. Core measures (`Sales Amount`, `COGS`, `Gross Profit`, `Gross Margin %`, etc.)
  live in a dedicated `Measure` table rather than being scattered across the fact
  table.
- **Filtering** — each page has its own slicer panel in the left rail; selections apply
  only to that page, not globally across the whole report.
- **Navigation** — page tabs are intentionally hidden for a cleaner viewing experience.
  Moving between pages only happens through the on-canvas buttons (Main Menu → a page,
  and a "Main Menu" button on each page to go back).
