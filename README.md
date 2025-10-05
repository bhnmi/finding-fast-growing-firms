**Predicting High-Growth Companies**

Authors: Behnam Zoghi Roudsari & Omar Mohamed
Dataset: Bisnode Firms (2010–2015)

**Overview**

This project explores methods to predict high-growth firms using econometric and machine learning models. We test different definitions of high growth, drawing on corporate finance literature, and evaluate models across the manufacturing and service sectors.

**Methodology**

Data preparation: Panel dataset cleaning, feature engineering, and handling of extreme values.

Models: Multiple specifications of logit, LASSO logit (with regularization), and Random Forest (with grid search optimization).

Evaluation: Five-fold cross-validation, holdout validation, confusion tables, ROC curves, and loss-function-based classification thresholds.

Industry analysis: Comparison of predictive performance for manufacturing vs. service firms.

**Results**

LASSO logit outperformed standard logit models in terms of expected loss, RMSE, and AUC.

Random Forest achieved the best predictive accuracy but required balancing techniques to handle class imbalance.

Service-sector models performed better than those for manufacturing, though differences in the holdout set were smaller.

**Files**

data_preperation.ipynb → Cleans the panel dataset, constructs features, and prepares the sample for modeling.

finding-fast-growing-firms.ipynb → Trains and evaluates the predictive models, implements classification strategy, and generates performance metrics.

Report.pdf → Summary report describing methodology, results, and discussion.

**Dataset Access**

The dataset used in this project is available at:
https://osf.io/hbza3

**How to Run**

Run data_preperation.ipynb to generate a clean dataset.

Run finding-fast-growing-firms.ipynb to train models, evaluate performance, and reproduce results.
