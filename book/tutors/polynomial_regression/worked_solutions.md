# PSY111: Polynomial regression — worked solutions for the tutor

Source exercise: the "Polynomial Regression" exercises of the psy111 book (`book/statistics/8_Polynomial_Reg/3_Exercises.ipynb`; course solution `book/solutions/13_Polynomial_reg.ipynb`); theory in 13.1 Polynomial regression and 13.2 Centering predictors.
All numbers below were recomputed by running the notebook's simulation (`np.random.seed(42)`) with statsmodels. They are the ground truth as long as the student runs the simulation cell once, in order (re-running other random code before it changes the data).

Data (simulated): 200 measurements, `days` evenly spaced from 0 to 30 (mean 15), `stress` 0–100 (observed 1.9–95.9). True curve: stress = −((x³/60) − x) + 50 with x = days − 15, plus noise (SD 6). Shape: about 91 at day 0, falling to a local minimum ≈ 47 around day 10.5, a slight rise to a local maximum ≈ 53 around day 19.5, then falling again to ≈ 9 at day 30. In words: fast improvement, a plateau (or small relapse) in the middle, then further improvement. It is a cubic by construction.

---

## STEP 1 — Look at the data (Setup)

Run the given cell; it simulates the data and draws a scatterplot.
What students should describe: overall decline, but not straight: steep at the start, flat (even slightly rising) between days ~10 and ~20, steep again at the end. An S-shaped curve with two bends.
Check question: "If you had to draw one smooth curve through the points, how many times would it change direction?" (Twice: down, slightly up, down.)

## STEP 2 — Fit a linear model (Exercise 1.1–1.3)

```python
import statsmodels.api as sm
from sklearn.preprocessing import PolynomialFeatures
features = PolynomialFeatures(degree=1, include_bias=True)
X1 = features.fit_transform(days.reshape(-1, 1))   # columns: 1, days   → shape (200, 2)
model_fit = sm.OLS(stress, X1).fit()
print(model_fit.summary())
```
Expected: R² = 0.501, adjusted R² = 0.499, F(1, 198) = 198.9, p < .001; const = 68.16 (SE 1.51); x1 (days) = −1.227 (SE 0.087, t = −14.10, p < .001). AIC = 1518, BIC = 1525. Durbin–Watson = 0.58 (strong residual autocorrelation: neighbouring residuals are similar, a sign of a missed pattern).
Interpretation: stress drops on average by 1.23 points per day; the line explains 50 % of the variance. The intercept 68.2 is the predicted stress at day 0, well below the observed ≈ 90.
`reshape(-1, 1)` is needed because `PolynomialFeatures` expects a 2D array (rows = observations, one column). `include_bias=True` adds the column of 1s (the intercept), so `sm.add_constant` is not needed.
Common mistakes: `features.fit_transform(days)` (`ValueError: Expected 2D array`); `include_bias=False` without `sm.add_constant` (model without intercept, R² misleading); `sm.OLS(X1, stress)` (arguments swapped: outcome first).
Check question: "What are the two columns of the feature matrix, and why is the first one all 1s?"

## STEP 3 — Plot the line and the residuals (Exercise 1.4–1.5)

```python
predictions = model_fit.predict(X1)
residuals = model_fit.resid
fig, ax = plt.subplots(1, 2, figsize=(8, 4))
sns.scatterplot(x=days, y=stress, alpha=0.6, ax=ax[0])
ax[0].plot(days, predictions, color='red')
ax[0].set(xlabel='Time (days)', ylabel='Stress', title='Linear model')
ax[1].scatter(days, residuals, alpha=0.6)
ax[1].axhline(0, linestyle='--')
ax[1].set(xlabel='Time (days)', ylabel='Residuals', title='Residuals')
```
What to see: the residuals form a wave, not a random cloud. Positive at the start (days 0–~4: stress *under*-predicted, mean residual ≈ +11), negative around days ~4–15 (over-predicted, down to ≈ −9), positive around days ~15–27 (under-predicted, up to ≈ +10: the plateau/relapse), negative again in the last days (≈ −13, over-predicted). Yes: clear curvature that the line misses; the errors are systematic over time.
Check question: "On which days does the linear model predict too much stress, and on which too little?"

## STEP 4 — Improve the model (Exercise 2)

