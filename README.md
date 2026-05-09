# WoodCorp Order-to-Cash Process Mining Capstone

## Project Overview

This capstone project analyzes the **Order-to-Cash (O2C)** process using **Celonis Process Mining**.

The objective of the project was to understand how customer orders move through the delivery lifecycle, identify late delivery patterns, detect operational bottlenecks, evaluate contractor performance, and quantify customer and revenue impact.

The analysis was built using event-log based process mining and interactive dashboards.

---

## Business Problem

In many organizations, customer orders are completed through multiple operational steps such as order creation, product preparation, shipment, and final delivery.

When delays occur, they can create:

- poor customer experience
- revenue realization risk
- operational inefficiencies
- process deviations across different process variants

The goal of this project was to convert raw operational event data into actionable business insights.

---

## Dataset Used

The analysis was built using a cleaned Order-to-Cash event dataset containing:

### Activity-level event log
Contains the process execution trail.

Key fields include:

- `CASE_KEY` — unique order identifier
- `Activity_EN` — process activity name
- `Eventtime` — event timestamp
- `Sorting` — event order

### Case-level order attributes
Contains business context for each order.

Key fields include:

- delivery company
- product type
- factory
- ordered quantity
- delivered quantity
- delivery date
- promised date
- customer information
- market
- order value
- unit price
- days to delivery deadline
- order tolerance indicator

---

# Dashboard 1 — Order-to-Cash Overview

This dashboard provides a high-level operational overview of order execution performance.
<img width="818" height="380" alt="Order to Cash " src="https://github.com/user-attachments/assets/203f351c-dec3-4f1d-9332-40f986d0e8be" />


---

## 1. End-to-End Order-to-Cash Process Explorer

### Purpose

The process explorer visualizes how orders actually move through the operational process.

### What it shows

- dominant process paths
- process variants
- rework loops
- deviations from the expected flow

### Business value

It helps identify where operational complexity and process deviations occur.

---

## 2. Total Orders KPI

### Metric

Total number of unique customer orders processed.

### Result

**19,953 orders**

### Business value

Provides the overall scale of operational activity.

---

## 3. On-Time Orders KPI

### Metric

Orders delivered within the expected delivery tolerance.

### Result

**17,426 orders**

### Business value

Represents delivery reliability and fulfillment effectiveness.

---

## 4. Late Orders KPI

### Metric

Orders that missed expected delivery tolerance.

### Result

**2,527 orders**

### Business value

Highlights delayed deliveries requiring investigation.

---

## 5. Orders by Delivery Company (Pie Chart)

### Purpose

Compares order distribution across delivery companies.

### What it shows

The relative contribution of each contractor to total deliveries.

### Business insight

A large share of orders is handled by a few major delivery partners.

### Why it matters

Helps assess delivery dependency concentration.

---

## 6. Days Late vs Quantity (Scatter Plot)

### Purpose

Analyzes the relationship between delivery delay and delivered quantity.

### What it shows

Each point represents an individual order.

- x-axis: days to delivery deadline
- y-axis: delivered quantity

### Business insight

Helps detect whether larger deliveries are associated with higher delay variability.

---

## 7. Order Volume by Delivery Company (Bar Chart)

### Purpose

Compares total order volume handled by each delivery contractor.

### Business value

Useful for contractor workload comparison.

---

## 8. Late Orders Detailed Breakdown (Table)

### Fields included

- order ID
- customer name
- market
- days late
- ordered quantity
- delivered quantity

### Purpose

Provides order-level drill-down for detailed analysis.

### Business value

Allows identification of specific delayed customer orders.

---

# Dashboard 2 — Customer Impact & Revenue Risk

This dashboard focuses on the financial impact of delivery performance.

<img width="812" height="403" alt="Customer impact " src="https://github.com/user-attachments/assets/7b63ccc6-c66d-43a3-ab86-6eb33a79eb08" />

---

## 1. Total Revenue KPI

