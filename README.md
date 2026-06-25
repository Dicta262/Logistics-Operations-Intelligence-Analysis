# 🚛 Logistics Operations Intelligence Analytics

---

## A Power BI Capstone Project by Benedicta Izegbue

## 📌 Project Background
The Logistics Operations Intelligence Analytics is a comprehensive Power BI analytics solution developed for a trucking and logistics company. The project provides end-to-end operational visibility across revenue performance, fleet utilization, route profitability, maintenance management, driver productivity, customer value, and safety risk analysis.
Designed as a multi-page business intelligence solution, the project transforms complex operational data into actionable insights that support strategic decision-making and operational efficiency improvements.
### Industry: Transportation & Logistics 
### Tool: Microsoft Power BI 
### Scope: End-to-end operational intelligence

---

## 🎯 Business Problem Statement
Trucking and logistics operations generate data across dozens of systems — driver records, trip logs, fuel purchases, maintenance records, safety incidents, and customer accounts — yet this data rarely speaks to each other in a way that supports decision-making.
The core business problems this project addresses are:
•	Revenue leakage — identifying which routes, load types, and booking methods yield the best and worst margins
•	Fleet inefficiency — understanding where idle time, fuel waste, and underutilized trucks are draining profitability
•	Driver productivity gaps — connecting driver experience and tenure with output metrics like revenue per driver and on-time delivery rate
•	Rising maintenance costs — determining whether ageing trucks are costing more to maintain than they earn in revenue
•	Safety & liability exposure — quantifying the financial impact of incidents, particularly those classified as preventable
•	Customer value gaps — identifying high-potential customers whose actual revenue falls short of their annual revenue potential

---

## 🛠 Tech Stack

| Tool | Purpose |
|--------|---------|
| Microsoft Power BI Desktop | Dashboard Development & Visualization |
| Power Query (M Language) | Data Ingestion, Transformation & Cleaning |
| DAX | KPI Creation & Time Intelligence |
| Microsoft Excel / CSV | Source Data Format |
| GitHub | Documentation & Version Control |

---

## About the Data
The project utilizes **14 interconnected tables** containing over **542,000 records** covering all major operational domains of a logistics business. Below is a summary of each table's structure and volume.

| Table | Column | Rows | Blanks | Description |
|--------|---------|---------|---------|---------|
| Customers | 8 | 200 | — | Customer accounts including tier, type, revenue potential, and account status |
| Delivery_Events |16 | 170,821 | — | Event-level delivery tracking with scheduled vs. actual times and facility linkage |
| Driver_Monthly_Metrics | 9 | 4,465 | — | Monthly aggregated performance per driver — revenue, trips, idle hours, on-time rate |
| Driver | 12 | 151 | 124 | Driver profiles, employment status, tenure, and terminal assignment |
| Facilities | 9 | 51 | — | Terminal and depot details including geolocation, operating hours, and dock count |
| Fuel_Purchases | 11 | 196,443 | — | Granular fuel purchase records by driver, location, gallons, and cost per gallon |
| Loads | 12 | 85,411 | — | Load records with revenue, fuel surcharge, accessorial charges, booking type, and route|
| Maintenance_Records | 12 | 2,921 | — | Cost, labor hours, parts cost, and service type per maintenance event |
| Routes | 9 | 59 | — | Route master data with origin/destination, distance, and base rate per mile |
| Safety_Incidents | 15 | 171 | 2 | Incident logs including claim amounts, cargo damage, and at-fault flags
| Trailers | 9 | 181 | — | Trailer inventory with type, status, dimensions, and acquisition details |
| Trips | 12 | 85,411 | 5,066 | Individual trip records with distance, fuel used, idle time, duration, and load linkage |
| Truck_Utilization_Metrics | 10 | 3,313 | — | Aggregated truck-level metrics — miles, utilization rate, downtime, maintenance events |
| Trucks | 11 | 121 | — | Fleet register with make, model year, status, fuel type, and home terminal |

---

## 🗂️ Schema & Relationships
The data model follows a **Snowflake Schema** with Trips and Loads serving as the central fact tables, connected outward to dimension tables across all operational domains. A dedicated Date Table enables all time-intelligence calculations via USERELATIONSHIP and SAMEPERIODLASTYEAR.

---

