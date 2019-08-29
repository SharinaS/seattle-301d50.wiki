* Structured Query Language (SQL) is a language. 
* Allows for working with data from a relational database

# The many SQL databases out there
* SQLite
* MySQL
* Postgres
* Oracle
* Microsoft SQL

# Resources
* cheatsheet - http://www.cheat-sheets.org/sites/sql.su/
* interactive exercises to learn SQL - https://sqlbolt.com/
* practice writing queries - https://www.w3schools.com/sql/trysql.asp?filename=trysql_select_all 
* primer on SQL to download - https://openlibra.com/en/book/a-primer-on-sql-3rd-edition

# What is a relational database
* Tables represented as two-dimensional structures (rows and columns)
* If one table has one set in information, there is often related tables with related data within the database.

# SQL Queries
* A statement which declares what data is being looked for
* Written with SELECT statements
* Syntax: SELECT column_name (, another_column, yet_another_column) FROM mytable_name
* Use SELECT * FROM mytable_name to select all the columns

## Queries with Constraints
### Use WHERE clause to filter results
* The WHERE clause checks specified column values to see if it should be included in the results
* Syntax: SELECT column FROM my_table WHERE condition (AND/OR another_condition etc)
* Can use operators, like standard numerical operators like =, BETWEEN... AND..., NOT BETWEEN... AND, IN(...), NOT IN(...)
* More operators to use: LIKE, NOT LIKE, % (match a sequence of z or more characters, and only used with LIKE or NOT LIKE), - (used anywhere in a string to match a single character (use with LIKE or NOT LIKE only), IN (...) to check if a string is in a list, NOT IN (...) to check for if a string is not in a list
* Example: SELECT title, director FROM movies WHERE title LIKE "Toy Story%";
* SELECT * FROM locations WHERE search_query='boston';

### Use the DISTINCT keyword to discard rows that have a duplicate column value
* Syntax: SELECT DISTINCT column FROM myTable WHERE condition(s);

### Use the ORDER BY keyword to organize in either ascending or descending order
* Syntax: SELECT column FROM myTable WHERE conditions(s) ORDER BY column ASC/DESC;
* Also used with the ORDER BY clause, is LIMIT and OFFSET clauses.
* LIMIT reduces the number of rows to return (helpful with giant databases)
* OFFSET says where to start counting the rows from.
* Syntax: SELECT column FROM myTable WHERE conditions(s) ORDER BY column ASC/DESC LIMIT num_limit OFFSET num_offset;
* For more examples: https://sqlbolt.com/lesson/filtering_sorting_query_results

## Insert Rows with INSERT
* Syntax: INSERT INTO myTable VALUES (value_or_expr, another_value_or_expr, …),(value_or_expr_2, another_value_or_expr_2, …), …;

## Update data with UPDATE
* Syntax: UPDATE mytable SET column = value_or_expr, other_column = another_value_or_expr, … WHERE condition;

## Delete rows with DELETE
* Syntax: DELETE FROM myTable WHERE condition;
* Routes that correspond: .delete

## Create a new database table with CREATE TABLE
* Syntax: CREATE TABLE IF NOT EXISTS mytable (column DataType TableConstraint DEFAULT default_value, another_column DataType TableConstraint DEFAULT default_value, …);
* Make sure to look up Data types and constraints for databases, such as from: https://sqlbolt.com/lesson/creating_tables

### Example of creating a table with various columns:

city_explorer=# CREATE TABLE test (

city_explorer(# id SERIAL PRIMARY KEY, <--- this says the first id is going to be 1, and it will increment for every line. Primary key means this column is the front of the table; it's the important thing in the table. 

city_explorer(# name TEXT, 

city_explorer(# coolness IN,

city_explorer(# nickname VARCHAR(255) <---- we save memory in bytes. If we know our stuff is small, we store stuff with less than 256.

city_explorer(# );

city_explorer=# INSERT INTO test (name, coolness, nickname) VALUES ('nicholas', 9, 'teacherguy');

... or...
city_explorer=# INSERT into test (name) VALUES ('Sharina');


## Alter tables with ALTER TABLE
* Allows you to add, remove, or change columns and table constraints
### Add Columns
* Syntax: ALTER TABLE mytable ADD column DataType OptionalTableConstraint DEFAULT default_value;
### Remove Columns
* Syntax: ALTER TABLE mytable DROP column_to_be_deleted;
### Rename Table
* Syntax: ALTER TABLE mytable RENAME TO new_table_name;