Fit across degrees (same code, change `degree`):

| degree | R² | adj. R² | AIC | BIC | p of highest term |
|---|---|---|---|---|---|
| 1 | .501 | .499 | 1518.0 | 1524.6 | <.001 |
| 2 | .501 | .496 | 1520.0 | 1529.9 | .869 |
| 3 | **.865** | **.863** | **1260.1** | **1273.3** | <.001 |
| 4 | .865 | .863 | 1262.0 | 1278.5 | .783 |
| 5 | .869 | .866 | 1257.8 | 1277.6 | .014 |

Best choice: **cubic (degree 3)**. The quadratic adds nothing (one bend can't follow an S-shape). The cubic jumps to R² = .865, the residuals become a random cloud around 0 (Durbin–Watson 2.12), and BIC is lowest. Degree 5 has a slightly lower AIC and a significant 5th term, but the gain is tiny (R² +.004) and it starts to chase noise: prefer the simpler model that matches the shape (and here we know the truth is cubic).
Cubic coefficients (uncentered days): const 91.26, x1 −10.64, x2 0.789, x3 −0.0176 (all p < .001); F(3, 196) = 419.7. Only the cubic term has an easy meaning on its own; the curve as a whole is what matters (plot it).
statsmodels warns about a large condition number (4.16e+04): the columns days, days², days³ are highly correlated (multicollinearity); centering helps (Voluntary 1).
Common mistakes: choosing the degree with the highest R² (always rises); very high degrees (e.g. 10) that wiggle at the edges.
Check question: "Why does the quadratic model barely improve on the linear one here?"

## STEP 5 (voluntary) — Center the predictor

(The exercise text calls the predictor `TimeDays`; it means `days`.)
```python
days_centered = days - np.mean(days)        # mean = 15
X3c = PolynomialFeatures(degree=3).fit_transform(days_centered.reshape(-1, 1))
fit_c = sm.OLS(stress, X3c).fit()
print(fit_c.summary())
```
Expected: R² = .865 (identical), predictions and residuals identical; const 49.90 (SE 0.59), x1 1.170 (SE 0.114, p < .001), x2 −0.0019 (SE 0.006, p = .751), x3 −0.0176 (unchanged). Condition number drops to 1.94e+03.
Interpretation: after centering, the lower-order terms describe the curve *at day 15* (the middle): predicted stress there is 49.9; the slope there is +1.17 per day (the plateau phase is slightly rising); the curvature there is ~0 (x2 n.s.: day 15 is the inflection point of the S). Uncentered, they described day 0, where stress is falling steeply (slope −10.6). The highest-order term (cubic) and the fit never change.
Does centering make sense here? It helps numerically (less collinearity) and makes the lower-order terms describe a meaningful point (mid-therapy). But day 0 (therapy start) is also meaningful, so either is defensible if interpreted correctly.
Check question: "What does the linear coefficient of 1.17 mean in the centered model?"

## STEP 6 (voluntary) — Build the features by hand

The study-time data (500 points, `np.random.seed(69)`) are generated in the notebook. First create the reference with PolynomialFeatures:
```python
study_time_p2 = PolynomialFeatures(degree=2, include_bias=True).fit_transform(study_time.reshape(-1, 1))
print(study_time_p2.shape)       # (500, 3): columns 1, x, x²
```
By hand:
```python
manual_study_time_p2 = np.column_stack([np.ones(500), study_time, study_time ** 2])
# or: np.vstack([np.ones(500), study_time, study_time**2]).T
print(np.allclose(manual_study_time_p2, study_time_p2))   # True
fit = sm.OLS(grades, manual_study_time_p2).fit()
```
Expected: R² = .750, adjusted R² = .749, F(2, 497) = 744.5; const 0.25 (p = .882), x1 26.34, x2 −2.197 (both p < .001). Identical to the PolynomialFeatures version: the two models are the same, because the matrices are the same.
Interpretation: grades rise with study time, then level off and fall (inverted U); the peak is at −b1 / (2·b2) = 26.34 / 4.39 ≈ 6.0 hours (the simulation's true peak h = 6).
Common mistakes: `np.vstack` without `.T` → shape (3, 500), OLS fails; forgetting the column of 1s (model without intercept).
Check question: "Where is the peak of the fitted curve, and how do you get it from the coefficients?"
