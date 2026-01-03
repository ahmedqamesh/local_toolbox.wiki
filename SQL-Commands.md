## Data cleaning with SQL
```bash
sudo apt update
sudo apt install sqlite3
```
## Create & Open a Database
```
sqlite3 mydatabase.db
```
# Basic SQL Usage
```sql
CREATE TABLE students (
  id INTEGER PRIMARY KEY,
  name TEXT,
  grade INTEGER
);


INSERT INTO students VALUES (1, 'Ahmed', 90);
SELECT * FROM students;
```
## Data cleaning with SQL

1.  Select SQL queries
```sql
SELECT 
  address 
FROM `durable-firefly-481012-a3.customer_data.customer_data` LIMIT 1000
```

1. Lets sort all purchases in descending order:
```sql
SELECT 
    CAST(purchase_movies AS FLOAT64)
FROM `durable-firefly-481012-a3.movie_data.movies`
ORDER BY
     CAST(purchase_movies  AS FLOAT64) DESC
```


## Others
```sql
SELECT *
FROM `durable-firefly-481012-a3.movie_data.movies`
WHERE Genre = 'Comedy';
```