# PSY111: Path modelling — worked solutions for the tutor

Source exercise: the "Path Modelling" exercises of the psy111 book (`book/statistics/5_Path_Modelling/3_Exercises.ipynb`; course solution `book/solutions/10_Path_modelling.ipynb`); theory in 10.1 Semopy and 10.2 Example.
All numbers below were recomputed from the UCI Cleveland Heart Disease data (`fetch_ucirepo(id=45)`) with semopy. They are the ground truth. Small differences in the last decimal are fine.

Variables used: `age` (years), `chol` (serum cholesterol, mg/dl), `trestbps` (resting blood pressure, mm Hg), `thalach` (maximum heart rate achieved), `exang` (exercise-induced angina, 0/1), `num` (diagnosis 0 = no heart disease, 1–4 = increasing severity; treated as continuous here). N = 303; none of these variables has missing values.
Hypotheses: (1) age → num directly; (2) chol and trestbps mediate age → num (age → chol → num, age → trestbps → num); (3) thalach → num and exang → num directly.

---

## STEP 1 — Load the data (Setup)

```python
import pandas as pd
import semopy
from semopy import calc_stats
from ucimlrepo import fetch_ucirepo
heart_disease = fetch_ucirepo(id=45)
df = pd.concat([heart_disease.data.features, heart_disease.data.targets], axis=1)
print(df.describe())
```
Expected: 303 rows, 14 columns; same data as the categorical regression session. Means: age 54.4, chol 246.7, trestbps 131.7, thalach 149.6, exang 0.33, num 0.94.
Install if needed: `pip install semopy graphviz` (and the Graphviz program for `semplot`; Colab has it).
Note: `num` is ordinal (0–4). Treating it as continuous is a simplification the exercise makes; worth one sentence if a student asks.
Check question: "Which variables are only predictors in today's model, and which are predicted by something?"

## STEP 2 — Hypotheses to a model (Exercise 1.1)

Arrows: age → num; age → chol → num; age → trestbps → num; thalach → num; exang → num.
```python
model = semopy.Model("""
    num ~ age + chol + trestbps + thalach + exang
    trestbps ~ age
    chol ~ age
""")
info = model.fit(df)
print(info)       # Optimization successful, objective value 0.283
```
Key ideas: each line is a regression (`outcome ~ predictors`). Mediation needs both parts: the mediator is predicted by age (`chol ~ age`) *and* predicts num (`num ~ ... chol`). Exogenous variables: age, thalach, exang. Endogenous: chol, trestbps, num.
Common mistakes: forgetting `chol ~ age` / `trestbps ~ age` (then there is no mediation in the model); writing `num ~ chol ~ age` on one line (syntax error); `=~` (that defines a latent factor, not a regression); passing the DataFrame to `semopy.Model` instead of `fit`.
Check question: "Which two lines make cholesterol a mediator, and why do you need both?"

## STEP 3 — Read the estimates (Exercise 1.2)

```python
estimates = model.inspect(std_est=True)
print(estimates)
```
Expected:

| path | estimate | std. est. | SE | z | p |
|---|---|---|---|---|---|
| trestbps ~ age | 0.554 | .281 | 0.109 | 5.11 | <.001 |
| chol ~ age | 1.197 | .282 | 0.234 | 5.11 | <.001 |
| num ~ age | 0.006 | .047 | 0.008 | 0.82 | .414 |
| num ~ chol | 0.0007 | .021 | 0.0016 | 0.42 | .677 |
| num ~ trestbps | 0.0077 | .111 | 0.0036 | 2.15 | .031 |
| num ~ thalach | −0.0154 | −.287 | 0.0031 | −4.95 | <.001 |
| num ~ exang | 0.720 | .275 | 0.140 | 5.14 | <.001 |
| residual variances (~~) | chol 1353.2, trestbps 290.7, num 1.116 (std. .74) | | | | |