### DATA MODEL
Figure 1: Full data model showing all 14 tables and their relationships. The central fact tables (Trips, Loads) connect to dimension tables for Drivers, Trucks, Routes, Customers, Facilities, and the Date Table.
![Data Model](dashboard_images/data_modeling.png)

---

## Key Relationships At A Glance

| From Table | To Table | Key | Type | 
|--------|---------|---------|---------|
| Trips | Loads | Load_ID | Many-to-One | 
| Trips | Drivers | Driver_ID | Many-to-One | 
| Trips | Trucks | Truck_ID | Many-to-One | 
| Trips | Date Table | Dispatch_Date | Many-to-One | 
| Loads | Route | Route_ID | Many-to-One | 
| Loads | Customer | Customer_ID | Many-to-One | 
| Loads | Date Table | Load_Date | Inactive (via USERELATIONSHIP) | 
| Driver_Monthly_Metrics | Driver_ID | Driver_ID | Many-to-One | 
| Maitenance_Records | Trucks | Truck_ID | Many-to-One | 
| Truck_Utilization_Metrics | Trucks | Truck_ID | Many-to-One | 
| Safety_Incidents | Trucks | Truck_ID | Many-to-One | 
| Delivery_Events | Facilities | Facility_ID | Many-to-One | 
| Fuel_Purchases | Drivers | Driver_ID | Many-to-One | 

---

## 🧹 Data Preparation

All data transformation was performed in Power Query before loading into the data model. The following steps were applied across the dataset:
1.	Column profiling — Assessed data types, null counts, and value distributions for all 14 tables using Power Query's Column Quality and Column Distribution views.
2.	Type enforcement — Corrected misclassified data types (e.g., date columns stored as text, numeric IDs stored as decimals).
3.	Null handling — Applied context-appropriate strategies per table: 
•	Rows with null primary keys were removed.
•	Nullable metric columns (e.g., idle hours, parts cost) were replaced with 0 where nulls represented no activity.
•	Sparse driver records (124 blanks in Drivers) were retained but flagged for downstream filtering.
4.	Date table construction — A fully calculated Date Table was created in DAX using CALENDARAUTO() with extended columns for Year, Month, Month Name, Quarter, and Week — enabling all time-intelligence measures.
5.	Relationship activation — Inactive relationships (e.g., Loads[Load_Date] to Date Table) were configured for selective activation via USERELATIONSHIP inside DAX measures.
6.	Calculated columns — Added derived fields such as Full Name (Drivers), Truck Age, and Revenue Category to support report-level filtering and visualization.

---

### 📋 Cleaning Notes

| Table | Issue | Resolution |
|--------|---------|---------|
| Drivers | 124 blanks across in one column | Retained rows; blanks represent optional/missing fields. Filtered out in relevant visuals |
| Trips | 5,066 blanks across 12 columns | Retained rows; blanks represent optional/missing fields. Filtered out in relevant visuals |
| Safety_Incidents | 2 blanks | Retained rows; blanks represent optional/missing fields. Filtered out in relevant visuals |
| Loads | Inactive date relationship | Handled via USERELATIONSHIP in all load-date DAX measures |
| Fuel_Purchases | High row volume (196,443) | Retained rows; blanks represent optional/missing fields. Filtered out in relevant visuals |
| Delivery_Events | High row volume (170,821) | Retained rows; blanks represent optional/missing fields. Filtered out in relevant visuals |

---

## 📐 DAX Measures

All measures follow a consistent 4-pattern formula architecture: base measure, prior year (PY), year-over-year delta (ΔPY %), and month-over-month comparison (vs Last Month %).

### Universal Formula Pattern

| Comparison Type | Pattern |
|--------|---------|
| Prior Year Base | CALCULATE([Measure], SAMEPERIODLASTYEAR('Date Table'[Date])) |
| ΔPY % | DIVIDE([Measure] - [Measure PY], [Measure PY]) |
| vs Last Month | DIVIDE([Measure] - CALCULATE([Measure], DATEADD('Date'[Date],-1,MONTH)) |
| % | CALCULATE([Measure], DATEADD('Date'[Date],-1,MONTH))) |

---

### 📦 Overview (Loads & Trips Tables)
1.	Overall Total Revenue
Overall Total Revenue =
SUMX(Loads, Loads[Revenue] + Loads[Fuel_Surcharge] + Loads[Accessorial_Charges])

