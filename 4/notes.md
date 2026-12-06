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
SELECT origin FROM flights WHERE id = 3;
```

### Format

```sqlite
-- Format with rows and headers
.mode columns
.headers yes
```

### Update data

```sqlite
UPDATE flights
    SET duration = 430
    WHERE origin = "New York"
    AND destination = "London";
```

### Delete data

```sqlite
DELETE FROM flights WHERE destination = "Tokyo";
```

### Other Clauses

* LIMIT
* ORDER BY
* GROUP BY
* HAVING
* ...

### Join

```sqlite
SELECT first, origin, destination
  FROM flights JOIN passengers
  ON passengers.flight_id = flights.id;
```

* JOIN / INNER JOIN (default)
* LEFT OUTER JOIN (include everything in the ...left?)
* RIGHT OUTER JOIN
* FULL OUTER JOIN

### Create index

Costs time and memory to set up and maintain, but makes querying very efficient.

I expect that I will frequently be looking up passengers by their last name:

```sqlite
CREATE INDEX name_index ON passengers (last);
```

### SQL Injection

E.g. storing users in a table with username and password.

Username:

Password:

```sqlite
SELECT * FROM users WHERE username = username AND password = password;
SELECT * FROM users WHERE username = "harry" AND password = "12345";

-- Bypass the password check and log in to an account.
SELECT * FROM users WHERE username = "hacker"--" AND password = "";
```

Instead, we make sure to "escape" these inputs, or to use an abstraction layer on top of SQL (which is what we will do in Django).

### Race Conditions

Multiple events happening in parallel threads - can't predict which will complete first. Two people adding a like at the same time - both add to the same base value and set the number to base + 1.

Can "lock" while querying and modifying an entry.

## Django Data Models

Remember flow to set up an app:

* .venv and install Django
* django-admin startproject projectname
* python3 manage.py startapp appname
* projectname/settings.py --> add the app as an INSTALLED_APP
* projectname/urls.py --> from django.urls import include, add to urlpattens:
  * path("appname/", include ("appname.urls"))
* appname/urls.py --> from django.urls import path; from . import views
  * urlpatterns = [] (set up url patterns)

### Model syntax

appname > models.py

```py
class Name(models.Model):
  col_one = models.CharField(max=64)
  col_two = models.IntegerField()
```

Now, tell Django to update the database including the model - create migration.

Two steps - create migrations, then apply migrations.

```bash
python3 manage.py makemigrations
python3 manage.py migrate
```

### Managing with the Shell.