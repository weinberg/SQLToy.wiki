## What is a Join?

A join operation in a relational database is a cross-join of the joined tables with a filtering predicate applied to the
result.

What is a cross join? Well it's every possible combination of rows from the first table and rows from the second table.

For example if your two tables look like:

```
people:
id | name | department_id 
-------------------------
1  | Josh | 1
2  | Ruth | 2

department:
id | name
---------------
1  | Sales
2  | Marketing
```

Then the cross join of these two tables would look like:

```
people.id | people.name | people.department_id | department.id | department.name 
--------------------------------------------------------------------------------
1         | Josh        | 1                    | 1             | Sales           
1         | Josh        | 1                    | 2             | Marketing       
2         | Ruth        | 2                    | 1             | Sales           
2         | Ruth        | 2                    | 2             | Marketing       
```

Note that since there is no predicate which filters the rows by some criteria it returns all possible combinations of rows.
A cross join is the starting point for other joins which do have a predicate.

For a good discussion of this see https://medium.com/basecs/set-theory-the-method-to-database-madness-5ec4b4f05d79 .

# Implementation

## Cross Join

`CROSS_JOIN(a,b)`: cross takes two tables and returns a table which includes a cross join of all rows

```
const CROSS_JOIN = (a, b) => {
  const result = {
    name: '',
    rows: []
  }
  for (const x of a.rows) {
    for (const y of b.rows) {
      const row = {};
      for (const k of Object.keys(x)) {
        const columnName = a.name ? `${a.name}.${k}` : k;
        row[columnName] = x[k];
      }
      for (const k of Object.keys(y)) {
        const columnName = b.name ? `${b.name}.${k}` : k;
        row[columnName] = y[k];
      }
      row._tableRows = [x, y];
      result.rows.push(row);
    }
  }
  return result;
};
```

The implementation is simply a nested loop. We loop over the first table's rows and for every row we then loop over every row in the second table. We then add all the columns from each table into a new row which gets pushed onto the output table. For column names in the new table we concatenate the table name and the column name like `table.column` so that we can refer to these columns when filtering.

## Inner Join

An inner join operation returns the join of two tables where both sides are not null. An inner join is required to have a 

For example:

if your two tables look like:

```
+------+--------+-----------------+
| id   | name   | department_id   |
|------+--------+-----------------|
| 1    | Josh   | 1               |
| 2    | Ruth   | 2               |
| 3    | Greg   | <null>          |
+------+--------+-----------------+
SELECT 3
Time: 0.012s
postgres@localhost:test> select * from department
+------+-------------+
| id   | name        |
|------+-------------|
| 1    | Sales       |
| 2    | Marketing   |
| 3    | Engineering |
+------+-------------+
SELECT 3
Time: 0.010s
postgres@localhost:test> select * from employee join department on department.id = employee.id group by department_id
column "employee.id" must appear in the GROUP BY clause or be used in an aggregate function
LINE 1: select * from employee join department on department.id = em...
               ^

Time: 0.005s
postgres@localhost:test> select * from employee join department on department.id = employee.id
+------+--------+-----------------+------+-------------+
| id   | name   | department_id   | id   | name        |
|------+--------+-----------------+------+-------------|
| 1    | Josh   | 1               | 1    | Sales       |
| 2    | Ruth   | 2               | 2    | Marketing   |
| 3    | Greg   | <null>          | 3    | Engineering |
+------+--------+-----------------+------+-------------+
SELECT 3
Time: 0.012s
postgres@localhost:test> select * from employee join department on department.id = employee.department_id
+------+--------+-----------------+------+-----------+
| id   | name   | department_id   | id   | name      |
|------+--------+-----------------+------+-----------|
| 1    | Josh   | 1               | 1    | Sales     |
| 2    | Ruth   | 2               | 2    | Marketing |
+------+--------+-----------------+------+-----------+
SELECT 2
Time: 0.011s
postgres@localhost:test> select * from employee left join department on department.id = employee.department_id
+------+--------+-----------------+--------+-----------+
| id   | name   | department_id   | id     | name      |
|------+--------+-----------------+--------+-----------|
| 1    | Josh   | 1               | 1      | Sales     |
| 2    | Ruth   | 2               | 2      | Marketing |
| 3    | Greg   | <null>          | <null> | <null>    |
+------+--------+-----------------+--------+-----------+
SELECT 3
Time: 0.011s
postgres@localhost:test> select * from employee right join department on department.id = employee.department_id
+--------+--------+-----------------+------+-------------+
| id     | name   | department_id   | id   | name        |
|--------+--------+-----------------+------+-------------|
| 1      | Josh   | 1               | 1    | Sales       |
| 2      | Ruth   | 2               | 2    | Marketing   |
| <null> | <null> | <null>          | 3    | Engineering |
+--------+--------+-----------------+------+-------------+
SELECT 3
Time: 0.011s
postgres@localhost:test> select * from employee outer join department on department.id = employee.department_id
syntax error at or near "outer"
LINE 1: select * from employee outer join department on department.i...
                               ^

Time: 0.005s
postgres@localhost:test> select * from employee full outer join department on department.id = employee.department_id
+--------+--------+-----------------+--------+-------------+
| id     | name   | department_id   | id     | name        |
|--------+--------+-----------------+--------+-------------|
| 1      | Josh   | 1               | 1      | Sales       |
| 2      | Ruth   | 2               | 2      | Marketing   |
| <null> | <null> | <null>          | 3      | Engineering |
| 3      | Greg   | <null>          | <null> | <null>      |
+--------+--------+-----------------+--------+-------------+
```





