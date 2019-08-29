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

# Steps to Database Migration
1. Create a new table called bookshelves
2. Populate the bookshelves table with the unique bookshelves data from books
3. Add bookshelf_id to our existing books table
4. Populate the bookshelf_id column in books from the bookshelf table
5. Delete bookshelf column from books

## In Terminal:
### Create database
create database lab14
### get into database
\c lab14
### hook up .sql file by going outside of database
pql -d lab14 -f schema.sql
### Go into database
psql lab14

select * from books;

select count(*) from books;
### create a replica of the original database
create database lab14_normal with template lab14;
### Go into that lab
\c lab14_normal

select count(*) from books
### Mess with lab14_normal
create table bookshelves (id serial primary key, name varchar(255));

\dt 
### Select unique categories and put into new table 
insert into bookshelves(name) select distinct bookshelf from books;
### Alter the books table to include a field for bookshelf id
alter table books add column bookshelf_id int;
### Check column names of table
\d books;
### Retrieve primary key on each bookshelf and fill it in the bookshelf id field in the books table, ie, link the books to the bookshelf table
* update books set bookshelf_id=shelf.id means we are literally creating the shelf id within this query.

update books set bookshelf_id=shelf.id from (select * from bookshelves) as shelf where books.bookshelf = shelf.name;
### Retrieves the primary key on each bookshelf and fills in the bookshelf id field in the books table
* In the real world, use dummy data first before doing any deleting.

alter table books drop column bookshelf;

### Set the bookshelf_id as a foreign key of the books table; this will link the two tables together
alter table books add constraint fk_bookshelves foreign key (bookshelf_id) references bookshelves(id); 

### Checkout the normalization
\d books

# Resources:
* Article - https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/