2.	Revenue by Load Date (activates inactive relationship)
Revenue by Load Date =
CALCULATE([Overall Total Revenue], USERELATIONSHIP('Date Table'[Date], Loads[Load_Date]))

3.	Total Revenue PY
Total Revenue PY = CALCULATE([Revenue by Load Date], SAMEPERIODLASTYEAR('Date Table'[Date]))

4.	Total Revenue ΔPY %
Total Revenue ΔPY % = DIVIDE([Revenue by Load Date] - [Total Revenue PY], [Total Revenue PY])

5.	Total Profit
Total Profit = [Overall Total Revenue] - [Total Fuel Cost] - [Total Maintenance Cost]

6.	Average MPG
Average MPG = DIVIDE(SUM(Trips[Actual_Distance_Miles]), SUM(Trips[Fuel_Gallons_Used]))

7.	Total Trips
Total_Trips = DISTINCTCOUNT('TRIPs'[Trip_ID])

---

### 👤 Driver Performance (Driver_Monthly_Metrics Table)
1)	Total Revenue
Total Revenue = SUM('Driver_Monthly_Metrics'[Total_Revenue])

2)	Total Trips
Total Trips = SUM('Driver_Monthly_Metrics'[Trips_Completed])

3)	Average Idle Hours
Average Idle Hours = AVERAGE(Driver_Monthly_Metrics[Average_Idle_Hours])

4)	On-Time Delivery Rate
On-Time Delivery Rate = AVERAGE('Driver_Monthly_Metrics'[On_Time_Delivery_Rate])

---

### 🗺 Route & Load Profitability (Loads & Routes Tables)
I.	Total Loads
Total Loads = COUNT(Loads[Load_ID])

II.	Total Loads by Load Date (inactive relationship)
Total Loads By Load Date =
CALCULATE([Total Loads], USERELATIONSHIP('Date Table'[Date], Loads[Load_Date]))

III.	Average Distance Per Mile
Average Distance Per Miles = AVERAGE(Routes[Typical_Distance_Miles])

IV.	Average Revenue Per Route
Average Revenue Per Route =
DIVIDE(Loads[Overall Total Revenue], DISTINCTCOUNT(Loads[Route_ID]))

---

### 🚛 Fleet Utilisation (Truck_Utilization_Metrics & Trips Tables)
a)	Total Miles
Total Miles = SUM(Truck_Utilization_Metrics[Total_Miles])

b)	Total Idle Time
Total Idle Time = SUM('TRIPs'[Idle_Time_Hours])

c)	Fuel Gallons Used
Fuel Gallons Used = SUM('TRIps'[Fuel_Gallons_Used])

d)	Average Utilisation Rate
Average Utilization Rate = AVERAGE(Truck_Utilization_Metrics[Utilization_Rate])

---

###🔧 Maintenance Records (Maintenance_Records & Truck_Utilization_Metrics Tables)
A.	Total Maintenance Cost
Total Maintenance Cost = SUM(MAINTENANCE_RECORDS[Total_Cost])

B.	Total Downtime Hours
Total Downtime = SUM(Truck_Utilization_Metrics[Downtime_Hours])

C.	Total Labour Hours
Total Labour Hours = SUM(MAINTENANCE_RECORDS[Labor_Hours])

D.	Total Parts Cost
Total Parts Cost = SUM(MAINTENANCE_RECORDS[Parts_Cost])

---

### 👥 Customer Analysis (Customers & Loads Tables)
a.	Total Customers
Total Customers = COUNT(Customers[Customer_ID])

b.	Active Customers
Active Customers =
CALCULATE(DISTINCTCOUNT(Customers[Customer_ID]), Customers[Account_Status] = "Active")

c.	Total Revenue Potential
Total Revenue Potential = SUM(Customers[Annual_Revenue_Potential])

d.	Total Accessorial Charges
Total Accessorial Charges = SUM(Loads[Accessorial_Charges])

---

### ⚠️ Safety Incidents (Safety_Incidents Table)
i.	Total Incidents
Total Incidents = COUNT('Safety_Incidents'[Incident_ID])

ii.	Total Claim Amount
Total Claim Amount = SUM('Safety_Incidents'[Claim_Amount])

iii.	Preventable Incident Rate
Preventable Incident Rate =
DIVIDE(
    CALCULATE(COUNT('Safety_Incidents'[Incident_ID]), 'Safety_Incidents'[Preventable_Flag] = "Yes"),
    [Total Incidents]
)

