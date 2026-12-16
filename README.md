# 🚗 SwiftAuto Traders: Dealership Sales & Service Analytics

## 📌 Project Overview
Acting as a Data Analyst for **SwiftAuto Traders**, a regional chain of car dealerships, I analyzed historical vehicle sales, dealership profitability, and service recall metrics. The project combines **Microsoft Excel** for multi-dimensional pivot chart reporting and **IBM Cognos Analytics** for interactive executive dashboards.

- **Data Source:** [IBM Accelerator Catalog — Automotive Dataset](https://community.ibm.com/accelerators/?context=analytics&type=Data&product=Cognos%20Analytics&industry=Automotive)
- **Tools Used:** Microsoft Excel (Pivot Tables & Charts), IBM Cognos Analytics (Interactive Dashboards)

---

## 📊 Part 1: Excel Sales & Profit Visualizations (`CarSalesByModelEnd.xlsx`)
Using Pivot Tables across four worksheets, I built custom visualizations to track dealership and model performance from 2018 to 2019 (**21,597 total units sold** | **$29.97M total profit** in the Excel subset):

1. **Quantity Sold by Dealer ID (Sorted Bar Chart):** Ranked all 10 dealerships by sales volume, identifying **Dealer 1288 (2,644 units)** and **Dealer 1301 (2,523 units)** as top volume performers.
2. **Profit by Date and Model (Line Chart):** Tracked monthly profit trajectories across all 5 car models, highlighting **Salish ($12.46M total profit)** as the top revenue-generating model.
3. **Profit by Year and Dealer ID (Column Chart):** Compared 2018 vs. 2019 dealership profitability ($15.17M vs. $14.80M), showing **Dealer 1288** leading both years.
4. **Profit of Hudson Models by Dealer ID (Formatted Line Chart):** Isolated Hudson model performance ($5.06M total profit) across all dealership locations.

### Top Dealership Performance Summary (2018–2019 Excel Subset)

| Dealer ID | Quantity Sold | 2018 Profit | 2019 Profit | Total Profit |
| :--- | :---: | :---: | :---: | :---: |
| **1288** | 2,644 | $1,862,804 | $1,810,750 | **$3,673,554** |
| **1301** | 2,523 | $1,782,084 | $1,721,338 | **$3,503,421** |
| **1224** | 2,422 | $1,684,246 | $1,648,825 | **$3,333,071** |
| **1215** | 2,238 | $1,546,386 | $1,539,600 | **$3,085,986** |
| **1217** | 2,158 | $1,477,023 | $1,468,763 | **$2,945,785** |
| **All Other Dealers (5)** | 9,612 | $6,818,586 | $6,608,463 | **$13,427,049** |
| **Grand Total** | **21,597** | **$15,171,129** | **$14,797,738** | **$29,968,866** |

---

## 📈 Part 2: IBM Cognos Analytics Dashboards
Using the `Auto group data module` in IBM Cognos Analytics, I designed a two-tab executive dashboard covering Sales KPIs and Service quality metrics:

### 1. Sales Dashboard
- **Headline KPIs:** **$78.4M** Total Profit | **58,118** Total Quantity Sold | **19.373** Average Quantity Sold
- **Visualizations:** Horizontal bar chart of Quantity Sold by Model and ascending column chart of Profit by Dealer ID.

![Sales Dashboard](sales-dashboard.png)

### 2. Service Dashboard
- **Recalls by Model (Column Chart):** Identifies recall frequency across Beaufort, Champlain, Hudson, Labrador, and Salish models.
- **Customer Sentiment (Treemap):** Compares Positive, Neutral, and Negative customer review volumes.
- **Monthly Quantity Sold vs. Profit (Line & Column Chart):** Tracks seasonal volume fluctuations against monthly profit margins.
- **Recalls by Model & Affected System (Heatmap):** Pinpoints defect concentrations across vehicle subsystems (e.g., Engine, Electrical, Brakes) to prioritize quality improvements.

![Service Dashboard](service-dashboard.png)

---

## 📂 Repository Files
- `CarSalesByModelEnd.xlsx` — Completed Excel workbook containing Pivot Tables and custom charts
- `sales-dashboard.png` — IBM Cognos Analytics Sales KPI dashboard view
- `service-dashboard.png` — IBM Cognos Analytics Service & Recalls dashboard view
ytics dashboard analyzing dealership car sales, profit trends, and vehicle recalls.
