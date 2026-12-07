# CK12D2 findings (written by code)

**h = 7 (tau 0.66, 1,794,656 test rows, 22.4% moved).** The gate `MAE_vs_zero` is **0.8405**, so the gate makes 16.0% fewer absolute errors than "no change". The regressor alone is 4.7547 (it does not beat "no change" alone, the gate is what makes it useful). The gate collects 35.5% of the gain of a perfect gate (answer-key gate 0.5502). RMSE (reference): gate 0.9318.

- *Against the earlier scores.* The earlier test scoring of the same block (`base63`, tau 0.62) gave 0.8911; the mean of the validation folds of `all129` at the same tau is 0.8887. This test is lower (better) than the earlier `base63` scoring and lower (better) than the validation mean.
- *By base day.* The gate beats "no change" on **13 of 13** base days. Best day 2026-10-21 (0.8113), worst day 2026-10-09 (0.8628).
- *By price group.* Lowest gate `MAE_vs_zero` (largest gain) in Q3: 0.69 to below 3.49 (0.8231), highest (smallest gain) in Q1: price < 0.49 (0.9077). The gate beats "no change" in all four groups.
- *By finish.* foil 0.8293; normal 0.8455; etched 0.9416. The gate beats "no change" for every finish.
- *Classifier.* ROC AUC 0.9351; accuracy at tau 88.1% against 77.6% for always "no move"; direction right on 76.0% of the rows that moved more than 1 percent; 82.2% of the rows are set to 0.

**h = 14 (tau 0.68, 1,788,050 test rows, 36.4% moved).** The gate `MAE_vs_zero` is **0.8586**, so the gate makes 14.1% fewer absolute errors than "no change". The regressor alone is 2.6328 (it does not beat "no change" alone, the gate is what makes it useful). The gate collects 37.8% of the gain of a perfect gate (answer-key gate 0.6263). RMSE (reference): gate 0.9276.

- *Against the earlier scores.* The earlier test scoring of the same block (`base63`, tau 0.64) gave 0.9017; the mean of the validation folds of `all129` at the same tau is 0.8936. This test is lower (better) than the earlier `base63` scoring and lower (better) than the validation mean.
- *By base day.* The gate beats "no change" on **13 of 13** base days. Best day 2026-10-13 (0.8412), worst day 2026-10-03 (0.8730).
- *By price group.* Lowest gate `MAE_vs_zero` (largest gain) in Q3: 0.69 to below 3.49 (0.8434), highest (smallest gain) in Q1: price < 0.49 (0.9289). The gate beats "no change" in all four groups.
- *By finish.* foil 0.8395; normal 0.8697; etched 0.9333. The gate beats "no change" for every finish.
- *Classifier.* ROC AUC 0.9223; accuracy at tau 84.1% against 63.6% for always "no move"; direction right on 73.7% of the rows that moved more than 1 percent; 68.6% of the rows are set to 0.

**h = 7, model A against model B, confusion matrix, intervals, trees.** Model A (fitted on `train` only) has a gate `MAE_vs_zero` of 0.8506 against 0.8405 for model B, so adding the validation block to the training data lowers the gate score by 1.02 percentage points (the gate decisions of the two models agree on 98.2% of the rows).
- *Confusion matrix (B).* Of the rows the gate sets to 0, 90.0% really did not move; of the rows it keeps, 79.6% moved; it keeps 63.2% of the rows that moved.
- *Interval (B, level 70%).* The interval holds the true change in 86.7% of all rows, 44.9% of the rows that moved and 71.1% of the rows that the gate kept and that moved. The overall hit rate is above the level because the rows that did not move are hit almost automatically (the interval of the rows set to 0 is narrow).
- *Trees (B, shown only).* The regressor reaches its lowest test MAE at 25 trees; at the 2,977 trees used its test MAE is 103.52% above that lowest value. The classifier reaches its lowest test log loss at 1282 trees, and at the 1,282 trees used it is 0.00% above its lowest value.

**h = 14, model A against model B, confusion matrix, intervals, trees.** Model A (fitted on `train` only) has a gate `MAE_vs_zero` of 0.8705 against 0.8586 for model B, so adding the validation block to the training data lowers the gate score by 1.19 percentage points (the gate decisions of the two models agree on 98.1% of the rows).
- *Confusion matrix (B).* Of the rows the gate sets to 0, 84.8% really did not move; of the rows it keeps, 82.7% moved; it keeps 71.4% of the rows that moved.
- *Interval (B, level 70%).* The interval holds the true change in 81.5% of all rows, 52.0% of the rows that moved and 69.0% of the rows that the gate kept and that moved. The overall hit rate is above the level because the rows that did not move are hit almost automatically (the interval of the rows set to 0 is narrow).
- *Trees (B, shown only).* The regressor reaches its lowest test MAE at 25 trees; at the 2,000 trees used its test MAE is 61.49% above that lowest value. The classifier reaches its lowest test log loss at 950 trees, and at the 950 trees used it is 0.00% above its lowest value.

**Limits.** (1) The test block is the **second look**: it was scored twice before (`CK07B2`, `base63`), so this is not a clean test. (2) The feature set (`all129`), the tau (0.66 and 0.68) and the number of trees (a rule of 1.2 times the trees of the latest `CK12A` fold, a proposal that is not confirmed as final) were chosen on the walk-forward folds, not on this block, and the `CK12C` models did not see these base days. (3) The block is 13 related base days of one period, so there is no significance test and the daily results are not independent. (4) The models were fitted on a GPU and scored here on the CPU: the last digits can differ. (5) The new days after 2026-10-21 were not used (decision of the project owner, 2026-12-07).
