# PSY111: Data types and structures — worked solutions for the tutor

Source exercise: the "Data types and structures" exercises of the psy111 book (`book/introduction/2_Data_structures/4_Exercises.ipynb`; course solution `book/solutions/2_Data.ipynb`); theory in 2.1 Variables and data types, 2.2 Built-in types, 2.3 Collections.
All outputs below were produced by running the code. Plain Python, no packages needed.

---

## STEP 1 — Variables (Exercise 1)

```python
my_var = 42
print(my_var)                 # 42

greeting = "Hello, World!"
print(greeting)               # Hello, World!

# Add a and b and store the result in c
a = 10
b = 20
c = a + b
print(c)                      # 30
```
Part 4 just asks for a comment (a line starting with `#`) explaining that the code adds `a` and `b` and stores the sum in `c`.
Common mistakes: quotes around numbers (`a = "10"` → `"10" + "20"` gives `"1020"`, string concatenation); forgetting quotes around text (`NameError: name 'Hello' is not defined`); `Print` with capital P (`NameError`); writing the comment without `#` (`SyntaxError`).
Check question: "What would `c` be if you wrote `a = '10'` and `b = '20'`, and why?" (`'1020'`, because `+` joins strings.)

## STEP 2 — Types (Exercise 2)

```python
x = 3.14
print(type(x))                                   # <class 'float'>

y = "Hello"
print(f"{y} has type: {type(y)} and length: {len(y)}")
# Hello has type: <class 'str'> and length: 5

print(type(1 * 2))                               # <class 'int'>
print(type(1 / 2))                               # <class 'float'>
```
4. Why a float: multiplying two integers always gives an integer, but dividing two integers often does not (1 / 2 = 0.5), so Python's `/` always returns a float, even for `4 / 2` (= `2.0`). (`//` is integer/floor division: `7 // 2` = 3.)
Common mistakes: `len(x)` on a number (`TypeError: object of type 'float' has no len()`); thinking `4 / 2` gives `int`.
Check question: "What type does `4 / 2` return, and what is its value?" (`float`, `2.0`.)

## STEP 3 — Strings (Exercise 3)

