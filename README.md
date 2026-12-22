# SQL-Database-Sales-Analysis
SQL project using PostgreSQL for database management, sales analysis, and inventory management.
# 📊 SQL Database & Sales Analysis Project

A practical SQL project developed using **PostgreSQL and pgAdmin 4**, focusing on database creation, data management, sales analysis, and inventory management.

## 📌 Project Overview

This project demonstrates the practical implementation of SQL concepts using three relational tables: Books, Customers, and Orders.

The main objective is to analyze book sales, customer purchasing behavior, revenue, and inventory information through SQL queries.

## 🛠️ Technologies Used

- PostgreSQL
- pgAdmin 4
- SQL
- CSV Datasets

## 🗂️ Project Structure

```text
SQL-Database-Sales-Analysis/
│
├── Dataset/
│   ├── Books.csv
│   ├── Customers.csv
│   └── Orders.csv
│
├── SQL/
│   └── Project 1(SQL).sql
│
├── Screenshots/
│   ├── 01_Database_Creation.png
│   ├── 02_Data_Import.png
│   ├── 03_SQL_Queries.png
│   ├── 04_Advanced_SQL.png
│   └── 05_Business_Analysis.png
│
└── README.md
```

## 🗄️ Database Tables

The project uses three main tables:

**1. Books**
- Book_ID
- Title
- Author
- Genre
- Published_Year
- Price
- Stock

**2. Customers**
- Customer_ID
- Name
- Email
- Phone
- City
- Country

**3. Orders**
- Order_ID
- Customer_ID
- Book_ID
- Order_Date
- Quantity
- Total_Amount

## 💡 SQL Concepts Implemented

- Database and Table Creation
- Primary Keys and Data Types
- CSV Data Import using COPY
- SELECT and WHERE
- ORDER BY and LIMIT
- DISTINCT
- Aggregate Functions (SUM, AVG, COUNT)
- INNER JOIN and LEFT JOIN
- GROUP BY and HAVING
- COALESCE()
- Sales and Revenue Analysis
- Inventory Management

## 📸 Project Screenshots

### 1. Database Creation & Table Structure
![Database Creation](Screenshots/01_Database_Creation.png)

### 2. CSV Data Import
![Data Import](Screenshots/02_Data_Import.png)

### 3. SQL Queries
![SQL Queries](Screenshots/03_SQL_Queries.png)

### 4. Advanced SQL Queries
![Advanced SQL](Screenshots/04_Advanced_SQL.png)

### 5. Business Analysis & Inventory Management
![Business Analysis](Screenshots/05_Business_Analysis.png)

## 📈 Key Analysis Performed

- Analyzed book sales by genre.
- Calculated total sales revenue.
- Identified top-selling books.
- Analyzed customer purchasing behavior.
- Calculated average book prices.
- Identified highest-spending customers.
- Analyzed author-wise book sales.
- Calculated ordered and remaining stock quantities.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in PostgreSQL, relational database management, SQL query writing, data analysis, and inventory management.

## 👨‍💻 Author

**Sahil Sayankar**

GitHub: [sahilsayankar869-creator](https://github.com/sahilsayankar869-creator)

---

⭐ If you find this project useful, feel free to explore the repository!
