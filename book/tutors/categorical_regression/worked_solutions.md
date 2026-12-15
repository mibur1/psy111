# PSY111: Categorical predictors — worked solutions for the tutor

Source exercise: the "Categorical Regression" exercises of the psy111 book (`book/statistics/2_Categorical_Reg/4_Exercises.ipynb`; course solution `book/solutions/7_Categorical_reg.ipynb`); theory in 7.1 Dummy coding, 7.2 Effects coding, 7.3 Contrast coding.
All numbers below were recomputed from the UCI Cleveland Heart Disease data (`fetch_ucirepo(id=45)`) with pandas + statsmodels. They are the ground truth. Small differences in the last decimal are fine.

Research question: **Does age differ between the four types of chest pain?**
Variables: `age` (years, outcome), `cp` = chest pain type: 1 typical angina, 2 atypical angina, 3 non-anginal pain, 4 asymptomatic. `num` = diagnosis: 0 no heart disease, 1–4 heart disease of increasing severity.
Note on the exercise text: Exercise 3 says "cp as the outcome and age as the predictor", but the model fitted (and intended) is **age ~ cp**: age is the outcome, chest pain type the categorical predictor. If a student is confused by this, explain the intended model.

Group sizes and mean age: cp 1: n = 23, M = 55.87 (SD 10.03); cp 2: n = 50, M = 51.36 (9.51); cp 3: n = 86, M = 53.70 (9.32); cp 4: n = 144, M = 55.72 (8.29). Overall mean age 54.44 (N = 303). Unweighted mean of the four group means: 54.16.

---

## STEP 1 — Load the heart disease data (Exercise 1)

```python
# In Colab: !pip install ucimlrepo
import pandas as pd
from ucimlrepo import fetch_ucirepo
heart_disease = fetch_ucirepo(id=45)
X = heart_disease.data.features
y = heart_disease.data.targets
df = pd.concat([X, y], axis=1)
print(df.describe())
print(df.head())
```
Expected: 303 patients, 14 columns (13 features + `num`). Missing values: `ca` 4, `thal` 2 (not used today). Mean age 54.4 (SD 9.0, range 29–77); 68 % male (`sex` = 1). Diagnosis counts: num 0: 164, 1: 55, 2: 36, 3: 35, 4: 13.
Note: the exercise text says "along the first axis"; `axis=1` means side by side (columns). That is what is needed.
Common mistakes: `ModuleNotFoundError: ucimlrepo` → install; `pd.concat([X, y])` without `axis=1` → 606 rows with NaNs; printing `heart_disease.metadata` (long, not needed).
Check question: "Is `cp` a number you can do arithmetic with, or a label for a category?"

## STEP 2 — Boxplot of age by chest pain (Exercise 2)

```python
import seaborn as sns
import matplotlib.pyplot as plt
plt.figure(figsize=(10, 6))
sns.boxplot(data=df, x="cp", y="age", hue="num")
plt.title('Age Distribution by Chest Pain Type')
plt.xlabel('Chest Pain Type (cp)')
plt.ylabel('Age')
plt.show()
```
What to see: 4 groups of 5 boxes (num 0–4); the medians differ only modestly between chest pain types (overall group means 51–56 years); patients with heart disease (num ≥ 1) tend to be somewhat older than those without (num 0) in most chest pain groups. Some boxes are based on very few patients (e.g. typical angina with num 4, or none for cp 1 & num 3 / cp 2 & num 4), so their shape means little.
Common mistakes: `x="age", y="cp"` (horizontal, hard to read); forgetting `hue`; using `plt.title` before `sns.boxplot` in a new figure (fine either way within one cell).
Check question: "Why should you be careful interpreting the boxes for typical angina?" (Only 23 patients, split over 5 diagnosis levels.)

## STEP 3 — Dummy coding (Exercise 3)

```python
import statsmodels.formula.api as smf
df['cp'] = df['cp'].astype('category')
results = smf.ols('age ~ C(cp, Treatment(reference=1))', data=df).fit()
print(results.summary())
```
`C(cp)` alone gives the same result, because level 1 is the default reference.
Expected (N = 303): R² = 0.033, adjusted R² = 0.023, F(3, 299) = 3.36, p = .019.

| term | coef | SE | t | p |
|---|---|---|---|---|
| Intercept | 55.87 | 1.86 | 29.99 | <.001 |
| T.2 (atypical angina) | −4.51 | 2.25 | −2.00 | .046 |
| T.3 (non-anginal pain) | −2.17 | 2.10 | −1.04 | .301 |
| T.4 (asymptomatic) | −0.15 | 2.01 | −0.07 | .942 |

Interpretation:
- Intercept = mean age of the reference group (typical angina): 55.87 years.
- Each dummy coefficient = difference in mean age between that group and typical angina: atypical angina patients are 4.51 years younger on average (p = .046, just significant); non-anginal pain 2.17 years younger (n.s.); asymptomatic 0.15 years younger (n.s.). Check: 55.87 − 4.51 = 51.36 = mean of group 2.
- Overall: chest pain type explains only 3.3 % of the variance in age. The F-test is significant (p = .019), so the four group means are not all equal, but the effect is small; age is mostly unrelated to chest pain type. The one significant comparison has p just below .05, with several comparisons made.
- The reference group is small (n = 23), so all comparisons against it have large SEs.
Common mistakes: forgetting `C()` / not making cp categorical → one slope for cp as if it were a number (b = 0.98 years per "unit" of chest pain type, meaningless); `Treatment(reference='1')` with a string when the categories are integers (`KeyError` or wrong level); reading the intercept as the overall mean.
Check question: "What does the intercept of 55.87 represent here?"

