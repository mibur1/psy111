# PSY111: Step functions and splines — worked solutions for the tutor

Source exercise: the "Spline Regression" exercises of the psy111 book (`book/statistics/9_Spline_Reg/3_Exercises.ipynb`; course solution `book/solutions/14_Splines.ipynb`); theory in 14.1 Stepwise functions and 14.2 Regression splines.
All numbers below were recomputed from the ISLP `Wage` data with patsy + statsmodels. They are the ground truth. Small differences in the last decimal are fine.

Data: 3000 male workers in the US Mid-Atlantic region; `age` 18–80; `wage` in thousands of dollars (M = 111.7, SD = 41.7, range 20.1–318.3; right-skewed, with a separate cluster of very high earners above ~250).
Mean wage by age bin: <30: 86.73 (n = 448); 30–39: 112.10 (768); 40–49: 119.03 (933); 50–59: 117.30 (641); 60–69: 117.53 (175); 70+: 95.95 (35).
Shape: wage rises steeply until about 40, is flat from about 40 to 60, and drops after 65–70 (few data there).

---

## STEP 1 — Load the wage data (Setup)

```python
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import patsy
import statsmodels.api as sm
from ISLP import load_data          # Colab: !pip install ISLP
df = load_data('Wage')
print(df.head())
sns.scatterplot(data=df, x="age", y="wage", alpha=0.4)
```
Expected: 3000 rows, 11 columns (year, age, maritl, race, education, region, jobclass, health, health_ins, logwage, wage).
Description: a non-linear (inverted-U) relationship, large spread at every age, and a band of very high wages; a straight line would miss the rise-and-fall.
Check question: "Why would a straight line be a poor model here?"

## STEP 2 — Step function with custom cut points (Exercise 1)

```python
transformed_age = patsy.dmatrix("bs(age, knots=(30,40,50,60,70), degree=0)",
                                data={"age": df['age']}, return_type='dataframe')
model_fit = sm.OLS(df['wage'], transformed_age).fit()
print(model_fit.summary())

xp = np.linspace(df['age'].min(), df['age'].max(), 100)
xp_trans = patsy.dmatrix("bs(xp, knots=(30,40,50,60,70), degree=0)",
                         data={"xp": xp}, return_type='dataframe')
plt.figure(figsize=(10, 6))
sns.scatterplot(data=df, x="age", y="wage", alpha=0.4)
plt.plot(xp, model_fit.predict(xp_trans), color='red')
```
Five cut points → 6 bins: <30, 30–39, 40–49, 50–59, 60–69, ≥70.
Expected: R² = 0.070, adjusted R² = 0.068, F(5, 2994) = 44.90, p < .001; AIC = 30695.

| term | coef | SE | p | meaning |
|---|---|---|---|---|
| Intercept | 86.73 | 1.90 | <.001 | mean wage of under-30s |
| [0] 30–39 | 25.37 | 2.40 | <.001 | +25.4 vs. under-30 → 112.1 |
| [1] 40–49 | 32.30 | 2.32 | <.001 | → 119.0 |
| [2] 50–59 | 30.57 | 2.48 | <.001 | → 117.3 |
| [3] 60–69 | 30.80 | 3.59 | <.001 | → 117.5 |
| [4] ≥70 | 9.22 | 7.07 | .192 | → 96.0 (n.s.: only 35 people) |

