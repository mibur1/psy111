# PSY111: CFA and SEM — worked solutions for the tutor

Source exercise: the "CFA & SEM" exercises of the psy111 book (`book/statistics/7_CFA_SEM/4_Exercises.ipynb`; course solution `book/solutions/12_CFA_SEM.ipynb`); theory in 12.1 CFA, 12.2 SEM, 12.3 Summary.
All numbers below were recomputed with semopy on `semopy.examples.holzinger39.get_data()`. They are the ground truth. Small differences in the last decimal are fine.

Data: Holzinger & Swineford (1939), 301 seventh/eighth-grade children from two schools (Pasteur, Grant-White), 15 columns. Nine ability tests: x1–x3 visual ability (visual perception, cubes, lozenges), x4–x6 textual/verbal skills (paragraph comprehension, sentence completion, word meaning), x7–x9 speed (speeded addition, counting dots, discriminating straight and curved capitals).
The exercises use only two tests per factor (x2, x3; x5, x6; x8, x9) until Voluntary 3, which uses all nine.
Note on semopy: its AIC/BIC are computed on an unusual scale (from the fit function, not the full log-likelihood) and can even favour a clearly worse model. Compare models with χ² differences and CFI/TLI/RMSEA, not with semopy's AIC/BIC.

---

## STEP 1 — Meet the data (Setup)

```python
import semopy          # Colab: !pip install semopy
data = semopy.examples.holzinger39.get_data()
print(data.shape)      # (301, 15)
print(data.head())
```
Columns: id, sex, ageyr, agemo, school, grade (1 missing), x1–x9 (no missing). Test scores are on different scales (e.g. x3 0.25–4.5, x9 2.78–9.25).
Check question: "Which tests are supposed to measure the 'speed' factor, and what do they have in common?"

## STEP 2 — Specify and fit the CFA (Exercise 1)

```python
desc = '''
    visual =~ x2 + x3
    text   =~ x5 + x6
    speed  =~ x8 + x9

    speed ~~ 0*visual
    speed ~~ 0*text
    text  ~~ 0*visual
'''
model = semopy.Model(desc)
results = model.fit(data)
print(results)         # optimization successful, objective 0.243
```
Operators: `=~` "is measured by" (latent factor ← indicators); `~~` (co)variance; `0*` fixes a parameter to 0. Without the three `0*` lines semopy estimates the factor covariances.
A semopy warning "Fisher Information Matrix is not PD" may appear: it's about the SE computation and can be ignored here.
Common mistakes: `visual ~ x2 + x3` (a regression of visual on x2 and x3, not a measurement model); fixing covariances with `~` instead of `~~`; forgetting one of the three pairs.
Check question: "What does the line `speed ~~ 0*visual` claim about the two abilities?"

## STEP 3 — Read the CFA output (Exercise 1)

```python
print(model.inspect(std_est=True))
print(semopy.calc_stats(model).T)
semopy.semplot(model, 'holzinger39.png', plot_covs=True, std_ests=True)
```
Loadings (raw / standardized): x2 1.00 / .71, x3 0.65 / .48; x5 1.00 / .90, x6 0.75 / .80; x8 1.00 / .83, x9 0.64 / .54 (all p < .001). Factor variances: visual 0.70, text 1.35, speed 0.71.
Why some loadings are exactly 1 without SE: the first indicator of each factor is a **marker variable**. A latent variable has no unit of its own; fixing one loading to 1 gives it the unit of that indicator (identification). Standardized loadings are comparable across items: x5 (.90) is the best indicator, x3 (.48) the weakest.
Fit: χ²(9) = 73.08, p < .001; CFI = .833; TLI = .721; RMSEA = .154; GFI = .816. **Poor fit** (targets: CFI/TLI ≥ .95, RMSEA ≤ .06–.08). The assumption of uncorrelated factors is too strict: in reality, children good at one ability tend to be good at others.
The semplot needs the Graphviz program; the folder in the file path (`figures/`) must exist.
Check question: "Which assumption of this model is most likely responsible for the poor fit?"

## STEP 4 — Add a structural part (SEM) (Exercise 2)

