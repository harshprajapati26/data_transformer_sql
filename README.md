# 📊 Data Transformer -- SQL Project

> A practical SQL project for learning advanced SQL operations through a
> Corporate Data Analysis System.

------------------------------------------------------------------------

## 🎯 Objective

**Data Transformer** is a comprehensive SQL project designed to enhance
practical knowledge of advanced SQL operations. This project guides
students through working with **Joins, Subqueries, Date and String
Manipulation Functions, Window Functions, and the SQL CASE Expression**.

By completing this project, students will build the skills needed to
transform and manipulate data for reporting, analysis, and complex
queries.

------------------------------------------------------------------------

## 📌 Project Overview

The project simulates a **Corporate Data Analysis System** with the
following core functionalities:

1.  Customer Information Management
2.  Sales Transaction Processing
3.  Employee Performance Data

The database contains three tables: `Customers`, `Orders`, and
`Employees`.

------------------------------------------------------------------------

## 🗂️ Database Structure

### 1️⃣ Customers Table

Stores customer details and registration information.

  Column               Description
  -------------------- ------------------------------
  `CustomerID`         Customer's unique ID
  `FirstName`          Customer's first name
  `LastName`           Customer's last name
  `Email`              Customer's email address
  `RegistrationDate`   Customer's registration date

**Sample Data**

    CustomerID FirstName   LastName   Email                  RegistrationDate
  ------------ ----------- ---------- ---------------------- ------------------
             1 John        Doe        john.doe@email.com     2022-03-15
             2 Jane        Smith      jane.smith@email.com   2021-11-02

### 2️⃣ Orders Table

Stores customer order and sales transaction information.

  Column          Description
  --------------- -----------------------------------------
  `OrderID`       Order's unique ID
  `CustomerID`    ID of the customer who placed the order
  `OrderDate`     Date on which the order was placed
  `TotalAmount`   Total amount of the order

**Sample Data**

    OrderID   CustomerID OrderDate      TotalAmount
  --------- ------------ ------------ -------------
        101            1 2023-07-01          150.50
        102            2 2023-07-03          200.75

### 3️⃣ Employees Table

Stores employee details, department, joining date, and salary
information.

  Column         Description
  -------------- ------------------------
  `EmployeeID`   Employee's unique ID
  `FirstName`    Employee's first name
  `LastName`     Employee's last name
  `Department`   Employee's department
  `HireDate`     Employee's hiring date
  `Salary`       Employee's salary

**Sample Data**

    EmployeeID FirstName   LastName   Department   HireDate         Salary
  ------------ ----------- ---------- ------------ ------------ ----------
             1 Mark        Johnson    Sales        2020-01-15     50000.00
             2 Susan       Lee        HR           2021-03-20     55000.00

------------------------------------------------------------------------

## 🧠 SQL Queries to Perform

Complete the following 17 tasks using SQL queries.

### 🔗 Joins

1.  **INNER JOIN:** Retrieve all orders and customer details where
    orders exist.
2.  **LEFT JOIN:** Retrieve all customers and their orders, if any.
3.  **RIGHT JOIN:** Retrieve all orders and their corresponding
    customers, if any.
4.  **FULL OUTER JOIN:** Retrieve all customers and all orders,
    regardless of matching.

### 🔍 Subqueries

5.  Find customers who have placed orders worth more than the average
    amount.
6.  Find employees with salaries above the average salary.

### 📅 Date Functions

7.  Extract the year and month from the `OrderDate`.
8.  Calculate the difference in days between two dates (order date and
    current date).
9.  Format the `OrderDate` into a more readable format (for example,
    `DD-MMM-YYYY`).

### 🔤 String Functions

10. Concatenate `FirstName` and `LastName` to form a full name.
11. Replace part of a string (for example, replace `'John'` with
    `'Jonathan'`).
12. Convert `FirstName` to uppercase and `LastName` to lowercase.
13. Trim extra spaces from the `Email` field.

### 📈 Window Functions and Calculations

14. Calculate the running total of `TotalAmount` for each order.
15. Rank orders based on `TotalAmount` using the `RANK()` function.

### 🧮 CASE Expression

16. Assign a discount based on `TotalAmount`:
    -   More than 1000: 10% off
    -   More than 500: 5% off
17. Categorize employee salaries as **high**, **medium**, or **low**.

------------------------------------------------------------------------

## 🛠️ SQL Concepts Used

-   Database tables and relational data
-   `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and `FULL OUTER JOIN`
-   Subqueries and aggregate functions
-   Date and time manipulation functions
-   String manipulation functions
-   Window functions
-   Running totals
-   `RANK()` function
-   `CASE` expression
-   Data transformation and analysis

------------------------------------------------------------------------

## 🚀 Project Workflow

1.  Create the database and the three tables: `Customers`, `Orders`, and
    `Employees`.
2.  Insert the sample records provided in this documentation.
3.  Write and execute SQL queries for all 17 tasks.
4.  Check the output of each query and understand how the SQL operation
    works.
5.  Save the queries and their outputs as part of the project.

------------------------------------------------------------------------

## 📁 Suggested Repository Structure

``` text
Data-Transformer/
│
├── README.md
├── Data_Transformer.sql
└── screenshots/
    └── query-results/
```

*The SQL script and screenshots are suggested repository files; add them
when they are available.*

------------------------------------------------------------------------

## 🎓 Learning Outcomes

After completing this project, students will be able to:

-   Retrieve related information from multiple tables using SQL joins.
-   Use subqueries to perform data-based comparisons.
-   Work with dates and format date values.
-   Manipulate strings using SQL functions.
-   Perform calculations using window functions.
-   Apply ranking and running-total operations.
-   Use `CASE` expressions to categorize data and assign conditional
    values.
-   Transform data for reporting and analysis.

------------------------------------------------------------------------

## ⚙️ SQL Compatibility Note

Date functions and some SQL features can differ between database systems
such as MySQL, PostgreSQL, SQL Server, and Oracle. In particular,
`FULL OUTER JOIN` is not supported directly by every database system.
Use the syntax supported by the SQL database selected for your project.

------------------------------------------------------------------------

## 👨‍💻 Author

**Name:** **HARSH PRAJAPATI**

**Project:** Data Transformer -- SQL Project

------------------------------------------------------------------------

⭐ If you find this project useful, consider giving the repository a
star!
