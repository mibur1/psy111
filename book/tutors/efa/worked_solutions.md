# PSY111: Exploratory factor analysis — worked solutions for the tutor

Source exercise: the "Exploratory Factor Analysis" exercises of the psy111 book (`book/statistics/6_EFA/3_Exercises.ipynb`; course solution `book/solutions/11_EFA.ipynb`); theory in 11.1 Example and 11.2 Summary.
All numbers below were recomputed from scikit-learn's diabetes data with statsmodels 0.14 (`statsmodels.multivariate.factor.Factor`). They are the ground truth. Small differences in the last decimal are fine; other packages (e.g. factor_analyzer) give somewhat different loadings.

Data: 442 patients, six blood serum measures: s1 total cholesterol (tc), s2 LDL ("bad" cholesterol), s3 HDL ("good" cholesterol), s4 total cholesterol / HDL ratio (tch), s5 log triglycerides (ltg), s6 blood sugar (glu). Values are centered and scaled (as in the GLM session); scaling does not matter for factor analysis, which works on correlations.

---

## STEP 1 — Explore the serum measures (Exercise 1)

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
from sklearn import datasets
diabetes_data = datasets.load_diabetes(as_frame=True)
df = diabetes_data.data[['s1', 's2', 's3', 's4', 's5', 's6']]
print(diabetes_data.DESCR)
print(df.head())
sns.heatmap(df.corr(), cmap='coolwarm', annot=True, vmin=-1, vmax=1)
```
Correlations (rounded):

| | s1 | s2 | s3 | s4 | s5 | s6 |
|---|---|---|---|---|---|---|
| s1 | 1 | .90 | .05 | .54 | .52 | .33 |
| s2 | | 1 | −.20 | .66 | .32 | .29 |
| s3 | | | 1 | −.74 | −.40 | −.27 |
| s4 | | | | 1 | .62 | .42 |
| s5 | | | | | 1 | .46 |

Observations: s1 and s2 (total cholesterol and LDL) are almost redundant (r = .90); s3 (HDL) correlates strongly *negatively* with s4 (r = −.74), which makes sense because s4 = total cholesterol / HDL; s5 and s6 correlate moderately with the rest. So we can expect a cholesterol-amount factor and an HDL/ratio factor.
Note: s4 is computed from s1 and s3, so the items are not independent measurements, which can cause trouble in factor analysis (see Step 3).
Check question: "Why does s3 correlate negatively with s4?"

## STEP 2 — How many factors? (Exercise 2)

```python
from statsmodels.multivariate.factor import Factor
fa = Factor(df, n_factor=6, method="pa").fit()
ev = np.sort(np.linalg.eigvalsh(df.corr()))[::-1]
print(ev)
ax = sns.lineplot(x=range(1, len(ev) + 1), y=ev)
ax.set(xlabel="Factors", ylabel="Eigenvalue")
```
Eigenvalues of the correlation matrix: **3.28, 1.31, 0.80, 0.53, 0.08, 0.01**.
Kaiser criterion: keep factors with eigenvalue > 1 → **2 factors**. They explain (3.28 + 1.31) / 6 = 76 % of the total variance. The scree plot shows the elbow after factor 2 (or 3), consistent with 2.
The near-zero last eigenvalue (0.009) shows that the items are almost linearly dependent (s4 is a ratio of s1 and s3, and s1 ≈ s2).
Common mistakes: using `fa.eigenvals` from the 6-factor PA model (these are eigenvalues of the reduced correlation matrix, with communalities on the diagonal: smaller values; the course uses the plain correlation matrix); counting eigenvalues ≥ 1 including 0.80; `np.linalg.eigvalsh` returns ascending order, so sort descending.
Check question: "What does an eigenvalue of 3.28 mean in terms of the six items?" (That factor accounts for as much variance as about 3.3 of the 6 standardized items.)

## STEP 3 — Loadings and communalities (Exercise 3)

```python
fa2 = Factor(df, n_factor=2, method="pa").fit()
fa2.rotate('oblimin')
print(np.real_if_close(fa2.loadings))
print(1 - fa2.uniqueness)
```
Expected rotated loadings and communalities:

| item | F1 | F2 | communality |
|---|---|---|---|
| s1 total chol. | **1.26** | 0.01 | **1.57** |
| s2 LDL | **0.63** | −0.30 | 0.59 |
| s3 HDL | 0.29 | **0.85** | 0.67 |
| s4 chol/HDL | 0.18 | **−0.94** | **1.03** |
| s5 triglycerides | 0.23 | **−0.54** | 0.42 |
| s6 blood sugar | 0.16 | −0.40 | 0.23 |

Interpretation:
- F1 ≈ "cholesterol amount" (s1, s2). F2 ≈ "HDL vs. ratio/triglycerides": high HDL on one side, high cholesterol ratio, triglycerides and blood sugar on the other (a "good vs. bad lipid profile" dimension). The sign of a factor is arbitrary.
- **The communalities do not suggest a good model.** s1 (1.57) and s4 (1.03) are above 1: a communality is the share of an item's variance explained by the factors and must lie between 0 and 1. Values above 1 (negative uniqueness) are **Heywood cases**: an improper solution. Loadings above 1 (s1: 1.26) are a symptom of the same problem. Causes here: few items, nearly redundant items (s1/s2 r = .90), and s4 being computed from s1 and s3. s6 (0.23) and s5 (0.42) are poorly represented.
- Remedies: fewer factors, dropping problem items, another extraction method (e.g. ML), or rethinking the item set. Treat this solution as a demonstration of the workflow, not as a valid model. (The course solution notebook has a warning box about exactly this.)
For comparison: a 1-factor PA solution gives proper communalities (s1 .51, s2 .56, s3 .21, s4 .88, s5 .44, s6 .24).
Common mistakes: printing `fa2.uniqueness` and calling it communality (it is 1 − communality); forgetting `.rotate` (unrotated loadings are harder to interpret: s1 .999/.754, s3 −.45/.68); assuming an orthogonal solution (oblimin lets factors correlate).
Check question: "What does a communality of 1.57 for s1 tell you about this solution?"

## STEP 4 (voluntary) — Improve the fit

Lowest communalities: s6 (0.23) and s5 (0.42). Drop them and refit:
```python
df_small = df.drop(columns=['s5', 's6'])
fa3 = Factor(df_small, n_factor=2, method="pa").fit()
fa3.rotate('oblimin')
print(np.real_if_close(fa3.loadings))
print(1 - fa3.uniqueness)
```
Expected:

| item | F1 | F2 | communality |
|---|---|---|---|
| s1 | 1.04 | −0.11 | 1.05 |
| s2 | 0.86 | 0.16 | 0.83 |
| s3 | 0.16 | −0.99 | 0.93 |
| s4 | 0.45 | 0.75 | 0.91 |

Did it improve? The remaining items are now well represented (communalities .83–.93) and the structure is clearer (F1 = cholesterol amount: s1, s2; F2 = HDL vs. ratio: s3, s4). But s1 is still a Heywood case (1.05), so the solution is still improper. With 4 items, 2 factors are a lot (two items per factor), and s4 is a function of s1 and s3. An honest conclusion: the fit improved, but these serum measures are not a good item set for EFA.
Note: (sign flips of a whole factor between runs are normal and don't change the meaning.)
Check question: "Removing items raised the communalities. Is that automatically a better model? What do you lose?"
