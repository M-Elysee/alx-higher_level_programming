# Objects, Scopes and Closures

JavaScript classes for rectangles and squares, and functions that work with lists or remember values between calls.

## Files

| File | Purpose |
| --- | --- |
| [`0-rectangle.js`](0-rectangle.js) | An empty class |
| [`1-rectangle.js`](1-rectangle.js) | Adds a width and a height |
| [`2-rectangle.js`](2-rectangle.js) | Creates an empty object when a size is not a positive number |
| [`3-rectangle.js`](3-rectangle.js) | Prints the rectangle with `X` |
| [`4-rectangle.js`](4-rectangle.js) | Adds `rotate` and `double` |
| [`5-square.js`](5-square.js) | A `Square` that inherits from `Rectangle` |
| [`6-square.js`](6-square.js) | Adds printing with any character |
| [`7-occurrences.js`](7-occurrences.js) | Counts how often a value is in a list |
| [`8-esrever.js`](8-esrever.js) | Returns a reversed list |
| [`9-logme.js`](9-logme.js) | Numbers each message it prints |
| [`10-converter.js`](10-converter.js) | Creates a function that converts numbers to another base |
| [`main.js`](main.js) | Test script for `6-square.js` |

## How the classes are related

```mermaid
flowchart BT
    S6["Square in 6-square.js"] --> S5["Square in 5-square.js"]
    S5 --> R["Rectangle in 4-rectangle.js"]
```

Each arrow points to the class that is inherited from.

## Examples

The scripts were checked with Node.js 20.

Create a rectangle, then exchange its width and height:

```bash
node -e "
const Rectangle = require('./4-rectangle');
const rectangle = new Rectangle(4, 2);
rectangle.print();
rectangle.rotate();
console.log(rectangle);"
```

```text
XXXX
XXXX
Rectangle { width: 2, height: 4 }
```

Create a function that converts numbers to base 16:

```bash
node -e "
const { converter } = require('./10-converter');
const toHex = converter(16);
console.log(toHex(255), toHex(12));"
```

```text
ff c
```

`toHex` remembers the base 16 after `converter` has finished. This is a closure.

## Concepts practised

- Classes, constructors and methods
- Inheritance with `extends` and `super`
- `reduce` and `reduceRight`
- Module variables that keep their value
- Closures

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
My solution for "0x13. JavaScript - Objects, Scopes and Closures"

0. Rectangle #0

Write an empty class Rectangle that defines a rectangle:

You must use the class notation for defining your class


1. Rectangle #1

Write a class Rectangle that defines a rectangle:

You must use the class notation for defining your class
The constructor must take 2 arguments w and h
Initialize the instance attribute width with the value of w
Initialize the instance attribute height with the value of h



2. Rectangle #2

Write a class Rectangle that defines a rectangle:

You must use the class notation for defining your class
The constructor must take 2 arguments w and h
Initialize the instance attribute width with the value of w
Initialize the instance attribute height with the value of h
If w or h is equal to 0 or not a positive integer, create an empty object



3. Rectangle #3

Write a class Rectangle that defines a rectangle:

You must use the class notation for defining your class
The constructor must take 2 arguments: w and h
Initialize the instance attribute width with the value of w
Initialize the instance attribute height with the value of h
If w or h is equal to 0 or not a positive integer, create an empty object
Create an instance method called print() that prints the rectangle using the character X


4. Rectangle #4

Write a class Rectangle that defines a rectangle:

You must use the class notation for defining your class
The constructor must take 2 arguments: w and h
Initialize the instance attribute width with the value of w
Initialize the instance attribute height with the value of h
If w or h is equal to 0 or not a positive integer, create an empty object
Create an instance method called print() that prints the rectangle using the character X
Create an instance method called rotate() that exchanges the width and the height of the rectangle
Create an instance method called double() that multiples the width and the height of the rectangle by 2



5. Square #0

Write a class Square that defines a square and inherits from Rectangle of 4-rectangle.js:

You must use the class notation for defining your class and extends
The constructor must take 1 argument: size
The constructor of Rectangle must be called (by using super())



6. Square #1

Write a class Square that defines a square and inherits from Square of 5-square.js:

You must use the class notation for defining your class and extends
Create an instance method called charPrint(c) that prints the rectangle using the character c
If c is undefined, use the character X


7. Occurrences

Write a function that returns the number of occurrences in a list:

Prototype: exports.nbOccurences = function (list, searchElement)



8. Esrever

Write a function that returns the reversed version of a list:

Prototype: exports.esrever = function (list)
You are not allow to use the built-in method reverse


9. Log me

Write a function that prints the number of arguments already printed and the new argument value. (see example below)

Prototype: exports.logMe = function (item)
Output format: <number arguments already printed>: <current argument value>


10. Number conversion

Write a function that converts a number from base 10 to another base passed as argument:

Prototype: exports.converter = function (base)
You are not allowed to import any file
You are not allowed to declare any new variable (var, let, etc..)
```

</details>
