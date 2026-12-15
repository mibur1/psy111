# PSY111: The general linear model — worked solutions for the tutor

Source exercise: the "General Linear Model" exercises of the psy111 book (`book/statistics/1_GLM/4_Exercises.ipynb`; course solution `book/solutions/6_GLM.ipynb`); theory in 6.1 Multiple linear regression, 6.2 Correlations, 6.3 Partial correlation.
All numbers below were recomputed from scikit-learn's diabetes data with pandas, statsmodels and pingouin. They are the ground truth. Small differences in the last decimal are fine.
Packages: locally `pip install scikit-learn seaborn pingouin` in the `psy111` environment; in Colab only `!pip install pingouin`.

Data: n = 442 diabetes patients; outcome `diabetes` (originally `target`) = disease progression one year after baseline (M = 152.1, SD = 77.1, range 25–346). Ten predictors: age, sex, bmi, bp (blood pressure), s1–s6 (blood serum measures: s1 total cholesterol, s2 LDL, s3 HDL, s4 total cholesterol/HDL, s5 log triglycerides, s6 blood sugar).
Important: every predictor is mean-centered and scaled so that its sum of squares is 1 (each value ≈ z-score / √442). So coefficients are large (hundreds), and "one unit" of a predictor is about 21 SDs: do not interpret raw coefficient sizes literally. Comparing coefficients *between* predictors is fine because all are on the same scale.

---

## STEP 1 — Load and prepare the data (Data preparation)

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import statsmodels.formula.api as smf
import pingouin as pg
from sklearn import datasets

diabetes = datasets.load_diabetes(as_frame=True)
diabetes_df = diabetes.frame
print(diabetes.DESCR)
diabetes_df.rename(columns={'target': 'diabetes'}, inplace=True)
print(diabetes_df.head())
```
Expected: 442 rows, 11 columns (10 predictors + `diabetes`). First row: diabetes = 151.0.
Common mistakes: `ModuleNotFoundError: No module named 'pingouin'` / `'sklearn'` → install (package name is `scikit-learn`, import name is `sklearn`); `diabetes_df.rename(columns={'target': 'diabetes'})` without `inplace=True` or reassignment → the column is still called `target` (and a later formula fails with `PatsyError: ... name 'diabetes' is not defined`); `rename({'target': 'diabetes'})` without `columns=` renames index labels, so nothing changes.
Check question: "Why don't the predictor values look like real ages or BMIs?" (They are centered and scaled.)

## STEP 2 — Fit a multiple regression (Exercise 1.1)

```python
model = smf.ols(formula='diabetes ~ bmi + bp + s5', data=diabetes_df)
results = model.fit()
print(results.summary())
```
Expected (N = 442): R² = 0.480, adjusted R² = 0.477, F(3, 438) = 134.8, p < .001.

| term | coef | SE | t | p |
|---|---|---|---|---|
| Intercept | 152.13 | 2.65 | 57.34 | <.001 |
| bmi | 603.08 | 64.68 | 9.32 | <.001 |
| bp | 262.27 | 62.96 | 4.17 | <.001 |
| s5 | 543.87 | 64.62 | 8.42 | <.001 |

Interpretation: the intercept (152.13) is the predicted progression for a patient at the mean of all three predictors (because predictors are centered), which equals the outcome mean. Each slope is the predicted change in progression per unit of that predictor *holding the other two constant*. Higher BMI, blood pressure and triglycerides (s5) all predict faster progression; bmi and s5 have the largest effects (same scale, so comparable).
Common mistakes: interpreting 603 as "per kg/m²" (units are scaled); forgetting `.fit()` (no `summary`); `data=diabetes` (the Bunch object instead of the DataFrame).
Check question: "Why is the intercept exactly the mean of the outcome here?"

## STEP 3 — Compare two models (Exercise 1.2)

Any second model is fine. The course solution:
```python
results2 = smf.ols('diabetes ~ sex + s1 + s6', data=diabetes_df).fit()
print(results2.summary())
```
Expected: R² = 0.156, adjusted R² = 0.150, F(3, 438) = 26.99, p < .001. Coefficients: sex −56.53 (SE 72.70, p = .437), s1 156.31 (SE 75.21, p = .038), s6 580.08 (SE 76.85, p < .001).
Comparison: model 1 explains 48 % of the variance in progression, model 2 only 15.6 %. Both have 3 predictors, so R² can be compared directly; model 1 fits much better. With different numbers of predictors, compare adjusted R² (R² always rises when predictors are added). Reference points: all 10 predictors give R² = 0.518 (adjusted 0.507), barely more than the 3-predictor model 1.
Simple-regression R² values (= r²) for orientation: bmi .344, s5 .320, bp .195, s4 .185, s6 .146, s3 .156, s1 .045, age .035, s2 .030, sex .002.
Common mistakes: concluding a predictor "has no effect" from p > .05 (not significant ≠ no effect); comparing models only by p-values.
Check question: "Why should you use adjusted R² when the two models have different numbers of predictors?"

## STEP 4 — Correlation matrix and heatmap (Exercise 2)

```python
correlation_matrix = diabetes_df.corr()
print(correlation_matrix.shape)        # (11, 11)

