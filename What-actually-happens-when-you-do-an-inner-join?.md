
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



## Non-Equi Joins: Beyond Equality

So far, we've looked at inner joins that use equality conditions (e.g., `Employees.department_id = Departments.id`). However, joins can use other types of conditions as well. These are called non-equi joins.

A non-equi join uses comparison operators other than equality (=) in the join condition. These can include <, >, <=, >=, !=, or BETWEEN.

Let's look at an example using our Employees table and a new Salary_Grades table:

| Employees ||||
|-----------|------|------------|--------|
| id | name | department_id | salary |
| 1 | Alice | 1 | 55000 |
| 2 | Bob | 2 | 62000 |
| 3 | Charlie | 1 | 48000 |
| 4 | Diana | 3 | 71000 |
| 5 | Eva | 2 | 59000 |

| Salary_Grades |||
|----------------|------------|------------|
| grade | min_salary | max_salary |
| A | 65000 | 80000 |
| B | 55000 | 64999 |
| C | 45000 | 54999 |

Now, let's use a non-equi join to match employees with their salary grade:

```sql
SELECT e.name, e.salary, sg.grade
FROM Employees e
INNER JOIN Salary_Grades sg ON e.salary BETWEEN sg.min_salary AND sg.max_salary;
```

This join operation works as follows:

1. It starts with the `Employees` table.
2. For each employee, it looks for a row in `Salary_Grades` where the employee's salary falls between `min_salary` and `max_salary`.
3. When a match is found, it combines the data from both tables into a single row in the result.

The result would be:

| name | salary | grade |
|------|--------|-------|
| Alice | 55000 | B |
| Bob | 62000 | B |
| Charlie | 48000 | C |
| Diana | 71000 | A |
| Eva | 59000 | B |

Key points about non-equi joins:

1. They allow for more flexible join conditions beyond simple equality.
2. They can be used to categorize data (as in our salary grade example) or to find relationships based on ranges or inequalities.
3. Like equi-joins, they only include rows in the result when the join condition is met.
4. They can sometimes produce multiple matches if ranges overlap, though that's not the case in our example.

Non-equi joins expand the possibilities of how we can relate data between tables, allowing for more complex and nuanced data analysis.

## Self Joins and Non-Equi Conditions: Creating Pairs

Now, let's explore a more advanced application of non-equi joins: using them with self joins to create pairs. A self join is when a table is joined with itself. Combined with non-equi conditions, this can be a powerful tool for data analysis.

Let's use our Employees table again, but this time we'll focus on the salary field:

| Employees ||||
|-----------|------|------------|--------|
| id | name | department_id | salary |
| 1 | Alice | 1 | 55000 |
| 2 | Bob | 2 | 62000 |
| 3 | Charlie | 1 | 48000 |
| 4 | Diana | 3 | 71000 |
| 5 | Eva | 2 | 59000 |

Now, let's say we want to find pairs of employees where one employee earns more than another, but by no more than $10,000. We can do this with a self join and a non-equi condition:

```sql
SELECT e1.name AS employee1, e1.salary AS salary1, 
       e2.name AS employee2, e2.salary AS salary2
FROM Employees e1
JOIN Employees e2 ON e1.salary > e2.salary 
                  AND e1.salary <= e2.salary + 10000
                  AND e1.id != e2.id
ORDER BY e1.salary DESC, e2.salary DESC;
```

This join operation works as follows:

1. It starts with the Employees table (aliased as e1).
2. For each employee in e1, it looks for other employees (e2) where:
   - e1's salary is greater than e2's salary
   - e1's salary is no more than $10,000 more than e2's salary
   - e1 and e2 are not the same employee (avoiding self-pairing)
3. When these conditions are met, it creates a row in the result pairing these employees.

The result would be:

| employee1 | salary1 | employee2 | salary2 |
|-----------|---------|-----------|---------|
| Diana | 71000 | Bob | 62000 |
| Bob | 62000 | Eva | 59000 |
| Bob | 62000 | Alice | 55000 |
| Eva | 59000 | Alice | 55000 |
| Eva | 59000 | Charlie | 48000 |
| Alice | 55000 | Charlie | 48000 |

Key points about this self join with non-equi conditions:

1. It allows us to compare each employee with every other employee based on complex conditions.
2. The non-equi conditions (> and <=) let us define a specific range for comparison.
3. The additional condition `e1.id != e2.id` prevents an employee from being paired with themselves.
4. This type of query can be useful for finding potential mentorship pairs, identifying salary discrepancies, or other comparative analyses within a dataset.
5. The ORDER BY clause helps present the results in a more readable format, though it's not part of the join itself.

This example demonstrates how combining self joins with non-equi conditions can uncover relationships within a single table, providing powerful analytical capabilities. It's particularly useful when you need to compare elements within a dataset based on ranges or inequalities rather than simple equivalence.

[Junction Tables](https://github.com/maxxts7/Techbook/wiki)

Artifact : https://claude.site/artifacts/45573730-fb60-4c54-a436-d33757848d3b
