# SQL Data Warehouse Project

Built a data warehouse in SQL Server that brings together sales data from two source systems, a CRM and an ERP, and prepares it for reporting and analysis.

## Data Architecture

The project follows the Medallion Architecture, with Bronze, Silver and Gold layers.

![Data architecture](docs/data_architecture.png)

| Layer | Purpose | Object type | Load |
|---|---|---|---|
| **Bronze** | Stores raw data as it arrives from the CSV files | Tables | Batch, full load (truncate and insert) |
| **Silver** | Holds cleaned and standardized data | Tables | Batch, full load (truncate and insert) |
| **Gold** | Serves business-ready data for analysis | Views | No load |

**Consumers:** BI and reporting, ad-hoc SQL queries, and machine learning.

## Objectives

- **Ingest:** Load CSV files from the CRM and ERP systems into SQL Server.
- **Clean:** Resolve data quality issues before analysis.
- **Integrate:** Combine both sources into one user-friendly data model.
- **Model:** Build fact and dimension views in a star schema.
- **Analyze:** Use SQL to study customer behavior, product performance and sales trends.

The scope is limited to the latest dataset, so data historization is not included.

## Tools

- SQL Server and SQL Server Management Studio (SSMS)
- T-SQL
- draw.io
- Git and GitHub

## Repository Structure

```
sql-data-warehouse-project/
├── datasets/     CRM and ERP source files
├── docs/         Architecture diagram and documentation
├── scripts/
│   ├── bronze/   Load raw data
│   ├── silver/   Clean and standardize
│   └── gold/     Create analytical views
├── tests/        Data quality checks
└── README.md
```

## Data Quality Checks (Gold Layer)

After building the Gold layer views, validation queries were run to verify key uniqueness and referential integrity across the star schema.

### 1. Customer Key Uniqueness (`gold.dim_customers`)
Checks for duplicate surrogate keys in the customer dimension. Returning 0 rows confirms every `customer_key` is unique.

![Customer Key Uniqueness Check](docs/customer_key_uniqueness.png)

### 2. Fact-to-Dimension Integrity (`gold.fact_sales`)
Verifies that every sales record in `gold.fact_sales` links to a valid record in `gold.dim_customers` and `gold.dim_products`. Returning 0 rows confirms there are no orphaned keys.

![Fact Sales Referential Integrity Check](docs/fact_sales_integrity.png)

## About Me

I am Nandini Jha, an aspiring Data Engineer.
