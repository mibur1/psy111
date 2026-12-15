# PSY111: Control flow — worked solutions for the tutor

Source exercise: the "Control flow" exercises of the psy111 book (`book/introduction/3_Control_flow/3_Exercises.ipynb`; course solution `book/solutions/3_Control_flow.ipynb`); theory in 3.1 Conditionals and 3.2 Loops.
All outputs below were produced by running the code. Plain Python, no packages needed.
The exercises ask for loops; built-ins such as `sum()`, `max()` or `Counter` are fine as a check afterwards, but encourage the loop version first.

---

## STEP 1 — Clean up conditionals (Exercise 1)

The given code has five separate `if` statements. Problems: `points > 15` prints "more than 10" (wrong threshold), `points > 10` repeats it, `points <= 5` prints "less than 10" (already covered by `< 10`), and separate `if`s can print several messages for one value (e.g. 20 prints "more than 10" twice; 3 prints "less than 10" twice).
Solution:
```python
points = 12
if points > 10:
    print("Points are more than 10.")
elif points == 10:
    print("Points are exactly 10.")
else:
    print("Points are less than 10.")
# Points are more than 10.
```
Any order of the three branches is fine as long as each value prints exactly one correct message (e.g. `if points < 10 ... elif points == 10 ... else`).
Key idea: in an if/elif/else chain only the first true branch runs, so the cases cannot overlap.
Common mistakes: `=` instead of `==` (`SyntaxError`); `else points < 10:` (`else` takes no condition); missing colon or indentation.
Check question: "With the original code, what would `points = 20` print, and why does the elif version avoid that?"

## STEP 2 — Sum and count with loops (Exercise 2)

```python
numbers = [10, 15, 8, 23, 42, 4, 16, 9, 7, 30]

total_sum = 0
for num in numbers:
    total_sum += num
print(total_sum)            # 164

total_sum = 0
for i, num in enumerate(numbers):
    if i != 3:
        total_sum += num
print(total_sum)            # 141  (the item at index 3 is 23)

even_count = 0
for num in numbers:
    if num % 2 == 0:
        even_count += 1
print(even_count)           # 6  (10, 8, 42, 4, 16, 30)
```
Alternatives for part 2: `for i in range(len(numbers)): if i != 3: total_sum += numbers[i]`, or `164 - numbers[3]` as a check.
Common mistakes: resetting `total_sum = 0` inside the loop (gives the last number); excluding the *value* 3 or the 3rd item (index 2, value 8 → 156) instead of index 3; forgetting to reset the sum before part 2 (→ 305); `num % 2 == 1` counts odd numbers (4).
Check question: "Why does the counter have to be set to 0 *before* the loop and not inside it?"

## STEP 3 — Reaction times (Exercise 3)

```python
reaction_times = [250, 320, 300, 450, 280, 310, 290, 510, 305, 330]
threshold = 300

total_time = 0
for time in reaction_times:
    total_time += time
average_time = total_time / len(reaction_times)
print(f"Average reaction time: {average_time} ms")      # 334.5 ms

fast_trials = 0
for time in reaction_times:
    if time < threshold:
        fast_trials += 1
print(f"Number of trials faster than {threshold} ms: {fast_trials}")   # 3  (250, 280, 290)
```
"Faster" = shorter time = `<`. Using `<=` gives 4 (includes the 300 ms trial); fine to discuss, but "faster than" is strict.
Common mistakes: `>` (counts slower trials: 6); dividing by a hard-coded 10 (works here but breaks for other data); integer division `//` (→ 334).
Check question: "Why is a *faster* trial one with a *smaller* number?"

## STEP 4 — Count spikes (Exercise 4)

```python
voltage_readings = [45, 52, 49, 55, 60, 48, 47, 53, 49, 50, 65]
threshold = 50
spike_count = 0
for voltage in voltage_readings:
    if voltage > threshold:
        spike_count += 1
print(f"Number of spikes: {spike_count}")   # 5  (52, 55, 60, 53, 65)
```
"Above the threshold" = `>`; `>=` gives 6 because of the reading of exactly 50.
Note for curious students: in real data one spike spans several samples, so you would count threshold *crossings* (below → above), not samples above. Here each reading is treated as one spike.
Check question: "What would change if you used `>=`, and which reading causes the difference?"

## STEP 5 — Emotional word count (Exercise 5)

```python
words = ["peaceful", "happy", "sad", "joy", "angry", "calm", "excited", "joyful", "miserable"]
positive_words = ["happy", "thankful", "joy", "calm", "excited", "joyful", "peaceful", "content"]
negative_words = ["sad", "depressed", "angry", "miserable", "anxious"]

positive_count = 0
negative_count = 0
for word in words:
    if word in positive_words:
        positive_count += 1
    elif word in negative_words:
        negative_count += 1
print(positive_count, negative_count)    # 6 3
```
Positive: peaceful, happy, joy, calm, excited, joyful. Negative: sad, angry, miserable.
`in` checks membership of the whole item: `"joy" in positive_words` is True; "joyful" matches only because "joyful" is itself in the list. Two separate `if`s also work here because no word is in both lists.
Common mistakes: looping over `positive_words` instead of `words`; `if word == positive_words` (compares a string with a list, always False).
Check question: "Would `elif` vs a second `if` change the result here? When would it matter?"

## STEP 6 — Three yeses in a row (Exercise 6)

```python
responses = ["no", "yes", "yes", "yes", "no", "no", "yes", "no"]
high_response = False
for i in range(len(responses) - 2):
    if responses[i] == "yes" and responses[i + 1] == "yes" and responses[i + 2] == "yes":
        high_response = True
        break
if high_response:
    print("High response period detected (three consecutive 'yes' responses).")
else:
    print("No high response period detected.")
# High response period detected ... (positions 1, 2, 3)
```
Why `len(responses) - 2`: the loop looks two positions ahead; stopping earlier prevents `IndexError: list index out of range`.
Alternative: a running counter of consecutive yeses that resets to 0 on "no" and triggers at 3; or `zip(responses, responses[1:], responses[2:])`.
Common mistakes: `range(len(responses))` → IndexError; checking only that there are 3 yeses in total (also 4 here, but not "in a row"); printing inside the loop for every position.
Check question: "Why does the loop run only to `len(responses) - 2`?"

## STEP 7 — Stroop task (Exercise 7)

```python
color_word_pairs = [("red", "BLUE"), ("green", "RED"), ("blue", "GREEN"), ("yellow", "BLUE")]
for pair in color_word_pairs:
    color, word = pair
    print(f"Say the color: {color}")
# Say the color: red / green / blue / yellow
```
Shorter: `for color, word in color_word_pairs:`. Indexing `pair[0]` also works.
Note: the first item of each tuple is the color (lowercase), the second is the written word (uppercase). Printing the word (BLUE, RED, ...) is the classic Stroop error.
Check question: "What does `color, word = pair` do?" (Tuple unpacking: assigns the first item to `color`, the second to `word`.)

## STEP 8 — Firing rates (Exercise 8)

```python
intervals = [100, 200, 150, 120, 180, 90]   # ms
firing_rates = []
for interval in intervals:
    firing_rates.append(1000 / interval)    # 1 / (interval / 1000 s) = Hz
total_rate = 0
for rate in firing_rates:
    total_rate += rate
average_firing_rate = total_rate / len(firing_rates)
print(firing_rates)   # [10.0, 5.0, 6.67, 8.33, 5.56, 11.11]
print(f"Average firing rate: {average_firing_rate:.2f} Hz")   # 7.78 Hz
```
Formula: rate (Hz) = 1 / (interval in seconds) = 1000 / interval in ms.
Nuance for curious students: the mean of the rates (7.78 Hz) is not the same as 1000 / mean interval (1000 / 140 = 7.14 Hz). The exercise asks for the mean of the individual rates.
Common mistakes: `1 / interval` (forgets ms → s, gives 0.01 etc.); `interval / 1000` (gives seconds, not Hz).
Check question: "What firing rate does an interval of 250 ms correspond to?" (4 Hz.)

