# InstalL [MySQL](https://dev.mysql.com/downloads/installer/)
1. Install
```bash
# Check if MySQL is installed:
sudo apt update
sudo apt install mysql-server -y
snap install mysql-workbench-community
```
2. Start and Check MySQL Service
```bash
# create MySQL runtime directory for the socket
sudo mkdir -p /var/run/mysqld
sudo chown mysql:mysql /var/run/mysqld

# Start and enable MySQL:
sudo systemctl start mysql
sudo systemctl enable mysql
sudo systemctl status mysql

# Run MySQL
mysql -u root -p --socket=/var/run/mysqld/mysqld.sock
```
# Using the Import Wizard (Creates the Table Automatically)
1. In the Schemas tab on the left, right-click on mydatabase.
2. Select **Table Data Import Wizard**.
3. Select File: Browse to /home/aq/git/local_toolbox/sql_project/movie-data.csv.
4. Destination: Choose "Create new table" and ensure the name is set to movies.
5. Configure Import: The wizard will show a preview. It automatically detects your column names (headers) and data types (e.g., INT, TEXT).
6. Click Next and then Finish. The table will be created and the data imported simultaneously. 


3. Create the database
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