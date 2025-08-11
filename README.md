Task 5 Description – SQL Joins (LibraryDB)

In this task, we explored how to merge and retrieve related data from multiple tables in the LibraryDB database using different types of SQL joins. We used two related tables — Authors and Books — connected through the AuthorID foreign key. The goal was to understand how each join type behaves:

INNER JOIN – Returns only rows where there is a match in both tables.

LEFT JOIN – Returns all rows from the left table (Books), and matched rows from the right table (Authors), with NULL for unmatched authors.

RIGHT JOIN – Returns all rows from the right table (Authors), and matched rows from the left table (Books), with NULL for unmatched books.

FULL OUTER JOIN – Combines results of LEFT and RIGHT joins to return all rows from both tables, showing NULL where matches do not exist (simulated in MySQL using UNION).

This task helped reinforce understanding of data relationships and how to retrieve comprehensive results from connected tables.# Task-5-SQL-Joins-
