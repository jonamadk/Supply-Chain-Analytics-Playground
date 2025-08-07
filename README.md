# Supply Chain Analytics

This project provides an end-to-end supply chain analysis.  It leverages a real-world inspired dataset to identify key inefficiencies in inventory and shipment processes and provides actionable insights through detailed dashboards and strategic recommendations.

---

## 📊 Project Objectives

- Identify key supply chain performance indicators.
- Diagnose the causes behind shipment delays and drops in revenue.
- Analyze inventory segmentation using ABC–XYZ methodology.
- Design dashboards to serve different managerial roles.
- Recommend improvements to optimize supply chain performance.

---

## 🧰 Tools & Technologies

- **Python**: Data cleaning, transformation, and feature engineering.
- **Power BI**: Interactive dashboards for data visualization.
- **Pandas, NumPy, Matplotlib**: For EDA and analysis.
- **ABC–XYZ Analysis**: For inventory classification.

---

## 🗂️ Dataset Description

The project utilizes three main datasets:

1. **Order and Shipment Data**  
   - Customer details, product info, order dates, quantities, prices, and shipping durations.

2. **Inventory Data**  
   - Monthly stock levels, inventory cost per unit, product categories.

3. **Fulfillment Data**  
   - Fulfillment centers, locations, shipping delays, and warehouse storage metrics.

---

## 🔧 Data Preprocessing

- Removed unnecessary fields and standardized data types.
- Created new features/measures for KPI definition:
  - `Net Sales`, `Unit Price`, `Profit Margin`, `Storage Cost`
  - Shipment status (on-time vs. late)
- Filtered records with invalid shipping durations (e.g., negative values or over 28 days).
- Data imputation using K-means and mean imputation.
- Correlational study between features.
- Observe data distribution - binomial.
- Outlier Analysis across column values using `z-score` method

---


## 📊 Dashboards

### Power BI dashboards were developed for:
- **Sales Managers**: Performance KPIs, top categories, trends.
- **Inventory Managers**: Stock levels, turnover, storage costs.
- **Shipping Managers**: Order delivery status, warehouse efficiency.

> Dashboards not included in repo due to Power BI format limitations. Screenshots or `.pbix` files can be shared on request.

---

## 💡 Recommendations

1. **Reintroduce Profitable Segments (XA & YA)**  
   - Restore high-value product categories to recover lost revenue.

2. **Explore Growing Segments (XB & XC)**  
   - Capitalize on emerging products with increasing demand.

3. **Eliminate Underperformers (YB, YC, ZB, ZC)**  
   - Reduce storage costs by phasing out low-value, volatile items.

4. **Enhance Forecasting & Inventory Control**  
   - Implement predictive demand models and safety stock policies.

5. **Optimize Logistics**  
   - Reduce delivery times via cross-docking, local fulfillment centers, and strategic warehouse locations (e.g., in Singapore).

---



