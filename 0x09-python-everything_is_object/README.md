# Everything Is an Object

Answers to questions about how Python stores and compares objects. Each answer is in a small text file with the number of its question.

## Files

| Questions | Topic | Answers |
| --- | --- | --- |
| 0 and 1 | The type and the identifier of an object | [0](0-answer.txt), [1](1-answer.txt) |
| 2 to 5 | Integer variables that point to the same object or not | [2](2-answer.txt), [3](3-answer.txt), [4](4-answer.txt), [5](5-answer.txt) |
| 6 to 9 | Comparing strings with `==` and `is` | [6](6-answer.txt), [7](7-answer.txt), [8](8-answer.txt), [9](9-answer.txt) |
| 10 to 13 | Comparing lists with `==` and `is` | [10](10-answer.txt), [11](11-answer.txt), [12](12-answer.txt), [13](13-answer.txt) |
| 14 and 15 | Changing a list or creating a new one | [14](14-answer.txt), [15](15-answer.txt) |
| 16 to 18 | Passing integers and lists to functions | [16](16-answer.txt), [17](17-answer.txt), [18](18-answer.txt) |
| 20 to 23 | What makes a tuple | [20](20-answer.txt), [21](21-answer.txt), [22](22-answer.txt), [23](23-answer.txt) |
| 24 to 26 | Comparing integers and tuples with `is` | [24](24-answer.txt), [25](25-answer.txt), [26](26-answer.txt) |
| 27 and 28 | `a = a + [5]` and `a += [4]` | [27](27-answer.txt), [28](28-answer.txt) |

The folder also has answers to four advanced questions that are not in the original text. They have one file per answer line:

| Question | Answer lines |
| --- | --- |
| 103 | [1](103-line1.txt), [2](103-line2.txt) |
| 104 | [1](104-line1.txt), [2](104-line2.txt), [3](104-line3.txt), [4](104-line4.txt), [5](104-line5.txt) |
| 105 | [1](105-line1.txt) |
| 106 | [1](106-line1.txt), [2](106-line2.txt), [3](106-line3.txt), [4](106-line4.txt), [5](106-line5.txt) |

## Example

Questions 15, 27 and 28 are about the difference between changing a list and creating a new one:

```bash
python3 -c "
a = [1, 2, 3]
b = a
a += [4]
print(b, a is b)
a = a + [5]
print(b, a is b)"
```

```text
[1, 2, 3, 4] True
[1, 2, 3, 4] False
```

`a += [4]` changes the list that `a` and `b` share. `a = a + [5]` creates a new list for `a`, so `b` stays the same.

## Concepts practised

- Variables as references to objects
- The difference between `==` and `is`
- Objects that can change and objects that cannot
- How function arguments are passed

## Exercise descriptions

<details>
<summary>Show the original text</summary>

```text
Solution on (0x09. Python - Everything is object) challenges

0. Who am I?

What function would you use to get the type of an object?
Write the name of the function in the file, without ().


1. Where are you?

How do you get the variable identifier (which is the memory address in the CPython implementation)?
Write the name of the function in the file, without ().


2. Right count

In the following code, do a and b point to the same object? Answer with Yes or No.

>>> a = 89
>>> b = 100


3. Right count =

In the following code, do a and b point to the same object? Answer with Yes or No.

>>> a = 89
>>> b = 89


4. Right count =

In the following code, do a and b point to the same object? Answer with Yes or No.

>>> a = 89
>>> b = a


5. Right count =+

In the following code, do a and b point to the same object? Answer with Yes or No.

>>> a = 89
>>> b = a + 1


6. Is equal

What do these 3 lines print?

>>> s1 = "Best School"
>>> s2 = s1
>>> print(s1 == s2)


7. Is the same

What do these 3 lines print?

>>> s1 = "Best"
>>> s2 = s1
>>> print(s1 is s2)


8. Is really equal

What do these 3 lines print?

>>> s1 = "Best School"
>>> s2 = "Best School"
>>> print(s1 == s2)


9. Is really the same

What do these 3 lines print?

>>> s1 = "Best School"
>>> s2 = "Best School"
>>> print(s1 is s2)


10. And with a list, is it equal

What do these 3 lines print?

>>> l1 = [1, 2, 3]
>>> l2 = [1, 2, 3] 
>>> print(l1 == l2)


11. And with a list, is it the same

What do these 3 lines print?

>>> l1 = [1, 2, 3]
>>> l2 = [1, 2, 3] 
>>> print(l1 is l2)


12. And with a list, is it really equal

What do these 3 lines print?

>>> l1 = [1, 2, 3]
>>> l2 = l1
>>> print(l1 == l2)


13. And with a list, is it really the same

What do these 3 lines print?

>>> l1 = [1, 2, 3]
>>> l2 = l1
>>> print(l1 is l2)


14. List append

What does this script print?

l1 = [1, 2, 3]
l2 = l1
l1.append(4)
print(l2)


15. List add

What does this script print?

l1 = [1, 2, 3]
l2 = l1
l1 = l1 + [4]
print(l2)


16. Integer incrementation

What does this script print?

def increment(n):
    n += 1

a = 1
increment(a)
print(a)


17. List incrementation

What does this script print?

def increment(n):
    n.append(4)

l = [1, 2, 3]
increment(l)
print(l)


18. List assignation

What does this script print?

def assign_value(n, v):
    n = v

l1 = [1, 2, 3]
l2 = [4, 5, 6]
assign_value(l1, l2)
print(l1)


19. Copy a list object

Write a function def copy_list(l): that returns a copy of a list.

The input list can contain any type of objects
Your file should be maximum 3-line long (no documentation needed)
You are not allowed to import any module


20. Tuple or not?

a = ()
Is a a tuple? Answer with Yes or No.

21. Tuple or not?

a = (1, 2)
Is a a tuple? Answer with Yes or No.


22. Tuple or not?

a = (1)
Is a a tuple? Answer with Yes or No.


23. Tuple or not?

a = (1, )
Is a a tuple? Answer with Yes or No.


24. Who I am?

What does this script print?

a = (1)
b = (1)
a is b


25. Tuple or not

What does this script print?

a = (1, 2)
b = (1, 2)
a is b


26. Empty is not empty

What does this script print?

a = ()
b = ()
a is b


27. Still the same?

>>> id(a)
139926795932424
>>> a
[1, 2, 3, 4]
>>> a = a + [5]
>>> id(a)
Will the last line of this script print 139926795932424? Answer with Yes or No.


28. Same or not?

>>> a
[1, 2, 3]
>>> id (a)
139926795932424
>>> a += [4]
>>> id(a)
Will the last line of this script print 139926795932424? Answer with Yes or No.
```

</details>
