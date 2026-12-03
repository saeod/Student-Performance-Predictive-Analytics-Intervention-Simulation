# Student Performance: Predictive Analytics & Intervention Simulation (R)

Can a school identify students at risk of failing **early enough to act**, and what would changing study time and absences realistically achieve?

This project answers that with 10-fold cross-validated models, statistical tests, and a bootstrapped what-if simulation on the UCI Student Performance dataset (Math course).

## Key findings

| Question | Result |
|---|---|
| How much do earlier grades drive the final grade (G3)? | Hugely. With G1+G2, Random Forest reaches **R² = 0.85** (RMSE 1.74). Without any prior grades it falls to **R² = 0.25** (RMSE 3.89). |
| When is the earliest useful warning point? | **After the first-term grade (G1):** R² = 0.70 (RMSE 2.44), leaving time to intervene. |
| Can we predict failure from background and behaviour alone? | Only weakly. Best model (RF, no prior grades) explains ~25% of variance vs. a mean-prediction baseline at ≈ 0. |
| What matters most among behavioural factors? | **Past failures**: each previous failure is associated with about **−1.7 grade points** (p < 0.001). |
| Do study time and absences matter? | Not significantly in this data (p = 0.17 and p = 0.11). |
| Would raising study time and halving absences rescue at-risk students? | **Inconclusive.** Estimated average gain +0.35 points, 95% bootstrap CI **−0.30 to +1.14** (includes zero). |

**Bottom line:** early prediction without grades is weak, the first-term grade is the practical trigger for intervention, and the proposed study-time/absence intervention shows no confirmed effect in this data.

## Cross-validation results (10-fold, mean over folds)

| Scenario | Model | RMSE | MAE | R² |
|---|---|---|---|---|
| Baseline (predict mean) | – | 4.57 | 3.43 | −0.02 |
| A: with G1 + G2 | Linear Regression | 1.98 | 1.34 | 0.81 |
| A: with G1 + G2 | Random Forest | 1.74 | 1.15 | 0.85 |
| B: with G1 only | Linear Regression | 2.79 | 2.09 | 0.61 |
| B: with G1 only | Random Forest | 2.44 | 1.79 | 0.70 |
| C: no prior grades | Linear Regression | 4.38 | 3.34 | 0.05 |
| C: no prior grades | Random Forest | 3.89 | 2.98 | 0.25 |

R² is computed as `1 − SSE/SST` on each held-out fold (not the squared correlation).

## Statistical tests

- Final grade by sex (Welch t-test): p = 0.040. Boys average ~0.95 points higher.
- Final grade by internet access (Welch t-test): p = 0.0496.
- Study time vs. G3 (Spearman): ρ = 0.11, p = 0.037. Weak.
- Final grade by number of past failures (ANOVA): p < 0.001.

With several tests on one dataset, borderline p-values (≈ 0.04–0.05) should be read as weak evidence, not as established effects.

## Approach

1. **Data quality checks:** no missing values or duplicates; 38 students (9.6%) have G3 = 0, likely dropouts or no-shows rather than true zero scores.
2. **Exploratory analysis:** grade distribution, correlations with G3, grades by past failures, absences vs. grade.
3. **Statistical tests:** see above.
4. **Modelling with 10-fold CV:** Linear Regression and Random Forest, three feature scenarios (A/B/C) to expose data leakage from prior grades, plus a naive baseline. All models use the same folds for a fair comparison.
5. **Sensitivity check:** repeating scenario C without G3 = 0 students (RF R² = 0.18, LM R² = 0.08) shows the weak early-warning result is not driven only by dropouts.
6. **Feature importance:** permutation importance (%IncMSE) from a Random Forest without prior grades.
7. **What-if simulation:** an interpretable linear model, at-risk = predicted G3 < 10, scenario = study time raised to at least level 3 and absences halved, with a 1,000-resample bootstrap for uncertainty.

## Limitations

- 395 students from two Portuguese schools, a single course and year. Results may not generalise.
- Observational data: associations, not causal effects. The simulation shows what the model predicts, not what an intervention would achieve.
- Absences has a counter-intuitive positive coefficient (not significant), likely related to students who dropped out; it should not be taken as "absences help".
- The at-risk flag in the simulation comes from a weak model (R² ≈ 0.2), so at-risk membership itself is uncertain.
- Study time and several other variables are self-reported ordinal scales treated as numeric.

## Recommendations

1. Use the **first-term grade (G1)** as the trigger for early-warning flags, as it is the earliest point with strong predictive power.
2. Treat **past failures** as the main risk marker for targeted support.
3. **Pilot** any study-time or attendance programme with a proper comparison group before scaling; this data cannot confirm it works.

## How to run

1. Open `Student_Performance_Analytics_R_v2.ipynb` in Google Colab (R runtime) or Jupyter with an R kernel.
2. Run all cells top to bottom. The notebook downloads the dataset from UCI automatically (internet required) and installs `tidyverse` and `randomForest` if missing.
3. Random seed is fixed (`set.seed(42)`) for reproducibility.

## Tech

R · tidyverse · ggplot2 · randomForest · base R `lm`, `t.test`, `cor.test`, `aov`

## Data

[UCI Machine Learning Repository: Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance) (Cortez & Silva, 2008). Please check and follow the dataset's license/citation terms on the source page. The raw data is not included in this repository.

## Author

Saeed Alshahrani · Computer Science, King Khalid University
