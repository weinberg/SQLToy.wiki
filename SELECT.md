# SELECT

***Specifying the columns to be returned by the query***

Contrary to what you might have thought, `SELECT` is one of the last operations in the [SQL Order of Operations](https://github.com/weinberg/SQLToy/wiki/Two-Key-Concepts). This is logical when you consider it's role. `SELECT` basically just prepares a table for output. So any processing of data needs to happen before `SELECT` is invoked.

For example:

```SQL
SELECT * FROM games;
+--------------+--------------+------------+-------------+------------------+
| player1_id   | player2_id   | type       | winner_id   | length_minutes   |
|--------------+--------------+------------+-------------+------------------|
| 1            | 2            | Chess      | 1           | 35               |
| 1            | 2            | Checkers   | 2           | 10               |
| 2            | 3            | Battleship | 2           | 30               |
+--------------+--------------+------------+-------------+------------------+
```

This table stores the results of some two-player games. If we only want to view the type of game and the winner_id we could `SELECT`:

```SQL
SELECT type, winner_id FROM games;
+------------+-------------+
| type       | winner_id   |
|------------+-------------|
| Chess      | 1           |
| Checkers   | 2           |
| Battleship | 2           |
+------------+-------------+
```

In SQLToy we can do the same:

```javascript
const games = FROM('games');
const result = SELECT(games, ['type', 'winner_id']);
table(result);
```

Resulting in:

```
┌──────────────┬───────────┐
│     type     │ winner_id │
├──────────────┼───────────┤
│    Chess     │     1     │
│   Checkers   │     2     │
│  Battleship  │     2     │
└──────────────┴───────────┘
```

Select can pull from any column which was created by any previous operation. This includes from `JOIN` operations and Aggregate Functions. Joined tables' columns will have the original table name prefixed on the column. So when selecting, use the `table.column` syntax.

For example:


problem here is we don't support aliases on joins so we can't make a good example from this table
