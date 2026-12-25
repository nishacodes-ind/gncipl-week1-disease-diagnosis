# Week 1 Project: Disease Diagnosis Accuracy

- **Programme:** PIIP internship, Global Next Consulting India Private Limited (GNCIPL)
- **Week:** 1
- **Project:** 17, Medical Science, from the Week 1 project list
- **Author:** Nisha Kumari
- **Dataset:** Breast Cancer Wisconsin (Diagnostic), UCI Machine Learning Repository, which ships inside scikit-learn

## What this project is

The brief asks for a worked example of how the accuracy of a diagnostic test is measured: a confusion matrix, ROC curves and false positive rates. This repository is that work, done on a public dataset. Two simple classifiers are trained and compared, and their mistakes are examined rather than only their hit rate.

This is a demonstration, not a diagnosis tool. Nothing here is validated for clinical use and nothing in it is a medical claim. The data is a public teaching dataset, not patient data from a screening programme.

## Approach

- **Malignant is the positive class.** scikit-learn stores this dataset with 0 = malignant and 1 = benign, so the label is flipped to make 1 mean "the condition is present". Without that step, the false positive rate would be measured on the wrong group and every number after it would be misread.
- **80/20 stratified split.** 455 samples for training, 114 held back for testing, with the same malignant and benign mix in both halves. A fixed random seed makes the split reproducible.
- **Features standardised** to mean 0 and standard deviation 1, with the scaler fitted on the training data only and then applied to both sets, so no information from the test set leaks into training.
- **Two classifiers trained and compared:** logistic regression and a decision tree at default settings, both on the same scaled data.

## Why accuracy alone is not enough

The test set holds 114 cases: 72 benign and 42 malignant. A model that always answers "benign" would be right on all 72 benign cases and score about 63%, while catching no cancers at all. Accuracy on its own would call that a pass.

So the numbers that matter here are the confusion matrix and the two error rates:

- **False positive rate**: of the truly benign cases, the share wrongly flagged. A false alarm sends a healthy person for tests they did not need.
- **False negative rate**: of the truly malignant cases, the share missed. A missed cancer is the error with the worse consequence.

Sensitivity (the share of cancers caught) and specificity (the share of healthy cases correctly cleared) are the same two facts seen from the other side.

## Results

Test set, 114 cases, malignant as the positive class.

| Metric | Logistic regression | Decision tree |
| --- | --- | --- |
| Accuracy | 96.5% | 93.0% |
| False positive rate | 1.4% (1 of 72) | 5.6% (4 of 72) |
| False negative rate | 7.1% (3 of 42) | 9.5% (4 of 42) |
| Sensitivity | 92.9% | 90.5% |
| Specificity | 98.6% | 94.4% |
| AUC | 0.996 | 0.925 |

Logistic regression got 110 of the 114 cases right: one false alarm and three missed cancers. The decision tree got 106 right: four false alarms and four missed cancers. The tree scored 100% on its training data, so part of the gap to its test score is memorisation.

### Confusion matrices

![Confusion matrices for logistic regression and the decision tree on the 114 test cases](figures/confusion_matrices.png)

Rows are the true label, columns the prediction. The bottom row is the cancers, and the left-hand cell of that row is the one that hurts.

### ROC curves

![ROC curves for both models on the test set](figures/roc_curves.png)

Both models above were scored at one fixed threshold, 0.5. The ROC curve asks the same question at every threshold. AUC compresses the whole curve into one number: the probability that a randomly picked malignant case scores higher than a randomly picked benign one. 0.5 is a coin flip, 1.0 is perfect.

## What these numbers do not tell you

- The test set is only 114 samples, so one or two cases moving shifts the rates by a percentage point or two, and a different random seed would give slightly different figures.
- There was no hyperparameter tuning, no cross-validation and no feature selection. Both models are at their defaults.
- This is one dataset from one source, with clean measurements. Real screening data is messier, the share of malignant cases is far lower, and the images come from different scanners and different people.
- These rates describe how two models behave on this data. They say nothing about whether a test like this would help real patients.

## What is in this repository

| File | What it is |
| --- | --- |
| `disease_diagnosis_accuracy.ipynb` | The notebook. Loads the data, splits it, trains both models and computes every number above. Saved with its outputs. |
| `Week1_Report_Disease_Diagnosis_Accuracy.pdf` | The three-page written report for the submission. |
| `Disease_Diagnosis_Accuracy_Week1_Nisha_Kumari.pptx` | The presentation deck, eight slides. |
| `Disease_Diagnosis_Accuracy_Week1_Nisha_Kumari.pdf` | The same deck as a PDF. |
| `figures/confusion_matrices.png` | The confusion matrices for both models, as plotted by the notebook. |
| `figures/roc_curves.png` | The ROC curves for both models, as plotted by the notebook. |

## How to run

```
pip install numpy pandas matplotlib scikit-learn
```

Then open `disease_diagnosis_accuracy.ipynb` and run it top to bottom. It writes the two figures into `figures/` and takes about a second.