plt.figure(figsize=(8, 6))
sns.heatmap(correlation_matrix, annot=True, cmap="coolwarm", vmin=-1, vmax=1,
            square=True, linewidths=1)
plt.title('Correlation Matrix'); plt.tight_layout(); plt.show()
```
Shape (11, 11): one row and one column per variable (10 predictors + outcome); each cell is the correlation of a pair. It is symmetric with 1s on the diagonal.
Correlations with `diabetes` (Pearson): bmi .586 (highest), s5 .566, bp .441, s4 .430, s3 −.395 (the only clear negative one: HDL, "good" cholesterol), s6 .382, s1 .212, age .188, s2 .174, sex .043.
Answer: **bmi** shows the highest correlation with progression (r = .59).
Notes: `fmt=".2f"` makes annotations shorter (optional). Strong predictor–predictor correlations exist (s1–s2 r = .90), which matters for multiple regression (multicollinearity).
Common mistakes: `vmin`/`vmax` missing (the color scale then runs only over the observed range); `linewidth=1` also works; `annot=True` forgotten.
Check question: "Why is the diagonal of the matrix all 1s, and why is the matrix symmetric?"

## STEP 5 — Partial correlation (Exercise 3)

```python
partial_corr = pg.partial_corr(data=diabetes_df, x='bmi', y='diabetes', covar='age')
pearson_corr = diabetes_df['bmi'].corr(diabetes_df['diabetes'])
print(partial_corr)
print(pearson_corr)
```
Expected: partial r = .572, 95% CI [.51, .63], p < .001 (p ≈ 1.3e-39), n = 442; Pearson r = .586.
Interpretation: the BMI–progression correlation drops only slightly (.586 → .572) after controlling for age. Reject H0: BMI is related to progression independently of age. Age is at most a weak confounder here, because it correlates only weakly with BMI (r = .185) and with progression (r = .188).
Nuance: a partial correlation removes age's linear association from both BMI and progression. It does not prove causality, and other unmeasured variables could still confound.
Common mistakes: `covar=['age']` also works; `pg.partial_corr(diabetes_df, 'bmi', 'diabetes', 'age')` positional arguments also fine; confusing with semi-partial (`x_covar=` or `y_covar=`).
Check question: "Why did the correlation barely change after controlling for age?"

## STEP 6 (voluntary) — Build the DataFrame yourself

```python
dataset = datasets.load_diabetes()
X, y, names = dataset.data, dataset.target, dataset.feature_names
print(type(X), X.shape, type(y), y.shape, type(names))
# <class 'numpy.ndarray'> (442, 10)  <class 'numpy.ndarray'> (442,)  <class 'list'>

# Option 1: concatenate a DataFrame and a Series
df1 = pd.concat([pd.DataFrame(X, columns=names), pd.Series(y, name="diabetes")], axis=1)
# Option 2: add a column
df2 = pd.DataFrame(X, columns=names)
df2["diabetes"] = y
print(df2.head())     # same as the as_frame version after renaming
```
`dataset` is a scikit-learn `Bunch` (dictionary-like). Check with `df1.equals(diabetes_df)` → True.
Common mistake: `pd.concat([...])` without `axis=1` stacks rows (884 rows with NaN) instead of adding a column.
Check question: "What does `axis=1` do in `pd.concat`?"
