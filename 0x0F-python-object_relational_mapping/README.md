# Object-relational Mapping

Python scripts that work with a MySQL database in two ways: SQL queries with `MySQLdb`, and Python classes with SQLAlchemy.

## Files

### SQL queries with MySQLdb

| File | Purpose |
| --- | --- |
| [`0-select_states.py`](0-select_states.py) | Lists all states |
| [`1-filter_states.py`](1-filter_states.py) | Lists the states that start with N |
| [`2-my_filter_states.py`](2-my_filter_states.py) | Finds a state by name, with the name placed in the query by `format` |
| [`3-my_safe_filter_states.py`](3-my_safe_filter_states.py) | Finds a state by name, with the name passed separately from the query |
| [`4-cities_by_state.py`](4-cities_by_state.py) | Lists all cities with their state |
| [`5-filter_cities.py`](5-filter_cities.py) | Lists the cities of one state |

### Python classes with SQLAlchemy

| File | Purpose |
| --- | --- |
| [`model_state.py`](model_state.py) | The `State` class, linked to the `states` table |
| [`model_city.py`](model_city.py) | The `City` class, linked to the `cities` table |
| [`6-model_state.py`](6-model_state.py) | Creates the `states` table from the class |
| [`7-model_state_fetch_all.py`](7-model_state_fetch_all.py) | Lists all states |
| [`8-model_state_fetch_first.py`](8-model_state_fetch_first.py) | Shows the first state |
| [`9-model_state_filter_a.py`](9-model_state_filter_a.py) | Lists the states that contain the letter a |
| [`10-model_state_my_get.py`](10-model_state_my_get.py) | Shows the id of a state |
| [`11-model_state_insert.py`](11-model_state_insert.py) | Adds Louisiana |
| [`12-model_state_update_id_2.py`](12-model_state_update_id_2.py) | Renames state 2 to New Mexico |
| [`13-model_state_delete_a.py`](13-model_state_delete_a.py) | Deletes the states that contain the letter a |
| [`14-model_city_fetch_by_state.py`](14-model_city_fetch_by_state.py) | Lists all cities with their state |
| [`relationship_state.py`](relationship_state.py) | `State` with a list of its cities |
| [`relationship_city.py`](relationship_city.py) | `City` for the relationship scripts |
| [`100-relationship_states_cities.py`](100-relationship_states_cities.py) | Adds California with San Francisco |
| [`101-relationship_states_cities_list.py`](101-relationship_states_cities_list.py) | Lists each state with its cities |
| [`102-relationship_cities_states_list.py`](102-relationship_cities_states_list.py) | Lists each city with its state |

### Practice data

| File | Purpose |
| --- | --- |
| [`0-select_states.sql`](0-select_states.sql) | Creates `hbtn_0e_0_usa` with five states |
| [`4-cities_by_state.sql`](4-cities_by_state.sql) | Creates `hbtn_0e_4_usa` with states and cities |
| [`6-model_state.sql`](6-model_state.sql) | Creates `hbtn_0e_6_usa` and shows its table |
| [`7-model_state_fetch_all.sql`](7-model_state_fetch_all.sql) | Adds five states |
| [`14-model_city_fetch_by_state.sql`](14-model_city_fetch_by_state.sql) | Creates `hbtn_0e_14_usa` with states and cities |

## Run a script

The scripts need a MySQL server on your computer, and the Python packages `mysqlclient` and `SQLAlchemy`. They were checked with Python 3.8, MySQL 8.0 and SQLAlchemy 2.0.

Create the practice data first. The command asks for your MySQL password:

```sh
mysql -u your_user -p < 4-cities_by_state.sql
```

Every numbered Python script takes a MySQL user, a password and a database name. Some also take a state name:

```bash
python3 5-filter_cities.py your_user your_password hbtn_0e_4_usa Texas
```

```text
Dallas, Houston, Austin
```

```bash
python3 101-relationship_states_cities_list.py your_user your_password hbtn_0e_4_usa | head -n 9
```

```text
1: California
    1: San Francisco
    2: San Jose
    3: Los Angeles
    4: Fremont
    5: Livermore
2: Arizona
    6: Page
    7: Phoenix
```

Use a practice database: scripts 11, 12, 13 and 100 add, change or delete data.

## Two ways to use a value in a query

Exercises 2 and 3 find a state by name. Exercise 2 asks for `format`, which makes the name part of the SQL text, so a specially written name can change the query. Exercise 3 passes the name separately, and MySQL treats it only as a value.

## Concepts practised

- Connecting Python to MySQL
- Joining tables
- Passing values to queries safely
- Linking Python classes to tables
- Adding, changing and deleting data through objects
- Relationships between classes

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for (0x0F. Python - Object-relational mapping) challenge

0. Get all states

Write a script that lists all states from the database hbtn_0e_0_usa:

Your script should take 3 arguments: mysql username, mysql password and database name (no argument validation needed)
You must use the module MySQLdb (import MySQLdb)
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by states.id
Results must be displayed as they are in the example below
Your code should not be executed when imported


