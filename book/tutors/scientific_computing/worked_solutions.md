# PSY111: NumPy, pandas and matplotlib — worked solutions for the tutor

Source exercise: the "Scientific computing" exercises of the psy111 book (`book/introduction/5_Scientific_Comp/4_Exercises.ipynb`; course solution `book/solutions/5_Scientific_comp.ipynb`); theory in 5.1 NumPy, 5.2 Pandas, 5.3 Matplotlib.
Imports used throughout: `import numpy as np`, `import pandas as pd`, `from matplotlib import pyplot as plt` (and `import seaborn as sns` for the voluntary part).
Fixed numbers below were recomputed by running the code. Many exercises use random numbers: each student's values differ, so check the logic and shapes, not the values.

---

## STEP 1 — Create and explore arrays (Exercise 1)

```python
array = np.arange(0, 10)            # or np.arange(10)
print(array, array.shape)           # [0 1 2 3 4 5 6 7 8 9] (10,)

array_from_list = np.asarray([10, 20, 30, 40, 50])
print(array_from_list, type(array_from_list))   # [10 20 30 40 50] <class 'numpy.ndarray'>

reshaped = array.reshape(2, 5)      # or np.reshape(array, (2, 5))
print(reshaped, reshaped.shape)     # [[0 1 2 3 4] [5 6 7 8 9]] (2, 5)

zeros_3d = np.zeros((2, 2, 2))      # floats: 0.
manual = np.array([[[0, 0], [0, 0]], [[0, 0], [0, 0]]])   # voluntary: list of lists of lists (ints)
```
Notes: `np.arange(0, 10)` stops *before* 10. Shape `(10,)` means one dimension with 10 elements. A (2, 2, 2) array is like a cube of 8 values, or two 2×2 tables stacked (e.g. 2 participants × 2 conditions × 2 time points). In the printout the outer brackets are axis 0 (two blocks), then rows, then columns.
Common mistakes: `np.arange(0, 9)` (gives 0–8); `np.zeros(2, 2, 2)` (`TypeError`: the shape must be one tuple); `reshape(3, 4)` (`ValueError`: 10 elements can't fill 12 places).
Check question: "Why does `array.reshape(3, 3)` fail for this array?"

## STEP 2 — Random arrays and basic calculations (Exercise 2)

```python
random_array = np.random.randint(1, 100, (3, 4))   # 1 up to 99 (high is exclusive)
print(random_array.sum())                          # random; between 12 and 1188

a = np.array([5, 10, 15, 20])
a_plus_5 = a + 5            # [10 15 20 25]
print(a_plus_5 * 2)         # [20 30 40 50]

lin = np.linspace(0, 10, 21)          # 0, 0.5, 1.0, ..., 10.0
print(np.mean(lin), np.median(lin), np.std(lin))   # 5.0 5.0 3.0276503540974917
```
Notes: `randint`'s upper bound is exclusive, so "between 1 and 100" strictly needs `randint(1, 101, ...)`; both versions are accepted. Arithmetic on arrays is element-wise ("vectorized"), no loop needed; with a list, `[5, 10] * 2` would repeat the list instead.
`np.std` uses the population SD (ddof=0) = 3.028; `np.std(lin, ddof=1)` (sample SD, like pandas' `.std()`) = 3.102. Both are fine if the student knows which one they used.
Common mistakes: `np.random.randint(1, 100, 3, 4)` (`TypeError`; size must be a tuple); `np.linspace(0, 10, 0.5)` (the third argument is the number of points, not the step).
Check question: "What happens if you multiply a NumPy array by 2, and what happens if you multiply a Python list by 2?"

## STEP 3 — Indexing and slicing (Exercise 3)

```python
my_array = np.random.randint(10, 50, (4, 4))
element = my_array[1, 2]          # second row, third column (0-based)
sliced = my_array[:2, -2:]        # first two rows, last two columns → shape (2, 2)

array_1d = np.random.randint(0, 100, 10)
greater_50 = array_1d[array_1d > 50]
print(array_1d, greater_50)
```
Notes: `array_1d > 50` is a boolean mask (True/False per element); indexing with it keeps the True positions. Values are random, so check that every value in the result is > 50 and none is missing. `my_array[1][2]` also works.
Common mistakes: `my_array[2, 3]` (third row, fourth column; off by one); `my_array[:2, 2:]` (works for 4 columns, but `-2:` is the general "last two"); `array_1d > 50` alone (prints the mask, not the values).
Check question: "What does `array_1d > 50` return on its own?"

## STEP 4 — Your first DataFrame (Exercise 4)

```python
data = {"Name": ["Alice", "Bob", "Charlie", "David", "Eve"],
        "Age": [25, 32, 29, 35, 22],
        "City": ["New York", "Los Angeles", "Chicago", "Houston", "Phoenix"]}
df = pd.DataFrame(data)
print(df.head(2))
filtered_df = df[df["Age"] <= 30]          # "filter out" rows with Age > 30
print(filtered_df["Age"].mean())           # 25.33 with these example data
```
Students make up their own people, so their mean differs; check the code. "Filter out rows where Age > 30" means *remove* them, i.e. keep `Age <= 30`. Keeping `> 30` instead is the most common misreading (with the example data: 33.5).
Common mistakes: lists of unequal length (`ValueError: All arrays must be of the same length`); `df["Age" <= 30]` (brackets in the wrong place); `df[df.Age <= 30].mean()` (tries to average text columns: error or warning; select the column first).
Check question: "Does 'filter out' mean keep or remove those rows?"

## STEP 5 — Real data: the Yeatman dataset (Exercise 5)

```python
df = pd.read_csv('https://yeatmanlab.github.io/AFQBrowser-demo/data/subjects.csv')
print(df.head())
df['Age < 30'] = df['Age'] < 30
young, old = df[df['Age < 30']], df[~df['Age < 30']]
print(young['Age'].mean(), young['IQ'].mean())     # 13.67  121.78
print(old['Age'].mean(), old['IQ'].mean())         # 39.13  124.33
```
Data facts: 77 participants, 8 columns (`Unnamed: 0` is a leftover index column; `subjectID`, `Age`, `Gender`, `Handedness`, `IQ`, `IQ_Matrix`, `IQ_Vocab`). Missing: IQ 14, Handedness 11, Gender 1.
Groups: younger than 30: n = 61 (IQ available for 54); 30 or older: n = 16 (IQ for 9).
Interpretation: the "young" group is mostly children/teenagers (mean age 13.7); mean IQ is similar in both groups (121.8 vs 124.3); with only 9 IQ values in the older group the difference is not meaningful. pandas `.mean()` skips NaN automatically.
`~` means "not" for a boolean column. `df.groupby('Age < 30')[['Age', 'IQ']].mean()` gives both groups at once.
Common mistakes: `df[not df['Age < 30']]` (`ValueError`: use `~`); `df['Age' < 30]` (`TypeError`); naming the column without the exact string `'Age < 30'`.
Check question: "Why can the mean IQ be computed even though some IQ values are missing, and how many values does each mean actually use?"

## STEP 6 — Line colors (Exercise 6)

```python
ax.plot(trials, first_block,  marker='o', linestyle='--', label="First block",  color='dodgerblue')
ax.plot(trials, middle_block, marker='v', linestyle='--', label="Middle block", color='seagreen')
ax.plot(trials, last_block,   marker='^', linestyle='--', label="Last block",   color='firebrick')
```
Any named colors (or hex codes like `'#1f77b4'`) are fine. Good practice: colors that are easy to tell apart, and a legend.
Content: in Harlow's experiment, later blocks start at 50 % (chance) and rise faster: the animals "learned to learn".
Common mistakes: misspelled color name (`ValueError: ... is not a valid value for color`); `colour=` (`AttributeError`/unexpected keyword).
Check question: "What does the plot tell you about learning across the three blocks?"

## STEP 7 — Reaction time bar plot (Exercise 7)

```python
conditions = ['No Distraction', 'Low Distraction', 'High Distraction']
reaction_times = [250, 300, 400]
fig, ax = plt.subplots()
ax.bar(conditions, reaction_times, color=['skyblue', 'orange', 'red'])
ax.set(xlabel='Condition', ylabel='Reaction Time (ms)', title='Reaction Times Experiment')
plt.show()
```
`plt.bar(...)`, `plt.xlabel(...)` etc. also work. The y-axis label should include the unit (ms).
Common mistakes: one color string for all bars; `ax.title('...')` (`TypeError`; it's `ax.set_title`); `plt.plot` (draws a line, not bars).
Check question: "Why should the y-axis label include the unit?"

## STEP 8 — EEG signal processing (Exercise 8)

```python
time = np.linspace(0, 1, 250)
eeg_signal = np.sin(2 * np.pi * 10 * time)        # 10 Hz sine, amplitude 1

fig, axs = plt.subplots(3, 1, figsize=(8, 7))
axs[0].plot(time, eeg_signal, label='Original EEG Signal')

noise = np.random.normal(0, 0.5, eeg_signal.shape)
noisy = eeg_signal + noise
axs[1].plot(time, noisy, label='Noisy', color='orange')
axs[1].plot(time, eeg_signal, label='Original', linestyle='--', alpha=0.7)

filtered = np.clip(noisy, -1, 1)
axs[2].plot(time, filtered, label='Clipped', color='green')
axs[2].plot(time, noisy, label='Noisy', linestyle='--', alpha=0.7)

for ax in axs:
    ax.set_xlabel('Time (s)'); ax.set_ylabel('Amplitude'); ax.legend()
plt.tight_layout(); plt.show()
```
What to see: 10 full cycles in 1 s; noise makes the curve jagged; clipping cuts everything above 1 and below −1 (flat tops), but the noise *inside* [−1, 1] stays. So clipping is not a real filter; a real EEG pipeline would use a band-pass filter. Good discussion point.
Note: `np.linspace(0, 1, 250)` has a spacing of 1/249 s, not exactly 1/250; irrelevant here.
Common mistakes: `plt.subplots(1, 3)` (side by side instead of stacked); `np.random.normal(0, 0.5)` without a size (adds one single number to all samples); forgetting `ax.legend()` on each subplot.
Check question: "Does clipping remove the noise? What does it actually do?"

## STEP 9 — Plot a brain image (Exercise 9)

```python
from nilearn import datasets
import nibabel as nib
adhd = datasets.fetch_adhd(n_subjects=1)
fmri_data = nib.load(adhd.func[0]).get_fdata()     # (61, 73, 61, 176): x, y, z, time
averaged = np.mean(fmri_data, axis=3)              # (61, 73, 61)

fig, ax = plt.subplots(1, 3)
ax[0].imshow(averaged[:, :, averaged.shape[2] // 2]); ax[0].set_title('Horizontal (axial)')
ax[1].imshow(averaged[:, averaged.shape[1] // 2, :]); ax[1].set_title('Coronal')
ax[2].imshow(averaged[averaged.shape[0] // 2, :, :]); ax[2].set_title('Sagittal')
for a in ax: a.axis('off')
plt.tight_layout(); plt.show()
```
Axes: fixing the last index (z) gives a horizontal slice; fixing y gives a coronal slice; fixing x gives a sagittal slice. The images appear rotated/flipped because `imshow` puts the first array axis on the vertical; `.T` and `origin='lower'` fix the orientation (optional). `cmap='gray'` looks more like a scan.
Colab: run `!pip install nilearn nibabel` first. The download takes a while the first time.
Common mistakes: `ModuleNotFoundError: nilearn`; averaging over `axis=0` (averages over x, gives a (73, 61, 176) array); passing a 3D array to `imshow` (`TypeError: Invalid shape`).
Check question: "Which index do you fix to get a sagittal slice, and why?"

## STEP 10 (voluntary) — More NumPy indexing

```python
matrix = np.random.randint(10, 99, size=(10, 10))      # 10..98
max_index = np.where(matrix == matrix.max())
matrix[max_index] = 0          # if the maximum occurs twice, all copies become 0
row_sums = matrix.sum(axis=1)  # one sum per row (10 values)
col_sums = matrix.sum(axis=0)  # one sum per column
```
Random values; check that the max became 0 and that `axis=1` = across columns = per row. Alternative: `np.unravel_index(matrix.argmax(), matrix.shape)` (finds only the first maximum).
Check question: "Does `axis=0` give the sums of the rows or of the columns?"

## STEP 11 (voluntary) — Cumulative sales

```python
df = pd.DataFrame({'Product': ['A', 'A', 'B', 'B', 'A', 'B'],
                   'Sales': [100, 150, 200, 50, 300, 400],
                   'Date': pd.date_range(start='2023-01-01', periods=6, freq='D')})
df['Cumulative_Sale'] = df.groupby('Product')['Sales'].cumsum()
# A: 100, 250, 550   B: 200, 250, 650
for product in df['Product'].unique():
    d = df[df['Product'] == product]
    plt.plot(d['Date'], d['Cumulative_Sale'], marker='o', label=f'Product {product}')
plt.legend(); plt.xticks(rotation=45); plt.show()
```
Common mistake: `df['Sales'].cumsum()` without groupby → 100, 250, 450, 500, 800, 1200 (one running total over both products).
Check question: "Why do you need `groupby` here?"

## STEP 12 (voluntary) — A 3×3 grid of plots

```python
fig, axes = plt.subplots(3, 3, figsize=(10, 10))
functions = [np.sin, np.cos, np.tan, np.exp, np.log, np.sqrt, np.abs, np.square, np.sinh]
x = np.linspace(0.1, 10, 100)      # starts at 0.1 so log works
for ax, func in zip(axes.flat, functions):
    ax.plot(x, func(x))
    ax.set(xlabel='x', ylabel='y', title=f'{func.__name__}(x)')
plt.tight_layout(); plt.show()
```
`axes` is a 3×3 array of subplots; `axes.flat` goes through them one by one. Starting x at 0 makes `np.log` warn (log(0) = −inf). `tan` shows spikes at its asymptotes.
Check question: "Why does x start at 0.1 instead of 0?"

## STEP 13 (voluntary) — Seaborn bar plot with error bars

```python
import seaborn as sns
conditions = ['No Distraction', 'Low Distraction', 'High Distraction']
reaction_times = [[240, 250, 260, 255], [290, 300, 310, 295], [390, 400, 410, 405]]
rows = [{"Condition": c, "Reaction Time (ms)": t} for c, ts in zip(conditions, reaction_times) for t in ts]
df = pd.DataFrame(rows)          # long format: 12 rows, 2 columns
sns.barplot(data=df, x="Condition", y="Reaction Time (ms)", errorbar="sd", palette="pastel", hue="Condition")
plt.title('Reaction Times by Condition'); plt.show()
```
Means: 251.25, 298.75, 401.25 ms; SDs (ddof=1): 8.54, 8.54, 8.54.
Notes: `errorbar="sd"` (seaborn ≥ 0.12; older versions used `ci="sd"`). Using `palette` without `hue` gives a FutureWarning in recent seaborn, hence `hue="Condition"` (add `legend=False` to hide the legend).
Check question: "What is 'long format', and why does seaborn want it?"

## STEP 14 (voluntary) — Penguin flipper lengths

```python
import seaborn as sns
df = sns.load_dataset("penguins").dropna()      # 333 rows (the course solution drops NaN only in the plotted columns: 342 rows)
sns.set_theme(style="whitegrid")
plt.figure(figsize=(10, 6))
sns.violinplot(data=df, x="species", y="flipper_length_mm", inner=None, color="lightgray")
sns.stripplot(data=df, x="species", y="flipper_length_mm", hue="island", palette="Set2",
              jitter=True, size=8, edgecolor="black", linewidth=0.5, alpha=0.8)
plt.title("Flipper lengths across penguin species")
plt.xlabel("Penguin Species"); plt.ylabel("Flipper Length (mm)")
plt.legend(title="Island", loc="upper left"); plt.show()
```
Answers (342 penguins with flipper length): **Biscoe** has the longest flippers (mean 209.7 mm, max 231 mm), because the Gentoo penguins, the species with the longest flippers (mean 217.2 mm), live only there.
Who lives where: Adelie on all three islands (Biscoe 44, Dream 56, Torgersen 51); Chinstrap only on Dream (68); Gentoo only on Biscoe (123). Island means: Dream 193.1, Torgersen 191.2 mm.
Nuance: the island difference is mostly a species difference (Adelie flippers are similar on all three islands, 189–191 mm).
Check question: "Is Biscoe's longer mean flipper length an island effect or a species effect? How can you tell from the plot?"
