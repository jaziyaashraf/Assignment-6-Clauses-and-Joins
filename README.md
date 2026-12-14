# SQL Employee Database – SQL Practice Assignment

## Project Overview
This project focuses on practicing SQL queries using an Employee Database. It covers database creation, table relationships, data manipulation, aggregate functions, and different types of SQL JOIN operations.

## Database Tables

The project consists of three tables:

1. **Employees:** Stores employee details such as employee ID, name, gender, age, hire date, designation, department ID, location ID, and salary.
2. **Departments:** Stores department IDs and department names.
3. **Location:** Stores location IDs and location names.

## SQL Concepts and Queries Practiced

### 1. Database and Table Creation

```sql
CREATE DATABASE employee;
USE employee;
```

### 2. Constraints
- PRIMARY KEY
- FOREIGN KEY
- ENUM
- NOT NULL
- UNIQUE

Example:

```sql
FOREIGN KEY (department_id)
REFERENCES departments(department_id);
```

### 3. Data Retrieval and Filtering

**Retrieve distinct salaries:**

```sql
SELECT DISTINCT salary
FROM employees;
```

**Find employees earning more than 50000:**

```sql
SELECT employee_name, salary
FROM employees
WHERE salary > 50000;
```

**Sort employees by department and salary:**

```sql
SELECT *
FROM employees
ORDER BY department_id ASC, salary DESC;
```

### 4. Column Aliases

```sql
SELECT age AS Employee_Age,
       salary AS Employee_Salary
FROM employees;
```

### 5. Aggregate Functions

**Calculate total salary:**

```sql
SELECT SUM(salary) AS Total_Salary
FROM employees;
```

**Find minimum age:**

```sql
SELECT MIN(age) AS Minimum_Age
FROM employees;
```

**Find maximum salary for each location:**

```sql
SELECT location_id, MAX(salary) AS Maximum_Salary
FROM employees
GROUP BY location_id;
```

**Calculate average age:**

```sql
SELECT AVG(age) AS Average_Age
FROM employees;
```

### 6. GROUP BY and HAVING

**Find departments with fewer than 3 employees:**

```sql
SELECT d.department_name,
       COUNT(e.employee_id) AS Total_Employees
FROM departments d
INNER JOIN employees e
ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name
HAVING COUNT(e.employee_id) < 3;
```

### 7. SQL JOIN Operations

**INNER JOIN:**

```sql
SELECT e.employee_name, e.designation, d.department_name
FROM employees e
INNER JOIN departments d
ON e.department_id = d.department_id;
```

**LEFT JOIN:**

```sql
SELECT d.department_name,
       COUNT(e.employee_id) AS Total_Employees
FROM departments d
LEFT JOIN employees e
ON d.department_id = e.department_id
GROUP BY d.department_id, d.department_name;
```

**RIGHT JOIN:**

```sql
SELECT l.location, e.employee_name
FROM employees e
RIGHT JOIN location l
ON e.location_id = l.location_id;
```

## Tools Used
- MySQL
- MySQL Workbench

## Learning Outcomes
- Created relational database tables.
- Established relationships using Primary Keys and Foreign Keys.
- Practiced SQL queries for retrieving, filtering, and sorting data.
- Used aggregate functions for data calculations.
- Applied GROUP BY and HAVING clauses.
- Practiced INNER JOIN, LEFT JOIN, and RIGHT JOIN.
- Updated records and handled NULL values.

## Conclusion
This project helped strengthen my practical understanding of SQL and relational database management through hands-on exercises and query practice.
