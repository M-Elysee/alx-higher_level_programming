# Higher-Level Programming: Python, SQL and JavaScript

My solutions to the higher-level programming track of the ALX Software Engineering programme, written between June and November 2023. The 21 topics start with basic Python and move on to object-oriented programming, automated tests, MySQL, SQLAlchemy, HTTP requests, JavaScript and jQuery.

Each folder is one topic. Its README contains the exercise descriptions, and each numbered file solves one exercise.

## Contents

- [Where to start](#where-to-start)
- [All topics](#all-topics)
- [Getting started](#getting-started)
- [Featured project: Almost a circle](#featured-project-almost-a-circle)
- [Featured topic: Object-relational mapping](#featured-topic-object-relational-mapping)
- [JavaScript example](#javascript-example)
- [Tests](#tests)
- [Skills practised](#skills-practised)
- [Author](#author)
- [Original description](#original-description)

## Where to start

| Topic | Why look at it |
| --- | --- |
| [Almost a circle](0x0C-python-almost_a_circle) | A small Python package with inheritance, validation, JSON and CSV storage, and 332 unit tests |
| [Object-relational mapping](0x0F-python-object_relational_mapping) | The same kind of data read first with SQL queries, then with SQLAlchemy models and relationships |
| [Test-driven development](0x07-python-test_driven_development) | Functions documented and checked with `doctest` and `unittest` |
| [JavaScript objects, scopes and closures](0x13-javascript_objects_scopes_closures) | Classes, inheritance and closures in JavaScript |

## All topics

### Python

| Folder | Topic |
| --- | --- |
| [`0x00`](0x00-python-hello_world) | First scripts, printing and strings |
| [`0x01`](0x01-python-if_else_loops_functions) | Conditions, loops and functions |
| [`0x02`](0x02-python-import_modules) | Modules, imports and command-line arguments |
| [`0x03`](0x03-python-data_structures) | Lists and tuples |
| [`0x04`](0x04-python-more_data_structures) | Sets, dictionaries, `map` and `lambda` |
| [`0x05`](0x05-python-exceptions) | Handling and raising exceptions |
| [`0x06`](0x06-python-classes) | Classes, private attributes and properties |
| [`0x07`](0x07-python-test_driven_development) | Test-driven development |
| [`0x08`](0x08-python-more_classes) | Special methods, class methods and static methods |
| [`0x09`](0x09-python-everything_is_object) | Object identity and mutability |
| [`0x0A`](0x0A-python-inheritance) | Inheritance |
| [`0x0C`](0x0C-python-almost_a_circle) | Almost a circle: a complete object-oriented project |
| [`0x0F`](0x0F-python-object_relational_mapping) | MySQLdb and SQLAlchemy |
| [`0x11`](0x11-python-network_1) | HTTP requests with `urllib` and `requests` |

### SQL and shell

| Folder | Topic |
| --- | --- |
| [`0x0D`](0x0D-SQL_introduction) | Creating databases and tables, inserting, filtering and grouping |
| [`0x0E`](0x0E-SQL_more_queries) | Users and privileges, constraints, subqueries and joins |
| [`0x10`](0x10-python-network_0) | HTTP requests with `curl` in Bash |

### JavaScript

| Folder | Topic |
| --- | --- |
| [`0x12`](0x12-javascript-warm_up) | Language basics |
| [`0x13`](0x13-javascript_objects_scopes_closures) | Classes, scopes and closures |
| [`0x14`](0x14-javascript-web_scraping) | Reading files and calling web APIs with Node.js |
| [`0x15`](0x15-javascript-web_jquery) | Page updates, events and AJAX with jQuery |

## Getting started

The examples below were checked with Python 3.8, SQLAlchemy 2.0.23, mysqlclient 2.2.7, MySQL 8.0 and Node.js 20.

```bash
git clone https://github.com/M-Elysee/alx-higher_level_programming.git
cd alx-higher_level_programming
```

Most Python and JavaScript exercises need no extra packages. These topics do:

| Topic | Needs |
| --- | --- |
| `0x0D`, `0x0E` | A MySQL server |
| `0x0F` | A MySQL server on port 3306, and the Python packages `mysqlclient` and `SQLAlchemy` |
| `0x11` | The Python package `requests` |
| `0x14` | The npm package `request` |

## Featured project: Almost a circle

A package of three classes. `Base` manages IDs and storage, `Rectangle` adds validated dimensions and a position, and `Square` is a rectangle with equal sides.

```mermaid
classDiagram
    Base <|-- Rectangle
    Rectangle <|-- Square
    class Base {
        +id
        +create()
        +save_to_file()
        +load_from_file()
        +save_to_file_csv()
        +load_from_file_csv()
    }
    class Rectangle {
        +width
        +height
        +x
        +y
        +area()
        +display()
        +update()
        +to_dictionary()
    }
    class Square {
        +size
        +update()
        +to_dictionary()
    }
```

Run this from the `0x0C-python-almost_a_circle` folder:

```python
from models.rectangle import Rectangle
from models.square import Square

r = Rectangle(4, 2, 1, 0, 10)
s = Square(3, id=11)
print(r)
print(s)
r.display()
print(r.area())

Square.save_to_file([s])
print(Square.load_from_file()[0].to_dictionary())

try:
    Rectangle(0, 5)
except ValueError as error:
    print(error)
```

Output:

```text
[Rectangle] (10) 1/0 - 4/2
[Square] (11) 0/0 - 3
 ####
 ####
8
{'id': 11, 'x': 0, 'size': 3, 'y': 0}
width must be > 0
```

## Featured topic: Object-relational mapping

The scripts in [`0x0F`](0x0F-python-object_relational_mapping) work with states and cities in MySQL:

| Files | Approach |
| --- | --- |
| `0` to `5` | SQL queries through MySQLdb. `3-my_safe_filter_states.py` passes user input as a query parameter to prevent SQL injection |
| `6` to `14` | SQLAlchemy models: reading, filtering, inserting, updating and deleting |
| `100` to `102` | A one-to-many relationship between `State` and `City` |

Each script takes a MySQL username, password and database name. Some also take a state name. To try the relationship scripts, create an empty database, then run them from the topic folder:

```sql
CREATE DATABASE hbtn_0e_101_usa;
```

```bash
python3 100-relationship_states_cities.py <user> <password> hbtn_0e_101_usa
python3 101-relationship_states_cities_list.py <user> <password> hbtn_0e_101_usa
```

The first script creates the tables and adds a state with a city. The second prints:

```text
1: California
    1: San Francisco
```

## JavaScript example

`6-square.js` extends the `Square` class of the previous exercise, which itself extends `Rectangle`. Run this from the `0x13-javascript_objects_scopes_closures` folder:

```bash
node -e "const Square = require('./6-square'); new Square(3).charPrint('C')"
```

```text
CCC
CCC
CCC
```

## Tests

Run each block from the root of the repository:

```bash
cd 0x0C-python-almost_a_circle
python3 -m unittest discover tests
```

```bash
cd 0x07-python-test_driven_development
python3 -m unittest tests.6-max_integer_test
python3 -m doctest tests/0-add_integer.txt
```

The first block runs 332 tests. `doctest` prints nothing when every example passes, and the other `.txt` files in `tests/` run the same way.

## Skills practised

- **Python:** functions, data structures, exceptions, classes, inheritance and properties
- **Testing:** `unittest`, `doctest` and writing tests alongside code
- **Databases:** SQL queries, joins, subqueries, privileges, SQLAlchemy models and relationships
- **Web:** HTTP methods, headers, status codes, JSON APIs, jQuery and AJAX
- **JavaScript:** classes, closures, callbacks and Node.js scripts

## Author

[Mutaganda Elysee](https://github.com/M-Elysee)

## Original description

> This repository contains high level programing languages projects,and i will be updating it every step of the way as i learn them in ALX program.
