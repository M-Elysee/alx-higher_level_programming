# More SQL Queries

MySQL scripts for user accounts, table rules, and queries that combine several tables.

## Files

### Users and table rules

| File | Purpose |
| --- | --- |
| [`0-privileges.sql`](0-privileges.sql) | Shows what two users are allowed to do |
| [`1-create_user.sql`](1-create_user.sql) | Creates a user with all privileges |
| [`2-create_read_user.sql`](2-create_read_user.sql) | Creates a database and a user who can only read it |
| [`3-force_name.sql`](3-force_name.sql) | Creates a table where the name is required |
| [`4-never_empty.sql`](4-never_empty.sql) | Creates a table where the id is 1 by default |
| [`5-unique_id.sql`](5-unique_id.sql) | Creates a table where each id must be different |

### States and cities

| File | Purpose |
| --- | --- |
| [`6-states.sql`](6-states.sql) | Creates the `states` table |
| [`7-cities.sql`](7-cities.sql) | Creates the `cities` table, linked to `states` |
| [`8-cities_of_california_subquery.sql`](8-cities_of_california_subquery.sql) | Lists the cities of California with a query inside a query |
| [`9-cities_by_state_join.sql`](9-cities_by_state_join.sql) | Lists each city with its state |

### TV shows

| File | Purpose |
| --- | --- |
| [`10-genre_id_by_show.sql`](10-genre_id_by_show.sql) | Lists the shows that have a genre |
| [`11-genre_id_all_shows.sql`](11-genre_id_all_shows.sql) | Lists all shows, with or without a genre |
| [`12-no_genre.sql`](12-no_genre.sql) | Lists the shows without a genre |
| [`13-count_shows_by_genre.sql`](13-count_shows_by_genre.sql) | Counts the shows of each genre |
| [`14-my_genres.sql`](14-my_genres.sql) | Lists the genres of Dexter |
| [`15-comedy_only.sql`](15-comedy_only.sql) | Lists the comedy shows |
| [`16-shows_by_genre.sql`](16-shows_by_genre.sql) | Lists each show with the names of its genres |
| [`102-rating_shows.sql`](102-rating_shows.sql) | Lists the shows by the sum of their ratings |

## Example

The scripts need a MySQL server. They were checked with MySQL 8.0. Each command asks for your MySQL password.

Create the tables and add a few rows:

```sh
mysql -u your_user -p < 6-states.sql
mysql -u your_user -p < 7-cities.sql
mysql -u your_user -p hbtn_0d_usa -e "
INSERT INTO states (name) VALUES ('California'), ('Texas');
INSERT INTO cities (state_id, name) VALUES (1, 'San Jose'), (2, 'Dallas');"
```

List each city with its state:

```bash
mysql -u your_user -p hbtn_0d_usa < 9-cities_by_state_join.sql
```

```text
id	name	name
1	San Jose	California
2	Dallas	Texas
```

The TV show scripts need the practice databases from the course, which are not in this folder.

Use scripts 1 and 2 only on a practice server. The user names and passwords come from the exercise and are visible in the files.

## Two kinds of join

Scripts 10 and 11 read the same tables. Script 10 uses `INNER JOIN` and shows only the shows that have a genre. Script 11 uses `LEFT JOIN` and keeps every show. When a show has no genre, MySQL prints `NULL`.

## Concepts practised

- Creating users and giving them privileges
- Required, default and unique values
- Primary keys and foreign keys
- Queries inside queries
- Joining two or three tables
- Grouping and adding up values

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for "0x0E. SQL - More queries" challenges

0. My privileges!

Write a script that lists all privileges of the MySQL users user_0d_1 and user_0d_2 on your server (in localhost).



1. Root user

Write a script that creates the MySQL server user user_0d_1.

user_0d_1 should have all privileges on your MySQL server
The user_0d_1 password should be set to user_0d_1_pwd
If the user user_0d_1 already exists, your script should not fail



2. Read user

Write a script that creates the database hbtn_0d_2 and the user user_0d_2.

user_0d_2 should have only SELECT privilege in the database hbtn_0d_2
The user_0d_2 password should be set to user_0d_2_pwd
If the database hbtn_0d_2 already exists, your script should not fail
If the user user_0d_2 already exists, your script should not fail



3. Always a name

Write a script that creates the table force_name on your MySQL server.

force_name description:
id INT
name VARCHAR(256) can’t be null
The database name will be passed as an argument of the mysql command
If the table force_name already exists, your script should not fail



4. ID can't be null

Write a script that creates the table id_not_null on your MySQL server.

