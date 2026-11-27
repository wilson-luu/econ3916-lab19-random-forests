# Tree-Based Models: Random Forests

## Objective
I compared a single decision tree, linear models, and a Random Forest on California Housing data to evaluate how tree ensembles reduce variance, how two feature-importance measures differ, and how cross-validation tuning improves test performance.

## Methodology
* Split California Housing into training and test sets and compared a single unrestricted decision tree, OLS, Ridge, and a Random Forest on the same rows.
* Checked the single tree's leaf count and the Random Forest's out-of-bag score against test performance.
* Computed both mean decrease in impurity (MDI) and test-set permutation importance for the forest and compared their feature rankings side by side.
* Tuned `max_depth` and `max_features` by cross-validation and evaluated the tuned forest on the held-out test set.
* Wrote my own prompt from scratch asking an AI for a reusable feature-importance chart function, revised it across 2 rounds, and verified its output against my own permutation-importance numbers and an unseen decision tree.

## Key Findings
* On the test set, the single decision tree scored an R² of 0.6161, Ridge scored 0.5758, and the untuned Random Forest reached 0.8044.
* Impurity and permutation importance disagreed on geographic features: Latitude scored 0.0889 by MDI but 0.4465 by permutation importance.
* Tuning the forest by cross-validation raised test R² to 0.8116.
* Across 2 rounds of prompting, my AI-written feature-importance function matched all of my permutation-importance numbers and feature rankings while fitting zero new forests and generalizing to an unseen tree.
