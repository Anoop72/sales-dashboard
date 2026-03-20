# 📊 Sales Performance Dashboard — Power BI

An end-to-end Sales Analytics Dashboard built in Power BI to track and visualize key business metrics across products, regions, and sales representatives.

---

## 🔧 Tech Stack

| Layer | Technology |
|---|---|
| BI Tool | Power BI Desktop & Power BI Service |
| Formula Language | DAX (Data Analysis Expressions) |
| Query Language | Power Query (M Language) |
| Data Model | Star Schema (Fact + Dimension tables) |
| Visualization | HTML / Chart.js (preview version) |
| Source Data | Excel / CSV |

---

## 📌 Key Features

- **KPI Cards** — Total Revenue, Gross Margin %, Orders Closed, Avg Deal Size
- **Time Analysis** — MTD, QTD, YTD, Year-over-Year comparisons
- **Trend Charts** — Monthly Revenue vs Target vs Last Year (line chart)
- **Segment View** — Revenue breakdown by product segment (donut chart)
- **Product Ranking** — Top products by revenue (horizontal bar chart)
- **Rep Tracker** — Sales rep attainment % with Green / Amber / Red status
- **Security** — Row-Level Security (RLS) for role-based data access
- **Deployment** — Published to Power BI Service with scheduled refresh

---

## 📐 DAX Measures Used

```dax
-- Total Revenue
Total Revenue = SUM(Sales[Revenue])

-- Gross Margin %
Gross Margin % = DIVIDE([Total Revenue] - [Total COGS], [Total Revenue])

-- Revenue Last Year
Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))

-- YoY Growth %
YoY Growth % = DIVIDE([Total Revenue] - [Revenue LY], [Revenue LY])

-- YTD Revenue
Revenue YTD = TOTALYTD([Total Revenue], 'Date'[Date])

-- Attainment %
Attainment % = DIVIDE([Actual Sales], [Quota], 0)

-- KPI Status Color
KPI Color =
IF([Attainment %] >= 1, "Green",
IF([Attainment %] >= 0.8, "Amber", "Red"))

-- Revenue % of Total
Revenue % of Total =
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(Sales)))
```

---

## 📁 Project Structure

```
sales-dashboard-powerbi/
│
├── SalesDashboard.pbix          ← Main Power BI file
├── README.md                    ← Project description
├── DAX_Measures.md              ← All DAX formulas documented
├── index.html                   ← HTML preview of dashboard
│
├── data/
│   └── SalesData.xlsx           ← Sample data file
│
└── screenshots/
    ├── dashboard.png            ← Full dashboard view
    ├── kpi_cards.png            ← KPI section
    └── data_model.png           ← Star schema model
```

---

## 📊 Dashboard Preview

![Sales Dashboard Preview](screenshots/dashboard.png)

> Open `index.html` in your browser to see the interactive HTML preview of the dashboard.

---

## 🗃️ Data Model

The project uses a **Star Schema** with:

- **Fact Table** — Sales (Order ID, Date Key, Product ID, Rep ID, Revenue, Quantity, Cost)
- **Date Dimension** — Full calendar table with Year, Quarter, Month, Week columns
- **Product Dimension** — Product ID, Name, Category, Segment
- **Rep Dimension** — Rep ID, Name, Region, Quota
- **Region Dimension** — Region ID, Country, Territory

---

## 🔐 Row-Level Security (RLS)

RLS is implemented so each regional manager sees only their region's data:

```dax
[Region] = USERPRINCIPALNAME()
```

---

## 🚀 How to Run

1. Download and install **Power BI Desktop** (free) from microsoft.com
2. Open `SalesDashboard.pbix`
3. If prompted, update the data source path to your local `data/SalesData.xlsx`
4. Click **Refresh** to load data
5. Explore the dashboard!

**OR** — open `index.html` in any browser for the HTML preview version.

---

## 📬 Contact

Feel free to connect on [LinkedIn](#) or raise an issue if you have any questions!
