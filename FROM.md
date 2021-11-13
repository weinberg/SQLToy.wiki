The FROM clause is used to pick a table from which to select data from.

In traditional SQL you can list multiple tables (and subqueries) after the FROM keyword. Multiple tables in the FROM clause are treated as if they were cross joined.

In our database we support this with the CROSS_JOIN method. Subqueries are also possible by just joining on a separately prepared table. So for simplicity sake we only accept a single table argument in the FROM method.

Therefore the method is very simple:

```javascript
function FROM(tableName) {
  return database.tables[tableName];
}
```
