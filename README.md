# Energy & Gas Distribution — Power BI Dashboards

A three-page Power BI report for an LP gas distribution business, built to answer three different audiences: **leadership**, **finance** and **operations**. Each page turns a transactional service-level dataset (2025–2026) into decision-ready KPIs, trends and breakdowns by plant, customer type and delivery unit.

> **Note:** The data model, source files and `.pbix` are not included in this repository for confidentiality reasons. All company identifiers have been removed. The report interface is in Spanish; descriptions below are in English.

**Tools:** Power BI Desktop · DAX · Power Query · Data modeling (star schema)

---

## 1. Executive Overview (Dirección)

![Executive Overview dashboard](images/executive-overview.png)

**Business question:** *How is the business performing overall, and where does revenue come from?*

| KPI | Value shown | Definition |
|---|---|---|
| Total Sales | $11.59M | Sum of sales amount |
| Total Services | 2,400 | Count of service orders |
| Active / Cancelled / Delivered | 316 / 197 / 1,805 | Services filtered by status |

**Visuals and insights**
- **Service trend:** monthly evolution of total, delivered, active and cancelled services, to spot drops in fulfilment or spikes in cancellations.
- **Cumulative sales growth (YTD):** running year-to-date revenue that resets every January, making year-over-year pacing easy to compare.
- **Plant performance table:** delivered services and delivered sales by plant, with data bars for quick ranking.
- **Sales by customer type:** commercial customers account for ~92% of revenue, highlighting customer concentration risk.

---

## 2. Finance (Finanzas)

![Finance dashboard](images/finance.png)

**Business question:** *Are sales growing versus last year, and how much is each customer segment worth?*

| KPI | Value shown | Definition |
|---|---|---|
| Total Sales | $11.59M | Sum of sales amount |
| Prior-Year Sales | $5.89M | Same period last year (time intelligence) |
| Average Delivered Sale | $6.42K | Average ticket for delivered services only |

**Visuals and insights**
- **Sales by month and by year:** seasonality and annual comparison.
- **Average ticket by customer type and unit type** (stationary tank vs. portable cylinder): commercial stationary customers have an average ticket of ~$12.2K, far above residential segments, which supports prioritising them in pricing and retention.

---

## 3. Operations (Operaciones)

![Operations dashboard](images/operations.png)

**Business question:** *How much volume is each plant and delivery unit moving, and how is workload distributed?*

| KPI | Value shown | Definition |
|---|---|---|
| Active Services | 316 | Services currently in progress |
| Total Liters Dispensed | 894K | Sum of liters delivered |
| Total Kilograms Sold | 482.77K | Liters × 0.54 (LP gas density conversion) |

**Visuals and insights**
- **Liters by plant (treemap):** share of total volume per plant.
- **Total services by plant:** workload comparison across the eight plants.
- **Active services by plant and unit type:** stationary vs. portable split.
- **Top delivery units by liters:** ranking of individual trucks/units to identify the most and least productive assets.

---

## DAX Highlights

Measures are organised in dedicated measure tables per area (Executive, Finance, Operations). Key patterns used:

```dax
-- Filter context with CALCULATE
Delivered Services =
CALCULATE ( [Total Services], fact_table_dataset[status] = "ENTREGADO" )

-- Safe ratios with DIVIDE
Cancellation Rate =
DIVIDE ( [Cancelled Services], [Total Services], 0 )

-- Share of total by removing a filter with ALL
% Sales by Customer =
DIVIDE (
    [Total Sales],
    CALCULATE ( [Total Sales], ALL ( fact_table_dataset[tipo_de_cliente] ) ),
    0
)

-- Time intelligence
Prior-Year Sales =
CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( fact_table_dataset[fecha_service].[Date] ) )

Cumulative Sales (YTD) =
CALCULATE ( [Total Sales], DATESYTD ( fact_table_dataset[fecha_service].[Date] ) )

-- Unit conversion for operations
Total Kilograms Sold = [Total Liters Dispensed] * 0.54
```

*(Measure names are translated to English here; the original report uses Spanish names.)*

## Skills Demonstrated

- Translating business questions into KPIs for different stakeholders (leadership, finance, operations)
- DAX: `CALCULATE`, `DIVIDE`, `ALL`, `SAMEPERIODLASTYEAR`, `DATESYTD`
- Interactive filtering with year and month slicers across all pages
- Cost and revenue analysis by segment, plant and asset
- Clear, consistent dashboard design for executive reporting

## Author

**Emilio Riverón** — Finance & Business Intelligence