iv.	Cargo Damage Cost
Cargo Damage Cost = SUM('Safety_Incidents'[Cargo_Damage_Cost])

---

## 🔍 Analytical Questions
The dashboard was designed to answer the following business questions across its 7 report pages:

| Page | Business Question |
|--------|---------|
| Executive Overview | How is overall revenue, profit, fuel efficiency, and trip volume trending year-over-year? Which load types and locations drive the most activity? |
| Driver Performance | Which drivers generate the highest revenue and fewest idle hours? Does employment tenure correlate with productivity? |
| Route Optimization & Freight Intelligence | Which origin–destination pairs and booking types yield the best revenue per load? Where are accessorial charges and fuel surcharges concentrated? |
| Fleet Utilization | Which truck makes and home terminals deliver the best revenue per mile? Where is idle time and fuel waste most severe? |
| Asset Lifecycle & Operational Cost Analysis | How do maintenance costs, downtime, and parts expenses vary by truck model year and status? |
| Customer Value & Revenue Intelligence | Which customer tiers hold the most revenue potential? Are high-potential customers being fully monetized? |
| Safety Risk & Incident Impact Analysis | What is the financial exposure from incidents? Which incidents are preventable, and which truck makes carry the highest risk profiles? |

---

## 💡 What the Data Reveals
### Executive Overview
•	Four headline KPIs — total revenue, total profit, average MPG, and total trips — are all benchmarked against the prior year, enabling immediate YoY performance assessment.
•	Fuel consumption trends by month and trip volume per driver indicate that operational efficiency and workforce productivity are the two primary leadership levers.
•	A geographic delivery map reveals regional demand concentration, supporting network planning decisions.
### Driver Performance
•	Revenue per driver and idle hours are tracked alongside years employed, exposing cases where seniority does not translate to higher output.
•	On-time delivery rate is monitored year-over-year, making service quality trends visible as the fleet scales.
•	Employment status filters allow direct comparison between the current active workforce and historical attrition patterns.
### Route Optimization & Freight Intelligence
•	Revenue broken down by load type and booking type reveals which freight categories are most profitable per load.
•	Destination states with the highest accessorial charges and cities with the highest fuel surcharges highlight routes where add-on costs are excessive — candidates for renegotiation or redesign.
•	Revenue per route tracked year-over-year shows whether longer hauls are becoming more or less financially justified over time.
### Fleet Utilization
•	Revenue by truck make, combined with idle time and fuel consumption, enables a true cost-efficiency ranking across the fleet.
•	Terminal-level analysis identifies depots with structural disadvantages — shorter hauls, higher idle time, or lower revenue-per-truck ratios.
### Asset Lifecycle & Operational Costs
•	Maintenance cost is decomposed into labour and parts, broken down by truck status and maintenance type — creating full transparency into where off-road spending goes.
•	Downtime hours by model year reveal whether older trucks are disproportionately impacting fleet availability.
•	A downtime category breakdown separates scheduled from unscheduled maintenance, directly informing a predictive maintenance strategy.
### Customer Value & Revenue Intelligence
•	Customer tiers are mapped against active counts and fuel surcharges, identifying which tier generates the most surcharge revenue relative to volume.
•	Annual revenue potential by freight type reveals untapped segments where the right product offering could unlock significantly more revenue.
•	Accessorial charges by account status show whether churned customers were disproportionately costly to service.
### Safety Risk & Incident Impact
•	Total incidents, claim amounts, preventable incident rate, and cargo damage cost are all tracked year-over-year, providing a complete financial risk picture.
•	At-fault vs. not-at-fault incident attribution separates genuine liability exposure from externally caused events.
•	A truck make risk review cross-references vehicle damage costs with claim amounts, flagging manufacturers with elevated risk profiles.

---

## ✅ Strategic Recommendations

