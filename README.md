# Integrated Plant Operations & Supply Chain Logistics Analytics (Power BI)

An end-to-end Power BI analytics solution designed to monitor raw material procurement, supplier On-Time In-Full (OTIF) performance, inventory reorder thresholds (EOQ, Safety Stock, ROP), and inbound logistics costs across multi-plant steel/DRI operations.

---

## Business Problem & Objectives
In heavy manufacturing and sponge iron plants, inbound raw material delays and railway rake detentions directly increase demurrage penalties and threaten kiln continuity. This 3-page interactive dashboard consolidates 240 shipment records, 8 suppliers, 6 raw materials, and 6 transport routes to answer three operational questions:
1. **Executive Health:** Are raw materials arriving On-Time and In-Full (OTIF), and how are freight and demurrage costs trending?
2. **Inventory & Supplier Control:** Which materials have breached their Reorder Point (ROP) or Safety Stock buffers, and which vendors are driving delays and rejections?
3. **Logistics Bottlenecks:** Which origin routes and transport modes (Rail Rake vs. Road Tippers) generate the highest cost per MT and demurrage penalties?

---

## Data Architecture (5-Table Star Schema)
* **Fact Table:** `Fact_Operations_Logistics` (240 shipments tracking ordered, received, and rejected tonnage, freight cost, demurrage, and Power Query engineered flags: `Actual_TAT_Days`, `Delay_Days`, `Is_On_Time`, `Is_In_Full`, `Is_OTIF`)
* **Dimension Tables:** `Dim_Vendor`, `Dim_Material`, `Dim_Route_Plant`, and `Dim_Date` connected via `1:*` single-direction relationships (`Dimension -> Fact`), plus a dedicated `_Measures` table holding 19 DAX measures.

![Star Schema Data Model](Plant_Operations_Logistics_Analytics_3.png)

---

## Dashboard Pages & Key Insights

### Page 1: Executive Overview
* **Baseline Performance:** Moved **45,115 MT** across **240 shipments** with **81.3% On-Time Delivery**, **62.9% OTIF**, **2.9 days** average Turnaround Time (TAT), and **₹38.57M** total logistics spend (**₹37.64M** freight + **₹936K** demurrage).
* **Plant Split:** **Ghugus DRI Plant** accounts for **76.6% (~35K MT)** of inbound volume, while **Konsari Steel Plant** accounts for **23.4% (~11K MT)**.

![Executive Overview](Plant_Operations_Logistics_Analytics.png)

### Page 2: Inventory & Vendors Scorecard
* **Dynamic Inventory Alerts:** DAX-driven conditional formatting flags **Thermal Coal (GCV 4800)** (`1,450 MT` closing stock vs. `2,720 MT` ROP) and **Dolomite Flux** (`380 MT` vs. `650 MT` ROP) under **`CRITICAL - REORDER`**, while four other materials sit in **`REORDER TRIGGERED`**.
* **Vendor Benchmarking:** **Vidarbha Mineral & Mining Corp** leads with **~75% OTIF** and a **1.6-day** average TAT, whereas Tier-3 supplier **Korba Bulk Energy Suppliers** trails at **~29% OTIF**, **0.80% rejection**, and **₹2,16,000** in demurrage.

![Inventory & Vendors Scorecard](Plant_Operations_Logistics_Analytics_1.png)

### Page 3: Route & Demurrage Analysis
* **Rail Rake Bottleneck:** Rail rake corridors account for **84.6% (₹7,92,000)** of total demurrage penalties—led by **Korba Coalfield Siding (`R003`, ₹5,04,000)** and **Raipur Industrial Hub (`R005`, ₹2,88,000)**.
* **Mode Comparison:** Road Tippers average **2.1 days TAT** at roughly half the freight cost per MT compared to long-haul Rail Rakes (**4.5 days TAT**).

![Route & Demurrage Analysis](Plant_Operations_Logistics_Analytics_2.png)

---

## Core DAX Measures Implemented
* `OTIF % = DIVIDE(SUM(Fact_Operations_Logistics[Is_OTIF]), [Total Shipments], 0)`
* `EOQ (MT) = SUMX(Dim_Material, SQRT(DIVIDE(2 * Dim_Material[Annual_Demand_MT] * Dim_Material[Ordering_Cost_INR], Dim_Material[Holding_Cost_INR], 0)))`
* `Safety Stock (MT) = SUMX(Dim_Material, (Dim_Material[Max_Daily_Usage_MT] * Dim_Material[Max_Lead_Time_Days]) - (Dim_Material[Avg_Daily_Usage_MT] * Dim_Material[Avg_Lead_Time_Days]))`
* `Reorder Point (MT) = SUMX(Dim_Material, Dim_Material[Avg_Daily_Usage_MT] * Dim_Material[Avg_Lead_Time_Days]) + [Safety Stock (MT)]`
* `Freight Cost per MT = DIVIDE([Total Freight Cost], [Total Received MT], 0)`

---

## Tools Used
* **Power BI Desktop** (Power Query M ETL, Star Schema Data Modeling, DAX, Conditional Formatting, Page Navigator)
* **Microsoft Excel** (Multi-sheet relational operational dataset)
