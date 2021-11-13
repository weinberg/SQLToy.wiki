The FROM clause is used to pick a table from which to select data from. It accepts a single table name and returns the table from the database.

The method is very simple:

```javascript
function FROM(tableName) {
  return database.tables[tableName];
}
```

### What about FROM multiple tables?

In traditional SQL you can list multiple tables (and subqueries) after the FROM keyword. Multiple tables in the FROM clause are treated as if they were cross joined. For example:

```SQL
CREATE TABLE test1 (c char);
CREATE TABLE test2 (c char);
INSERT INTO test1 VALUES ('A'),('B');
INSERT INTO test2 VALUES ('1'),('2');
SELECT * FROM test1, test2;
+-----+-----+
| c   | c   |
|-----+-----|
| A   | 1   |
| A   | 2   |
| B   | 1   |
| B   | 2   |
+-----+-----+
```

In our database we support this with the CROSS_JOIN method. Subqueries are also possible by just joining on a separately prepared table. So for simplicity sake we only accept a single table argument in the FROM method.

Therefore the method is very simple:

