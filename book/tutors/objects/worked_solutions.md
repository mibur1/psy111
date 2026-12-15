# PSY111: Functions and objects — worked solutions for the tutor

Source exercise: the "Objects" exercises of the psy111 book (`book/introduction/4_Objects/5_Exercises.ipynb`; course solution `book/solutions/4_Objects.ipynb`); theory in 4.1 Everything is an object, 4.2 Namespaces and imports, 4.3 Functions, 4.4 Classes.
All outputs below were produced by running the code (Python 3.11+; standard library only).

---

## STEP 1 — Dot notation and basic methods (Exercise 1)

```python
my_list = [3, 1, 4, 6, 1, 7]
print("My list:", my_list)          # [3, 1, 4, 6, 1, 7]
my_list.sort()
print("After sorting:", my_list)    # [1, 1, 3, 4, 6, 7]
my_list.append(9)
print("After appending:", my_list)  # [1, 1, 3, 4, 6, 7, 9]
```
Any two methods are fine (`.reverse()`, `.remove(1)` removes the first 1, `.insert(0, 5)`, `.pop()`, `.count(1)` → 2, `.index(4)`).
Key idea: methods like `.sort()` change the list *in place* and return `None`.
Common mistakes: `my_list = my_list.sort()` → `my_list` becomes `None`; `sort(my_list)` (`NameError`; it's a method; the built-in function is `sorted(my_list)`, which returns a new list).
Check question: "What is the difference between `my_list.sort()` and `sorted(my_list)`?"

## STEP 2 — Everything is an object (Exercise 2)

```python
my_dict = {}
print(dir(my_list))
print(dir(my_dict))
```
The non-underscore list methods: append, clear, copy, count, extend, index, insert, pop, remove, reverse, sort.
Dictionary methods: clear, copy, fromkeys, get, items, keys, pop, popitem, setdefault, update, values.
Answer: yes, they differ. Shared: clear, copy, pop. Only lists: append, extend, insert, sort, reverse, index, count, remove. Only dicts: keys, values, items, get, update, ... The double-underscore ("dunder") names are special methods Python uses behind the scenes (e.g. `__len__` makes `len()` work).
Nice extra: `[m for m in dir(my_list) if not m.startswith('_')]` hides the dunders.
Check question: "Why does a list have `.append()` but a dictionary doesn't?" (Methods belong to the object's type; a dict adds items by key: `d[key] = value`.)

## STEP 3 — Modules and imports (Exercise 3)

```python
import math
print(math.log(20))          # 2.995732273553991   (natural log, base e)

from math import pow
print(pow(2, 3))             # 8.0   (math.pow returns a float)

import math as m
numbers = [1, 4, 9, 16, 25]
for number in numbers:
    print(f"The square root of {number} is: {m.sqrt(number)}")   # 1.0, 2.0, 3.0, 4.0, 5.0
```
Notes: `math.log(x)` is the natural log; `math.log10` is base 10 (1.301). `math.pow` returns 8.0 (float), while `2 ** 3` and the built-in `pow(2, 3)` return 8 (int). After `from math import pow`, `pow` refers to math's version.
Common mistakes: `log(20)` without `math.` after `import math` (`NameError`); `math.ln(20)` (`AttributeError`, no such function); `sqrt(number)` after `import math as m` (needs `m.sqrt`).
Check question: "After `import math as m`, why does `math.sqrt(4)` still work in this notebook, but would fail in a fresh one?" (The earlier `import math` cell still defined `math`.)

## STEP 4 — Classify reaction times (Exercise 4)

```python
def classify_reaction_time(rt):
    if rt < 400:
        return "Fast Response"
    elif rt <= 600:
        return "Normal Response"
    else:
        return "Slow Response"

reaction_times = [350, 450, 700]
for rt in reaction_times:
    print(f"Response Time: {rt} ms - Classification: {classify_reaction_time(rt)}")
# 350 → Fast Response, 450 → Normal Response, 700 → Slow Response
```
Boundaries: 400 and 600 count as "Normal" (the course solution uses `400 <= rt <= 600`; `elif rt <= 600` is equivalent after the first check).
Common mistakes: `print` inside the function instead of `return` (then `result` is `None` and the f-string prints "None"); forgetting to call the function in the loop; `def classify_reaction_time():` without the parameter; returning from inside a loop.
Check question: "What would `result` be if the function printed the label instead of returning it?" (None.)

## STEP 5 — Area of a circle (Exercise 5)

```python
import math
def calculate_area(radius):
    return math.pi * radius ** 2

print(calculate_area(5))     # 78.53981633974483
```
Other radii: r = 1 → 3.14159; r = 2 → 12.566; r = 10 → 314.159.
Common mistakes: `radius ^ 2` (`^` is bitwise XOR in Python, not a power: gives wrong numbers or a TypeError for floats); `pi` without importing it; `2 * math.pi * radius` (that is the circumference).
Check question: "What does `**` do, and what does `^` do in Python?"

## STEP 6 — Classes (Exercise 6)

```python
from math import pi

class Circle:
    def __init__(self, radius):
        self.radius = radius
    def calculate_area(self):
        self.area = pi * self.radius ** 2
    def calculate_circumference(self):
        self.circumference = 2 * pi * self.radius

my_circle = Circle(radius=5)
my_circle.calculate_area()
my_circle.calculate_circumference()
print(my_circle.area)            # 78.53981633974483
print(my_circle.circumference)   # 31.41592653589793

class Square:
    def __init__(self, side):
        self.side = side
    def calculate_area(self):
        self.area = self.side ** 2
    def calculate_perimeter(self):
        self.perimeter = 4 * self.side

my_square = Square(side=5)
my_square.calculate_area()
my_square.calculate_perimeter()
print(my_square.area, my_square.perimeter)   # 25 20
```
Methods that `return` the value instead of storing it as an attribute are fine too (then print `my_circle.calculate_circumference()`).
Key ideas: `__init__` runs when the instance is created; `self` is the specific instance (my_circle), so `self.radius` is that circle's radius.
Common mistakes: forgetting `self` as the first parameter (`TypeError: ... takes 0 positional arguments but 1 was given`); `radius` instead of `self.radius` inside a method (`NameError`); printing `my_circle.circumference` before calling the method (`AttributeError`); forgetting `()` when calling (prints `<bound method ...>`).
Check question: "Why do you get an AttributeError if you print `my_circle.area` before calling `calculate_area()`?"

## STEP 7 (voluntary) — Simulate a decision task

```python
import random

def make_decision(response_time, threshold):
    if response_time <= threshold:
        print("Decision Made!")
    else:
        print("Too Slow! No Decision.")

def simulate_reaction_task(mean_rt, variability):
    return mean_rt + random.randint(-variability, variability)

def run_experiment():
    mean_rt, variability, threshold = 500, 100, 550
    for i in range(3):
        rt = simulate_reaction_task(mean_rt, variability)
        print(f"Response Time {i+1}: {rt} ms")
        make_decision(rt, threshold)

run_experiment()
```
Output is random: response times between 400 and 600 ms; ≤ 550 → "Decision Made!". Students' numbers will differ each run, so only check the logic. `random.seed(42)` before the call makes runs repeatable. `random.uniform(-v, v)` gives floats; also fine.
Expected share: about 75 % of trials are decisions (451 of 601 equally likely values from 400 to 600 are ≤ 550).
Common mistakes: `random.randint(variability)` (needs two arguments); defining `run_experiment` but never calling it; calling `simulate_reaction_task` once and reusing the same value three times.
Check question: "Why do you get different numbers each time you run it, and how could you make them repeatable?"

## STEP 8 (voluntary) — A neuron class, and inheritance

```python
class Neuron:
    def __init__(self, neuron_name, activation_level=0):
        self.neuron_name = neuron_name
        self.activation_level = activation_level
    def excite(self, amount):
        self.activation_level += amount
    def inhibit(self, amount):
        self.activation_level -= amount
        if self.activation_level < 0:
            self.activation_level = 0
            print(f"{self.neuron_name} reached inhibitory limit. Activation level set to 0.")
    def check_activation(self):
        print(f"{self.neuron_name}'s current activation level: {self.activation_level}")

neuron_a = Neuron("Neuron A", activation_level=20)
neuron_a.excite(30)      # 50
neuron_a.inhibit(70)     # −20 → set to 0, prints the limit message
neuron_a.check_activation()   # 0

class InhibitoryNeuron(Neuron):
    def inhibit(self, amount):
        super().inhibit(amount * 1.1)

b = InhibitoryNeuron("Inhibitory Neuron B", activation_level=50)
b.excite(20)             # 70
b.inhibit(30)            # inhibits by 33.0 → 37.0
b.check_activation()     # 37.0
```
The course solution also prints a message inside `excite` and `inhibit`; optional.
Key ideas: a default parameter (`activation_level=0`); the subclass inherits everything and overrides only `inhibit`; `super().inhibit(...)` reuses the parent's logic (including the floor at 0).
Common mistakes: overriding `inhibit` by copying all code (works, but misses the point of `super()`); `class InhibitoryNeuron(Neuron()):` (parentheses create an instance → error); activation becomes a float (37.0) because of `* 1.1`, which is fine.
Check question: "What does `super().inhibit(...)` do?"

## STEP 9 (voluntary) — List comprehensions

The loop keeps only the elements of `random_stuff` that are strings: `['banana', 'apple', 'hello']`.
One-line version:
```python
strings_only = [elem for elem in random_stuff if isinstance(elem, str)]
print(strings_only)   # ['banana', 'apple', 'hello']
```
`type(elem) == str` also works; `isinstance` is preferred (it also accepts subclasses).
Pattern: `[expression for item in iterable if condition]`.
Check question: "How would you get only the numbers (ints and floats) instead?" (`isinstance(elem, (int, float))` → [1, 3.14, 7].)