Interpretation by hypothesis:
1. **No direct effect of age** on num once the other variables are in the model (b = 0.006, β = .05, p = .41).
2. **Mediation:** age predicts both mediators (each year of age: +0.55 mm Hg blood pressure, +1.20 mg/dl cholesterol; β ≈ .28). Blood pressure predicts num (β = .11, p = .031), cholesterol does not (p = .68). Indirect effects (a × b): via trestbps 0.554 × 0.0077 = 0.0042 per year; via chol 1.197 × 0.0007 = 0.0008. So only blood pressure is a plausible (small) mediator; cholesterol is not. Semopy does not test the indirect effect directly; a bootstrap would be needed for a formal test.
3. **thalach and exang** both have clear direct effects: a higher maximum heart rate goes with less severe disease (b = −0.015 per beat/min, β = −.29); exercise-induced angina goes with more severe disease (+0.72 levels, β = .27).
Residual variance of num: 74 % unexplained (R² ≈ .26).
Standardized estimates let you compare paths across variables measured in different units; raw estimates stay in the variables' units.
Common mistakes: reading the `~~` rows as covariances between variables (they are residual variances here); calling a path "the effect" without "holding the other predictors constant"; concluding mediation from significant a-paths alone.
Check question: "How large is the indirect effect of age through blood pressure, and how do you compute it?"

## STEP 4 — Does the model fit? (Exercise 1.2)

```python
stats = calc_stats(model)
print(stats.T)
```
Expected: χ²(11) = 85.69, p < .001; CFI = 0.758; TLI = 0.604; GFI = 0.738; AGFI = 0.571; NFI = 0.738; RMSEA = 0.150; AIC = 19.43; BIC = 56.57.
Usual cut-offs: CFI/TLI ≥ .95 (≥ .90 acceptable), RMSEA ≤ .06 (≤ .08 acceptable), non-significant χ² (sensitive to N).
Interpretation: the model **fits poorly**. The data contain associations the model forces to be zero. Likely sources: no covariance between the residuals of chol and trestbps (both are caused by more than age; r = .13), and no paths or covariances linking age with thalach and exang (r(age, thalach) = −.39). Good fit is a precondition for trusting the path estimates.
Possible improvements (for strong students): add `chol ~~ trestbps`, `thalach ~ age`, or let the exogenous variables covary; but changes should be theory-driven, not fishing.
Check question: "The path estimates look sensible. Why should a poor CFI and RMSEA still make you careful about interpreting them?"

## STEP 5 — Draw the path diagram (Exercise 1.3)

```python
semopy.semplot(model, "heart_disease_model.png", std_ests=True)
```
The course solution saves to `figures/heart_disease_model.png`; the `figures` folder must exist, otherwise there is a file error. In Jupyter the returned graphviz object also displays inline.
What to check: arrows from age to chol, trestbps and num; from chol, trestbps, thalach and exang to num; standardized estimates on the arrows and the p-values; residual variances on endogenous variables.
Common problems: `ExecutableNotFound: failed to execute 'dot'` → the Graphviz program is not installed (install from graphviz.org or `conda install graphviz`; in Colab it works); `FileNotFoundError` → the target folder doesn't exist.
Check question: "Which arrow in the diagram stands for hypothesis 1, and what does its estimate say?"

## STEP 6 — Quiz (Exercise 2)

The quiz uses `target` as the name of the outcome (= `num`).
- Q1 "Choose all significant relationships" → **target ~ trestbps** (p = .031) and **target ~ exang** (p < .001). The other options ("thalach ~ age", "thalach + chol") are not paths in the model.
- Q2 "In 'target ~ thalach', the coefficient means" → **"Increasing thalach decreases target by 0.016 units"** (estimate −0.0154 ≈ −0.015 per beat/min; the quiz rounds to 0.016). The option "no effect" is wrong (p < .001).
The tutor should ask the student to explain their choice before confirming.
Check question: "Why is 'thalach + chol' not even a possible path?"