## STEP 4 — Weighted effects coding (Exercise 4)

Idea: each coefficient = group mean − **sample (grand) mean** (54.44), and the intercept = the sample mean. The reference group (typical angina, cp = 1) gets no coefficient; its row in the contrast matrix is −(n₂, n₃, n₄)/n₁ so that the weighted codes sum to zero.
Correct code:
```python
import numpy as np
import statsmodels.api as sm
levels = df['cp'].cat.categories.tolist()          # [1, 2, 3, 4]
counts = df['cp'].value_counts(sort=False).values  # [23, 50, 86, 144]

contrast_matrix = {
    1: -counts[1:] / counts[0],   # reference: [-2.174, -3.739, -6.261]
    2: np.array([1, 0, 0]),
    3: np.array([0, 1, 0]),
    4: np.array([0, 0, 1]),
}
X = sm.add_constant(np.array([contrast_matrix[c] for c in df['cp']]))
results = sm.OLS(df['age'], X).fit()
print(results.summary())
```
Expected: R² = 0.033, F(3, 299) = 3.36, p = .019 (identical to dummy coding: same model, different coding).

| term | coef | SE | p | meaning |
|---|---|---|---|---|
| const | 54.44 | 0.51 | <.001 | sample mean age |
| x1 (atypical angina) | −3.08 | 1.16 | .008 | 51.36 − 54.44 |
| x2 (non-anginal pain) | −0.74 | 0.82 | .364 | 53.70 − 54.44 |
| x3 (asymptomatic) | +1.28 | 0.54 | .018 | 55.72 − 54.44 |

(The reference group's deviation, 55.87 − 54.44 = +1.43, is not estimated directly.)
**Known issue in the course solution notebook:** it uses `-counts[:-1] / counts[-1]` for the reference row (weights of groups 1–3 divided by n of group 4), which mixes up the groups. That gives const 55.13, x1 −3.77, x2 −1.43, x3 +0.60, which are not group-mean deviations. If a student reproduces those numbers, explain the fix above; do not call the correct numbers wrong.
Comparison with dummy coding:
- Dummy: compared with one small group (typical angina, n = 23): large SEs, and the answer depends on which group is the reference.
- Weighted effects: compared with the sample mean, weighted by group size: large groups pull the grand mean towards themselves. Atypical angina patients are 3.1 years younger than the average patient (p = .008); asymptomatic patients 1.3 years older (p = .018), a small but reliable deviation because that group is large (n = 144).
- Unweighted effects coding (`C(cp, Sum)`) compares with the unweighted mean of group means (54.16) instead: useful when group sizes are arbitrary (experiments), while weighted is better when group sizes reflect the population (observational data like this).
Check question: "Why do R² and the F-test stay the same, while the coefficients change?"

## STEP 5 (voluntary) — Contrast and design matrix

```python
from patsy.contrasts import Treatment
levels = df['cp'].cat.categories.tolist()               # [1, 2, 3, 4]
contrast = Treatment(reference=1)                       # reference = the level value 1 (typical angina)
contrast_matrix = contrast.code_without_intercept(levels)
print(contrast_matrix.matrix)
# [[0. 0. 0.]   cp 1 (reference)
#  [1. 0. 0.]   cp 2
#  [0. 1. 0.]   cp 3
#  [0. 0. 1.]]  cp 4
cp_mapping = {level: idx for idx, level in enumerate(levels)}
X = sm.add_constant(np.array([contrast_matrix.matrix[cp_mapping[c]] for c in df['cp']]))
print(X.shape)       # (303, 4): intercept + 3 dummies, one row per patient
```
Building the 4×3 matrix by hand with `np.array` is equally fine. The design matrix has one row per patient: the first patient (cp = 1) is [1, 0, 0, 0]; the second (cp = 4) is [1, 0, 0, 1]. Fitting `sm.OLS(df['age'], X)` reproduces the Exercise 3 coefficients.
Note: the comment in the course solution says "reference level to atypical angina"; it is typical angina (level 1).
Check question: "Why does the contrast matrix have 3 columns for 4 groups?"

## STEP 6 (voluntary) — Your own contrasts

Open task; no single answer. Two sensible examples:
1. Typical angina vs. all other chest pain types, then atypical vs. the remaining two, then non-anginal vs. asymptomatic (Helmert-like, reversed). Or patsy's built-in `C(cp, Helmert)`: each level vs. the mean of the previous levels. Results: intercept 54.16 (unweighted mean of group means), H.2 −2.26 (atypical vs. typical: half the difference 51.36 − 55.87), H.3 0.03, H.4 0.52.
2. A custom contrast "angina (types 1 and 2) vs. no angina (types 3 and 4)": e.g. codes [0.5, 0.5, −0.5, −0.5] in one column, plus two orthogonal contrasts ([1, −1, 0, 0], [0, 0, 1, −1]).
Check that the student's contrasts: have k − 1 = 3 columns; are interpretable (each column answers a question); and, if they claim orthogonality, that the columns' products sum to zero. R² stays 0.033 whatever the full-rank coding.
Check question: "What question does each column of your contrast matrix answer?"
