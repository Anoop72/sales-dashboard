# DAX Measures — Sales Performance Dashboard

All DAX measures used in this Power BI project, organized by category.

---

## 1. Revenue Measures

```dax
-- Basic total revenue
Total Revenue = SUM(Sales[Revenue])

-- Revenue for current year to date
Revenue YTD = TOTALYTD([Total Revenue], 'Date'[Date])

-- Revenue for same period last year
Revenue LY = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))

-- Revenue for previous month
Revenue PM = CALCULATE([Total Revenue], PREVIOUSMONTH('Date'[Date]))

-- Revenue for previous quarter
Revenue PQ = CALCULATE([Total Revenue], PREVIOUSQUARTER('Date'[Date]))

-- Revenue % of total (used in segment breakdown)
Revenue % of Total =
DIVIDE(
    [Total Revenue],
    CALCULATE([Total Revenue], ALL(Sales)),
    0
)
```

---

## 2. Growth & Variance Measures

```dax
-- Year over Year growth %
YoY Growth % =
DIVIDE(
    [Total Revenue] - [Revenue LY],
    [Revenue LY],
    0
)

-- Month over Month growth %
MoM Growth % =
DIVIDE(
    [Total Revenue] - [Revenue PM],
    [Revenue PM],
    0
)

-- Revenue vs Target variance
Revenue vs Target =
[Total Revenue] - [Total Target]

-- Revenue vs Target %
Revenue vs Target % =
DIVIDE([Total Revenue], [Total Target], 0)
```

---

## 3. Profitability Measures

```dax
-- Total Cost of Goods Sold
Total COGS = SUM(Sales[Cost])

-- Gross Profit
Gross Profit = [Total Revenue] - [Total COGS]

-- Gross Margin %
Gross Margin % =
DIVIDE(
    [Gross Profit],
    [Total Revenue],
    0
)
```

---

## 4. Orders & Volume Measures

```dax
-- Total number of orders
Orders Closed = COUNTROWS(Sales)

-- Total quantity sold
Total Quantity = SUM(Sales[Quantity])

-- Average deal size
Avg Deal Size = DIVIDE([Total Revenue], [Orders Closed], 0)

-- Average order quantity
Avg Order Qty = DIVIDE([Total Quantity], [Orders Closed], 0)
```

---

## 5. Sales Rep Performance Measures

```dax
-- Total quota assigned
Total Quota = SUM(Quota[QuotaAmount])

-- Attainment % per rep
Attainment % = DIVIDE([Total Revenue], [Total Quota], 0)

-- KPI status color based on attainment
KPI Status =
IF([Attainment %] >= 1, "On Track",
IF([Attainment %] >= 0.8, "At Risk", "Behind"))

-- KPI color for conditional formatting
KPI Color =
IF([Attainment %] >= 1, "Green",
IF([Attainment %] >= 0.8, "Amber", "Red"))
```

---

## 6. Segment-wise Revenue Measures

```dax
-- Enterprise segment revenue
Revenue Enterprise =
CALCULATE([Total Revenue], Product[Segment] = "Enterprise")

-- Pro Suite segment revenue
Revenue Pro Suite =
CALCULATE([Total Revenue], Product[Segment] = "Pro Suite")

-- Starter segment revenue
Revenue Starter =
CALCULATE([Total Revenue], Product[Segment] = "Starter")
```

---

## 7. Time Intelligence Measures

```dax
-- Quarter to date revenue
Revenue QTD = TOTALQTD([Total Revenue], 'Date'[Date])

-- Month to date revenue
Revenue MTD = TOTALMTD([Total Revenue], 'Date'[Date])

-- Rolling 3 months revenue
Revenue Rolling 3M =
CALCULATE(
    [Total Revenue],
    DATESINPERIOD('Date'[Date], LASTDATE('Date'[Date]), -3, MONTH)
)

-- Rolling 12 months revenue
Revenue Rolling 12M =
CALCULATE(
    [Total Revenue],
    DATESINPERIOD('Date'[Date], LASTDATE('Date'[Date]), -12, MONTH)
)
```

---

## 8. Date Table (DAX Generated)

```dax
DateTable =
VAR MinDate = MIN(Sales[OrderDate])
VAR MaxDate = MAX(Sales[OrderDate])
RETURN
ADDCOLUMNS(
    CALENDAR(MinDate, MaxDate),
    "Year", YEAR([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Month Number", MONTH([Date]),
    "Week Number", WEEKNUM([Date]),
    "Day", DAY([Date]),
    "Weekday", FORMAT([Date], "DDD"),
    "Is Weekend", IF(WEEKDAY([Date], 2) > 5, TRUE, FALSE)
)
```

---

## 9. Row-Level Security (RLS)

```dax
-- Applied on Region table to filter by logged-in user
[RegionManager Email] = USERPRINCIPALNAME()
```

---

## Key DAX Functions Used

| Function | Purpose |
|---|---|
| `SUM` | Basic column aggregation |
| `CALCULATE` | Modify filter context |
| `FILTER` | Apply custom row filters |
| `ALL` | Remove all filters from table/column |
| `ALLEXCEPT` | Remove all filters except specified column |
| `REMOVEFILTERS` | Clean filter removal (modern syntax) |
| `DIVIDE` | Safe division with alternate result |
| `SUMX` | Row-by-row iteration and sum |
| `COUNTROWS` | Count rows in a table |
| `TOTALYTD` | Year-to-date aggregation |
| `TOTALQTD` | Quarter-to-date aggregation |
| `TOTALMTD` | Month-to-date aggregation |
| `SAMEPERIODLASTYEAR` | Same period in previous year |
| `PREVIOUSMONTH` | Previous month context |
| `DATEADD` | Shift date by period |
| `DATESINPERIOD` | Rolling period calculation |
| `IFERROR` | Handle errors gracefully |
| `IF / ISBLANK` | Conditional logic |
| `USERPRINCIPALNAME` | Current logged-in user (for RLS) |
| `FORMAT` | Format values as text |
| `CALENDAR` | Generate date table |
| `ADDCOLUMNS` | Add computed columns to a table |
