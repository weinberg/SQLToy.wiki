## Group By

***Grouping rows in preparation for aggregate functions***

Group By and the Aggregate Functions are used to summarize multiple rows of data.

For example:

```SQL
SELECT * FROM employee;

+------+--------+-----------------+---------+
| id   | name   | department_id   | role    |
|------+--------+-----------------+---------|
| 1    | Josh   | 1               | Manager |
| 2    | Ruth   | 2               | Worker  |
| 3    | Jake   | 1               | Worker  |
| 4    | John   | 2               | Worker  |
| 5    | Alice  | 2               | Manager |
| 6    | Dan    | 1               | Manager |
| 7    | Janet  | 1               | Manager |
+------+--------+-----------------+---------+
```

This table shows multiple employees in each department. If we want to know how many employees are in each department we can ask the database:

```SQL
SELECT department_id, COUNT(*) FROM employee GROUP BY department_id;

+-----------------+---------+
| department_id   | count   |
|-----------------+---------|
| 1               | 4       |
| 2               | 3       |
+-----------------+---------+
```

This `GROUP BY` operation returns a new table with a single row for every distinct department_id. So every row with department_id 1 is collapsed into a single row and every row with department_id 2 is collapsed into another single row. In addition to collapsing rows, this new table only includes columns for the group by columns. In this case that means there is only one column: `department_id`. Then the `COUNT(*)` operation summarizes the grouped data in each row by counting how many rows are in the group. `COUNT(*)` adds a new column onto the table to report the result of this aggregation and calls it `count`.

Note that since the new table that `GROUP BY` creates only has a column for each of the group by columns you cannot reference any other columns in later operations. For example you cannot use `name` in the select clause of this query because no `name` column exists. This is the source of the common SQL error `column "name" must appear in the GROUP BY clause or be used in an aggregate function`.

Said another way: After a `GROUP BY` the only columns left are the columns used for the grouping. However the database remembers which rows went into each group. Aggregate functions can peer into each group and see what makes it up.

The `COUNT(*)` operator is an aggregate function. It looks at the data that went into each group and outputs a table with a new column containing a count of how many rows were condensed into that group.

Let's look at another example:

```SQL
SELECT role, COUNT(*) FROM employee GROUP BY role;
+---------+---------+
| role    | count   |
|---------+---------|
| Manager | 4       |
| Worker  | 3       |
+---------+---------+
```

This query is grouping the data by a different column: `role`. In this case we are telling the database to return a new table with a single row for each distinct value of `role`. Then the `COUNT(*)` aggregate function is adding a column with the count of how many rows were condensed into that group.

This organization looks a little top heavy. It might be time for a reorganization. To do so we'll need to know the names of the employees in each group.

We can find this with another aggregate function: `ARRAY_AGG()`. Instead of counting the number of rows which went into the group it will create a column with all the values of a given column from the grouped rows in an array.

```SQL
select role, ARRAY_AGG(name) FROM employee GROUP BY role;

+---------+-----------------------------------+
| role    | array_agg                         |
|---------+-----------------------------------|
| Manager | ['Josh', 'Alice', 'Dan', 'Janet'] |
| Worker  | ['Jake', 'John', 'Ruth']          |
+---------+-----------------------------------+
```

This shows us the value from the name column of each row which went into in the group.

There are many aggregate functions but they all have the same function: to summarize data which was grouped by a `GROUP BY` operation. Likewise the `GROUP BY` operation is used to prepare groups of rows for summarization by aggregate functions. They work hand in glove.
