# SQL Introduction

MySQL scripts that create a database and its tables, then add, read, change and delete rows.

## Files

| File | Purpose |
| --- | --- |
| [`0-list_databases.sql`](0-list_databases.sql) | Lists all databases |
| [`1-create_database_if_missing.sql`](1-create_database_if_missing.sql) | Creates the database `hbtn_0c_0` |
| [`2-remove_database.sql`](2-remove_database.sql) | Deletes the database `hbtn_0c_0` |
| [`3-list_tables.sql`](3-list_tables.sql) | Lists the tables of a database |
| [`4-first_table.sql`](4-first_table.sql) | Creates `first_table` |
| [`5-full_table.sql`](5-full_table.sql) | Shows how `first_table` was created |
| [`6-list_values.sql`](6-list_values.sql) | Lists all rows of `first_table` |
| [`7-insert_value.sql`](7-insert_value.sql) | Adds a row |
| [`8-count_89.sql`](8-count_89.sql) | Counts the rows with id 89 |
| [`9-full_creation.sql`](9-full_creation.sql) | Creates `second_table` with four rows |
| [`10-top_score.sql`](10-top_score.sql) | Lists scores and names, highest score first |
| [`11-best_score.sql`](11-best_score.sql) | Lists the scores of 10 or more |
| [`12-no_cheating.sql`](12-no_cheating.sql) | Changes Bob's score to 10 |
| [`13-change_class.sql`](13-change_class.sql) | Deletes the rows with a score of 5 or less |
| [`14-average.sql`](14-average.sql) | Calculates the average score |
| [`15-groups.sql`](15-groups.sql) | Counts how many rows have each score |
| [`16-no_link.sql`](16-no_link.sql) | Lists only the rows that have a name |

## Example

The scripts need a MySQL server. They were checked with MySQL 8.0. Each command asks for your MySQL password.

Create the database and a table with four rows:

```sh
mysql -u your_user -p < 1-create_database_if_missing.sql
mysql -u your_user -p hbtn_0c_0 < 9-full_creation.sql
```

List the scores:

```bash
mysql -u your_user -p hbtn_0c_0 < 10-top_score.sql
```

```text
score	name
14	Bob
10	John
8	George
3	Alex
```

The database name comes after `-p`, except for scripts 0, 1 and 2, which work on the whole server. Script 2 deletes `hbtn_0c_0` and everything in it.

## Concepts practised

- Creating and deleting databases and tables
- `SELECT`, `INSERT`, `UPDATE` and `DELETE`
- Filtering and sorting rows
- Counting, averaging and grouping
- Rows without a value (`NULL`)

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solutions for "0x0D. SQL - Introduction" challenges

0. List databases

Write a script that lists all databases of your MySQL server.



1. Create a database'

Write a script that creates the database hbtn_0c_0 in your MySQL server.

If the database hbtn_0c_0 already exists, your script should not fail
You are not allowed to use the SELECT or SHOW statements



2. Delete a database

Write a script that deletes the database hbtn_0c_0 in your MySQL server.

If the database hbtn_0c_0 doesn’t exist, your script should not fail
You are not allowed to use the SELECT or SHOW statements



3. List tables

Write a script that lists all the tables of a database in your MySQL server.

The database name will be passed as argument of mysql command (in the following example: mysql is the name of the database)



4. First table

Write a script that creates a table called first_table in the current database in your MySQL server.

first_table description:
id INT
name VARCHAR(256)
The database name will be passed as an argument of the mysql command
If the table first_table already exists, your script should not fail
You are not allowed to use the SELECT or SHOW statements



5. Full description

Write a script that prints the full description of the table first_table from the database hbtn_0c_0 in your MySQL server.

The database name will be passed as an argument of the mysql command
You are not allowed to use the DESCRIBE or EXPLAIN statements



6. List all in table

Write a script that lists all rows of the table first_table from the database hbtn_0c_0 in your MySQL server.

All fields should be printed
The database name will be passed as an argument of the mysql command



7. First add

Write a script that inserts a new row in the table first_table (database hbtn_0c_0) in your MySQL server.

New row:
id = 89
name = Best School
The database name will be passed as an argument of the mysql command



8. Count 89

Write a script that displays the number of records with id = 89 in the table first_table of the database hbtn_0c_0 in your MySQL server.

The database name will be passed as an argument of the mysql command



9. Full creation

Write a script that creates a table second_table in the database hbtn_0c_0 in your MySQL server and add multiples rows.

second_table description:
id INT
name VARCHAR(256)
score INT
The database name will be passed as an argument to the mysql command
If the table second_table already exists, your script should not fail
You are not allowed to use the SELECT and SHOW statements
Your script should create these records:
id = 1, name = “John”, score = 10
id = 2, name = “Alex”, score = 3
id = 3, name = “Bob”, score = 14
id = 4, name = “George”, score = 8



10. List by best

Write a script that lists all records of the table second_table of the database hbtn_0c_0 in your MySQL server.

Results should display both the score and the name (in this order)
Records should be ordered by score (top first)
The database name will be passed as an argument of the mysql command



11. Select the best

Write a script that lists all records with a score >= 10 in the table second_table of the database hbtn_0c_0 in your MySQL server.

Results should display both the score and the name (in this order)
Records should be ordered by score (top first)
The database name will be passed as an argument of the mysql command



12. Cheating is bad

Write a script that updates the score of Bob to 10 in the table second_table.

You are not allowed to use Bob’s id value, only the name field
The database name will be passed as an argument of the mysql command



13. Score too low

Write a script that removes all records with a score <= 5 in the table second_table of the database hbtn_0c_0 in your MySQL server.

The database name will be passed as an argument of the mysql command



14. Average

Write a script that computes the score average of all records in the table second_table of the database hbtn_0c_0 in your MySQL server.

The result column name should be average
The database name will be passed as an argument of the mysql command



15. Number by score

Write a script that lists the number of records with the same score in the table second_table of the database hbtn_0c_0 in your MySQL server.

The result should display:
the score
the number of records for this score with the label number
The list should be sorted by the number of records (descending)
The database name will be passed as an argument to the mysql command



16. Say my name

Write a script that lists all records of the table second_table of the database hbtn_0c_0 in your MySQL server.

Don’t list rows without a name value
Results should display the score and the name (in this order)
Records should be listed by descending score
The database name will be passed as an argument to the mysql command
In this example, new data have been added to the table second_table.
```

</details>
