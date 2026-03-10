# 📊 BlinkIT Sales Analytics Dashboard

### Alteryx → PostgreSQL → Tableau

---

# 📌 Project Overview

This project demonstrates a **data analytics pipeline** where transformed data from **Alteryx** is stored in **PostgreSQL** and then visualized using **Tableau dashboards**.

The goal of this project was to analyze **BlinkIT grocery sales performance, customer satisfaction, and outlet distribution** using various KPIs and visualizations.

---

# 🏗 Data Pipeline Architecture

```
Raw Data (Excel)
       ↓
Alteryx Designer (ETL Workflow)
       ↓
PostgreSQL Database (Analytical Tables)
       ↓
Tableau Dashboard (Data Visualization)
```

---

# ⚙️ Step 1 — Data Transformation in Alteryx

The raw BlinkIT dataset was processed using **Alteryx Designer**.

Tools used in Alteryx workflow:

• Input Data Tool – Load Excel dataset
• Select Tool – Data cleaning and type correction
• Summarize Tool – Aggregations and KPI calculations
• Output Data Tool – Write processed data into PostgreSQL

---

# 📊 KPI Calculations in Alteryx

The following key metrics were calculated using **Summarize Tool**.

```
Total Sales = SUM(Sales)

Average Sales = AVG(Sales)

Number of Items = COUNT(Item Identifier)

Average Rating = AVG(Rating)
```

These KPIs were stored in the **kpi_summary table** in PostgreSQL.

---

# 💾 Step 2 — Alteryx Output to PostgreSQL

The processed datasets were exported from **Alteryx Output Tool** to PostgreSQL tables using **ODBC connection**.

Connection configuration:

```
Database: blinkit_sales
Connection Type: PostgreSQL ODBC
Write Mode: Append Existing
```

---

# 🗄 PostgreSQL Tables Used

The following analytical tables were created in PostgreSQL.

```
kpi_summary
sales_by_fat_content
sales_by_item_type
sales_by_outlet_size
sales_by_location
sales_by_establishment
fat_content_by_outlet
metrics_by_outlet_type
```

Each table contains aggregated metrics used for dashboard visualizations.

---

# 🔍 SQL Validation Queries

After loading data from Alteryx, the following SQL queries were used to verify the results.

```sql
SELECT * FROM public.kpi_summary;

SELECT * FROM public.sales_by_fat_content;

SELECT * FROM public.sales_by_item_type;

SELECT * FROM public.sales_by_outlet_size;

SELECT * FROM public.sales_by_location;

SELECT * FROM public.fat_content_by_outlet;

SELECT * FROM public.sales_by_establishment;

SELECT * FROM public.metrics_by_outlet_type;
```

---

# 📈 Step 3 — Connecting PostgreSQL to Tableau

The PostgreSQL database was connected to **Tableau Desktop**.

Connection configuration:

```
Server: localhost
Port: 5432
Database: blinkit_sales
Username: postgres
```

The analytical tables created by Alteryx were used directly as **data sources for Tableau visualizations**.

---

# 📊 Tableau Dashboard Visualizations

The following dashboards were created based on the business requirements.

### KPI Dashboard

Metrics displayed:

• Total Sales
• Average Sales
• Number of Items
• Average Rating

---

### Total Sales by Fat Content

Chart Type:

```
Donut Chart
```

Purpose:

Analyze the impact of **fat content on total sales performance**.

---

### Total Sales by Item Type

Chart Type:

```
Bar Chart
```

Purpose:

Identify the **best performing product categories**.

---

### Fat Content by Outlet

Chart Type:

```
Stacked Column Chart
```

Purpose:

Compare **fat content product sales across different outlets**.

---

### Total Sales by Outlet Establishment

Chart Type:

```
Line Chart
```

Purpose:

Analyze **sales trends by outlet establishment year**.

---

### Sales by Outlet Size

Chart Type:

```
Pie Chart
```

Purpose:

Evaluate relationship between **outlet size and sales**.

---

### Sales by Outlet Location

Chart Type:

```
Bar Chart / Map Chart
```

Purpose:

Understand **geographic distribution of sales**.

---

### Metrics by Outlet Type

Chart Type:

```
Matrix Table
```

Purpose:

Provide a detailed comparison of **sales performance by outlet type**.

---

Image of Tableau Dashboard: 

![Blink_it_Tableau](https://github.com/user-attachments/assets/0c981aa7-71a7-4b19-97af-cf0550a67d9c)


# 🚀 Key Skills Demonstrated

• Alteryx ETL Workflow Development
• PostgreSQL Database Design
• SQL Data Validation
• Tableau Dashboard Creation
• Data Pipeline Development

---

# 👨‍💻 Author

**Mohan**

Data Analytics | Alteryx | PostgreSQL | Tableau