```python
town = "Llanfairpwllgwyngyllgogerychwyrndrobwllllantysiliogogogoch"
ll_count = town.count("ll")
print(ll_count)                    # 4

ll_count = town.lower().count("ll")
print(ll_count)                    # 5
```
Why 4 first: counting is case-sensitive, and the name starts with a capital "Ll", which `"ll"` does not match. Lowercasing first (`.lower()`) gives 5.
Also: `.count()` counts non-overlapping matches. "wllll" contains "ll" twice (not three times).
Common mistakes: `count(town, "ll")` (`NameError`; it's a method: `town.count(...)`); `town.lower()` alone does not change `town` (strings are immutable), you must use or store the result.
Check question: "Why did your first count give 4 instead of 5?"

## STEP 4 — Booleans (Exercise 4)

```python
print(1 == True)     # True
print(0 == False)    # True
```
`True` behaves like the integer 1 and `False` like 0 (bool is a subtype of int; `True + True` is 2). Other numbers are not equal to True (`2 == True` is False), although any non-zero number counts as "truthy" in an `if`.
Check question: "What does `True + True` give?" (2.)

## STEP 5 — Lists (Exercise 5)

```python
fruits = ["apple", "banana", "cherry"]
fruits.append("orange")
print(fruits)      # ['apple', 'banana', 'cherry', 'orange']

fruits.remove("banana")
print(fruits)      # ['apple', 'cherry', 'orange']
```
Alternatives: `fruits.pop(1)` or `del fruits[1]` remove by index; `fruits = fruits + ["orange"]` also adds.
Common mistakes: `fruits = fruits.append("orange")` → `fruits` becomes `None` (list methods change the list in place and return None); `fruits.remove(1)` → `ValueError` (remove takes the value, not the index).
Check question: "What is the difference between `.remove()` and `.pop()`?" (remove by value; pop by index and returns the item.)

## STEP 6 — More lists (Exercise 6)

```python
list1 = [1, 2, 3]
list2 = [4, 5, 6]

combined_list = list1 + list2
print(combined_list)   # [1, 2, 3, 4, 5, 6]

list2.reverse()        # list2 is now [6, 5, 4]
new_list = list2[:2]   # [6, 5]
new_list.extend(list1)
print(new_list)        # [6, 5, 1, 2, 3]
```
Accept any approach with indexing/list methods, e.g. `list2[::-1][:2] + list1`, `[list2[2], list2[1]] + list1`, or `list2[:0:-1] + list1`.
Note: `.reverse()` changes `list2` itself; slicing `[::-1]` makes a reversed copy.
Common mistakes: `new_list = list2.reverse()` → None; `append(list1)` instead of `extend(list1)` → `[6, 5, [1, 2, 3]]` (a list inside a list).
Check question: "What is the difference between `.append(list1)` and `.extend(list1)`?"

## STEP 7 — Indexing (Exercise 7)

```python
my_list = ["Hello", 1, 3.14, True, 5, 1234, "Goodbye"]
print(my_list[-1])              # Goodbye   (last item: -1)
print(my_list[-7])              # Hello     (first item: -7, the list has 7 items)
print(my_list[-len(my_list)])   # Hello     (works for any length)
```
Answers: 1. `-1`; 2. `-7` (= −length); 3. `my_list[-len(my_list)]`.
Common mistakes: thinking the last item is `-0` (`-0` is `0`, the first item); `my_list[-8]` → `IndexError`.
Check question: "For a list of 10 items, what negative index gives the first item?" (−10.)

## STEP 8 — Dictionaries (Exercise 8)

```python
fruit_prices = {"apple": 0.5, "banana": 0.2}

fruit_prices["orange"] = [0.3, 0.4, 0.35]
print(fruit_prices)   # {'apple': 0.5, 'banana': 0.2, 'orange': [0.3, 0.4, 0.35]}

second_price = fruit_prices["orange"][1]
print(f"The second price of orange is {second_price} €")
# The second price of orange is 0.4 €
```
Any fruit and prices are fine. Key idea: first index the dictionary by key, then the list by position (`[1]` = second item).
Common mistakes: `fruit_prices["orange"][2]` (third, not second item); `fruit_prices[orange]` without quotes (`NameError`); `fruit_prices.orange` (`AttributeError`); forgetting the `f` before the string (prints `{second_price}` literally).
Check question: "Why is the second price at index 1, not 2?"

## STEP 9 (voluntary) — List of dictionaries

```python
students = [
    {"name": "John",  "age": 20, "grades": [1, 1, 3]},
    {"name": "Alice", "age": 22, "grades": [2, 3, 2]},
    {"name": "Bob",   "age": 21, "grades": [4, 1, 2]},
]
highest_avg = 0
top_student = ""
for student in students:
    average_grade = sum(student["grades"]) / len(student["grades"])
    if average_grade > highest_avg:
        highest_avg = average_grade
        top_student = student["name"]
print(f"The student with the highest average grade is {top_student} with an average of {highest_avg}.")
# ... is Alice with an average of 2.3333333333333335.
```
Averages with these example data: John 1.67, Alice 2.33, Bob 2.33. Alice wins because she comes first and `>` (not `>=`) keeps the first maximum on ties. Students' own data give other names.
Shorter alternative: `max(students, key=lambda s: sum(s["grades"]) / len(s["grades"]))["name"]`.
Nice discussion point: in the German grading system 1 is the best grade, so the *best* student is the one with the lowest average (John, 1.67).
Loops come in the next chapter; a hint with the loop skeleton is fine here.
Check question: "Why does the code pick Alice and not Bob, although both average 2.33?"

## STEP 10 (voluntary) — Swapping values

```python
a = 5
b = 10
a, b = b, a           # tuple unpacking
print(a, b)           # 10 5
```
Arithmetic alternative: `a = a + b; b = a - b; a = a - b` (works for numbers only). The tuple version is the clear, Pythonic one.
Check question: "Why does `a = b` followed by `b = a` not swap the values?" (After the first line both are 10; the old value of `a` is lost.)
