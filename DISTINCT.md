# DISTINCT

***Reducing rows based on the uniqueness of certain columns***

`DISTINCT` acts much like the `GROUP BY` operation in that it reduces rows of the output table by collapsing rows which have common values for the `columns` provided. In the case of `GROUP BY` these collapsed rows are made available to Aggregate Functions which follow. `DISTINCT` however just drops these rows completely.

For example in this table we have a list of friends and their home city and state:

```
+------+------------------+----------+
| id   | city             | state    |
|------+------------------+----------|
| 1    | Denver           | Colorado |
| 2    | Colorado Springs | Colorado |
| 3    | South Park       | Colorado |
| 4    | Corpus Christi   | Texas    |
| 5    | Houston          | Texas    |
| 6    | Denver           | Colorado |
| 7    | Corpus Christi   | Texas    |
+------+------------------+----------+
```

If we want to know which states our friends are in we can use distinct on state. In PostgreSQL:

```sql
SELECT DISTINCT state FROM friends;

+----------+
| state    |
|----------|
| Colorado |
| Texas    |
+----------+
```

In SQLToy:

```javascript
const friends = FROM('friends');
const result = DISTINCT(friends, ['state']);
table(result);
process.exit();
```

```
┌────────────┐
│   state    │
├────────────┤
│  Colorado  │
│   Texas    │
└────────────┘
```

Now if we want to know which city and state we have friends in we can do `DISTINCT` on multiple columns. In PostgreSQL:

```sql
SELECT DISTINCT state, city FROM friends;

+----------+------------------+
| state    | city             |
|----------+------------------|
| Texas    | Houston          |
| Texas    | Corpus Christi   |
| Colorado | South Park       |
| Colorado | Colorado Springs |
| Colorado | Denver           |
+----------+------------------+
```

Note that we have two friends in Denver, Colorado and two friends in Corpus Christi, Texas but those cities are only listed once each.

In SQLToy:

```javascript
const friends = FROM('friends');
const result = DISTINCT(friends, ['city','state']);
table(result);
process.exit();
```

```
┌────────────────────┬────────────┐
│        city        │   state    │
├────────────────────┼────────────┤
│       Denver       │  Colorado  │
│  Colorado Springs  │  Colorado  │
│     South Park     │  Colorado  │
│   Corpus Christi   │   Texas    │
│      Houston       │   Texas    │
└────────────────────┴────────────┘
```

# DISTINCT Implementation

`DISTINCT` loops over the rows of the input table and creates a composite key on the values of each of the columns in `columns[]`. It uses the key to populate an object which stores the column values for that row.

```javascript
const DISTINCT = (table, columns) => {
  const _colValuesByDistinct = {}
  for (const row of table.rows) {
    // make key out of all column values for this row separated by unit separator
    let key = columns.map(column => row[column]).join(US);
    if (!_colValuesByDistinct[key]) {
      _colValuesByDistinct[key] = {};
    }
    for (const col of columns) {
      _colValuesByDistinct[key][col] = row[col]
    }
  }

  const newRows = [];
  for (let key of Object.keys(_colValuesByDistinct)) {
    const newRow = {};
    for (let i = 0; i < columns.length; i++) {
      newRow[columns[i]] = _colValuesByDistinct[key][columns[i]]
    }
    newRows.push(newRow);
  }

  return {
    name: table.name,
    rows: newRows,
  };
}
```
