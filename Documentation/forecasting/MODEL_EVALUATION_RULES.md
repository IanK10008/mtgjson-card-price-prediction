# Model evaluation rules (notebooks 05 and later)

Written 2026-11-05. These rules are fixed BEFORE the v3 runs and the later tuning, so that no score is chosen after seeing the results. Everything is judged on the validation block. The test block stays closed until the model, the loss, the settings and the features are final, and is then scored once.

## 1. What notebook 05 is for

| Role | What | Where |
|---|---|---|
| Baselines | `dummy_mean` (every card gets the mean of `y` on the training rows) and `zero_change` (every card gets 0, the price does not move). They use no feature | every 05 notebook |
| Starting model | LightGBM (05A1 h = 7, 05A2 h = 14) and XGBoost (05B1, 05B2) with ONE agreed setting, the "reasonable limit" | every 05 notebook |
| Feature set question | the same model on `base63` (63 base features of `model_dataset_v3`) and on `all78` (plus the 15 new features) | run 1 and run 2 of each 05 notebook |
| Hyperparameter tuning | other losses (L1), the `limit` preset, learning rate and early stopping changes, a two step model | notebook 06, later |

The aim of 05 and 06: keep the ranking ability of the model and bring the MAE in percent below the zero change forecast. The bar on v2 was 3.64 percent for h = 7 and 6.09 percent for h = 14 (validation block).

## 2. The starting setting ("reasonable limit")

| Setting | LightGBM | XGBoost | Why |
|---|---|---|---|
| Loss | Huber, alpha 0.2 | pseudo-Huber, slope 0.2 | a few price glitches cannot pull the model. The two losses differ only in the shape at 0.2 (sharp or smooth), and on v2 the two models gave the same scores (correlation of predictions 0.98), so they are not forced to be identical |
| Leaves, depth | 255, 12 | 255 (lossguide), 12 | more room than the v2 setting (63, 8). Depth 12 leaves space for 255 leaves |
| Smallest leaf | 500 rows | hessian weight 250 | a series has about 52 training rows, so 500 rows is about 10 cards or more. A smaller leaf could hold 2 cards and learn them by heart |
| Bins | 255 | 255 (hist) | 1023 bins double the memory for almost no gain |
| L2 on leaves (`reg_lambda`) | 10 | 10 | shrinks leaf values toward 0, little effect with leaves of 500 rows |
| Learning rate, tree cap, patience | 0.02, 10,000, 500 | 0.02, 10,000, 500 | smaller steps with more trees is the safest way to push a model. Early stopping on the validation block only chooses the number of trees |
| Row and feature sampling | 0.7, 0.8 | 0.7, 0.8 | keeps trees different and limits over fitting |
| Refit for the final test | best trees x 1.2 on `train_full` | same | only when `SCORE_TEST = True` at the very end |

Fallback presets in Step 0: `limit` (1023 leaves, depth 15, 100 rows, 1023 bins, L2 50) and `v2_baseline` (the setting of the first run). Every saved file name carries a run tag such as `v3_base63_reasonable_limit`.

## 3. The scores

Example with 4 cards whose true changes are 0, 0, +10 and minus 4 percent.

| Score | Meaning | Example (zero change predicts 0 for all) |
|---|---|---|
| MAE | mean absolute error of `y_hat - y` in log units | zero change errs 0, 0, 10, 4, MAE 3.5 (in percent units here) |
| MAE in percent (`MAE_pct`) | the same in plain percent of price, `100 * mean(abs(exp(y_hat) - exp(y)))` | |
| RMSE | like MAE but a big miss counts much more | |
| `MAE_vs_zero` | MAE of the model divided by MAE of zero change. Under 1 means the model errs less than "nothing changes" | a model with MAE 2.55 gives 2.55 / 3.5 = 0.73 |
| Spearman | rank correlation of predictions and truth over all validation rows. Only the order counts, not the size | the card predicted highest really rose most |
| Direction accuracy | among rows that moved more than 1 percent, the share where the sign of the prediction equals the sign of the truth. 0.5 is a coin, a prediction of exactly 0 counts as wrong | |

Why zero change is hard to beat on MAE: about half of the 7 day changes are exactly 0. A model that predicts a small move for every card loses a little on each of those rows. Why the ranking scores are kept: a model can win MAE by predicting 0 for almost every card, which is useless for an app that should say which cards will rise.

## 4. The three gates (Step 6b of every 05 notebook)

| Gate | Rule |
|---|---|
| 1 must pass | RMSE below the RMSE of zero change, Spearman at least 90 percent of the reference run, direction accuracy at least 0.55 |
| 2 main score | the lowest MAE in percent |
| 3 not luck | a lower daily MAE in percent than the reference on at least 10 of the 14 validation days |

The reference is the first run of the same model on v2 (`lightgbm_valid.parquet` or `xgboost_valid.parquet`, no run tag). A run that passes gate 1 but not gate 3 is a tie, and then the simpler run is kept (fewer features, smaller trees, faster). h = 7 and h = 14 are judged separately.

Results of v2 against these gates (2026-11-01): LightGBM and XGBoost pass gate 1 for both horizons, but lose to zero change on MAE in percent (h = 7: 3.84 to 3.86 against 3.64, h = 14: 6.22 to 6.24 against 6.09). LightGBM and XGBoost are a tie.

## 5. Order of the runs

1. 05A1 and 05A2 (LightGBM) with `base63`, then with `all78`. Decide the feature set with the gates.
2. 05B1 and 05B2 (XGBoost) with the same choices, as a check.
3. Notebook 06: L1 loss, the `limit` preset, other learning rates, then a two step model (will the price move at all, then how much), then a light search of 20 to 40 settings over several walk forward folds.
4. Final: refit the chosen model on `train_full` and score the test block once.

## 6. How feature importance is computed

Gain importance: every split of every tree reduces the loss by some amount (the gain, computed from the gradients and hessians of the loss and the L2 term). The gains of all splits on one feature are added and divided by the total. It favours numeric features with many values, so a 0/1 feature with low gain is not useless. Permutation importance on the validation block and group ablation are the fair checks before a feature is dropped.
