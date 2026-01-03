# Install MySQL 
```bash
sudo apt update
sudo apt install mysql-server
# create MySQL runtime directory for the socket
sudo mkdir -p /var/run/mysqld
sudo chown mysql:mysql /var/run/mysqld
```
## Start and Check MySQL Service
1. Start MySQL `sudo systemctl start mysql`
2. Enable at boot `sudo systemctl enable mysql`
3. Verify status `sudo systemctl status mysql`
4. Log In to MySQL `sudo mysql` 
5. Verify You Are Running Real MySQL
```sql
SELECT VERSION();
```
6. Create the database
```sql
-- List all databases on the server
SHOW DATABASES;
-- create my own DATABASE
CREATE DATABASE mydatabase;
-- Use your target database
USE mydatabase;
```
## Load CSV into MySQL
```sql
LOAD DATA LOCAL INFILE '/home/aq/git/local_toolbox/sql_project/data_set/movie-data.csv'
SELECT *
FROM `projectID.movie_data.movies`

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