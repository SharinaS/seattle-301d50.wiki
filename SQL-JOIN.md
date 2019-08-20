Normalization - the reduction of duplicate data in a single table. Allows for database data to expand independently from other data.
Downside to normalization: queries get complicated when you have to look for data in different parts of the database, and performance can suffer with lots of giant tables. 
Solution: Combine all data and pull out just what is needed. 

JOIN is an SQL command that allows us to merge table data in various ways.

# Resources:
https://www.codeproject.com/Articles/33052/Visual-Representation-of-SQL-Joins
https://sqlbolt.com/lesson/select_queries_with_joins
https://sqlbolt.com/lesson/select_queries_with_outer_joins

# SQL JOINS
There are multiple “Joins” available for use. Let’s pretend there are two tables: TableA and TableB.

## INNER JOIN
* Most common Join
* Query will return all records in tableA that have a matching record in the tableB.
* Write this like: SELECT column FROM tableA A INNER JOIN tableB B ON A.Key = B.Key

## LEFT JOIN
* Query will return all records in tableA regardless, + any matching records from tableB
* Write this like: SELECT column FROM tableA A LEFT JOIN tableB B ON A.Key = B.Key

## RIGHT JOIN
* Query will return all records in tableB regardless, + any matching records from tableA
* Write this like: SELECT column FROM tableA A RIGHT JOIN tableB B ON A.Key = B.Key

## OUTER JOIN
* aka FULL OUTER JOIN, FULL JOIN
* Query will return all records from tableA + tableB, joining records from tableA that match records from tableB.
* Write this like: SELECT column FROM tableA A FULL OUTTER JOIN tableB B ON A.Key = B.Key

## LEFT EXCLUDING JOIN
* Query will return all records in tableA that do not match any records in tableB.
* Write this like: SELECT column FROM tableA A LEFT JOIN tableB B ON A.Key = B.Key WHERE B.Key IS NULL


## RIGHT EXCLUDING JOIN
* Query will return all records in tableB that do not match any records in tableA.
* Write this like: SELECT column FROM tableA A RIGHT JOIN tableB B ON A.Key = B.Key WHERE A.Key IS NULL


## OUTER JOIN EXCLUDING JOIN
* Query will return all records in tableA + all records in tableB that do not match. 
* Rarely needed.
* Write this like: SELECT column FROM tableA A FULL OUTER JOIN tableB B ON A.Key = B.Key WHERE A.Key IS NULL OR B.Key IS NULL

