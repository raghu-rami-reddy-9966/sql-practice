# SQL Practice

Basic SQL query examples for beginners, using a sample `employees` table.

## Sample Table

| id | name | department | salary |
| --- | --- | --- | --- |
| 1 | Raghu | IT Support | 30000 |
| 2 | Priya | HR | 35000 |
| 3 | Arun | IT Support | 32000 |

## Basic Queries

### Select all records

```sql
SELECT * FROM employees;
```

### Select specific columns

```sql
SELECT name, department FROM employees;
```

### Filter with WHERE

```sql
SELECT * FROM employees
WHERE department = 'IT Support';
```

### Sort results

```sql
SELECT name, salary FROM employees
ORDER BY salary DESC;
```

### Count records

```sql
SELECT COUNT(*) AS total_employees FROM employees;
```

### Group by department

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```

### Insert a record

```sql
INSERT INTO employees (id, name, department, salary)
VALUES (4, 'Sita', 'Finance', 40000);
```

### Update a record

```sql
UPDATE employees
SET salary = 33000
WHERE id = 3;
```

### Delete a record

```sql
DELETE FROM employees
WHERE id = 4;
```

## Practice Goal

Practice SELECT, WHERE, ORDER BY, GROUP BY, INSERT, UPDATE, and DELETE until they feel easy.

> Tip: Always use a WHERE clause with UPDATE and DELETE, and test queries on sample data first.
