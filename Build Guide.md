# Sales Performance Dashboard — Build Guide

**Scenario:** You're the BI analyst for **Harvest Grove Foods**, a fictional poultry
processor/distributor. Leadership wants a monthly view of sales performance across
regions, customers, and product lines, including visibility into a supply disruption
that hit the business in early 2025.

This guide walks through building the report in Power BI Desktop from the CSVs in
`/data`. Nothing here is pre-built — that's intentional, so the exercise proves you can
model data and write DAX, not just open a file someone else made.

## 1. Data model

Files (all in `/data`):

| File | Grain | Role |
|---|---|---|
| `Fact_Sales.csv` | one row per order line | Fact table |
| `Dim_Date.csv` | one row per calendar day, 2024-01-01 → 2026-06-30 | Date dimension |
| `Dim_Product.csv` | one row per product | Product dimension |
| `Dim_Customer.csv` | one row per customer | Customer dimension |
| `Dim_SalesRep.csv` | one row per sales rep | Sales rep dimension |

**Import:** Get Data → Text/CSV for each file. In Power Query, set data types explicitly
(don't trust auto-detect): `Fact_Sales[OrderDate]` → Date, `Quantity` → Whole Number,
`ListPrice`/`DiscountPct` → Decimal Number. Same for `Dim_Date[Date]`.

**Relationships** (Model view) — all single-direction, Dim → Fact:

- `Dim_Date[Date]` → `Fact_Sales[OrderDate]` (1 to many)
- `Dim_Product[ProductID]` → `Fact_Sales[ProductID]` (1 to many)
- `Dim_Customer[CustomerID]` → `Fact_Sales[CustomerID]` (1 to many)
- `Dim_SalesRep[SalesRepID]` → `Fact_Sales[SalesRepID]` (1 to many)

**Mark `Dim_Date` as a Date Table**: select the table → Table tools → "Mark as date
table" → pick the `Date` column. This unlocks time-intelligence functions
(`SAMEPERIODLASTYEAR`, `DATEADD`, etc.) — skipping this is the single most common reason
a portfolio DAX measure silently returns blank.

Build a star schema, not a single flat table — this is the thing reviewers actually
check for.

## 2. DAX measures

Create a dedicated measures table (New Table → name it `_Measures`, no columns needed)
and put everything here rather than scattering measures across the fact table.

```dax
Sales Amount =
SUMX ( Fact_Sales, Fact_Sales[Quantity] * Fact_Sales[ListPrice] * (1 - Fact_Sales[DiscountPct]) )

COGS =
SUMX ( Fact_Sales, Fact_Sales[Quantity] * RELATED ( Dim_Product[UnitCost] ) )

Gross Profit = [Sales Amount] - [COGS]

Gross Margin % = DIVIDE ( [Gross Profit], [Sales Amount] )

Cases Sold = SUM ( Fact_Sales[Quantity] )

Order Count = DISTINCTCOUNT ( Fact_Sales[OrderID] )

Avg Order Value = DIVIDE ( [Sales Amount], [Order Count] )

Active Customers = DISTINCTCOUNT ( Fact_Sales[CustomerID] )

Sales PY = CALCULATE ( [Sales Amount], SAMEPERIODLASTYEAR ( Dim_Date[Date] ) )

Sales YoY % = DIVIDE ( [Sales Amount] - [Sales PY], [Sales PY] )

Sales PM =
CALCULATE ( [Sales Amount], DATEADD ( Dim_Date[Date], -1, MONTH ) )

Sales MoM % = DIVIDE ( [Sales Amount] - [Sales PM], [Sales PM] )

Sales Rolling 3M =
CALCULATE ( [Sales Amount], DATESINPERIOD ( Dim_Date[Date], MAX ( Dim_Date[Date] ), -3, MONTH ) )

Discount Given =
SUMX ( Fact_Sales, Fact_Sales[Quantity] * Fact_Sales[ListPrice] * Fact_Sales[DiscountPct] )
```

Format `Gross Margin %`, `Sales YoY %`, `Sales MoM %` as percentages (Measure tools →
Format). Format `Sales Amount`, `COGS`, `Gross Profit` as currency.

## 3. Report pages

### Page 1 — Executive Overview
- **KPI cards** across the top: `Sales Amount`, `Sales YoY %`, `Gross Margin %`,
  `Active Customers`. Use conditional formatting (font color) on the YoY card — green if
  positive, red if negative.
- **Line chart**: `Sales Amount` by `Dim_Date[YearMonth]`, with a second line for
  `Sales PY` so the comparison is visible at a glance.
- **Bar chart**: `Sales Amount` by `Dim_Customer[Region]`.
- **Table or bar**: Top 5 products by `Sales Amount` (use a Top N filter on the visual).
- **Slicers**: `Dim_Date[Year]`, `Dim_Customer[Region]`, `Dim_Product[Category]`.
- Add a **text box** near the dip in the line chart: *"Feb–Apr 2025: simulated fresh
  poultry supply disruption — volume recovered by Q3."* Annotating a real pattern in the
  data, rather than a flat trend line, is what makes this look like an actual business
  dashboard instead of a demo.

### Page 2 — Product Performance
- **Matrix**: rows = `Category` → `ProductName`, values = `Sales Amount`, `Cases Sold`,
  `Gross Margin %`. Apply data bars to `Sales Amount`.
- **Treemap**: `Sales Amount` by `Category`.
- **Scatter chart**: `Cases Sold` (x) vs `Gross Margin %` (y), one bubble per product,
  sized by `Sales Amount` — this surfaces high-volume/low-margin products at a glance.

### Page 3 — Customer & Region Analysis
- **Filled map or bar chart**: `Sales Amount` by `State`.
- **Table**: `CustomerType` × `Sales Amount`, `Order Count`, `Avg Order Value`.
- **Sales rep leaderboard**: bar chart, `Sales Amount` by `SalesRepName`, sorted
  descending.
- **Drillthrough page**: right-click a customer → "Drill through" to a detail page
  showing that customer's order history table and a small trend line. Set this up via
  Format pane → Drillthrough fields = `CustomerName`.

### Page 4 (optional) — Trend Deep Dive
- **Decomposition tree** on `Sales Amount`, exploring by `Region → CustomerType →
  Category` — this visual specifically demonstrates you know how to let a stakeholder
  self-serve "why did this number move."

## 4. Polish that reviewers notice
- Apply a consistent theme (View → Themes) rather than default colors.
- Turn off gridlines/borders you don't need; align visuals to a grid.
- Add tooltips (a small tooltip page showing MoM trend) on the KPI cards.
- Use `Sales YoY %` conditional formatting instead of just a plain number — shows you
  think about how a metric will be *read*, not just calculated.
