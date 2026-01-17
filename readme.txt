# Snowflake Restaurant Sales Dashboard

An end-to-end data analytics project built using Snowflake and Power BI.  
This project demonstrates data ingestion, data cleaning, transformation, analytics modeling, dashboard creation, and cost-safe cloud usage.

---

## Project Overview

The objective of this project is to analyze restaurant sales data using a modern cloud analytics stack.  
Raw CSV data is loaded into Snowflake, cleaned and transformed using SQL, and visualized using Power BI.

---

## Tools & Technologies

- Snowflake (Cloud Data Warehouse)
- Power BI Desktop (Data Visualization)
- SQL (Data Transformation)
- CSV Dataset

---

## Dataset

**restaurant.csv**

Columns used:
- Order_ID  
- Order_Date  
- Customer_Name  
- Customer_Gender  
- Food_Category  
- Food_Item  
- Unit_Price  
- Quantity  
- Order_Mode  
- Total_Amount  
- Payment_Method  
- Tip_Amount  
- Rating  

---

## Project Architecture

CSV File  
→ Snowflake RAW Table (string data, safe ingestion)  
→ Snowflake CLEAN Table (typed and formatted)  
→ Power BI Dashboard  

---

## Step-by-Step Implementation

### Step 1: Create Database and Warehouse

CREATE DATABASE BABY_DB;

CREATE WAREHOUSE BABY_WH
WITH WAREHOUSE_SIZE = 'XSMALL'
AUTO_SUSPEND = 60
AUTO_RESUME = TRUE;

USE DATABASE BABY_DB;
USE WAREHOUSE BABY_WH;

---

### Step 2: Create RAW Table

Dates are stored as STRING to avoid load errors.

CREATE TABLE RESTAURANT_RAW (
  Order_ID STRING,
  Order_Date STRING,
  Customer_Name STRING,
  Customer_Gender STRING,
  Food_Category STRING,
  Food_Item STRING,
  Unit_Price NUMBER,
  Quantity NUMBER,
  Order_Mode STRING,
  Total_Amount NUMBER,
  Payment_Method STRING,
  Tip_Amount NUMBER,
  Rating NUMBER
);

---

### Step 3: Load CSV Data

- Go to Data → Databases → BABY_DB
- Select RESTAURANT_RAW table
- Click Load Data
- Upload restaurant.csv
- Match by column names: Case Insensitive

---

### Step 4: Create CLEAN Table

Convert Order_Date from STRING to DATE.

CREATE OR REPLACE TABLE RESTAURANT_CLEAN AS
SELECT
  Order_ID,
  TO_DATE(Order_Date, 'DD-MM-YYYY') AS Order_Date,
  Customer_Name,
  Customer_Gender,
  Food_Category,
  Food_Item,
  Unit_Price,
  Quantity,
  Order_Mode,
  Total_Amount,
  Payment_Method,
  Tip_Amount,
  Rating
FROM RESTAURANT_RAW;

---

### Step 5: Verify Clean Data

SELECT * FROM RESTAURANT_CLEAN LIMIT 5;

---

## Power BI Integration

### Connect Power BI to Snowflake

- Open Power BI Desktop
- Click Get Data → Snowflake
- Server: <account>.<region>.azure.snowflakecomputing.com
- Warehouse: COMPUTE_WH
- Select table: RESTAURANT_CLEAN
- Load data

---

## Dashboard Design

Dashboard Title:
Snowflake Restaurant Sales Dashboard

Visuals Created:
1. Total Revenue (Card)
2. Total Orders (Card)
3. Sales Trend Over Time (Line Chart)
4. Revenue by Food Category (Bar Chart)
5. Revenue by Payment Method (Donut Chart)

---

## Cost Management

Snowflake charges only when compute is running.  
All warehouses are suspended after use.

ALTER WAREHOUSE BABY_WH SUSPEND;
ALTER WAREHOUSE COMPUTE_WH SUSPEND;

---

## Key Learnings

- Snowflake database and warehouse management
- Safe data ingestion using RAW tables
- Date format handling and transformation
- SQL-based analytics modeling
- Power BI and Snowflake integration
- Cloud cost optimization

---

## Resume Description

Built an end-to-end Snowflake and Power BI analytics project by ingesting CSV data, performing SQL-based data cleaning and transformations, and creating an interactive restaurant sales dashboard with cost-optimized cloud resources.

---

## Project Status

Completed  
Cost-safe  
Resume-ready  

---

## Author

Faiz  
B.Tech Computer Science  
Aspiring Data Analyst
