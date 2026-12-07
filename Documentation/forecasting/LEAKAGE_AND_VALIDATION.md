# Leakage Prevention and Validation Rules (planned)

Written 2026-10-28. These rules apply to every forecasting notebook. They follow the data leakage rules of the household regression project, adapted to a time series.

## 1. Rules

- A feature at day t only uses prices up to and including day t. Rolling windows are trailing, never centred.
- The target uses the price at t+h. No feature may use any price after t.
- The split is **by date**, never random, because a random split lets the model see the future of the same card.
- A **gap of h days** sits between the end of one window and the start of the next, because the target of the last training day reaches h days into the next window.
- Cleaning thresholds, caps, price bands and any scaling are fitted on the training window only, then applied unchanged to validation and test.
- The test window is scored in **one notebook only** (`06_test_evaluation.ipynb`). Nothing is tuned or changed after that.
- The number of trees and all hyperparameters are chosen on the validation window, never on the training data.
- Forward filled days are flagged (`is_filled`). A filled price must never be used as the target price without the flag.
- A reprint, ban or announcement that happens after day t must not be visible in any feature of day t. Card attributes such as `isReprint` are taken as known at day t only if they were known then. Where this cannot be checked, the attribute is dropped.
- Cards of the same set move together, so results are also checked with a split that leaves a whole set out.
- The young card rule (base day at least 120 days after `card_release_date`) uses only the release date, which is known before day t, so it does not leak. A card released inside the test window cannot appear in training, and it only enters the test table once it is 120 days old.
- `is_canonical` in gold is decided per day from ids and finishes only, never from prices, so it does not look ahead.

## 2. Split plan (about 131 days of history)

| Window | Days (approx.) | Use |
|---|---|---|
| Train | the rest of the base days at the start. With data up to 2026-10-27 and a 28 day lookback there are about 97 base days for h = 7 (2026-07-16 to 2026-10-20), so train is about 45 to 50 days. For h = 14 (90 base days, gaps of 14) train is shorter, so h = 14 uses the rolling origin results more | Fit the model |
| Gap | h days | Not used |
| Validation | about 14 days | Tune and choose the number of trees |
| Gap | h days | Not used |
| Test | last 21 to 28 days | Final score, once |

Use an expanding window (rolling origin) for the validation results, with several origins, so one lucky period does not decide the choice. The exact dates are written into `03_data_preparation.ipynb` and printed.

## 3. Leakage checks to run

- **Horizon 1 check.** A model for h = 1 should look very good when features overlap with the target. If h = 7 looks as good as h = 1, something leaks.
- **Shuffled target check.** Shuffle `y` within the training window. The model must score no better than the baseline.
- **Feature date check.** Print the maximum date used by every feature group and confirm it is not after t.
- **Overlap check.** No `uuid + date` in more than one window.
- **Stale card check.** Report the score separately for cards that did not change price in the last 28 days.

## 4. Reporting rules

- Every table shows the number of days, cards and rows behind it.
- Metrics are shown for train, validation and test side by side, so overfitting is visible.
- All results are compared with the no change baseline, and the ranking metrics (Spearman, top decile) are reported next to the error metrics.
- State clearly that the training and validation scores of tuned models are in-sample for their own window.

## Update 2026-10-29: the split in use

From `03_lag_and_split_analysis.ipynb` and `04_build_model_dataset.ipynb`. Walk-forward by base day, 14 day blocks, expanding training window, purge gap of `h` days (last training base day = block start minus h minus 1), validation targets end before the test block.

| h | Fold | Train base days | Evaluate |
|---|---|---|---|
| 7 | val_1 | 07-16 to 08-11 | 08-19 to 09-01 |
| 7 | val_2 | 07-16 to 08-25 | 09-02 to 09-15 |
| 7 | val_3 | 07-16 to 09-08 | 09-16 to 09-29 |
| 7 | test | 07-16 to 09-29 | 10-07 to 10-20 |
| 14 | val_1 | 07-16 to 08-04 | 08-19 to 09-01 |
| 14 | val_2 | 07-16 to 08-18 | 09-02 to 09-15 |
| 14 | test | 07-16 to 09-15 | 09-30 to 10-13 |

Dates are for the data up to 2026-10-27 and move with every new pull. Notebook 04 asserts the purge gaps and runs a truncation test (features recomputed without any price after `t`, zero differences allowed). Details in `../drafts/LAG_AND_SPLIT_DECISION.md`.
