# PSY111: Logistic regression — worked solutions for the tutor

Source exercise: the "Logistic Regression" exercises of the psy111 book (`book/statistics/3_Logistic_Reg/3_Exercises.ipynb`; course solution `book/solutions/8_Logistic_reg.ipynb`); theory in 8.1 Logistic regression and 8.2 Model evaluation.
All numbers below were recomputed from the UCI Breast Cancer Wisconsin (Diagnostic) data (`fetch_ucirepo(id=17)`) with scikit-learn. They are the ground truth. Tiny differences between scikit-learn versions are possible.

Research question: **Can measurements of cell nuclei classify breast tumors as malignant or benign?**
Data: 569 tumors, 30 continuous features (10 measures of the cell nuclei, e.g. radius, texture, perimeter, area, smoothness, concavity, each as mean (…1), standard error (…2) and "worst" value (…3)), no missing values. Target `Diagnosis`: **'B' benign (357) and 'M' malignant (212)**, as letters, not 0/1 as the notebook text suggests.

---

## STEP 1 — Load the breast cancer data (Exercise 1)

```python
import pandas as pd
import numpy as np
from ucimlrepo import fetch_ucirepo     # Colab: !pip install ucimlrepo
data = fetch_ucirepo(id=17)
X = data.data.features
y = data.data.targets
print(data.variables)     # names, roles and types
print(X.head())
print(y.head())
print(y.value_counts())   # B 357, M 212
```
Expected: `X` shape (569, 30): `radius1, texture1, perimeter1, area1, ...`; `y` one column `Diagnosis` with B/M. The `ID` column is not among the features (good: an ID must never be a predictor).
The course solution converts `y` with `y = np.ravel(y)` to a 1D array; scikit-learn expects that and otherwise warns (`DataConversionWarning: A column-vector y was passed ...`).
Class balance: 63 % benign, 37 % malignant. Remember for Step 3: always predicting "benign" would already be 62.7 % accurate.
Check question: "If a model simply predicted 'benign' for every tumor, what accuracy would it get?" (357/569 = 62.7 %.)

## STEP 2 — Fit the model (Exercise 2.1)

```python
from sklearn.linear_model import LogisticRegression
y = np.ravel(y)
model = LogisticRegression(max_iter=10000)
model.fit(X, y)
print(model.intercept_, model.coef_)
print(model.classes_)          # ['B' 'M'] → probabilities and coefficients refer to 'M'
```
Why logistic: the outcome has two categories. Linear regression could predict values below 0 or above 1; logistic regression models the log-odds of being malignant, and the logistic (sigmoid) function turns them into probabilities between 0 and 1.
Convergence: with the default `max_iter=100` scikit-learn warns `ConvergenceWarning: lbfgs failed to converge` (features have very different scales, e.g. area in the hundreds, smoothness around 0.1). Fix: `max_iter=10000` (as the hint says) or standardize the features (`StandardScaler`). The unconverged default model reaches 94.9 % accuracy instead of 95.8 %.
Coefficients: intercept −27.89; 30 coefficients (e.g. radius1 −1.02, concave_points3 +0.61, concavity3 +1.43). Positive = higher values make 'M' more likely. Do not over-interpret them: the features are on different scales and highly correlated (radius, perimeter, area), and scikit-learn applies L2 regularization by default (C = 1), so they are shrunk and have no p-values. For inference you would use `statsmodels.Logit`.
Common mistakes: forgetting `.fit`; using `LinearRegression`; fitting on `X, data.data.targets` without ravel (works with a warning).
Check question: "Why can't we just use linear regression for a yes/no outcome?"

## STEP 3 — Accuracy and confusion matrix (Exercise 2.2–2.3)

```python
from sklearn.metrics import confusion_matrix
print(model.score(X, y))                    # 0.958
y_pred = model.predict(X)
conf = confusion_matrix(y, y_pred)
print(conf)
# [[348   9]
#  [ 15 197]]
```
Reading the matrix (rows = actual, columns = predicted, order B then M):
- 348 benign correctly classified (true negatives, if "malignant" is the positive class)
- 9 benign classified as malignant (false positives: false alarms)
- 15 malignant classified as benign (false negatives: missed cancers)
- 197 malignant correctly classified (true positives)
Accuracy = (348 + 197) / 569 = 95.8 %, far above the 62.7 % baseline.
Caveat: the model is evaluated on the same data it was trained on, so 95.8 % is optimistic. A fair estimate needs a train/test split or cross-validation (`train_test_split`, `cross_val_score`); a good extra question for strong students.
Common mistakes: `confusion_matrix(y_pred, y)` (rows and columns swapped: 9 and 15 change places); reading rows as predicted.
Check question: "Which cell counts the missed malignant tumors, and how many are there?"

## STEP 4 — Classification report (Exercise 2.4)

```python
from sklearn.metrics import classification_report
print(classification_report(y, y_pred))
```
Expected:

| class | precision | recall | F1 | support |
|---|---|---|---|---|
| B | 0.96 | 0.97 | 0.97 | 357 |
| M | 0.96 | 0.93 | 0.94 | 212 |
| accuracy | | | 0.96 | 569 |

In words:
- Precision M = 197 / (197 + 9) = 0.956: of the tumors the model calls malignant, 95.6 % really are.
- Recall M (sensitivity) = 197 / (197 + 15) = 0.929: the model finds 92.9 % of the malignant tumors and misses 7.1 % (15 tumors).
- Recall B (specificity for M) = 348 / 357 = 0.975.
- F1 = harmonic mean of precision and recall.
Interpretation: overall very good, but in a clinical setting a missed cancer (false negative) is worse than a false alarm. The weaker class is the malignant one (recall .93). One could lower the decision threshold (predict 'M' when p > .3 instead of .5, via `model.predict_proba`) to catch more malignant tumors at the cost of more false alarms.
Check question: "Would you rather raise precision or recall for the malignant class in a cancer screening, and why?"

## STEP 5 (voluntary) — Plot the confusion matrix

```python
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(6, 6))
im = ax.imshow(conf, cmap='Blues')
ax.set_xticks([0, 1], labels=['Predicted Benign', 'Predicted Malignant'])
ax.set_yticks([0, 1], labels=['Actual Benign', 'Actual Malignant'])
for i in range(2):
    for j in range(2):
        ax.text(j, i, conf[i, j], ha='center', va='center', color='red', fontsize=16)
ax.set_title('Confusion Matrix')
plt.colorbar(im)
plt.show()

from sklearn.metrics import ConfusionMatrixDisplay
ConfusionMatrixDisplay(confusion_matrix=conf, display_labels=["Benign", "Malignant"]).plot(cmap='Blues')
plt.title("Confusion Matrix"); plt.show()
```
`ax.text(x, y, ...)` takes the column first (x = j) and the row second (y = i); swapping them puts 9 and 15 in the wrong squares. `ConfusionMatrixDisplay.from_predictions(y, y_pred)` is a one-line alternative.
Check question: "In `ax.text(j, i, ...)`, why is the column index first?"