## STEP 9 (voluntary) — Prime numbers

```python
numbers = [2, 3, 4, 5, 10, 11, 15, 17, 18, 23, 29, 30]
for num in numbers:
    if num > 1:
        is_prime = True
        for i in range(2, num):
            if num % i == 0:
                is_prime = False
                break
        print(f"{num} is {'prime' if is_prime else 'not prime'}.")
    else:
        print(f"{num} is not prime.")
```
Primes in the list: 2, 3, 5, 11, 17, 23, 29. Not prime: 4, 10, 15, 18, 30.
Faster check: `range(2, int(num ** 0.5) + 1)`. A `for ... else` construct also works.
Common mistakes: printing "prime" inside the inner loop at the first non-divisor (prints many lines, e.g. 15 is "prime" because 2 doesn't divide it); `range(1, num)` (every number is divisible by 1 → nothing is prime).
Check question: "Why does the inner loop start at 2 and not at 1?"

## STEP 10 (voluntary) — Normalize scores

```python
scores = [45, 55, 80, 90, 60, 70]
max_score = max(scores)
normalized_scores = []
for score in scores:
    normalized_scores.append(score / max_score)
print(normalized_scores)   # [0.5, 0.611, 0.889, 1.0, 0.667, 0.778]
```
List comprehension alternative: `[s / max(scores) for s in scores]`.
Note: this scales to "proportion of the best score"; the lowest score does not become 0. Min–max scaling `(s - min) / (max - min)` would give a true 0–1 range: [0.0, 0.222, 0.778, 1.0, 0.333, 0.556].
Check question: "Which score becomes 1.0, and why?"

## STEP 11 (voluntary) — Sleep patterns

```python
sleep_stages = [
    "Awake", "Light Sleep", "Light Sleep", "Deep Sleep", "Deep Sleep", "Deep Sleep",
    "REM", "REM", "Light Sleep", "Light Sleep", "Awake", "Deep Sleep",
    "Light Sleep", "Deep Sleep", "REM", "REM", "Deep Sleep", "Light Sleep",
    "Awake", "Light Sleep", "Deep Sleep", "Deep Sleep", "REM", "REM",
    "Light Sleep", "Light Sleep", "REM", "Light Sleep", "Awake", "Light Sleep",
    "Awake", "Awake"
]
# 1. Time per stage
counts = {}
for stage in sleep_stages:
    if stage in counts:
        counts[stage] += 1
    else:
        counts[stage] = 1
for stage, count in counts.items():
    print(f"{stage}: {count * 15} minutes")
# Awake: 90, Light Sleep: 165, Deep Sleep: 120, REM: 105 minutes  (32 intervals = 480 min)

# 2. Longest continuous deep sleep
max_deep, current = 0, 0
for stage in sleep_stages:
    if stage == "Deep Sleep":
        current += 15
        max_deep = max(max_deep, current)
    else:
        current = 0
print(max_deep)          # 45 minutes (positions 3–5)

# 3. REM at least 20%?
rem_share = counts["REM"] * 15 / (len(sleep_stages) * 15)
print(rem_share >= 0.20) # True: 105 / 480 = 21.9 %
```
Nuance: the solution divides by all 480 minutes, including time awake. Relative to time actually asleep (480 − 90 = 390 min) REM is 26.9 %; both give "yes".
Common mistakes: not resetting the deep-sleep counter on other stages (gives total deep sleep, 120); `counts[stage] += 1` without first creating the key (`KeyError`); `counts.get(stage, 0) + 1` is a nice alternative.
Check question: "Why must `current` be reset to 0 whenever the stage is not deep sleep?"