### Metric

Total order value across all processed orders.

### Result

**18.98 B**

### Business value

Represents total business throughput.

---

## 2. Late Orders Value KPI

### Metric

Revenue associated with delayed orders.

### Result

**15.74 B**

### Business value

Quantifies revenue exposure caused by delivery delays.

---

## 3. On-Time Orders Value KPI

### Metric

Revenue associated with on-time deliveries.

### Result

**3.2 B**

### Business value

Measures realized delivery value.

---

## 4. Order Delay Distribution (Histogram)

### Purpose

Shows how delays are distributed across order population.

### What it shows

- number of delayed orders
- concentration of short vs long delays

### Business insight

Delay behavior is not uniform across orders.

---

## 5. Customer-wise Revenue at Risk (Donut Chart)

### Purpose

Identifies customers contributing most to revenue exposure.

### Business value

Supports customer prioritization and escalation.

---

## 6. Late Order Value by Factory (Bar Chart)

### Purpose

Compares delayed order value across factories.

### Business insight

Some factories contribute disproportionately to revenue risk.

### Why it matters

Useful for production planning and root-cause analysis.

---

## 7. Revenue Contribution by Product Type (Pie Chart)

### Purpose

Shows how revenue is distributed across product categories.

### Business insight

Revenue concentration is heavily influenced by specific product groups.

---

## 8. Insight and Action Panels

### Purpose

Summarize:

- observations
- impact
- recommended business action

### Why included

Helps convert analysis into decision-oriented recommendations.

---

# Dashboard 3 — Sales Order Type & Contractor Performance

This dashboard evaluates delivery contractor effectiveness and order performance behavior.
<img width="829" height="409" alt="Sales Order " src="https://github.com/user-attachments/assets/2a0e1958-a18d-492a-b56c-456f8f922cfb" />


---

## 1. Total Orders KPI

Total unique processed orders.

**19,953**

---

## 2. On-Time Orders KPI

Orders delivered within expected tolerance.

**17,426**

---

## 3. On-Time Percentage KPI

### Metric

Proportion of orders delivered on time.

### Result

**87%**

### Business value

A direct indicator of service performance.

---

## 4. Late Orders KPI

Orders delivered late.

**2,527**

---

## 5. Late Fee Exposure KPI

### Metric

Estimated financial exposure associated with late deliveries.

### Result

**€1,421.25**

---

## 6. On-Time Performance by Delivery Company (Pie Chart)

### Purpose

Compares delivery contractor contribution to on-time deliveries.

### Business insight

Some contractors perform better than others.

---

## 7. On-Time vs Late Deliveries by Delivery Company (Bar Chart)

### Purpose

Direct contractor comparison of:

- on-time deliveries
- late deliveries

### Business value

Makes performance gaps immediately visible.

---

## 8. Monthly Sales Trend (Line Chart)

### Purpose

Tracks sales behavior over time.

### What it shows

- seasonal variation
- spikes
- fluctuations

### Business value

Useful for planning and forecasting.

---

## 9. Insight and Recommendation Panels

### Includes

- contractor performance observations
- operational interpretation
- recommended corrective actions

---

# Key Findings

## Operational

- Order execution contains multiple variants and process deviations.
- Late deliveries are concentrated in specific operational areas.

## Financial

- Delayed orders create measurable revenue-at-risk exposure.

## Contractor Performance

- Delivery performance varies significantly across delivery companies.

## Factory-Level Impact

- Certain factories contribute disproportionately to delayed order value.

---

# Recommendations

- standardize process variants where possible
- monitor high-risk factories
- introduce proactive delay alerts
- improve contractor SLA tracking
- prioritize high-value delayed customer orders

---

# Tools Used

- Celonis Process Mining
- Process Explorer
- KPI Cards
- Pie Charts
- Bar Charts
- Scatter Plots
- Histogram
- Tabular Drill-down

---

# Author

**Sridevi K**  
BCA Analytics
