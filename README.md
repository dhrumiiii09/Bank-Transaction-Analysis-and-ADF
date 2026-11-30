# Bank-Transaction-Analysis-and-ADF

 **Banking Transactions: Data Quality and Reconciliation**

## Project Overview

The **Banking Transactions: Data Quality and Reconciliation** project is an end-to-end data engineering and analytics project. It focuses on collecting, profiling, cleaning, validating, storing, and analysing banking transaction data using Python, Microsoft Azure, Azure Data Factory, Azure SQL Database, and Power BI.

The project uses three source CSV files: `accounts.csv`, `branches.csv`, and `transactions.csv`. Python is used for data profiling and cleaning, Azure Data Factory (ADF) handles data integration and transformation, and Azure SQL Database is used to store and analyse the processed banking data. Power BI is planned as the reporting layer for presenting transaction trends, branch performance, and data quality results.

## Objectives

- Perform data profiling and identify data quality issues in the source datasets.
- Identify duplicate transaction IDs, missing account IDs, and invalid transaction amounts.
- Clean and prepare banking datasets using Python.
- Separate invalid records into an exception file with rejection reasons.
- Organise banking data in Azure Storage and process it through Azure Data Factory.
- Create relational SQL tables with suitable primary and foreign keys.
- Validate the loaded data using SQL queries.
- Calculate daily credits, debits, and net movement by branch and account type.
- Identify accounts with unusually high transaction counts or amounts using simple, explainable thresholds.
- Reconcile source transaction counts and amounts with accepted and rejected records.

## Tools and Technologies

- **Python:** Used for data profiling, cleaning, validation, and initial transformation.
- **Pandas:** Used for reading, handling, and processing CSV datasets.
- **NumPy:** Used for numerical operations and data processing.
- **Jupyter Notebook:** Used as the working environment for Python data profiling and cleaning.
- **Microsoft Azure:** Used as the cloud environment for the data engineering workflow.
- **Azure Data Lake Storage:** Used as the planned cloud storage layer for organising raw and processed datasets.
- **Azure Data Factory (ADF):** Used for data integration, transformation, validation, and loading.
- **Azure SQL Database:** Used to store the processed banking data in relational and dimensional tables.
- **SQL Server Management Studio (SSMS):** Used to create tables, execute SQL queries, validate records, and perform transaction analysis.
- **Power BI:** Planned as the reporting tool for data modelling, visualisation, and interactive dashboards.

## Project Architecture

The project follows an end-to-end data processing approach, combining Python, Azure Data Factory, and Azure SQL Database.

1. **Source Data:** The project starts with three CSV files: `accounts.csv`, `branches.csv`, and `transactions.csv`.
2. **Python:** Performs data profiling, checks missing values and duplicates, validates transaction fields, and prepares clean and exception records.
3. **Raw and Processed Data:** The original and cleaned datasets are organised into separate areas so that source data remains available for comparison.
4. **Azure Data Factory:** Uses pipelines and Mapping Data Flow to read transaction data, apply validation rules, and separate valid records from rejected records.
5. **Data Transformation:** The Mapping Data Flow named `df_clean_and_validation` applies cleaning, account validation, and business rules.
6. **Azure SQL Database:** Stores the processed data in branch, account, date, and transaction tables.
7. **SQL:** Performs data validation, referential integrity checks, branch-wise analysis, daily credit and debit calculations, high-activity account analysis, and reconciliation.
8. **Power BI:** Serves as the planned reporting layer for presenting transaction summaries, branch performance, daily movement, and data quality results.

## Data Warehouse Design

The SQL database follows a dimensional structure using dimension tables and a fact table.

### Dimension Tables

- `dim_branches`
- `dim_accounts`
- `dim_date`

### Fact Table

- `fact_transactions`

The dimension tables are connected to the `fact_transactions` table through relationships using account, branch, and date keys. This structure helps organise the banking data and makes analytical queries easier to perform.

## Azure Data Factory

Azure Data Factory is used to manage the data integration and transformation process.

### Main Pipeline

- **Pipeline Name:** `pl_banking_transaction`
- **Mapping Data Flow:** `df_clean_and_validation`

The Mapping Data Flow contains the following components:

