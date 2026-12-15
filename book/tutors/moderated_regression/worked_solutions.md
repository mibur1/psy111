# PSY111 Session 8: Moderated regression — worked solutions for the tutor

Source exercise: the "Moderated Regression" exercises of the psy111 book (`book/statistics/4_Moderated_Reg/3_Exercises.ipynb`, same as `statistics/S08_moderated_reg.ipynb` in exercises-psy111); theory in the chapter's sections 9.1 Centering and 9.2 Moderated regression.
All numbers below were recomputed from `StressLevelDataset.csv` with pandas + statsmodels. They are the ground truth. Small differences in the last decimal are fine.

Research question: **Does social support moderate the effect of anxiety on self-esteem?**
Variables: `anxiety_level` (0–21), `self_esteem` (0–30), `social_support` (0, 1, 2, 3; ordinal categories, NOT continuous).

---

## STEP 1 — Load and explore the dataset (Exercise 1.1)

Code:
```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/leonardozaggia/psy111/main/book/statistics/4_Moderated_Reg/data/StressLevelDataset.csv", delimiter=',')
print(df.shape)
print(df.head())
print(df.isna().sum().sum())
```
Expected: 1100 rows, 21 columns, 0 missing values. Columns include `anxiety_level`, `self_esteem`, `social_support`, `stress_level`, `depression`, ...
Good exploration also uses `df.info()` or `df.describe()`.
Common mistakes: wrong path (`FileNotFoundError` → use the URL); forgetting `import pandas as pd`.
Check question for the student: "How many students are in the data, and which three columns does our research question need?"

## STEP 2 — Subset with a deep copy (Exercise 1.2)

Code:
```python
df_small = df[['anxiety_level', 'self_esteem', 'social_support']].copy()
print(df_small.describe())
print(df_small['social_support'].value_counts().sort_index())
```
Expected descriptives: anxiety_level M = 11.06, SD = 6.12, range 0–21; self_esteem M = 17.78, SD = 8.94, range 0–30; social_support M = 1.88, range 0–3.
Group sizes for social_support: 0 → 88, 1 → 412, 2 → 142, 3 → 458 (unequal; level 0 is small).
Why `.copy()`: a plain subset can be a view of the original; adding columns to it later can trigger `SettingWithCopyWarning` or change the original. `.copy()` makes an independent DataFrame.
Common mistakes: single brackets `df['a','b']` (KeyError) — needs a list inside: `df[['a','b']]`.
Check question: "Why do we use `.copy()` here?"

## STEP 3 — Correlation matrix (Exercise 1.3)

