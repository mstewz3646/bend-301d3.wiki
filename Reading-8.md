## SQL
* To retrieve data from SQL database, need to write SELECT statements aka queries. This will select from specific columns.
* To filter results use WHERE
* * Use operators after WHERE
* Filtering and sorting
* * DISTINCT keyword removes duplicate rows
* * ORDER BY clause is specified; each row is sorted alpha-numerically based on specified column's value
* * * LIMIT and OFFSET clauses
* * * * LIMIT reduces rows to return
* * * * OFFSET specifies where to begin counting from
* Updating rows
* * To avoid mistakes, write the constraint first and test it in a SELECT query
* * Use DELETE statement to delete data from a table
* CREATE TABLE statement
* * when you have new entities and relationships to store
* * can have table constraints
* ALTER TABLE statement
* * add, remove, or modify columns and table constraints
* DROP TABLE statements
* * differs from DELETE statements in that it also removes the table schema from the database entirely