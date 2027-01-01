# Classes and Objects

A `Square` class that grows in seven steps, from an empty class to a square with a checked size and position.

## Files

| File | Purpose |
| --- | --- |
| [`0-square.py`](0-square.py) | An empty class |
| [`1-square.py`](1-square.py) | Adds a private size |
| [`2-square.py`](2-square.py) | Checks the size |
| [`3-square.py`](3-square.py) | Calculates the area |
| [`4-square.py`](4-square.py) | Adds a property to read and change the size |
| [`5-square.py`](5-square.py) | Prints the square with `#` |
| [`6-square.py`](6-square.py) | Adds a position |
| [`main.py`](main.py) | Test script for `6-square.py` |

## Example

The file names start with a number, so a normal `import` doesn't work. `__import__` loads them by name:

```bash
python3 -c "
Square = __import__('6-square').Square
square = Square(3, (2, 1))
square.my_print()
print(square.area())
try:
    square.size = -1
except ValueError as error:
    print(error)"
```

```text

  ###
  ###
  ###
9
size must be >= 0
```

The position `(2, 1)` moves the square two spaces to the right and one line down.

## Concepts practised

- Classes, objects and methods
- Private attributes
- Reading and changing attributes through properties
- Checking types and values

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
Problems to be solved

0. My first square

Write an empty class Square that defines a square:

You are not allowed to import any module



1. Square with size

Write a class Square that defines a square by: (based on 0-square.py)

Private instance attribute: size
Instantiation with size (no type/value verification)
You are not allowed to import any module



2. Size validation

Write a class Square that defines a square by: (based on 1-square.py)

Private instance attribute: size
Instantiation with optional size: def __init__(self, size=0):
size must be an integer, otherwise raise a TypeError exception with the message size must be an integer
if size is less than 0, raise a ValueError exception with the message size must be >= 0
You are not allowed to import any module



3. Area of a square

Write a class Square that defines a square by: (based on 2-square.py)

Private instance attribute: size
Instantiation with optional size: def __init__(self, size=0):
size must be an integer, otherwise raise a TypeError exception with the message size must be an integer
if size is less than 0, raise a ValueError exception with the message size must be >= 0
Public instance method: def area(self): that returns the current square area
You are not allowed to import any module



4. Access and update private attribute

Write a class Square that defines a square by: (based on 3-square.py)

Private instance attribute: size:
property def size(self): to retrieve it
property setter def size(self, value): to set it:
size must be an integer, otherwise raise a TypeError exception with the message size must be an integer
if size is less than 0, raise a ValueError exception with the message size must be >= 0
Instantiation with optional size: def __init__(self, size=0):
Public instance method: def area(self): that returns the current square area
You are not allowed to import any module



5. Printing a square

Write a class Square that defines a square by: (based on 4-square.py)

Private instance attribute: size:
property def size(self): to retrieve it
property setter def size(self, value): to set it:
size must be an integer, otherwise raise a TypeError exception with the message size must be an integer
if size is less than 0, raise a ValueError exception with the message size must be >= 0
Instantiation with optional size: def __init__(self, size=0):
Public instance method: def area(self): that returns the current square area
Public instance method: def my_print(self): that prints in stdout the square with the character #:
if size is equal to 0, print an empty line
You are not allowed to import any module



6. Coordinates of a square

Write a class Square that defines a square by: (based on 5-square.py)

Private instance attribute: size:
property def size(self): to retrieve it
property setter def size(self, value): to set it:
size must be an integer, otherwise raise a TypeError exception with the message size must be an integer
if size is less than 0, raise a ValueError exception with the message size must be >= 0
Private instance attribute: position:
property def position(self): to retrieve it
property setter def position(self, value): to set it:
position must be a tuple of 2 positive integers, otherwise raise a TypeError exception with the message position must be a tuple of 2 positive integers
Instantiation with optional size and optional position: def __init__(self, size=0, position=(0, 0)):
Public instance method: def area(self): that returns the current square area
Public instance method: def my_print(self): that prints in stdout the square with the character #:
if size is equal to 0, print an empty line
position should be use by using space - Don’t fill lines by spaces when position[1] > 0
You are not allowed to import any module
```

</details>
