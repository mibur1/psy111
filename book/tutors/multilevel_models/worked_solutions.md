# PSY111: Multilevel models — worked solutions for the tutor

Source exercise: the "Multilevel Models" exercises of the psy111 book (`book/statistics/10_Multilevel_Models/2_Exercises.ipynb`; course solution `book/solutions/15_Multilevel_models.ipynb`); theory in 15.1 Multilevel regression.
All numbers below were recomputed from the `Oxboys` data (R package nlme, via `sm.datasets.get_rdataset`) with statsmodels `mixedlm` (REML, `method="bfgs"`). They are the ground truth. Small differences in the last decimal, or with another optimizer, are fine.

Data: 26 boys (`Subject`), each measured on 9 occasions → 234 rows. `age` is standardized (−1 to 1, 0 ≈ the middle of the study period); `height` in cm (M = 149.5, SD = 9.1, range 126.2–174.8); `Occasion` 1–9 (can be ignored).
Structure: measurements (level 1) nested in boys (level 2). Measurements of the same boy are not independent.

---

## STEP 1 — Meet the data (Setup)

```python
import numpy as np
import pandas as pd
import statsmodels.api as sm
import statsmodels.formula.api as smf
import seaborn as sns
import matplotlib.pyplot as plt
data = sm.datasets.get_rdataset("Oxboys", "nlme").data   # needs internet
print(data.shape)                    # (234, 4)
print(data['Subject'].nunique())     # 26
print(data.groupby('Subject').size().unique())   # [9]
```
Why it matters: ordinary regression assumes independent observations; nine measurements from the same boy are strongly related (a tall boy is tall at every occasion). Ignoring that gives wrong SEs and mixes up differences *between* boys with growth *within* boys.
Check question: "Why are two measurements of the same boy more similar than two measurements of different boys?"

## STEP 2 — Visualize the data (Exercise 1)

```python
sns.lmplot(x='age', y='height', data=data)
plt.title("Combined regression")
sns.lmplot(x='age', y='height', hue='Subject', data=data)   # add legend=False to hide the 26-entry legend
plt.title("Subject-specific regressions")
```
What to see: plot 1 shows a wide cloud with a moderate upward line (OLS R² = .215: age seems to explain little). Plot 2 shows 26 nearly straight, almost parallel lines at very different heights: within each boy, age predicts height almost perfectly; most of the spread is between boys. Slopes differ a little (some boys grow faster).
Answer: **yes**, a multilevel model is needed: strong clustering by subject (large differences in level, plus some differences in slope).
Check question: "Why does age look like a weak predictor in plot 1 but a very strong one in plot 2?"

## STEP 3 — The null model and the ICC (Exercise 2)

```python
model1_fit = smf.mixedlm("height ~ 1", data, groups=data["Subject"]).fit(method="bfgs")
print(model1_fit.summary())

def calculate_icc(results):
    icc = results.cov_re / (results.cov_re + results.scale)
    return round(icc.values[0, 0], 4)
print(calculate_icc(model1_fit))     # 0.7445
```
Expected: Intercept 149.52 (SE 1.59) = average height; Group Var (between-boy intercept variance) = 63.31; Scale (within-boy residual variance) = 21.73. Log-likelihood −733.29.
ICC = 63.31 / (63.31 + 21.73) = **.74**: 74 % of the variance in height lies between boys; only 26 % is within boys (over time, plus error). Measurements of the same boy correlate about .74.
Common mistakes: ICC = Group Var / Scale (ratio, not proportion); taking `cov_re` as an SD; forgetting `groups=` (then it's not a mixed model).
Check question: "In words, what does the ICC of .74 tell you?"

## STEP 4 — Random intercept model (Exercise 3)

```python
model2_fit = smf.mixedlm("height ~ age", data, groups=data["Subject"]).fit(method="bfgs")
print(model2_fit.summary())
```
Expected: Intercept 149.37 (SE 1.59); **age 6.52** (SE 0.133, z = 49.2, p < .001); Group Var 65.55; Scale 1.72; log-likelihood −470.01.
Interpretation:
- Fixed effects (the average boy): at age 0 (middle of the study) the average height is 149.4 cm; per unit of standardized age (half the age range, from −1 to 0 or 0 to 1), height increases by 6.5 cm on average.
- Random intercept: boys differ a lot in their height at age 0 (variance 65.6, SD ≈ 8.1 cm).
- Scale dropped from 21.7 to 1.7: age explains about 92 % of the within-boy variance ((21.73 − 1.72) / 21.73).
- Compared with OLS (age 6.52, SE 0.82), the slope is the same but its SE is much smaller (0.13): the model separates between-boy differences from growth.
Check question: "Why is the SE of age so much smaller here than in an ordinary regression?"

## STEP 5 — Random intercept and slope (Exercise 4)

```python
model3_fit = smf.mixedlm("height ~ age", data, groups=data["Subject"], re_formula="~age").fit(method="bfgs")
print(model3_fit.summary())
```
Expected: Intercept 149.37 (SE 1.59); age 6.53 (SE 0.336, p < .001); Group Var 65.30; Group x age Cov 8.71; **age Var 2.83**; Scale 0.44; log-likelihood −362.05.
Interpretation:
- Average growth is unchanged (6.5 cm per unit age), but its SE is larger (0.34): the model now accounts for boys growing at different rates.
- Slope variance 2.83 (SD ≈ 1.68): growth rates vary; about 95 % of boys have slopes between roughly 3.2 and 9.8 cm per unit age (6.53 ± 2 × 1.68).
- Intercept–slope **covariance 8.71 → correlation = 8.71 / √(65.30 × 2.83) = .64**: boys who are taller at age 0 tend to grow faster.
- Scale dropped again (1.72 → 0.44), and the log-likelihood improved a lot (−470.0 → −362.0). A likelihood-ratio test (ML fits) gives χ² ≈ 214.6 for the 2 extra parameters: the random slope clearly improves the model.
**Known issue in the course solution notebook:** its comment says the correlation is 0.105; that is wrong. The output gives a *covariance* of 8.71, which corresponds to a correlation of .64. Do not mark .64 as wrong.
Common mistakes: reading the covariance as a correlation; forgetting `re_formula` (then it's the random intercept model again).
Check question: "How do you turn the covariance of 8.71 into a correlation, and what does that correlation mean for these boys?"

## STEP 6 (voluntary) — Random slope only

```python
model4_fit = smf.mixedlm("height ~ age", data, groups=data["Subject"], re_formula="~age - 1").fit(method="bfgs")
print(model4_fit.summary())
```
Expected (with convergence warnings): Intercept 149.37 (SE 0.53), age 6.52 (SE 0.82), age Var 0.22, Scale 65.27, log-likelihood −819.09, "Converged: No".
Interpretation: no intercept variance (and no intercept–slope covariance) is estimated, because the intercept is fixed: the model assumes all boys have the same height at age 0. That contradicts the data (the ICC showed 74 % between-boy variance in level), so the between-boy variance ends up in the residual (Scale 65.3), the slope variance collapses, and the model is almost an ordinary regression (same SEs as OLS: 0.53 and 0.82). The convergence warnings reflect this misspecification. Conclusion: a random slope without a random intercept rarely makes sense; here it clearly doesn't.
Check question: "Where did the big differences in height between boys go in this model?"