Code:
```python
import seaborn as sns
corr = df_small.corr()
print(corr.round(2))
sns.heatmap(corr, annot=True, cmap='coolwarm', center=0, vmin=-1, vmax=1, fmt=".2f", square=True)
```
Expected (Pearson):
- anxiety_level – self_esteem: r = −.67
- anxiety_level – social_support: r = −.57
- self_esteem – social_support: r = .68
Interpretation: more anxious students report lower self-esteem; students with more social support report less anxiety and higher self-esteem.
Important nuance: a correlation matrix shows bivariate associations only. It cannot show moderation. Moderation is about whether the *slope* of anxiety → self-esteem differs across support levels. Also, `social_support` is ordinal with 4 levels, so a Pearson r treats it as if equally spaced (acceptable as a rough look, not for the model).
Check question: "Does a strong correlation between social support and self-esteem tell us that support is a moderator? Why or why not?" (Answer: no; that's a main effect/association, moderation is about changing slopes.)

## STEP 4 — Center the variables (Exercise 2.1)

Code:
```python
df_small['anxiety_centered'] = df_small['anxiety_level'] - df_small['anxiety_level'].mean()
df_small['self_esteem_centered'] = df_small['self_esteem'] - df_small['self_esteem'].mean()
```
Means subtracted: anxiety 11.06, self-esteem 17.78. Centered variables have mean 0 (check with `.mean()`, gives ~1e-15) and the same SD as before.
Why center the predictor: so that the coefficients of the other terms are interpreted at the *average* anxiety (11.06) instead of at anxiety = 0 (a value only some students have). Centering does NOT change slopes of the highest-order term, the interaction, R², or p of the interaction.
Note: centering the outcome (self_esteem) is not necessary; it only shifts the intercept (intercept with raw self_esteem = 15.43 instead of −2.35). Accept either.
`social_support` is NOT centered because it is treated as categorical.
Check question: "After centering anxiety, what does anxiety_centered = 0 mean?" (A student with average anxiety, 11.06.)

## STEP 5 — Fit the moderated regression (Exercise 2.2)

Code (as in the course solution):
```python
import statsmodels.formula.api as smf
model = smf.ols('self_esteem_centered ~ anxiety_centered * C(social_support, Treatment(reference=0))', data=df_small)
results = model.fit()
print(results.summary())
```
`C(social_support)` (default reference = 0) gives identical results. `A * B` expands to `A + B + A:B`.
Why `C(...)`: social_support has 4 categories; `C()` creates 3 dummy variables (levels 1, 2, 3 vs. reference level 0). Without `C()`, statsmodels treats it as a continuous number and assumes the slope changes by the same amount from 0→1, 1→2, 2→3.

Expected output (N = 1100):
- R² = 0.658, adjusted R² = 0.655, F(7, 1092) = 299.6, p < .001

| term | coef | SE | t | p |
|---|---|---|---|---|
| Intercept | −2.350 | 0.566 | −4.16 | <.001 |
| C(...)[T.1] | −3.729 | 0.659 | −5.66 | <.001 |
| C(...)[T.2] | 4.627 | 0.718 | 6.45 | <.001 |
| C(...)[T.3] | 6.421 | 0.666 | 9.64 | <.001 |
| anxiety_centered | 0.071 | 0.093 | 0.76 | .450 |
| anxiety_centered:C(...)[T.1] | −0.523 | 0.105 | −4.99 | <.001 |
| anxiety_centered:C(...)[T.2] | −0.296 | 0.263 | −1.12 | .261 |
| anxiety_centered:C(...)[T.3] | −0.765 | 0.110 | −6.94 | <.001 |

Common mistakes and what they produce:
- Forgot `C()` → 4 coefficients: anxiety_centered −0.39 (wrong interpretation), social_support 3.51, interaction −0.14 (p < .001). Not wrong as a model, but treats support as interval-scaled; the exercise asks for dummy coding.
- Used `+` instead of `*` → no interaction terms; R² = 0.642, anxiety_centered = −0.46.
- Used raw (uncentered) anxiety → interaction coefficients identical, but the dummy coefficients and intercept change (they are then group differences at anxiety = 0).
- Different reference level (e.g., 3) → different numbers but the same model (same R², same fitted values). With reference 3: anxiety_centered = −0.694.
Check question: "How many dummy variables did C() create, and which level is the reference?"

## STEP 6 — Interpret the coefficients (Exercise 2.3)

Key idea: with dummy coding, each anxiety *slope* belongs to a group.
- **Intercept (−2.35)**: predicted centered self-esteem for a student with *average anxiety* in the *reference group* (support = 0). In raw units: 17.78 − 2.35 = 15.43.
- **Dummy T.1, T.2, T.3**: difference in predicted self-esteem between that support level and level 0, *at average anxiety*. E.g., level 3 students score 6.42 points higher than level 0 at average anxiety; level 1 students score 3.73 points lower.
- **anxiety_centered (0.071, p = .45)**: the anxiety slope *in the reference group only* (support = 0). Not "the overall effect of anxiety". Here: no reliable association in level 0.
- **Interaction terms**: how much the anxiety slope in that group *differs from* the level-0 slope. A significant interaction = moderation (the slope depends on support level).

Simple slopes (slope of anxiety on self-esteem within each support level = 0.071 + interaction):
| support | slope b | SE | p | n |
|---|---|---|---|---|
| 0 | +0.071 | 0.093 | .450 | 88 |
| 1 | −0.452 | 0.047 | <.001 | 412 |
| 2 | −0.225 | 0.246 | .360 | 142 |
| 3 | −0.694 | 0.058 | <.001 | 458 |
(Students can get these by refitting with `Treatment(reference=k)` and reading `anxiety_centered`, or by adding coefficients: e.g., level 3 = 0.071 + (−0.765) = −0.694.)

Equation: ŷ = −2.35 − 3.73·D1 + 4.63·D2 + 6.42·D3 + 0.07·anx_c − 0.52·anx_c·D1 − 0.30·anx_c·D2 − 0.76·anx_c·D3

Substantive conclusion: yes, social support moderates the anxiety–self-esteem association. The negative association is clearly present at support levels 1 and 3 (steepest at level 3) and absent at level 0. Note: this is NOT a simple "support buffers anxiety" pattern; the pattern is not monotonic. Students should describe what the data show, not what they expected.
Check question: "What is the slope of anxiety for students with support level 3, and how did you get it?"

## STEP 7 (extension) — Is the interaction significant overall?

Each interaction term compares one group with level 0. To test moderation as a whole, compare models with and without the interaction:
```python
from statsmodels.stats.anova import anova_lm
m_add = smf.ols('self_esteem_centered ~ anxiety_centered + C(social_support)', data=df_small).fit()
m_int = smf.ols('self_esteem_centered ~ anxiety_centered * C(social_support)', data=df_small).fit()
print(anova_lm(m_add, m_int))
print(m_int.rsquared - m_add.rsquared)
```
Expected: F(3, 1092) = 16.40, p < .001; R² from 0.642 to 0.658, ΔR² = 0.015.
APA-style sentence: "Adding the anxiety × social support interaction explained additional variance in self-esteem, ΔR² = .015, F(3, 1092) = 16.40, p < .001."
Caveats worth raising: group 2 has a narrow anxiety range (9–14; SD 1.8), so its slope is imprecise (SE 0.25); group 0 is small (n = 88); cross-sectional data, no causal claims; the dataset is from an online collection with unclear measurement details.

## STEP 8 — Quiz (Exercise 3)

- Q1 "Which term is NOT statistically significant?" → **anxiety_centered** (p = .45). (T.2 interaction, p = .26, is also non-significant but is not offered as an option.)
- Q2 "Which combination shows the largest moderation effect?" → **social_support level 3** (interaction −0.765, largest in absolute size, p < .001; relative to reference level 0).
The tutor should ask the student to explain their choice before confirming.

## STEP 9 (voluntary) — Visualize the moderation

The course solution draws one overall regression line with `regplot`. That does not show moderation. Better: one line per support level.
```python
import seaborn as sns
g = sns.lmplot(data=df_small, x='anxiety_level', y='self_esteem', hue='social_support',
               palette='viridis', ci=None, scatter_kws={'alpha': 0.3})
g.set_axis_labels('Anxiety level', 'Self-esteem')
```
What students should see: four lines with different slopes: flat/slightly positive for level 0, steepest negative for level 3, short line for level 2 (narrow anxiety range). Non-parallel lines = interaction. Per-group lines from lmplot match the simple slopes above (0.07, −0.45, −0.23, −0.69).
Check question: "If there were no moderation, what would the four lines look like?" (Parallel.)
