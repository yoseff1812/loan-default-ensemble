<<<<<<< HEAD
# Loan Default Prediction with Ensemble Learning

This project predicts whether a borrower will **not** fully repay a loan and compares single models with bagging, boosting, voting and stacking ensembles.

## Dataset

`loan_data.csv` contains 9,578 loans. The target is `not.fully.paid` (1 = not fully repaid), which is true for 16% of them.

| Feature | Meaning |
|---|---|
| `credit.policy` | 1 if the borrower meets the lender’s underwriting criteria |
| `purpose` | Purpose of the loan |
| `int.rate` | Interest rate |
| `installment` | Monthly payment |
| `log.annual.inc` | Natural log of annual income |
| `dti` | Debt-to-income ratio |
| `fico` | FICO credit score |
| `days.with.cr.line` | Days with a credit line |
| `revol.bal` | Revolving balance |
| `revol.util` | Revolving line utilisation |
| `inq.last.6mths` | Credit inquiries in the last 6 months |
| `delinq.2yrs` | Times 30+ days past due in the last 2 years |
| `pub.rec` | Derogatory public records |

![Target distribution](images/target_distribution.png)

## Method

1. **Exploration:** target balance, interest rate by purpose and feature correlations.
2. **Split:** stratified 70% train, 15% validation, 15% test (`random_state=42`).
3. **Preprocessing:** one-hot encoding for `purpose` and scaling for logistic regression, both inside scikit-learn pipelines so they are fitted on training data only.
4. **Models:** baselines (Dummy, Logistic Regression, Decision Tree), bagging (Bagging, Random Forest, Extra Trees), boosting (AdaBoost, Gradient Boosting, HistGradientBoosting, XGBoost, LightGBM, CatBoost), soft voting and stacking.
5. **Tuning:** 5-fold cross-validated search for Logistic Regression, Extra Trees and Random Forest, optimising F1.
6. **Threshold:** chosen to maximise F1 on the validation set.
7. **Test:** the final model is evaluated on the test set.

## Validation results

Sorted by PR-AUC. Precision, recall and F1 use the default 0.5 threshold.

| Model | Family | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---:|---:|---:|---:|---:|
| Logistic Regression | Baseline | 0.228 | 0.557 | 0.323 | 0.667 | 0.255 |
| Logistic Regression (tuned) | Tuned | 0.229 | 0.557 | 0.325 | 0.667 | 0.255 |
| Extra Trees | Bagging | 0.233 | 0.387 | 0.291 | 0.656 | 0.253 |
| Stacking | Combined | 0.225 | 0.535 | 0.317 | 0.667 | 0.251 |
| Soft Voting | Combined | 0.284 | 0.143 | 0.191 | 0.668 | 0.246 |
| Extra Trees (tuned) | Tuned | 0.249 | 0.491 | 0.330 | 0.654 | 0.240 |
| Random Forest (tuned) | Tuned | 0.239 | 0.357 | 0.286 | 0.652 | 0.240 |
| Random Forest | Bagging | 0.282 | 0.152 | 0.198 | 0.659 | 0.237 |
| Bagging | Bagging | 0.253 | 0.087 | 0.129 | 0.653 | 0.237 |
| XGBoost | Boosting | 0.273 | 0.013 | 0.025 | 0.654 | 0.236 |
| CatBoost | Boosting | 0.200 | 0.009 | 0.017 | 0.658 | 0.235 |
| Gradient Boosting | Boosting | 0.267 | 0.017 | 0.033 | 0.650 | 0.229 |
| LightGBM | Boosting | 0.188 | 0.013 | 0.024 | 0.647 | 0.228 |
| Hist Gradient Boosting | Boosting | 0.125 | 0.009 | 0.016 | 0.641 | 0.227 |
| AdaBoost | Boosting | 0.000 | 0.000 | 0.000 | 0.642 | 0.223 |
| Decision Tree | Baseline | 0.212 | 0.209 | 0.211 | 0.531 | 0.171 |
| Dummy | Baseline | 0.000 | 0.000 | 0.000 | 0.500 | 0.160 |

![Model comparison](images/model_comparison.png)

## Final model

Tuned logistic regression (`C=0.1`, balanced class weights) with a decision threshold of **0.458**. It has the highest validation PR-AUC and is easy to interpret.

| Test metric | Score |
|---|---:|
| Recall | 0.670 |
| Precision | 0.220 |
| F1 | 0.331 |
| ROC-AUC | 0.673 |
| PR-AUC | 0.322 |
| Balanced accuracy | 0.609 |

![Confusion matrix](images/confusion_matrix.png)

## What the results show

- Accuracy is misleading here: always predicting “repaid” scores 84%.
- The boosting models had no class weighting, so at the 0.5 threshold they found very few defaults. This is not a like-for-like comparison of the algorithms.
- The gaps between the best models are small, so no model is clearly the best.

## Limitations and next steps

The predictive signal is modest: of the borrowers flagged in the test set, 22% did not fully repay. This is a learning project, not a lending tool. Next steps are class weighting and threshold tuning for boosting, feature engineering, repeated cross-validation and probability calibration.

## How to run

```bash
pip install -r requirements.txt
```

Put `loan_data.csv` in the `data/` folder, then:

```bash
cd notebooks
jupyter notebook loan_default_ensemble.ipynb
```

XGBoost scores can differ slightly between machines.

## Repository structure

```
├── notebooks/loan_default_ensemble.ipynb
├── results/model_comparison.csv
├── images/
├── data/              (dataset not included)
├── requirements.txt
└── README.md
```
=======
# loan-default-ensemble
loan-default-ensemble
>>>>>>> 8aaa5a7d4a3ce9b39bc08d4870604ca31663d2ae
