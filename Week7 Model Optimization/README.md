# Week 7 - Model Optimization

## Overview
Last week we built our first models. This week we learn how to trust their scores and make them better. A single train/test split can be lucky or unlucky, so we test models several times with cross-validation. Then we let the computer choose model settings for us, learn why models fail by being too simple or too flexible, and fix them with regularization. We finish by diagnosing and repairing two broken models.

## What We Covered

**Day 1 - Cross-Validation (k-fold)**
Showed that the same model scored between 0.70 and 0.90 across 8 random splits. Learned k-fold and stratified k-fold, `cross_val_score`, reading the mean and the std, comparing models fairly, and using other scores such as recall, F1 and ROC-AUC.

**Day 2 - Hyperparameter Tuning**
Parameters versus hyperparameters. Used `GridSearchCV` (every combination) and `RandomizedSearchCV` (random combinations), tuned a pipeline with `step__setting` names, and learned the golden rule: tune with CV on the training data and look at the test set once. Also saw honestly that tuning does not always raise the test score.

**Day 3 - Overfitting, Underfitting and Regularization**
Saw underfitting and overfitting on a wave-shaped data set using polynomial degrees. Learned Ridge (shrinks) and Lasso (shrinks and can remove columns), the alpha setting, and why we scale first. Tested them on house data with 20 junk columns, including 30 repeated datasets to avoid trusting one lucky split.

**Day 4 - Review + Mini Challenge**
Reviewed the week, learned the diagnosis rule (train score versus test score), then diagnosed one overfit model and one underfit model, fixed both with GridSearchCV, and compared the final test scores.

## Files in This Folder
- `day-1-cross-validation.pdf` / `day-1-cross-validation.ipynb`
- `day-2-hyperparameter-tuning.pdf` / `day-2-hyperparameter-tuning.ipynb`
- `day-3-overfitting-regularization.pdf` / `day-3-overfitting-regularization.ipynb`
- `day-4-mini-challenge.pdf` / `day-4-mini-challenge.ipynb`
- `images/` - the diagrams used in the PDFs

All notebooks use made-up data created inside the notebook, so there is no data file to download.

## Week 7 Checklist

- [X] Day 1 - Cross-Validation (k-fold, StratifiedKFold, cross_val_score, mean and std)
- [X] Day 2 - Hyperparameter Tuning (GridSearchCV, RandomizedSearchCV, test set once)
- [X] Day 3 - Overfitting, Underfitting and Regularization (Ridge, Lasso, alpha, scaling)
- [X] Day 4 - Review + Mini Challenge (diagnose and fix an overfit and an underfit model)

## Skills Gained This Week
- Know why one train/test split is not enough, and can run k-fold cross-validation
- Can report a score as mean and std, and know when a gap is just noise
- Can tune hyperparameters with GridSearchCV and RandomizedSearchCV without touching the test set
- Can tell overfitting from underfitting by comparing train and test scores
- Understand Ridge and Lasso, and know that alpha must be tuned and features scaled first
- Can diagnose a poor model and choose a sensible fix

**Next up: Week 8 - Feature Engineering and Unsupervised Learning**
