# End-to-End Sales Analytics Dashboard (Azure SQL + Power BI)

End-to-end data analytics pipeline built using Azure SQL Database and Power BI.

---

## 📌 Project Overview
This project demonstrates a complete data analytics workflow starting from data storage in Azure SQL Database to dashboard creation in Power BI.

The main goal was to import raw flat file data into Azure, clean and transform it using SQL and Power Query, create calculated columns with DAX, and build an interactive business dashboard.

---

## ⚙️ Complete Workflow

### 1️⃣ Azure Setup
- Created Azure SQL Server
- Created Azure SQL Database
- Created required resources inside Azure Portal

### 2️⃣ Data Upload using SSMS
- Connected SSMS using:
  - Server Name
  - Username
  - Password
- Imported flat file dataset into Azure SQL Database

### 3️⃣ Data Cleaning using SQL
- Executed SQL queries to clean data
- Removed unwanted symbols and formatting issues
- Updated columns like:
  - Original Price
  - Sale Price

SQL query file:
SQL_Data_Cleaning.sql

### 4️⃣ Connecting Azure SQL to Power BI
- Connected Azure SQL Database to Power BI
- Loaded cleaned data for analysis

### 5️⃣ Power Query Transformations
- Removed unwanted columns
- Modified and formatted data
- Performed additional cleaning

### 6️⃣ DAX Calculations
Created calculated columns:
- Discount %
- Profit %
- Cost Price

### 7️⃣ Dashboard Creation
Built interactive dashboard showing:
- Top brands by discount
- Profit analysis
- Sales performance
- Brand insights

---

## 🛠️ Tools & Technologies Used
- Azure SQL Database
- SQL Server Management Studio (SSMS)
- SQL
- Power BI
- PBI Power Query
- DAX

---

## 📊 Project Files
- Azure_Power BI Report.pbix
- Sales_Data_MenTshirt.xlsx / csv
- SQL_Data_Cleaning.sql
- Dashboard Screenshots
