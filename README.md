# HR Analytics SQL

A collection of SQL queries for exploring employee and workforce data, including roles, department headcount, recruitment sources, compensation, performance, employment status, and tenure.

## Dataset and database

The queries expect an HR dataset with a table named `hrdataset_v14` and columns such as `Employee_Name`, `Department`, `Position`, `Salary`, and `EmploymentStatus`. Later queries also reference a table named `hr_data`, so review and align table names and columns with your own dataset before running the full script.

The script uses SQL features that vary by database (for example, `LIMIT`, `IFNULL`, `TIMESTAMPDIFF`, and `CURDATE`). Adjust syntax for your SQL engine.

## What it explores

- Employee roles and department counts
- Recruitment sources and manager reporting
- Salary summaries and high earners
- Performance scores and employment status
- Early exits and tenure groups

This is an analysis exercise; validate field names, date formats, and query results against your loaded dataset.
