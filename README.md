# Smartphone Addiction Analysis — Decision Tree Classifier

A machine learning project that predicts smartphone addiction using behavioural 
usage data. Built as part of a university ML assessment.

---

##  Dataset

- **Source:** Smartphone Usage and Addiction Analysis
- **Records:** 7,500 rows × 16 columns
- **Target Variable:** `addicted_label` (0 = Not Addicted, 1 = Addicted)

**Key Features Used:**
- Daily screen time, social media hours, gaming hours
- Sleep hours, work/study hours, age
- Notifications per day, app opens per day
- Weekend screen time, stress level, gender

---

##  What the Code Does

### 1. Data Preprocessing
- Drops irrelevant ID columns
- Fills 819 missing values in `addiction_level` using mode imputation
- Checks for outliers using the IQR method (none found)
- Applies **Min-Max Normalization** to all numerical features
- Applies **Label Encoding** to categorical columns

### 2. Model Training
Two Decision Tree models trained and compared:

| Model | Criterion | How it splits |
|---|---|---|
| DT 1 | Gini Impurity | Minimises probability of misclassification |
| DT 2 | Entropy | Maximises information gain at each split |

Both models tested at depths: 3, 5, 10, None

### 3. Evaluation
- Accuracy, Precision, Recall, F1 Score
- 5-Fold Cross Validation
- Confusion Matrix
- Feature Importance
- Overfitting curve (train vs test accuracy)

---

## 📈 Results

| Model | Accuracy | F1 Score | CV Accuracy | Leaves |
|---|---|---|---|---|
|  Entropy DT (depth=3) | 94.13% | 0.9568 | 93.76% | 4 |
| Gini DT (depth=3) | 94.07% | 0.9563 | 93.75% | 6 |

**Winner: Entropy** — marginally better on all metrics and produces 
a simpler tree (4 leaves vs 6), meaning it generalises better with 
less complexity.

**Top predictors:** `social_media_hours` and `daily_screen_time_hours` 
together account for ~95% of feature importance.

---

##  Dependencies

| Library | Purpose |
|---|---|
| pandas | Data loading and manipulation |
| numpy | Numerical operations |
| matplotlib | Plotting charts |
| seaborn | Heatmaps and styled plots |
| scikit-learn | Decision Tree, preprocessing, metrics |
| openpyxl | Excel report generation |

---

##  Key Concepts

**Why Decision Tree?**
Chosen for interpretability — the model produces human-readable rules
like *"if social_media_hours > 0.45 AND screen_time > 0.55 → Addicted"*

**Why depth=3?**
Deeper trees memorise training data (overfitting). At depth=3 the gap
between train accuracy (94.4%) and test accuracy (94.1%) is minimal,
meaning the model actually generalises to new data.

**Gini vs Entropy?**
Both produce nearly identical results. Entropy wins slightly on this
dataset and produces a simpler tree. Gini is faster to compute
(no logarithm), so for larger datasets Gini would be preferred.

---

| Final Report | 10 | Excel report with all sections |
