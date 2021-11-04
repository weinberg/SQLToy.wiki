A great way to learn how something works is to build it yourself. In this post I will walk you through the implementation of a very simple SQL database using only Javascript.

## But I'm not an "internals" guy/gal! I can't learn this stuff!

1. Put up your right hand.
1. Slap yourself in the face.

Snap out of it! You will be amazed at how simple most of this is. If you know some Javascript you will have no problem. And you will learn way more about SQL than you would by just reading a SQL manual.

For example here is one operation we will be implementing. It's called "LIMIT":

```
const LIMIT = (table, limit) => {
  return {
    name: table.name,
    rows: table.rows.slice(0, limit),
  }
}
```

It takes a table object and returns a table object with a slice of the rows array. That's it! Now did I cherry-pick the simplest possible operation? Yes I did; but it doesn't get _that_ much more complicated. Give it a shot!

## What is SQL?

SQL stands for Structured Query Language and it is the lingua franca of very many relational databases. A relational database is a common data storage and retrieval program in which you can put well… data. It’s like a home-base for your data.

When you want to put some data in or get some data out of a SQL Database you write a Query. Queries are written in a kind of quasi-English language which lets you tell the database what you want (but leaves the how-to-do-it up to the database).

Here’s an example:

`SELECT name FROM employee;`

This query will return the name of all the employees in a database.

## What are we going to implement?

A very simple SQL database which in fact has no parser and therefore cannot even understand the above query directly. What we will be building are Javascript methods for each of the most common SQL operations like SELECT and JOIN. Then we will manually call them (in code) in the correct order to execute the query.

For example the above query will look like this:

`SELECT(employee, ['name']);`

## But will it be cool?

It will be super cool! As a preview, here’s a much more complex query in
both SQL and our Javascript SQL which I’ll be calling JSDB.

SQL:
```
SELECT distinct status, charity_group.name, COUNT(*) AS count FROM employee
  JOIN employee_charity_group 
    ON employee_charity_group.a = employee.id
  JOIN charity_group
    ON charity_group.id = employee_charity_group.b
  WHERE employee.salary > 150000
  GROUP BY status, charity_group.name
  ORDER BY count DESC;

// PostgreSQL output:
+----------+--------------------+---------+
| status   | name               | count   |
|----------+--------------------+---------|
| active   | Cat Lovers         | 2       |
| active   | Environmentalists  | 1       |
| active   | Food for the Needy | 1       |
| active   | House Builders     | 1       |
| inactive | Education for Kids | 1       |
| inactive | Environmentalists  | 1       |
+----------+--------------------+---------+|
```


JSDB:
```
let result;
result = JOIN(employee, employee_charity_group, (c) => c["employee_charity_group.A"] === c["employee.id"]);
result = JOIN(result, charity_group, (c) => c["employee_charity_group.B"] === c["charity_group.id"] );
result = WHERE(result, (row) => row['employee.salary'] > 150000);
result = GROUP_BY(result, ['employee.status', 'charity_group.name']);
result = COUNT(result, 'charity_group.name');
result = SELECT(result,['employee.status', 'charity_group.name','COUNT(charity_group.name)'],{'COUNT(charity_group.name)': 'count'})
result = DISTINCT(result, ['employee.status', 'charity_group.name', 'count'])
result = ORDER_BY(result, (a,b) => a.count < b.count ? 1 : -1);

// JSDB Output:
┌─────────────────┬──────────────────────┬───────┐
│ employee.status │  charity_group.name  │ count │
├─────────────────┼──────────────────────┼───────┤
│     active      │      Cat Lovers      │   2   │
│     active      │  Environmentalists   │   1   │
│     active      │  Food for the Needy  │   1   │
│     active      │    House Builders    │   1   │
│    inactive     │  Education for Kids  │   1   │
│    inactive     │  Environmentalists   │   1   │
└─────────────────┴──────────────────────┴───────┘
```

As you can see the results are almost identical.

# SQL Order of Operations

If you look at the two blocks of code above you will notice that the order in which the operations are listed is different. The SQL query has `SELECT` first, then some `JOIN`s, `WHERE`, `GROUP BY` and `ORDER BY`.

The JSDB code calls the `JOIN`s first, then `WHERE`, `GROUP_BY`, `COUNT`, then the `SELECT`, etc. It's all jumbled up! Why is this?

## Key concept #1:

### SQL does not process a query in the order the operations are written in the query

Here is the logical sequence of some core operations which is followed by SQL databases when processing a query:

1. FROM and JOIN
1. WHERE
1. GROUP BY
1. AGGREGATE FUNCTIONS
1. HAVING
1. SELECT
1. ORDER BY
1. LIMIT

This **logical** order is different than the **lexical** order in which a query is written.

## Key concept #2:

### Logically speaking, SQL operations take tables as input and generate tables as output

This means that a JOIN between two tables will generate a single new table on which the rest of the query's operations will act. A GROUP BY query will generate a new table with the grouped columns as its output. Essentially SQL processing can be thought of as a pipeline which takes tables in and puts tables out.

When I say "Logically speaking" I mean this is how you should think about the database operation working. In fact it is how we will actually implement the operations as well. In practice however, in a "real" SQL database, there are many more internal data-structures than just tables. That's because they need to worry about lots of things we don't like actually reading and writing to disk, transactions, etc.

For our purposes 
