# ETL Pipeline with Microsoft Fabric

## Project Overview

This project demonstrates an end-to-end ETL pipeline built using **Microsoft Fabric**, based on a Quick Commerce (Blinkit) use case.

The project uses raw CSV files containing orders, products, and dark store data. These files are uploaded to a Fabric Lakehouse and transformed using PySpark notebooks following the Medallion Architecture (Bronze, Silver, and Gold).

The transformed data is used to generate business insights through Power BI reports. The project also explores Microsoft Fabric's AI capabilities, including Copilot for report creation and Fabric Data Agent for natural language data analysis.


## Technologies Used

- **Data Platform:** Microsoft Fabric
- **Programming:** Python, PySpark, Spark SQL
- **Architecture:** Medallion Architecture (Bronze, Silver, Gold)
- **Data Visualization:** Power BI
- **AI Features:** Microsoft Copilot, Fabric Data Agent

## Project Setup

### 1. Workspace Creation

- Created a Microsoft Fabric workspace named `DE_workspace`.
- Attached the workspace to a Fabric capacity created in Azure.

### 2. Lakehouse Creation

- Created a Lakehouse named `DE_Lakehouse` within the workspace.
- Created a folder named `blikit` under the Files section.
- Uploaded the raw CSV files containing orders, products, and dark stores data.

### 3. Data Transformation – Medallion Architecture

Created a PySpark notebook named `blinkit_fabric_etl` to perform data transformations and implement the Medallion Architecture.

**Bronze Layer**

- Read raw CSV files from the Lakehouse Files section.
- Loaded the data into Bronze Delta tables:
  - `bronze_orders`
  - `bronze_products`
  - `bronze_dark_stores`

**Silver Layer**

- Removed duplicate records.
- Handled missing timestamps.
- Trimmed unwanted spaces.
- Standardized payment methods.
- Calculated delivery time in minutes.
- Created a flag to identify late deliveries.

Created the cleaned table:

- `silver_orders`

**Gold Layer**

Joined and aggregated the cleaned data to generate business-level insights.

Created three Gold tables:

| Table                       | Purpose                                                 |
| --------------------------- | ------------------------------------------------------- |
| `gold_revenue_by_store`     | Analyze revenue and order count by dark store and area  |
| `gold_delivery_performance` | Analyze delivery speed and late order rates             |
| `gold_top_products_peak`    | Identify top-selling products during evening peak hours |

### 4. Data Consumption and Reporting

- Used the Gold tables to build business-level reports.
- Explored Microsoft Copilot to generate report visuals and suggest relevant KPIs.

### 5. AI Integration – Fabric Data Agent

- Created a Fabric Data Agent named `DE_Agent`.
- Connected `DE_Lakehouse` as the data source.
- Selected the required Bronze, Silver, and Gold tables for the agent.
- Added instructions to define the agent's role as a Blinkit executive.
- Asked business questions in natural language to retrieve insights without manually writing SQL queries.

## Key Business Insights

The project explores business questions such as:

- Which dark store generates the highest revenue?
- How many orders are delivered within the promised time?
- Which stores have the highest late delivery rates?
- Which products sell the most during evening peak hours?

Example insights generated from the analysis:

- Average delivery time of 12.3 minutes at a store.
- Late order rate of 40.7% across 519 orders.
- The Fabric Data Agent identified Kukatpally Store as the highest-revenue store, with total revenue of 84,530, and Bru Coffee 100g as its top revenue-generating product.

## Key Learnings

- Understanding Microsoft Fabric workspace and capacity management.
- Working with OneLake and Lakehouse architecture.
- Implementing Bronze, Silver, and Gold layers using PySpark.
- Reading raw CSV files and creating Delta tables.
- Performing data cleaning, transformation, joins, and aggregations.
- Exploring Copilot and Fabric Data Agent for AI-assisted analytics.
