* Structured Query Language (SQL) is a language. 
* Allows for working with data from a relational database

# The many SQL databases out there
* SQLite
* MySQL
* Postgres
* Oracle
* Microsoft SQL

# Resources
* interactive exercises to learn SQL - https://sqlbolt.com/

# What is a relational database
* Tables represented as two-dimensional structures (rows and columns)
* If one table has one set in information, there is often related tables with related data within the database.

# SQL queries
* A statement which declares what data is being looked for
* Written with SELECT statements
* Syntax: SELECT column_name (, another_column, yet_another_column) FROM mytable_name
* Use SELECT * FROM mytable_name to select all the columns

## Queries with Constraints
* Use WHERE clause to filter results
* The WHERE clause checks specified column values to see if it should be included in the results
* Syntax: SELECT column FROM my_table WHERE condition (AND/OR another_condition etc)
* Can use operators, like standard numerical operators like =, BETWEEN... AND..., NOT BETWEEN... AND, IN(...), NOT IN(...)
* More operators to use: LIKE, NOT LIKE, % (match a sequence of z or more characters, and only used with LIKE or NOT LIKE), - (used anywhere in a string to match a single character (use with LIKE or NOT LIKE only), IN (...) to check if a string is in a list, NOT IN (...) to check for if a string is not in a list
* Example: SELECT title, director FROM movies WHERE title LIKE "Toy Story%";

lesons 1-4, 13-18