- `srcRawTransactions` – Reads the raw transaction data.
- Cleaning and formatting – Prepares the data for validation.
- Account validation – Checks account references.
- Business rules – Applies transaction validation conditions.
- `CleanRecords` – Holds records that pass validation.
- `SinkToAzureSQL` – Loads valid records into Azure SQL Database.
- `ExceptionRecords` – Holds records that fail validation.
- `SinkToException` – Stores rejected records separately.

## SQL Data Validation and Analysis

SQL queries were used to check the quality and consistency of the loaded data.

The validation included:

- Total transaction count.
- Invalid transaction amounts.
- Invalid transaction types.
- Invalid transaction channels.
- Duplicate transaction IDs.
- Duplicate account IDs and branch IDs.
- Account-to-branch relationship checks.
- Transaction-to-account relationship checks.

### Transaction Analysis

The project includes the following SQL analysis:

- Total credits and debits, reported separately.
- Branch-wise transaction count and total transaction amount.
- Daily credits, debits, and net movement by branch and account type.
- Accounts with unusually high transaction counts or total transaction amounts.

### High-Activity Account Thresholds

A simple threshold was used to identify accounts with relatively high activity. An account is flagged when its transaction count or total transaction amount is greater than twice the average across all 40 accounts.

- **Average transaction count:** 3 per account.
- **High transaction count threshold:** More than 6 transactions.
- **Average transaction amount:** Approximately ₹21,654.52 per account.
- **High transaction amount threshold:** More than ₹43,309.03.

## Reconciliation Results

Reconciliation was performed to compare the original source data with the processed transaction records.

| Measure | Source | Accepted | Rejected |
|---|---:|---:|---:|
| Transaction count | 120 | 120 | 0 |
| Transaction amount | ₹844,526.11 | ₹844,526.11 | ₹0.00 |

The reconciliation follows two basic rules:

- **Row Count:** Source Rows = Accepted Rows + Rejected Rows.
- **Transaction Amount:** Source Amount = Accepted Amount + Rejected Amount.

The Python notebook output shows that all 120 source transaction records were accepted and no records were rejected. The count and amount totals balance in that run.

## Key Results

- **Total Accounts:** 40
- **Total Branches:** 5
- **Total Transactions:** 120
- **Total Credits:** 61 transactions
- **Credit Amount:** ₹431,655.14
- **Total Debits:** 59 transactions
- **Debit Amount:** ₹412,870.97
- **Overall Transaction Amount:** ₹844,526.11
- **Accepted Records:** 120
- **Rejected Records:** 0
- **High-Amount Accounts Identified:** 3
- **High-Count Accounts Identified:** 0


## Power BI Reports

**Page 1: Financial Overview**

- Displays key financial KPIs: Average Transaction Amount, Total Credits, Total Debits, Total Transactions, and Net Movement.
- Visualizes credit vs debit distribution and net movement by branch and account type.
- Shows account type distribution, transaction details, and branch-wise transaction analysis.
- Includes Branch Name, Transaction Type, and Transaction Date slicers.


**Page 2: Transaction & Branch Analysis**

- Displays Total Transactions, Credit Volume %, Debit Volume %, Net Movement YTD, and Average Transaction Amount.
- Compares credit and debit transactions across different channels (Transfer, UPI, Card, and ATM).
- Shows transaction counts by branch and transaction amount distribution by channel.
- Includes Channel and Account Type slicers.

**Page 3: Account Analysis**

- Displays Total Accounts, Savings Accounts, Debit Volume %, Average Volume per Account, and Net Movement.
- Analyses account opening trends over time.
- Compares credit and debit amounts across individual accounts.
- Identifies the Top 10 Accounts by Net Movement.
- Provides account-level transaction details.
- Includes Branch Name, Account Opening Date, and Account Type slicers.

## Project Deliverables

- Python notebook for data profiling and cleaning.
- Data profiling report for accounts, branches, and transactions.
- Clean transaction dataset.
- Exception transaction dataset with rejection reasons.
- Clean account and branch datasets.
- Azure Storage organisation for raw and processed data.
- Azure Data Factory pipeline and Mapping Data Flow.
- Azure SQL database tables and relationships.
- SQL scripts for table creation and data loading.
- SQL scripts for data validation and referential integrity checks.
- SQL scripts for branch-wise and daily transaction analysis.
- SQL script for high-activity account identification.
- Source-to-target reconciliation summary.
- Power BI dashboard and supporting screenshots.
- Project documentation and supporting files.


# Author

**Dhrumi Prajapati**

Aspiring Data Engineer | Python | SQL | Power BI | Azure
