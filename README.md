# DataBricks_Project
A MINI DATA ANALYTICS PROJECT TO EXPLORE DATABRICKS

## Project Overview

**Apex Capital Management – Investment Portfolio Analytics**

Apex Capital Management is a fictional investment management company that manages stock portfolios for clients. The project aims to demonstrate how modern data analytics tools can be used to process financial transaction data, analyse investment activities and support business decision-making.

The project was developed using **Databricks Free Edition**, with PySpark for data ingestion, cleaning and preparation, Spark SQL for analysis, and Databricks dashboards for data visualisation.

The dataset consists of four related tables: **Clients, Portfolios, Stocks and Transactions**, containing 3,074 fictional records generated with AI.

### Business Questions

The project focuses on answering three main questions:

1. Which five stocks have attracted the highest total investment?
2. Which clients have invested the most money?
3. Which stock sectors receive the highest investment allocations?

### Project Implementation

The project covers the following activities:

- Importing CSV datasets into Databricks.
- Cleaning and preparing data using PySpark.
- Creating Delta tables and a consolidated SQL JOIN view.
- Analysing investment transactions using Spark SQL.
- Building an interactive dashboard with charts and filters for stock sectors and transaction years.

Bonus: Automated Data Pipeline 
A scheduled Databricks job was configured to automatically execute the Apex Capital data ingestion and cleaning notebook.
The job uses serverless compute to read the source CSV files, clean and prepare the data using PySpark, and update the Delta tables.
The automation was tested through a manual job execution, and the run status was verified in Databricks and via email notification upon failure.
Since the project uses simulated datasets, the automation demonstrates scheduled data processing rather than real-time financial data collection.

### Project Outcome

The completed project demonstrates an end-to-end data analytics workflow, from raw data ingestion to business analysis and visualisation. It shows how investment transaction data can be transformed into useful insights about client investment behaviour, stock popularity and sector-level investment activity.

**Note:** All client and transaction data used in this project is simulated and intended for educational purposes only. The results do not represent actual investment performance or financial forecasts.
