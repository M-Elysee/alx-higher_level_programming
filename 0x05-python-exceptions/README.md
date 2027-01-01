# Exceptions

Python functions that handle errors without stopping the program, or raise errors themselves.

## Files

| File | Purpose |
| --- | --- |
| [`0-safe_print_list.py`](0-safe_print_list.py) | Prints part of a list, even if the list is shorter than expected |
| [`1-safe_print_integer.py`](1-safe_print_integer.py) | Prints a value only if it is an integer |
| [`2-safe_print_list_integers.py`](2-safe_print_list_integers.py) | Prints the integers of a list and skips other values |
| [`3-safe_print_division.py`](3-safe_print_division.py) | Divides two numbers and always prints the result |
| [`4-list_division.py`](4-list_division.py) | Divides the values of two lists and handles three kinds of errors |
| [`5-raise_exception.py`](5-raise_exception.py) | Raises a `TypeError` |
| [`6-raise_exception_msg.py`](6-raise_exception_msg.py) | Raises a `NameError` with a message |
| [`100-safe_print_integer_err.py`](100-safe_print_integer_err.py) | Prints an integer, or writes the error to the error output |
| [`101-safe_function.py`](101-safe_function.py) | Runs any function and reports its errors |
| [`main.py`](main.py) | Test script for `1-safe_print_integer.py` |

## Example

The file names start with a number, so a normal `import` doesn't work. `__import__` loads them by name:

```bash
python3 -c "
list_division = __import__('4-list_division').list_division
print(list_division([10, 8, 'H'], [2, 0, 4], 4))"
```

```text
division by 0
wrong type
out of range
[5.0, 0, 0, 0]
```

Each error is reported and replaced by 0, and the function continues with the next pair.

## Concepts practised

- `try`, `except` and `finally`
- Handling different errors in different ways
- Raising errors with a message
- Passing functions and their arguments to another function

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for some problems

0. Safe list printing

Write a function that prints x elements of a list.

Prototype: def safe_print_list(my_list=[], x=0):
my_list can contain any type (integer, string, etc.)
All elements must be printed on the same line followed by a new line.
x represents the number of elements to print
x can be bigger than the length of my_list
Returns the real number of elements printed
You have to use try: / except:
You are not allowed to import any module
You are not allowed to use len();



1. Safe printing of an integers list

Write a function that prints an integer with "{:d}".format().

Prototype: def safe_print_integer(value):
value can be any type (integer, string, etc.)
The integer should be printed followed by a new line
Returns True if value has been correctly printed (it means the value is an integer)
Otherwise, returns False
You have to use try: / except:
You have to use "{:d}".format() to print as integer
You are not allowed to import any module
You are not allowed to use type();



2. Print and count integers

Write a function that prints the first x elements of a list and only integers.

Prototype: def safe_print_list_integers(my_list=[], x=0):
my_list can contain any type (integer, string, etc.)
All integers have to be printed on the same line followed by a new line - other type of value in the list must be skipped (in silence).
x represents the number of elements to access in my_list
x can be bigger than the length of my_list - if it’s the case, an exception is expected to occur
Returns the real number of integers printed
You have to use try: / except:
You have to use "{:d}".format() to print an integer
You are not allowed to import any module
You are not allowed to use len();



3. Integers division with debug

Write a function that divides 2 integers and prints the result.

Prototype: def safe_print_division(a, b):
You can assume that a and b are integers
The result of the division should print on the finally: section preceded by Inside result:
Returns the value of the division, otherwise: None
You have to use try: / except: / finally:
You have to use "{}".format() to print the result
You are not allowed to import any module;



4. Divide a list

Write a function that divides element by element 2 lists.

Prototype: def list_division(my_list_1, my_list_2, list_length):
my_list_1 and my_list_2 can contain any type (integer, string, etc.)
list_length can be bigger than the length of both lists
Returns a new list (length = list_length) with all divisions
If 2 elements can’t be divided, the division result should be equal to 0
If an element is not an integer or float:
print: wrong type
If the division can’t be done (/0):
print: division by 0
If my_list_1 or my_list_2 is too short
print: out of range
You have to use try: / except: / finally:
You are not allowed to import any module;



5. Raise exception

Write a function that raises a type exception.

Prototype: def raise_exception():
You are not allowed to import any module;



6. Raise a message

Write a function that raises a name exception with a message.

Prototype: def raise_exception_msg(message=""):
You are not allowed to import any module;
```

</details>
