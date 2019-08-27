## What is database normalization?
The structuring of a database into tables and columns which are organized around a specific topic. It's the concept of restricting a table to a single purpose, and thereby reduces the amount of duplicate data.

## Why do we normalize a database?
* Reduce duplicate data - this decreases storage, improves performance & helps maintain data changes.
* Prevent data modification problems
* Simplify queries

## Modification anomalies that can occur:
* Insert anomaly
* Update anomaly
* Deletion anomaly

## 3 More Common Normal Forms
* A database must achieve the standards of an earlier form before attaining a later form.
* 1st normal form (aka 1NF) - Each column contains atomic values, without repeating groups of columns
* 2nd normal form (2NF) - Table is in 1NF and all columns depend on the table's primary key
* 3rd normal form (3NF) - Table is in 2NF and all columns are not transitively dependent on the primary key

# Resources:
* Article - https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/