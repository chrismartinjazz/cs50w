# SQL, Models and Migrations

|origin|destination|duration|
|---|---|---|
| New York | London | 415 |
| Shanghai | Paris | 760 |
| Istanbul | Tokyo | 700 |
| New York | Paris | 435 |

## Database Management Systems

* MySQL
* PostgreSQL
* SQLite

SQLite - a smaller model, storing everything in a single file.

Types of data...

* TEXT
* NUMERIC (boolean, date, other numeric types of data)
* INTEGER
* REAL (decimal points)
* BLOB (binary large object - e.g. files, audio, images)

MySQL has lots of other types:

* CHAR(size) - fixed length.
* VARCHAR(size) - variable length characters - up to a certain number of characters.
* SMALLINT / INT / BIGINT - different number of bytes to store integer, depending on its size.
* FLOAT / DOUBLE - decimals, double stores more precision or more size.
* ...

## SQL Syntax

### Create a table

```sqlite
CREATE TABLE flights (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  origin TEXT NOT NULL,
  destination TEXT NOT NULL,
  duration INTEGER NOT NULL
);
```

Note the id column, "NOT NULL".

Other constraints:

* CHECK (make sure obeys a certain condition)
* DEFAULT
* NOT NULL
* PRIMARY KEY
* UNIQUE

### Insert data

```sqlite
INSERT INTO flights
  (origin, destination, duration)
  VALUES ("New York", "London", 415);

INSERT INTO flights
  (origin, destination, duration)
  VALUES
    ("Shanghai", "Paris", 760),
    ("Istanbul", "Tokyo", 700),
    ("New York", "Paris", 435),
    ("Moscow", "Paris", 245),
    ("Lima", "New York", 455);
```

### Retrieve data

```sqlite
-- All rows and colunms
SELECT * FROM flights;

-- Selected columns
SELECT origin, destination FROM flights;

-- Selected rows
SELECT * FROM flights WHERE id = 3;


-- Selected row and columns
SELECT origin FROM flights WHERE id = 3
```
