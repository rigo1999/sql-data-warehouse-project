# SQL Data Warehouse Project

A complete data warehouse solution built with SQL Server, implementing the **Medallion Architecture** (Bronze → Silver → Gold) with ETL pipelines, data modeling, and quality checks.

---

## Architecture

This project follows the **Medallion Architecture** pattern with three layers:

```
          ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
          │   BRONZE     │     │   SILVER     │     │    GOLD      │
Source ──►│  Raw Data    │────►│  Cleansed    │────►│  Business    │
 CSV      │  (As-Is)     │     │  & Enriched  │     │  (Star       │
          │              │     │              │     │   Schema)    │
          └─────────────┘     └─────────────┘     └─────────────┘
```

| Layer | Description |
|-------|-------------|
| **Bronze** | Raw ingestion from source CSV files using `BULK INSERT`. Data is stored as-is. |
| **Silver** | Cleansed, deduplicated, and standardized data. Transformations applied during load. |
| **Gold** | Business-ready dimension and fact tables modeled as a **Star Schema** (views). |

---

## Data Model (Gold Layer — Star Schema)

```
 ┌──────────────────┐          ┌──────────────────┐
 │  dim_customers   │          │  dim_products     │
 ├──────────────────┤          ├──────────────────┤
 │ customer_key (PK)│◄───┐     │ product_key (PK) │◄──┐
 │ customer_id      │    │     │ product_id       │   │
 │ customer_number  │    │     │ product_number   │   │
 │ first_name       │    │     │ product_name     │   │
 │ last_name        │    │     │ category         │   │
 │ country          │    │     │ subcategory      │   │
 │ marital_status   │    │     │ cost             │   │
 │ gender           │    │     │ product_line     │   │
 │ birthdate        │    │     │ start_date       │   │
 │ create_date      │    │     └──────────────────┘   │
 └──────────────────┘    │                             │
                         │     ┌──────────────────┐    │
                         │     │   fact_sales      │   │
                         │     ├──────────────────┤    │
                         ├─────│ customer_key (FK) │   │
                         │     │ product_key  (FK) │───┘
                               │ order_number      │
                               │ order_date        │
                               │ shipping_date     │
                               │ due_date          │
                               │ sales_amount      │
                               │ quantity          │
                               │ price             │
                               └──────────────────┘
```

---

## Data Sources

| Source System | File | Description |
|---------------|------|-------------|
| CRM | `cust_info.csv` | Customer information |
| CRM | `prd_info.csv` | Product information |
| CRM | `sales_details.csv` | Sales transactions |
| ERP | `CUST_AZ12.csv` | Customer birthdate and gender |
| ERP | `LOC_A101.csv` | Customer country/location |
| ERP | `PX_CAT_G1V2.csv` | Product categories and subcategories |

---

## Project Structure

```
sql-data-warehouse-project/
│
├── datasets/                   # Source CSV files
│   ├── source_crm/             # CRM system exports
│   └── source_erp/             # ERP system exports
│
├── docs/                       # Documentation & diagrams
│   ├── data_catalog.md         # Gold layer data dictionary
│   ├── naming_conventions.md   # Naming standards
│   ├── data_architecture.drawio
│   ├── data_flow.drawio
│   ├── data_integration.drawio
│   ├── data_model.drawio
│   └── ETL.drawio
│
├── scripts/                    # SQL scripts
│   ├── init_database.sql       # Database & schema creation
│   ├── bronze/
│   │   ├── ddl_bronze.sql      # Bronze table definitions
│   │   └── proc_load_bronze.sql# Bronze ETL stored procedure
│   ├── silver/
│   │   ├── ddl_silver.sql      # Silver table definitions
│   │   └── proc_load_silver.sql# Silver ETL stored procedure
│   └── gold/
│       └── ddl_gold.sql        # Gold layer views (Star Schema)
│
└── tests/                      # Data quality checks
    ├── quality_checks_silver.sql
    └── quality_checks_gold.sql
```

---

## Getting Started

### Prerequisites

- **SQL Server** (2016 or later) or **SQL Server Express**
- **SQL Server Management Studio (SSMS)** or **Azure Data Studio**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/sql-data-warehouse-project.git
   ```

2. **Create the database and schemas**
   ```sql
   -- Run in SSMS or Azure Data Studio
   scripts/init_database.sql
   ```

3. **Create the Bronze layer tables**
   ```sql
   scripts/bronze/ddl_bronze.sql
   ```

4. **Load data into Bronze** (update CSV file paths in the procedure first)
   ```sql
   scripts/bronze/proc_load_bronze.sql   -- Create the procedure
   EXEC bronze.load_bronze;              -- Execute it
   ```

5. **Create the Silver layer tables**
   ```sql
   scripts/silver/ddl_silver.sql
   ```

6. **Load data into Silver**
   ```sql
   scripts/silver/proc_load_silver.sql   -- Create the procedure
   EXEC silver.load_silver;              -- Execute it
   ```

7. **Create the Gold layer views**
   ```sql
   scripts/gold/ddl_gold.sql
   ```

8. **Run quality checks**
   ```sql
   tests/quality_checks_silver.sql
   tests/quality_checks_gold.sql
   ```

---

## ETL Pipeline

| Step | Procedure | Description |
|------|-----------|-------------|
| 1 | `bronze.load_bronze` | Truncates Bronze tables, bulk-inserts raw CSV data |
| 2 | `silver.load_silver` | Truncates Silver tables, inserts cleansed & transformed data from Bronze |
| 3 | Gold Views | Views automatically reflect the latest Silver data |

---

## Quality Checks

- **Silver Layer**: Null/duplicate primary keys, unwanted spaces, data standardization, invalid date ranges
- **Gold Layer**: Surrogate key uniqueness, referential integrity between fact and dimension tables

---

## Naming Conventions

| Object | Pattern | Example |
|--------|---------|---------|
| Bronze tables | `<source>_<entity>` | `crm_cust_info` |
| Silver tables | `<source>_<entity>` | `crm_cust_info` |
| Gold tables | `<category>_<entity>` | `dim_customers`, `fact_sales` |
| Surrogate keys | `<table>_key` | `customer_key` |
| Technical columns | `dwh_<name>` | `dwh_create_date` |
| Stored procedures | `load_<layer>` | `load_bronze`, `load_silver` |

See [docs/naming_conventions.md](docs/naming_conventions.md) for full details.

---

## License

This project is licensed under the [MIT License](LICENSE).