Course solution (any defensible set of directed paths between factors is fine):
```python
desc2 = '''
    visual =~ x2 + x3
    text   =~ x5 + x6
    speed  =~ x8 + x9

    visual ~ text
    speed  ~ text
    visual ~ speed
'''
model2 = semopy.Model(desc2)
model2.fit(data)
print(model2.inspect(std_est=True))
print(semopy.calc_stats(model2).T)
```
Structural paths (raw / standardized, p): visual ~ text 0.12 / .19 (p = .029); visual ~ speed 0.53 / .47 (p < .001); speed ~ text 0.14 / .26 (p = .003). Loadings change because the factors are now allowed to share variance (e.g. x3 1.36 / .69, x6 1.11 / .97, x9 1.74 / .89). Residual variance of x6 (0.07, std .06) and x9 (0.22, p = .23) are small: x6 is nearly a perfect indicator.
Fit: χ²(6) = 11.15, p = .084; CFI = .987; TLI = .966; RMSEA = .053. **Good fit**, much better than the CFA: Δχ²(3) = 61.9, p < .001 (the models are nested: the CFA = SEM with the three paths fixed to 0).
Key insight: with three factors, three structural paths use exactly the 3 degrees of freedom that the factor covariances would use. This SEM is **equivalent** to a CFA with freely correlated factors (same χ² = 11.15, df = 6; estimated factor correlations visual–speed .52, visual–text .31, text–speed .26). So the data cannot tell the direction of the paths; the direction comes from theory. Different path directions give the same fit.
Common mistakes: using `=~` for the structural part; claiming the SEM "proves" that text causes visual ability; comparing models with semopy's AIC (here AIC is *lower* for the worse CFA: 23.5 vs 29.9, a semopy scale artefact).
Check question: "If you reversed the arrows (text ~ visual, etc.), would the fit change? Why not?"

## STEP 5 (voluntary) — A higher-order factor

```python
desc3 = '''
    visual =~ x2 + x3
    text   =~ x5 + x6
    speed  =~ x8 + x9
    intelligence =~ text + speed + visual
'''
```
Second-order loadings (std): text .40, speed .66, visual .79 (raw: text 1 fixed, speed 0.90, visual 1.20). Variance of intelligence 0.14 (p = .065).
Fit: χ²(6) = 11.15, p = .084; CFI = .987; TLI = .966; RMSEA = .053, identical to the SEM. Compared with the original (uncorrelated) CFA the fit improves a lot. But with exactly three first-order factors, a second-order factor is just-identified at the factor level: it reproduces the three factor correlations exactly, so it is **equivalent** to the correlated-factors model and cannot be tested against it. It is a different interpretation (one general ability explains why the abilities correlate), not a better fit.
Check question: "Why does the higher-order model fit exactly as well as the SEM?"

## STEP 6 (voluntary) — Fix a factor variance

```python
desc4 = desc2 + "\n    speed ~~ 1*speed\n"
```
What happens in semopy: the first loading of speed (x8) is **still fixed to 1** as a marker. Fixing the variance as well over-constrains the factor (two scaling constraints instead of one): df rises from 6 to 7 and the fit gets clearly worse: χ²(7) = 41.21, p < .001; CFI = .911; TLI = .808; RMSEA = .128. Estimates shift (x9 loading 0.49; x6 residual variance ≈ 0, a boundary/Heywood case).
Two more subtleties: in this SEM `speed` is predicted by `text`, so `speed ~~ 1*speed` fixes its *residual* (disturbance) variance, not its total variance (std. 0.98).
The intended idea: fixing the factor variance to 1 *instead of* a marker loading puts the factor on a standardized scale; then all its loadings are freely estimated and each loading is the expected change in the item per 1 SD of the factor. To do that properly you must free the first loading as well (in lavaan: `speed =~ NA*x8 + x9`). With both constraints, the loading of x8 no longer means anything substantive. A good student answer mentions that the scaling choice must be one or the other.
Check question: "What are the two common ways to give a latent variable a scale, and why use only one at a time?"

## STEP 7 (voluntary) — The full model

```python
data2 = semopy.examples.holzinger39.get_data()
desc5 = '''
    visual =~ x1 + x2 + x3
    text   =~ x4 + x5 + x6
    speed  =~ x7 + x8 + x9

    intelligence =~ text + visual
    text ~~ 0*visual           # intelligence explains all of their covariance
    speed ~ intelligence       # intelligence predicts speed
'''
model5 = semopy.Model(desc5)
model5.fit(data2)
print(model5.inspect())
print(semopy.calc_stats(model5).T)
```
("Re-load without deleting variables" just means: use all nine tests.)
Estimates: visual ~ intelligence 1.51 (p < .001), text ~ intelligence 1 (fixed), speed ~ intelligence 0.64 (p < .001). Loadings: x2 0.55, x3 0.73; x5 1.11, x6 0.93; x8 1.18, x9 1.08 (markers x1, x4, x7 = 1; all p < .001). Variances: intelligence 0.27, speed (residual) 0.27, visual (residual) 0.19 (p = .26), text (residual) 0.71.
Fit: χ²(24) = 85.31, p < .001; CFI = .931; TLI = .896; RMSEA = .092. Acceptable-to-mediocre: CFI just above .90, RMSEA above .08. The 3-factor CFA with all nine items is known to fit moderately (the classic cross-loading of x9 on visual is missing).
Identification note: a second-order factor with only two first-order indicators is identified here only because it also predicts speed; good to mention for strong students.
Check question: "Which line expresses 'intelligence explains 100 % of the covariance between visual and text', and why does it work?"
