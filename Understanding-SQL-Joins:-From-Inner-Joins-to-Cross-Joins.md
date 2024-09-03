
## Inner Joins: A Basic Scenario

Let's explore how inner joins work using a simple scenario with employees and departments. This will help us understand the fundamental concept of how inner joins connect data between tables.

We'll use these two tables:

| Employees |||
|-----------|------|------------|
| id | name | department_id |
| 1 | Alice | 1 |
| 2 | Bob | 2 |
| 3 | Charlie | 1 |
| 4 | Diana | 3 |
| 5 | Eva | 2 |
| 6 | Frank | 4 |

| Departments ||
|-------------|------|
| id | name |
| 1 | HR |
| 2 | IT |
| 3 | Finance |

Now, let's perform a basic inner join to get a list of employees with their department names:

```sql
SELECT Employees.name AS employee, Departments.name AS department
FROM Employees
INNER JOIN Departments ON Employees.department_id = Departments.id;
```

This join operation works as follows:

1. It starts with the `Employees` table.
2. For each row in `Employees`, it looks for a matching `department_id` in the `Departments` table.
3. When a match is found, it combines the data from both tables into a single row in the result.
4. If no match is found, that row is excluded from the result.

The result of this join would be:

| employee | department |
|----------|------------|
| Alice | HR |
| Bob | IT |
| Charlie | HR |
| Diana | Finance |
| Eva | IT |

Notice a few key points:

1. The result includes only employees who have a matching department. Frank, whose `department_id` is 4, doesn't appear in the result because there's no corresponding department with `id` 4. (Note: If we wanted to include Frank in the results despite not having a matching department, we would use a LEFT JOIN or OUTER JOIN instead of an INNER JOIN.)

2. The join allows us to see the department names instead of just the `department_id` numbers, making the data more readable and informative.

3. If multiple employees belong to the same department (like Alice and Charlie in HR), each gets their own row in the result.

4. The order of tables in the `FROM` and `JOIN` clauses matters for performance but doesn't change the final result. We could have written `FROM Departments INNER JOIN Employees` and gotten the same output.

This basic scenario demonstrates the core concept of inner joins: they combine rows from two tables based on a related column between them, including only the rows where this relationship exists in both tables. This allows us to bring together related data that's spread across multiple tables in a relational database, forming the foundation for more complex queries and data analysis.

[Junction Tables](https://github.com/maxxts7/Techbook/wiki)

Artifact : https://claude.site/artifacts/45573730-fb60-4c54-a436-d33757848d3b