id_not_null description:
id INT with the default value 1
name VARCHAR(256)
The database name will be passed as an argument of the mysql command
If the table id_not_null already exists, your script should not fail



5. Unique ID

Write a script that creates the table unique_id on your MySQL server.

unique_id description:
id INT with the default value 1 and must be unique
name VARCHAR(256)
The database name will be passed as an argument of the mysql command
If the table unique_id already exists, your script should not fail



6. States table

Write a script that creates the database hbtn_0d_usa and the table states (in the database hbtn_0d_usa) on your MySQL server.

states description:
id INT unique, auto generated, can’t be null and is a primary key
name VARCHAR(256) can’t be null
If the database hbtn_0d_usa already exists, your script should not fail
If the table states already exists, your script should not fail



7. Cities table

Write a script that creates the database hbtn_0d_usa and the table cities (in the database hbtn_0d_usa) on your MySQL server.

cities description:
id INT unique, auto generated, can’t be null and is a primary key
state_id INT, can’t be null and must be a FOREIGN KEY that references to id of the states table
name VARCHAR(256) can’t be null
If the database hbtn_0d_usa already exists, your script should not fail
If the table cities already exists, your script should not fail



8. Cities of California

Write a script that lists all the cities of California that can be found in the database hbtn_0d_usa.

The states table contains only one record where name = California (but the id can be different, as per the example)
Results must be sorted in ascending order by cities.id
You are not allowed to use the JOIN keyword
The database name will be passed as an argument of the mysql command



9. Cities by States

Write a script that lists all cities contained in the database hbtn_0d_usa.

Each record should display: cities.id - cities.name - states.name
Results must be sorted in ascending order by cities.id
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command



10. Genre ID by show

Import the database dump from hbtn_0d_tvshows to your MySQL server: download

Write a script that lists all shows contained in hbtn_0d_tvshows that have at least one genre linked.

Each record should display: tv_shows.title - tv_show_genres.genre_id
Results must be sorted in ascending order by tv_shows.title and tv_show_genres.genre_id
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command



11. Genre ID for all shows

Import the database dump of hbtn_0d_tvshows to your MySQL server: download (same as 10-genre_id_by_show.sql)

Write a script that lists all shows contained in the database hbtn_0d_tvshows.

Each record should display: tv_shows.title - tv_show_genres.genre_id
Results must be sorted in ascending order by tv_shows.title and tv_show_genres.genre_id
If a show doesn’t have a genre, display NULL
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command



12. No genre

Import the database dump from hbtn_0d_tvshows to your MySQL server: download (same as 11-genre_id_all_shows.sql)

Write a script that lists all shows contained in hbtn_0d_tvshows without a genre linked.

Each record should display: tv_shows.title - tv_show_genres.genre_id
Results must be sorted in ascending order by tv_shows.title and tv_show_genres.genre_id
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command



13. Number of shows by genre

Import the database dump from hbtn_0d_tvshows to your MySQL server: download (same as 12-no_genre.sql)

Write a script that lists all genres from hbtn_0d_tvshows and displays the number of shows linked to each.

Each record should display: <TV Show genre> - <Number of shows linked to this genre>
First column must be called genre
Second column must be called number_of_shows
Don’t display a genre that doesn’t have any shows linked
Results must be sorted in descending order by the number of shows linked
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command



14. My genres

Import the database dump from hbtn_0d_tvshows to your MySQL server: download (same as 13-count_shows_by_genre.sql)

Write a script that uses the hbtn_0d_tvshows database to lists all genres of the show Dexter.

The tv_shows table contains only one record where title = Dexter (but the id can be different)
Each record should display: tv_genres.name
Results must be sorted in ascending order by the genre name
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command



15. Only Comedy

Import the database dump from hbtn_0d_tvshows to your MySQL server: download (same as 14-my_genres.sql)

Write a script that lists all Comedy shows in the database hbtn_0d_tvshows.

The tv_genres table contains only one record where name = Comedy (but the id can be different)
Each record should display: tv_shows.title
Results must be sorted in ascending order by the show title
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command



16. List shows and genres

Import the database dump from hbtn_0d_tvshows to your MySQL server: download (same as 15-comedy_only.sql)

Write a script that lists all shows, and all genres linked to that show, from the database hbtn_0d_tvshows.

If a show doesn’t have a genre, display NULL in the genre column
Each record should display: tv_shows.title - tv_genres.name
Results must be sorted in ascending order by the show title and genre name
You can use only one SELECT statement
The database name will be passed as an argument of the mysql command
```

</details>
