# Applying-Filters-to-SQL-Queries

## Table of Contents
- [Project Description](#project-description)
- [Task 1. Retrieve After Hours Failed Login Attempts](#task-1-retrieve-after-hours-failed-login-attempts)
- [Task 2. Retrieve Login Attempts on Specific Dates](#task-2-retrieve-login-attempts-on-specific-dates)
- [Task 3. Retrieve Login Attempts Outside of Mexico](#task-3-retrieve-login-attempts-outside-of-mexico)
- [Task 4. Retrieve Employees in Marketing](#task-4-retrieve-employees-in-marketing)
- [Task 5. Retrieve Employees in Finance or Sales](#task-5-retrieve-employees-in-finance-or-sales)
- [Task 6. Retrieve All Employees Not in IT](#task-6-retrieve-all-employees-not-in-it)
- [Summary](#summary)

---

## Project Description
In this lab, I used SQL filters to review and find important security information in a database. My goal was to spot potential issues and make sure the system stayed secure. This `README` explains the steps I took and the queries I used.

---

## Task 1. Retrieve After Hours Failed Login Attempts
A security issue happened after business hours (after 18:00), so I needed to check all failed login attempts during that time. The code below shows how I wrote a SQL query to filter for these failed after-hours logins.

<img width="871" height="699" alt="Retrieve after hours failed login attempts" src="https://github.com/user-attachments/assets/ee732e17-3af9-4210-8ff0-6596e73a67ea" />

The screenshot shows my SQL query in the first part, as well as the outputted results. This query was created to successfully find all failed login attempts that happened after 18:00. I selected all rows from the `log_in_attempts` table, then used the `WHERE` keyword with two conditions: `login_time > '18:00'` to filter for after-hours activity, and `success = 0` to return only failed logins. Since 0 represents FALSE, this gives me all unsuccessful login attempts that occurred after business hours.

---

## Task 2. Retrieve Login Attempts on Specific Dates

There was a suspicious event on 2022-05-09, so I needed to review all login activity from that day and the day before. The code below shows the SQL query I used to filter login attempts for those two dates.

<img width="870" height="699" alt="Retrieve Login Attempts on Specific Dates" src="https://github.com/user-attachments/assets/b9170d0b-0899-4497-91e8-48a5f3743c37" />

The screenshot shows my query and part of its output. This query gets all login attempts from 2022-05-08 and 2022-05-09. I first selected all data from the `log_in_attempts` table, then used the `WHERE` keyword with an `OR` operator to only include logins from those two dates. The first condition filters for 2022-05-09, and the second filters for 2022-05-08.

---

## Task 3. Retrieve Login Attempts Outside of Mexico

There were issues found with logins from outside Mexico after investigating the organization’s login data, and the organization wanted to have these attempts investigated. The code below shows how I wrote a SQL query to filter for logins that happened outside Mexico.

<img width="959" height="848" alt="Retrieve login attempts outside of Mexico" src="https://github.com/user-attachments/assets/c250902a-6801-459f-bea6-83d99a485e63" />

This query finds all login attempts from countries other than Mexico. I selected all data from the `log_in_attempts` table, then used the `WHERE` keyword with a `NOT` operator to exclude Mexico. I used `LIKE 'MEX%'` because the table lists Mexico as either MEX or MEXICO. The `%` symbol is used to match any extra characters.

---

## Task 4. Retrieve Employees in Marketing

For tasks 4, 5, and 6, we are now working in the `employees` table instead of the `log_in_attempts` table.

<img width="737" height="219" alt="Retrieve employees in Marketing" src="https://github.com/user-attachments/assets/2d5ac6df-3840-4208-9bbf-3d11db199e1f" />

My team is updating employee machines, and I need to obtain the information about employees in the 'Marketing' department who are located in all offices in the East building (such as 'East-170' or 'East-320'). This information will be used to determine which employee machines need to be updated. The code below shows how I wrote a SQL query to get machines for Marketing employees in the East building.

<img width="729" height="278" alt="Retrieve employees in Marketing2" src="https://github.com/user-attachments/assets/2f5a331a-caab-4b73-88d1-12aa7fdb17ab" />

This query finds all Marketing employees in the East building. I selected all data from the `employees` table and used the `WHERE` keyword with an `AND` operator to filter for employees in Marketing and in the East building. I used `LIKE 'East%'` to filter for all offices in the East building.

---

## Task 5. Retrieve Employees in Finance or Sales

Now, my team needs to perform a different update to the computers of all employees in the Finance or the Sales department, and I need to locate information on these employees. The code below shows how I wrote a SQL query to get machines for employees in Finance or Sales.

<img width="740" height="712" alt="Retrieve employees in Finance or Sales" src="https://github.com/user-attachments/assets/0eb67684-51f3-4e72-8a7d-3c7a6c305816" />

This query finds all employees in Finance and Sales. I selected all data from the `employees` table, then used the `WHERE` keyword with an `OR` operator to filter for employees in either department. The first condition, `department = 'Finance'`, gets Finance employees, and the second, `department = 'Sales'`, gets Sales employees.

---

## Task 6. Retrieve All Employees Not in IT

My team needs to make one more update. This update was already made to employee computers in the Information Technology department, but no other department received this update yet. The code below shows how I wrote a SQL query to get machines for employees not in IT.

<img width="738" height="764" alt="Retrieve all employees not in IT" src="https://github.com/user-attachments/assets/0a1af20a-1490-4dec-8ba8-09eb6e5e46d3" />

This query finds all employees that aren't in the Information Technology department. I selected all data from the `employees` table and used the `WHERE` keyword with a `NOT` operator right after it to exclude employees from Information Technology and return results from all other departments.

---

## Summary

I filtered SQL queries to get specific data on login attempts and employee machines. The two tables I used were `log_in_attempts` and `employees`. I also used the `AND`, `OR`, and `NOT` operators to get the information needed, and `LIKE with %` to match patterns.

---




