# Customer-Transactions-Analysis
# End-to-End Customer Transactions Analysis & Automated Reporting (KNIME)

## 📌 Project Overview
This project automates a recurring monthly data analysis and reporting workflow for a sales team using **KNIME Analytics Platform**. Instead of manually collecting, cleaning, and merging data from disparate sources every month, this ETL (Extract, Transform, Load) pipeline consolidates customer demographics and transaction records into an automated, interactive reporting dashboard.

*(Buraya KNIME iş akışının ekran görüntüsünü ekleyebilirsin: `![Workflow](workflow.png)`)*

---

## 🎯 Business Problem
The sales department needed monthly insights into customer purchasing behavior—specifically total spend per customer, basket sizes across online vs. onsite stores, and demographic breakdowns. Performing these joins, data cleanups, and aggregations manually across Excel files and databases was time-consuming and prone to human error.

---

## 🛠️ Tech Stack & Key KNIME Nodes Used
* **Platform:** KNIME Analytics Platform
* **Data Ingestion:** `Excel Reader`, `Table Reader`, `CSV Reader`, `SQLite Connector`, `DB Table Selector`, `DB Reader`
* **Data Cleaning & Transformation:** `Table Cropper`, `Duplicate Row Filter`, `Missing Value`, `Rule Engine`, `String Manipulation`, `Cell Splitter`, `Column Merger`, `Number to String`
* **Workflow Modularity:** `Metanode` (for reusable data preprocessing pipelines)
* **Data Blending & Merging:** `Concatenate`, `Value Lookup`, `Joiner`
* **Aggregation & Pivoting:** `Row Aggregator`, `GroupBy`, `Pivot`
* **Visualization & Export:** `Excel Writer`, `Bar Chart`, `Scatter Plot`, `Parallel Coordinates Plot`, `Component` (Interactive Dashboard), `Report PDF Writer`

---

## 🔄 Workflow Architecture

1. **Data Access (Multi-Source Ingestion):**
   * Extracted customer profiles from `.xlsx` and `.table` files, store metadata from `.csv`, and sales transactions alongside product pricing tables from an **SQLite** database.
2. **Data Cleaning & Preprocessing:**
   * Removed irrelevant header/footer rows, deduplicated customer records based on `CustomerID`, and imputed missing age values using mean imputation.
3. **Feature Engineering & Modularity:**
   * Segmented customers into age brackets (*Adolescent, Adult, Older Adult*) via rule-based logic.
   * Standardized string formatting, parsed composite IDs into customer groups, and consolidated personal/corporate emails into a single contact column.
   * Encapsulated repetitive cleaning steps into a **Metanode** to keep the workflow clean and scalable.
4. **Data Blending:**
   * Appended multiple customer datasets (`Concatenate`), enriched transaction logs with store types and unit prices (`Value Lookup`), and executed an inner join (`Joiner`) between customers and transactions.
5. **Data Aggregation:**
   * Computed total revenue per customer, average order value, and unique product counts (`GroupBy`).
   * Generated a pivot table comparing basket sizes between **Online** and **Onsite** channels.
6. **Reporting & Visualization:**
   * Exported summary metrics to Excel for ad-hoc team use.
   * Built an interactive **Composite View (Dashboard)** featuring Bar Charts, Scatter Plots, and Parallel Coordinates Plots, configured to export directly as a PDF report.

---

## 💡 Key Takeaways
* **Automation:** Eliminated repetitive monthly manual data prep by creating a repeatable, one-click ETL pipeline.
* **Data Integrity:** Ensured accurate financial aggregations through systematic deduplication and missing value handling prior to table joins.
* **Scalability:** Utilized Metanodes and Components to separate backend data processing from frontend executive reporting.
