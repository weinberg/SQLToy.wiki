## Where

***Filtering a table by a predicate***

The where clause in a select query is used to reduce the resulting rows by a condition.

For example, using the following table:

```sql
employee
+------+--------+-----------------+
| id   | name   | department_id   |
|------+--------+-----------------|
| 1    | Josh   | 1               |
| 2    | Ruth   | 2               |
| 3    | Greg   | 5               |
| 4    | Pat    | 1               |
+------+--------+-----------------+
```

We can find all employees who have department_id of 1 by using a where clause.

In PostgreSQL:

```sql
SELECT * FROM employee WHERE department_id = 1;

+------+--------+-----------------+
| id   | name   | department_id   |
|------+--------+-----------------|
| 1    | Josh   | 1               |
| 4    | Pat    | 1               |
+------+--------+-----------------+
```

In JSDB:

```javascript
employee = FROM('employee');
result = WHERE(employee, (c) => c["department_id"] === 1);
table(result);
```
Results:
```
┌────┬────────┬───────────────┐
│ id │  name  │ department_id │
├────┼────────┼───────────────┤
│ 1  │  Josh  │       1       │
│ 4  │  Pat   │       1       │
└────┴────────┴───────────────┘
```

The where clause is applied after any JOIN operations.