```
people:
id | name | department_id 
-------------------------
1  | Josh | 1
2  | Ruth | 2

department:
id | name
---------------
1  | Sales
2  | Marketing
```

Then the cross join of these two tables would look like:

```
people.id | people.name | people.department_id | department.id | department.name 
--------------------------------------------------------------------------------
1         | Josh        | 1                    | 1             | Sales           
1         | Josh        | 1                    | 2             | Marketing       
2         | Ruth        | 2                    | 1             | Sales           
2         | Ruth        | 2                    | 2             | Marketing       
```


`INNER_JOIN(a,b, pred)`: innerJoin takes two tables and a predicate. Result will be a table which includes the cross join of
all rows which satisfy the predicate and have no null elements. The predicate has the signature `(a,b) => boolean` and should
return true for all rows which should be in the resulting table.

## Left Join

`LEFT_JOIN(a,b, pred)`: leftJoin takes two tables and a predicate. Result will be a table which includes the cross join of all
rows which satisfy the predicate and which has no nulls in table a.

## Right Join

`RIGHT_JOIN(a,b, pred)`: rightJoin takes two tables and a predicate. Result will be a table which includes the cross join of
all rows which satisfy the predicate and which has no nulls in table b.

# Sample output

For the following input:

```javascript
const employee = {
  name: "employee",
  rows: [
    {id: 1, name: "Josh", department_id: 1},
    {id: 2, name: "Jane", department_id: 2},
    {id: 3, name: "Ruth", department_id: 3},
    {id: 4, name: "Elliot", department_id: 1},
    {id: 5, name: "Michael", department_id: null},
    {id: 6, name: "Garth", department_id: null},
  ],
};

const department = {
  name: "department",
  rows: [
    {id: 1, name: "Sales"},
    {id: 2, name: "Engineering"},
    {id: 3, name: "Management"},
    {id: 4, name: "Consultants"},
  ],
};
```

### innerJoin

Equivalent SQL: `SELECT * FROM employee JOIN department ON employee.department_id = department.id;`

##### Code:

```javascript
INNER_JOIN(employee, department,
  (c) => c["employee.department_id"] === c["department.id"]
);
```

##### Result:

```text
-- Inner join employee, department on department id
-- Equivalent SQL: SELECT * FROM employee JOIN department ON employee.department_id = department.id;
employee.id,employee.name,employee.department_id,department.id,department.name
1,Josh,1,1,Sales
2,Jane,2,2,Engineering
3,Ruth,3,3,Management
4,Elliot,1,1,Sales
```

### leftJoin

Equivalent SQL: `SELECT * FROM employee LEFT JOIN department ON employee.department_id = department.id;`

##### Code:

```javascript
LEFT_JOIN(employee, department,
  (c) => c["employee.department_id"] === c["department.id"]
);
```

##### Result:

```text
-- Left join employee, department on department id --
-- Equivalent SQL: SELECT * FROM employee LEFT JOIN department ON employee.department_id = department.id;
employee.id,employee.name,employee.department_id,department.id,department.name
1,Josh,1,1,Sales
2,Jane,2,2,Engineering
3,Ruth,3,3,Management
4,Elliot,1,1,Sales
5,Michael,,,
6,Garth,,,
```

### rightJoin

Equivalent SQL: `SELECT * FROM employee RIGHT JOIN department ON employee.department_id = department.id;`

##### Code:

```javascript
RIGHT_JOIN(employee, department,
  (c) => c["employee.department_id"] === c["department.id"]
);
```

##### Result:

```text
-- Right outer join on department id --
-- Equivalent SQL: SELECT * FROM employee RIGHT JOIN department ON employee.department_id = department.id;
department.id,department.name,employee.id,employee.name,employee.department_id
1,Sales,1,Josh,1
1,Sales,4,Elliot,1
2,Engineering,2,Jane,2
3,Management,3,Ruth,3
4,Consultants,,,
```
