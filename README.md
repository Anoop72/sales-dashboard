# 📊 Sales Performance Dashboard

An interactive Sales Analytics Dashboard built with HTML, CSS, and Chart.js to visualize key business metrics across products, regions, and sales representatives.

![Dashboard Preview](screenshots/dashboard.png)

🔗 **[View Live Dashboard](https://anoop72.github.io/sales-dashboard/)**

---

## 🛠️ Tech Stack

| Layer              | Technology                          |
|---------------------|--------------------------------------|
| Visualization        | HTML / CSS / Chart.js               |
| Data Modeling Concept | Star Schema (Fact + Dimension tables) |
| Formula Logic         | DAX-style measures (documented separately) |
| Source Data           | CSV                                  |

---

## ⭐ Key Features

- **KPI Cards** — Total Revenue, Gross Margin %, Orders Closed, Avg Deal Size
- **Trend Chart** — Monthly Revenue vs Target vs Last Year (line chart)
- **Segment View** — Revenue breakdown by product segment (donut chart)
- **Product Ranking** — Top products by revenue (horizontal bar chart)
- **Rep Performance Table** — Revenue, attainment %, and status (On Track / At Risk / Behind)

---

### KPI Cards Close-up
![KPI Cards](screenshots/kpi_cards.png)

## 📐 Data Model (Concept)

The dashboard is designed around a Star Schema approach:

- **Fact Table** — Sales (Order ID, Date Key, Product ID, Rep ID, Revenue, Quantity, Cost)
- **Date Dimension** — Year, Quarter, Month, Week
- **Product Dimension** — Product ID, Name, Category, Segment
- **Rep Dimension** — Rep ID, Name, Region, Quota
- **Region Dimension** — Region ID, Country, Territory

DAX-style measure logic used for this model is documented in [`DAX_Measures.md`](./DAX_Measures.md), including Total Revenue, Gross Margin %, YoY Growth %, YTD Revenue, and Attainment %.

---

## 📁 Project Structure

```
sales-dashboard/
├── index.html          → Interactive dashboard (Chart.js)
├── README.md            → Project overview
├── DAX_Measures.md      → Documented DAX-style formula logic
├── SalesData.csv        → Sample sales dataset
└── screenshots/
    ├── dashboard.png     → Full dashboard preview
    └── kpi_cards.png     → KPI section close-up
```

---

## 🚀 How to Run

1. Clone the repository
2. Open `index.html` in any browser
3. Explore the dashboard

---

## 📌 Note

This is the HTML/Chart.js version of the dashboard. A Power BI Desktop (`.pbix`) version with full star-schema data modeling and Row-Level Security is in progress and will be added soon.

---

## 📬 Contact

Feel free to connect on [LinkedIn](https://www.linkedin.com/in/anoop-ch168) or raise an issue if you have any questions!
