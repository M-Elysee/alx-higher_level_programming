# Inheritance

Python classes that inherit from other classes, and functions that check how objects and classes are related.

## Files

| File | Purpose |
| --- | --- |
| [`0-lookup.py`](0-lookup.py) | Lists the attributes and methods of an object |
| [`1-my_list.py`](1-my_list.py) | A list that can print itself in sorted order |
| [`2-is_same_class.py`](2-is_same_class.py) | Checks if an object is exactly of one class |
| [`3-is_kind_of_class.py`](3-is_kind_of_class.py) | Checks if an object is of a class or of a class that inherits from it |
| [`4-inherits_from.py`](4-inherits_from.py) | Checks if the class of an object inherits from another class |
| [`5-base_geometry.py`](5-base_geometry.py) | An empty `BaseGeometry` class |
| [`6-base_geometry.py`](6-base_geometry.py) | Adds an `area` method that raises an error until a subclass defines it |
| [`7-base_geometry.py`](7-base_geometry.py) | Adds a check for positive integers |
| [`8-rectangle.py`](8-rectangle.py) | A `Rectangle` that inherits from `BaseGeometry` |
| [`9-rectangle.py`](9-rectangle.py) | Adds the area and a description |
| [`10-square.py`](10-square.py) | A `Square` that inherits from `Rectangle` |
| [`11-square.py`](11-square.py) | Adds its own description |
| [`100-my_int.py`](100-my_int.py) | An integer with `==` and `!=` swapped |
| [`101-add_attribute.py`](101-add_attribute.py) | Adds an attribute to an object if possible |
| [`main.py`](main.py) | Test script for `6-base_geometry.py` |
| [`tests/1-my_list.txt`](tests/1-my_list.txt) | Test file for `1-my_list.py`, still empty |

## How the shapes are related

```mermaid
flowchart BT
    R["Rectangle"] --> B["BaseGeometry"]
    S["Square"] --> R
```

Each arrow points to the class that is inherited from. `BaseGeometry` checks the sizes, `Rectangle` calculates the area, and `Square` needs only one size.

## Example

The file names start with a number, so a normal `import` doesn't work. `__import__` loads them by name:

```bash
python3 -c "
Square = __import__('11-square').Square
square = Square(13)
print(square)
print(square.area())
try:
    Square(0)
except ValueError as error:
    print(error)"
```

```text
[Square] 13/13
169
size must be greater than 0
```

## Concepts practised

- Inheriting from built-in and custom classes
- Replacing methods in a subclass
- Calling the parent class with `super()`
- `isinstance`, `issubclass` and `type`

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for (0x0A. Python - Inheritance) challenges

0. Lookup

Write a function that returns the list of available attributes and methods of an object:

Prototype: def lookup(obj):
Returns a list object
You are not allowed to import any module;



1. My list

Write a class MyList that inherits from list:

Public instance method: def print_sorted(self): that prints the list, but sorted (ascending sort)
You can assume that all the elements of the list will be of type int
You are not allowed to import any module;



2. Exact same object

Write a function that returns True if the object is exactly an instance of the specified class ; otherwise False.

Prototype: def is_same_class(obj, a_class):
You are not allowed to import any module;



3. Same class or inherit from

Write a function that returns True if the object is an instance of, or if the object is an instance of a class that inherited from, the specified class ; otherwise False.

Prototype: def is_kind_of_class(obj, a_class):
You are not allowed to import any module;



4. Only sub class of


Write a function that returns True if the object is an instance of a class that inherited (directly or indirectly) from the specified class ; otherwise False.

Prototype: def inherits_from(obj, a_class):
You are not allowed to import any module;



5. Geometry module

Write an empty class BaseGeometry.

You are not allowed to import any module



6. Improve Geometry

Write a class BaseGeometry (based on 5-base_geometry.py).

Public instance method: def area(self): that raises an Exception with the message area() is not implemented
You are not allowed to import any module;



7. Integer validator

Write a class BaseGeometry (based on 6-base_geometry.py).

Public instance method: def area(self): that raises an Exception with the message area() is not implemented
Public instance method: def integer_validator(self, name, value): that validates value:
you can assume name is always a string
if value is not an integer: raise a TypeError exception, with the message <name> must be an integer
if value is less or equal to 0: raise a ValueError exception with the message <name> must be greater than 0
You are not allowed to import any module;




8. Rectangle

Write a class Rectangle that inherits from BaseGeometry (7-base_geometry.py).

Instantiation with width and height: def __init__(self, width, height):
width and height must be private. No getter or setter
width and height must be positive integers, validated by integer_validator;



9. Full rectangle

Write a class Rectangle that inherits from BaseGeometry (7-base_geometry.py). (task based on 8-rectangle.py)

Instantiation with width and height: def __init__(self, width, height)::
width and height must be private. No getter or setter
width and height must be positive integers validated by integer_validator
the area() method must be implemented
print() should print, and str() should return, the following rectangle description: [Rectangle] <width>/<height>;



10. Square #1

Write a class Square that inherits from Rectangle (9-rectangle.py):

Instantiation with size: def __init__(self, size)::
size must be private. No getter or setter
size must be a positive integer, validated by integer_validator
the area() method must be implemented;



11. Square #2

Write a class Square that inherits from Rectangle (9-rectangle.py). (task based on 10-square.py).

Instantiation with size: def __init__(self, size)::
size must be private. No getter or setter
size must be a positive integer, validated by integer_validator
the area() method must be implemented
print() should print, and str() should return, the square description: [Square] <width>/<height>
```

</details>