Interpretation: the reference bin is the first one (under 30); each coefficient is the difference in mean wage between that bin and the under-30s; intercept + coefficient = the bin's mean. Wages jump after 30, plateau from 40 to 70, and drop after 70. Age explains only 7 % of wage variance (education, job etc. matter more).
The plot shows flat red segments with jumps at the cut points.
Common mistakes: forgetting `data={"age": ...}` (patsy then looks for a variable `age` in the workspace); building `xp_trans` with different knots than the model (predictions then don't match); expecting a coefficient for every bin (the first bin is absorbed into the intercept).
Check question: "What is the predicted wage of a 45-year-old, and how do you get it from the coefficients?" (86.73 + 32.30 = 119.03.)

## STEP 3 — Quadratic and cubic splines (Exercise 2)

```python
for degree in (2, 3):
    formula = f"bs(age, knots=(30,50,70), degree={degree})"
    X = patsy.dmatrix(formula, data={"age": df['age']}, return_type='dataframe')
    fit = sm.OLS(df['wage'], X).fit()
    print(fit.summary())
    xp_trans = patsy.dmatrix(formula.replace("age", "xp"), data={"xp": xp}, return_type='dataframe')
    plt.figure(figsize=(10, 6))
    sns.scatterplot(data=df, x="age", y="wage", alpha=0.4)
    plt.plot(xp, fit.predict(xp_trans), color='red')
    plt.title(f"Spline of degree {degree}")
```
Expected:
- Degree 2: 6 parameters (intercept + 5 basis functions); R² = 0.086, adjusted R² = 0.084, F(5, 2994) = 56.07; AIC = 30643, BIC = 30679.
- Degree 3: 7 parameters; R² = 0.087, adjusted R² = 0.086, F(6, 2993) = 47.77; AIC = 30639, BIC = 30682.
Comparison: both curves look almost the same: rise to ~40, plateau, decline after ~65; the cubic is slightly smoother and bends a bit more at the edges, where data are sparse. The cubic adds 0.002 to R², lowers AIC by 4 but raises BIC by 2. So **no meaningful improvement**: the third-order term adds almost nothing. Prefer the simpler quadratic, or call them equivalent. (The two models are not strictly nested, so a classic F-test of "the third-order term" is not appropriate; compare with AIC/BIC/adjusted R² and the plots.) Both splines fit better than the step function (R² .086 vs .070) with the same or one more parameter.
Basis coefficients (e.g. degree 2: 37.48, 69.67, 63.20, 50.15, 30.94) are weights of B-spline basis functions, not slopes. Do not interpret them one by one; look at the curve. (The course solution's plot titles still say "stepwise fit (zero-order)": a leftover, not a mistake by the student.)
Common mistakes: using `degree=2` but forgetting to change the knots to (30, 50, 70); trying to read a basis coefficient as "the effect of age".
Check question: "Why should you judge a spline by its plotted curve rather than by its coefficients?"

## STEP 4 (voluntary) — Choose the best model

```python
formulas = [f"bs(age, knots=(20,40,60,80), degree={d})" for d in range(4)]
for d, formula in enumerate(formulas):
    X = patsy.dmatrix(formula, data={"age": df['age']}, return_type='dataframe')
    print(f"degree {d}: AIC = {sm.OLS(df['wage'], X).fit().aic:.1f}")
```
Expected with the course's knots (20, 40, 60, 80): degree 0: 30780.4; degree 1: 30647.8; degree 2: **30638.8** (lowest); degree 3: 30642.6. → choose the **quadratic spline**.
For the knots (30, 50, 70) of Exercise 2: degree 2 30643.2, degree 3 30639.4 (cubic slightly lower). Any knots are fine; check that the student compares models on the *same* data and picks the lowest AIC.
Lower AIC = better trade-off between fit and number of parameters (AIC = −2·log-likelihood + 2·k). Differences under ~2 are negligible.
Note: a knot at 80 equals the maximum age (only 4 people are 80; 25 are under 20), so those knots are not ideal; a good discussion point.
Check question: "Why don't we simply pick the model with the highest R²?"

## STEP 5 (voluntary) — Dynamic plotting

```python
cut_points = (30, 50, 70)
degree = 2
formula = f"bs(age, knots={cut_points}, degree={degree})"
X = patsy.dmatrix(formula, data={"age": df['age']}, return_type='dataframe')
fit = sm.OLS(df['wage'], X).fit()

xp = np.linspace(df['age'].min(), df['age'].max(), 100)
xp_trans = patsy.dmatrix(f"bs(xp, knots={cut_points}, degree={degree})",
                         data={"xp": xp}, return_type='dataframe')
plt.figure(figsize=(10, 6))
sns.scatterplot(data=df, x="age", y="wage", alpha=0.4, label="data")
plt.plot(xp, fit.predict(xp_trans), color='red', label=f"spline (degree {degree})")
for i, cut in enumerate(cut_points):
    plt.axvline(cut, color='purple', linestyle=':', label="cut points" if i == 0 else None)
plt.legend()
```
Check: the exercise asks for **purple, dotted** lines (`linestyle=':'`); the course solution uses black dashed, which is also fine. Truly dynamic means the knots appear only once, in `cut_points`, and are used for both design matrices. (The course solution still hardcodes the knots in `xp_trans`, so changing `cut_points` there would break the prediction: a good bug to spot.) Labelling only the first vertical line avoids a legend entry per cut point.
Check question: "If you change `cut_points` to (25, 45, 65), which lines of your code need to change?" (None besides that one.)