| Priority | Recommendation |
|--------|---------|
| 🔴 High | Launch a driver idle-time reduction programme. Reducing idle hours directly lowers fuel costs, improves MPG, and increases truck availability |
| 🔴 High | Redesign or renegotiate routes with the highest accessorial charges and fuel surcharges — these are likely poorly optimized lanes bleeding margin |
| 🔴 High | Accelerate fleet renewal for older model-year trucks showing the highest downtime hours. The model-year chart likely marks a clear inflection point where maintenance costs exceed the asset's earnings |
| 🟡 Medium | Differentiate driver coaching by tenure and employment status. The idle hours vs. years employed matrix can distinguish whether the issue lies with onboarding quality or senior driver habits |
| 🟡 Medium | Shift booking mix toward the types showing the highest revenue per load. Prioritize contract or direct bookings over spot freight where the economics are demonstrably superior |
| 🟡 Medium | Build account growth plans for high-tier customers whose actual revenue falls below their annual revenue potential — the gap is directly visible in the Customer Value page |
| 🟢 Ongoing | Run monthly safety reviews focused exclusively on preventable incidents. This is the most cost-effective lever for reducing claim liability and cargo damage costs |
| 🟢 Ongoing | Rebalance driver and truck assignments using terminal-level utilization data. Terminals with persistently low revenue-per-truck ratios are candidates for route diversification or consolidation |

---

## 🏁 Final Takeaways
This project delivers a well-structured, end-to-end analytics solution for a trucking and logistics operation. It spans the full business value chain — from executive revenue tracking to granular driver idle-time monitoring and safety incident attribution — across seven clearly scoped report pages.
The consistent use of prior-year benchmarks on every KPI card demonstrates analytical maturity, allowing stakeholders to distinguish genuine growth from short-term fluctuations at a glance.
The three most strategically valuable pages are:
•	Route Optimization — ties revenue directly to geographic and booking decisions
•	Asset Lifecycle — quantifies the true cost of an ageing fleet
•	Safety Risk — converts incident data into actionable financial exposure figures
Together, these three give leadership the evidence needed for capital allocation decisions — whether retiring older trucks, redesigning freight lanes, or investing in driver safety programmes.
Future enhancements could include a profitability heatmap by route segment, a composite driver scorecard ranking, and predictive maintenance alerts derived from the downtime patterns already captured in the data model.

---

## 📸 Dashboard Preview

---

### Page 1 – Executive Overview
High-level KPIs: total revenue, profit, average MPG, and trip volume — all benchmarked against the prior year. Includes a monthly fuel trend line and a geographic delivery map.
![Overview](dashboard_images/executive_overview.png)

---

### Page 2 – Driver Performance
Revenue, idle hours, and on-time delivery rate per driver. Includes a revenue-by-date trend line, employment tenure breakdown, and a driver experience vs. idle metrics table.
![Driver Performance](dashboard_images/driver_performance.png)

---

Page 3 – Route Optimization & Freight Intelligence
Revenue by load type and booking type. Accessorial charges by destination state and fuel surcharges by city, with origin/destination slicers for ad hoc route analysis.
![Route Optimization & Freight Intelligence](dashboard_images/route_optimization_and_freight_intelligence.png)

---

### Page 4 – Fleet Utilization
Revenue by truck make, truck overview pivot, terminal analysis, and a facility location map. Filterable by model year and truck status.
![Fleet Utilization](dashboard_images/fleet_asset_utilization.png)

---

### Page 5 – Asset Lifecycle & Operational Cost Analysis
Maintenance cost breakdown by type, parts cost by truck status, downtime by model year, and a downtime category split (scheduled vs. unscheduled).
![Asset Lifecycle & Operational Cost Analysis](dashboard_images/asset_lifecycle_and_operational_cost_analysis.png)

---

### Page 6 – Customer Value & Revenue Intelligence
Customer tier analysis, active vs. inactive account comparison, accessorial charges by account status, and annual revenue potential by primary freight type.
![Customer Value & Revenue Intelligence](dashboard_images/customer_value_and_revenue_intelligence.png)

---

### Page 7 – Safety Risk & Incident Impact Analysis
Total incidents, claim amounts, preventable incident rate, and cargo damage cost. Includes at-fault attribution, monthly incident trend, and truck make risk review.
![Safety Risks and Incident Impact Analysis](dashboard_images/safety_risks_and_incident_impact_analysis.png)

---

## About the Author

**Benedicta Izegbue**
Data Analyst | Power BI Developer | Business Intelligence Enthusiast

•	🔗 LinkedIn - https://www.linkedin.com/in/benedicta-izegbue-b42198385/

•	📧 Email - benedictaizegbue6@gmail.com

---

This project was developed as a capstone analytics solution demonstrating end-to-end Power BI development — from raw data ingestion and Power Query transformation through DAX measure authoring, data modelling, and multi-page dashboard delivery