1. Filter states

Write a script that lists all states with a name starting with N (upper N) from the database hbtn_0e_0_usa:

Your script should take 3 arguments: mysql username, mysql password and database name (no argument validation needed)
You must use the module MySQLdb (import MySQLdb)
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by states.id
Results must be displayed as they are in the example below
Your code should not be executed when imported



2. Filter states by user input

Write a script that takes in an argument and displays all values in the states table of hbtn_0e_0_usa where name matches the argument.

Your script should take 4 arguments: mysql username, mysql password, database name and state name searched (no argument validation needed)
You must use the module MySQLdb (import MySQLdb)
Your script should connect to a MySQL server running on localhost at port 3306
You must use format to create the SQL query with the user input
Results must be sorted in ascending order by states.id
Results must be displayed as they are in the example below
Your code should not be executed when imported



3. SQL Injection...

Wait, do you remember the previous task? Did you test "Arizona'; TRUNCATE TABLE states ; SELECT * FROM states WHERE name = '" as an input?

Once again, write a script that takes in arguments and displays all values in the states table of hbtn_0e_0_usa where name matches the argument. But this time, write one that is safe from MySQL injections!

Your script should take 4 arguments: mysql username, mysql password, database name and state name searched (safe from MySQL injection)
You must use the module MySQLdb (import MySQLdb)
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by states.id
Results must be displayed as they are in the example below
Your code should not be executed when imported



4. Cities by states

Write a script that lists all cities from the database hbtn_0e_4_usa

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module MySQLdb (import MySQLdb)
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by cities.id
You can use only execute() once
Results must be displayed as they are in the example below
Your code should not be executed when imported



5. All cities by state

Write a script that takes in the name of a state as an argument and lists all cities of that state, using the database hbtn_0e_4_usa

Your script should take 4 arguments: mysql username, mysql password, database name and state name (SQL injection free!)
You must use the module MySQLdb (import MySQLdb)
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by cities.id
You can use only execute() once
The results must be displayed as they are in the example below
Your code should not be executed when imported



6. First state model

Write a python file that contains the class definition of a State and an instance Base = declarative_base():

State class:
inherits from Base Tips
links to the MySQL table states
class attribute id that represents a column of an auto-generated, unique integer, can’t be null and is a primary key
class attribute name that represents a column of a string with maximum 128 characters and can’t be null
You must use the module SQLAlchemy
Your script should connect to a MySQL server running on localhost at port 3306
WARNING: all classes who inherit from Base must be imported before calling Base.metadata.create_all(engine)



7. All states via SQLAlchemy

Write a script that lists all State objects from the database hbtn_0e_6_usa

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by states.id
The results must be displayed as they are in the example below
Your code should not be executed when imported



8. First state

Write a script that prints the first State object from the database hbtn_0e_6_usa

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
The state you display must be the first in states.id
You are not allowed to fetch all states from the database before displaying the result
The results must be displayed as they are in the example below
If the table states is empty, print Nothing followed by a new line
Your code should not be executed when imported



9. Contains `a`

Write a script that lists all State objects that contain the letter a from the database hbtn_0e_6_usa

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by states.id
The results must be displayed as they are in the example below
Your code should not be executed when imported



10. Get a state

Write a script that prints the State object with the name passed as argument from the database hbtn_0e_6_usa

Your script should take 4 arguments: mysql username, mysql password, database name and state name to search (SQL injection free)
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
You can assume you have one record with the state name to search
Results must display the states.id
If no state has the name you searched for, display Not found
Your code should not be executed when imported



11. Add a new state

Write a script that adds the State object “Louisiana” to the database hbtn_0e_6_usa

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
Print the new states.id after creation
Your code should not be executed when imported



12. Update a state

Write a script that changes the name of a State object from the database hbtn_0e_6_usa

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
Change the name of the State where id = 2 to New Mexico
Your code should not be executed when imported



13. Delete states

Write a script that deletes all State objects with a name containing the letter a from the database hbtn_0e_6_usa

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
Your code should not be executed when imported



14. Cities in state

Write a Python file similar to model_state.py named model_city.py that contains the class definition of a City.

City class:
inherits from Base (imported from model_state)
links to the MySQL table cities
class attribute id that represents a column of an auto-generated, unique integer, can’t be null and is a primary key
class attribute name that represents a column of a string of 128 characters and can’t be null
class attribute state_id that represents a column of an integer, can’t be null and is a foreign key to states.id
You must use the module SQLAlchemy
Next, write a script 14-model_city_fetch_by_state.py that prints all City objects from the database hbtn_0e_14_usa:

Your script should take 3 arguments: mysql username, mysql password and database name
You must use the module SQLAlchemy
You must import State and Base from model_state - from model_state import Base, State
Your script should connect to a MySQL server running on localhost at port 3306
Results must be sorted in ascending order by cities.id
Results must be display as they are in the example below (<state name>: (<city id>) <city name>)
Your code should not be executed when imported
```

</details>
