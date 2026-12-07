# Data Processing Specification (planned)

Written 2026-10-28, updated the same day after the gold rules and the card release dates were added. This is the specification for `forecasting/notebooks/03_data_preparation.ipynb` (the number 02 is now taken by `02_card_release_dates.ipynb`). It describes what the notebook must do, in order. Nothing here is built yet. Column names come from `../DATA_DICTIONARY.md`.

## 1. Inputs

| Input | Location | Key | Price column |
|---|---|---|---|
| MTGJSON gold | `mtgjson/gold/parquet/<SET>_gold.parquet` | `uuid + vendor + price_type + finish + platform + date` | `price` |
| Card release dates | gold column `card_release_date` (gold rules version 3, the pipeline builds it from the silver card table) | `uuid` | `card_release_date`, `first_usable_date` |
| tcgcsv gold | `tcgcsv/gold/parquet/<GROUPID>_gold.parquet` | `tcg_product_id + tcg_sub_type + date` | `market_price` |

Gold rules (see `../DATA_DICTIONARY.md`, gold rules version 2): read only rows with `is_canonical == True`. Cardmarket is not in gold. Cardhoarder (MTGO) and the Card Kingdom buylist are in gold but are not used.

The two gold tables name the price column differently (`price` and `market_price`). Rename `market_price` to `price` before stacking. The link between them is the TCGplayer product id, through `tcgcsv/silver/lookup/ProductMap_<date>.parquet`.

## 2. Steps

| # | Step | Rule |
|---|---|---|
| 1 | Load | Read the gold files of all sets with `is_canonical == True`. Keep `vendor = tcgplayer`, `price_type = retail`, `platform = paper` for the target series. Keep Card Kingdom retail and Manapool retail for Model B features. Do not use Cardhoarder or the Card Kingdom buylist |
| 1b | Card release | Join `card_release_dates.parquet` on `uuid`. Every card has a `card_release_date` (MTGJSON `originalReleaseDate`, else the set `releaseDate`) |
| 2 | Build the panel | One row per `uuid + finish + date`. Finish is `normal`, `foil` or `etched`. Etched is treated as a foil like finish: `finish_group` (normal or foil) plus `is_etched` |
| 3 | Complete the calendar | Insert every missing day between the first and last date of a card. Mark inserted days `is_filled = 1` and forward fill the price. A stale price is not a missing value. Never fill before the first price or after the last price. The source holes 2026-08-06, 2026-08-29 and 2026-10-14 are filled this way |
| 4 | Staleness | Compute `changed_today`, `days_since_change`, `flat_share_7d`, `flat_share_28d`, `n_changes_28d`, `flat_run_len`, `mean_abs_change_28d` from the raw prices before any cleaning |
| 5 | Clean | Keep `price_raw`. Add `price_clean`, `spike_flag` and `spike_reason` (see section 4). Drop prices at or below zero |
| 6 | Features | Build the features of `section 5` at day t using only data up to day t |
| 7 | Target | `y_h = ln(price_clean at t+h / price_clean at t)` for h = 7, 14 (and 1 for the leakage check). Drop rows where t+h is outside the history |
| 7b | Young cards | Keep a row (base day t) only when `t >= first_usable_date`, that is the card is at least `MIN_CARD_AGE_DAYS = 120` days old on day t. Rows before release are never used. The rule is per day: a new card enters the table on its `first_usable_date`. Print the rows removed by this rule |
| 7c | Thin series | Drop series with fewer than 28 days of real (not filled) prices. This removes the tiny promo, funny and box sets with sparse prices (for example MBC, PJAS, SLZ) |
| 8 | Split | By date only (see `LEAKAGE_AND_VALIDATION.md`) |
| 9 | Save | `data/processed/panel.parquet`, `features_h7.parquet`, `features_h14.parquet` and a `split` column |

## 3. Zero NaN policy

The features should have no missing values, so that every model family can use them (LightGBM and XGBoost accept NaN, but ridge and SGD do not).

- Minimum history of 28 days before a card enters the training table. A card with a shorter history is dropped for that row, not filled.
- Forward fill prices over inserted days and set `is_filled`.
- Where a feature has no value (for example `edhrec_rank` of a card without one), fill with a fixed value and add a flag (`has_rank`).
- Cap extreme values (for example returns) at a fixed percentile of the training window and record the cap values.
- Rows where `market_price` is NaN (only low, mid or high exist) are dropped.

## 4. Cleaning rules for spikes

Keep the raw price in every table. Flag a day as a spike when it is far from the trailing median of the same card, for example more than a set number of robust standard deviations (Hampel rule) **and** the move does not persist for N days. Cross checks: market price against low and mid (only from 2026-10-26), and TCGplayer against Card Kingdom. `highPrice` is not used because of price parking. The thresholds are decided in `01_01_single_set_gold_test_bench.ipynb` from the data, then fixed.

## 5. Planned features (Model A, TCGplayer only)

| Group | Features |
|---|---|
| Past returns | `ret_lag_1` to `ret_lag_10` (one day log returns) |
| Window summaries | `ret_14d`, `ret_28d`, `vol_28d` (standard deviation of daily returns), `max_ratio_28d` (max price over price now). 60 and 90 day versions are optional because of the short history |
| Staleness | `changed_today`, `days_since_change`, `flat_share_7d`, `flat_share_28d`, `n_changes_28d`, `flat_run_len`, `is_filled`, `mean_abs_change_28d` |
| Price level | `price_band` of the base day (a category), `log_price` |
| Card attributes | `finish_group`, `is_etched`, `rarity`, `version`, `edhrec_rank` with `has_rank`, `isReprint` count of printings, `isReserved` (absent means no) |
| Time since release | `days_since_card_release` from `card_release_date` (replaces the set date, which is wrong for Secret Lair, The List and promos). Always 120 or more in training because of step 7b. `days_to_set_release` is dropped, because cards before release are not used |
| Product type | `set_type` group (expansion and core, masters, commander, Secret Lair, promo, other), `is_promo`, `is_reprint` |
| Calendar | Day of week of the base day |

Dropped after discussion: ban status and rotation features (too complicated to maintain, and rare events in a 131 day window).

Model B adds cross vendor features from MTGJSON: the Card Kingdom retail to TCGplayer price ratio, recent Card Kingdom retail returns, and the same for Manapool retail. Manapool prices stay flat for long stretches and then jump, so Manapool is a feature only, never a target. The Card Kingdom buylist is not used (decision of 2026-10-28). A missing vendor price is never filled with a made up price: add a `has_<vendor>` flag, keep NaN for LightGBM and XGBoost, and use the fixed value plus flag of section 3 only for ridge. Join the vendors by `set_code + base collector number (without the star) + finish`, not by `uuid`, because a Card Kingdom foil price can sit on the plain `uuid` while the TCGplayer foil price sits on the star `uuid`.

## 6. Expected size (measured 2026-10-28 in `02_card_release_dates.ipynb`)

| Item | Value |
|---|---|
| TCGplayer retail paper series (card and finish) | 147,669 (97,993 cards, 668 sets) |
| Observed price days | 18.6 million, from 2026-06-18 to 2026-10-27 |
| Rows for h = 7, 28 day lookback, 120 day cut off | about 13.6 million (base days 2026-07-16 to 2026-10-20) |
| Rows for h = 14, same rules | about 12.6 million (base days 2026-07-16 to 2026-10-13) |
| Removed by the 120 day cut off | about 3 percent |

## 7. Checks to print in the notebook

- Rows and cards before and after each step, with the reason for every drop.
- Number of cards per set and per finish in the final table.
- Zero NaN check on the feature columns.
- Days of history per card (minimum, median, maximum).
- Distribution of `y_7` per split and per price band.
- Share of rows with `is_filled`, `spike_flag` and `flat_share_28d` above 0.9.

## Update 2026-10-29: what is built

`forecasting/notebooks/04_build_model_dataset.ipynb` implements this spec. Where it differs from the text above, the notebook is the current rule.

- Input is gold only (rules version 3). TCGplayer retail paper rows with `is_canonical == True`. Release dates come from the gold column `card_release_date`, with `card_release_dates.parquet` only as a fallback for older gold.
- A base day `t` and the target day `t + h` both need a real price. Carried forward prices (at most 7 days) are used for the features only, so the three source holes are never a base day or a target day.
- Rules in order: real price on `t`, real price on `t + h`, 28 days since the series' first price, card released, card at least 120 days old, price on `t` at least 0.25 dollars. The notebook prints the funnel.
- Features: log price, finish group, etched flag, rarity, card age, set age, own release after set, daily returns lags 1 to 7, and for windows 7, 14, 28 and 42 days the return, volatility, unchanged share, filled share and range position, plus days since the last change. 42 day features are empty when the history is shorter.
- Targets `y_7` and `y_14` with flags `use_h7` and `use_h14`. One file `model_dataset.parquet` with `metadata.json`, `funnel.csv`, `folds.csv` and `features.csv` next to it.
- A leakage test recomputes the features with every price after `t` removed and requires zero differences.
- Not built yet: cross vendor features (Card Kingdom retail, Manapool) and the Card Kingdom buylist flags for Model B, price spike cleaning.

## Update 2026-10-30: planned feature changes (not built yet)

These are proposals from the feature discussion of 2026-10-30. They are built first in a copy of `04_build_model_dataset.ipynb` and kept only if validation improves (acceptance rule below). Until then the feature list in "Update 2026-10-29" is the current rule.

### A. Base price and target price are never filled

A base day `t` and the target day `t + h` both need a real observed price. A row without a real price on `t` is not written (it is dropped, not a row with an empty base price), and a target is never filled. Training and evaluation therefore contain no missing base price. In live use, a card with no real price today gets no forecast (or is reported separately, with the last observed price and a stale flag).

### B. How filled days are used in the features

Carried forward prices stay limited to 7 days (`FILL_LIMIT_DAYS`) and only feed the features. Never interpolate, because a straight line between two prices uses the price after `t` (leakage). Change to test:

- The daily return of a filled day (`is_filled = 1`) is NaN, not 0. The next real day then carries the whole move since the last real price.
- `vol_k`, `unchanged_share_k` and `days_since_change` are counted on real observed days only, so a filled day is not counted as "no change".
- `filled_share_k` stays, so the model sees how much of the window is carried forward.
- Trees keep NaN. Ridge and neural networks get a fixed value (0 for returns) plus the flag, and every fill statistic is computed on the training rows only.

Sensitivity check: compare (1) the current rule, (2) NaN for filled days, (3) rows with `filled_share_28` above 10 percent removed. If the differences stay inside the bootstrap interval, keep the simplest version.

### C. Event features (computed on real observations up to `t`, searched back to the first price, not only inside the window)

| Feature | Meaning | NaN rule |
|---|---|---|
| `last_nonzero_return` | ln(price after the last change / price before it) | NaN when the series never changed |
| `prev_nonzero_return` | the same for the change before the last one | NaN with fewer than two changes |
| `days_between_last_two_changes` | days between the last two changes (update rhythm) | NaN with fewer than two changes |
| `never_changed` | 1 when the series has no change from its first price to `t` | none |

Already built and kept: `days_since_change` (cap 42) and `unchanged_share_7/14/28/42`. The number of changes in a window is `k × (1 − unchanged_share_k)`, so no separate `n_changes_k` is added (one of the two, never both, for ridge and neural networks).

### D. Other candidate groups, in order

1. Relative returns: the card return minus the median return of all cards on the same day, and minus the median of its set.
2. Price against the cheapest printing of the same card name (reprint pressure).
3. Cross vendor ratios for Model B (Card Kingdom retail and Manapool retail against TCGplayer), NaN plus a `has_<vendor>` flag.
4. Structured card attributes: `edhrec_rank` with `has_rank`, card type, colour, mana value, keywords.
5. TCGplayer mid and low against market (needs about 60 days of tcgcsv history, so not before about the end of 2026). The target stays the market price.

Not planned: word embeddings of the card text (adds little in the one MTG study that tried it, and the history is too short). If tested later, reduce to 5 to 10 dimensions first.

### E. Windows

Keep 7, 14 and 28 days, with 42 as an optional window that is empty when the history is shorter. No 56 day window until the history passes about 200 days, because it removes about 29 percent of the base days (28 days: about 97 usable days per card, 56 days: about 69).

### F. Acceptance rule

Add one group at a time. Keep it only if the validation Spearman (and direction accuracy on rows that moved) improves by more than the bootstrap interval. The bootstrap resamples cards (and dates or weeks) with 1,000 replicates for final results. A group that does not clear the interval is dropped.

### G. Decision of 2026-10-30 (agreed with the user, rule for the first modelling run)

- **Base day and target day must be real.** For `y_7` the price on `t` and on `t + 7` are real observed prices. For `y_14` the price on `t` and on `t + 14` are real. A row exists when at least one horizon is valid (as notebook 04 does). A joint rule (`t`, `t + 7` and `t + 14` all real) is an option only. Nothing is filled or interpolated for the base or the target.
- **Look back with forward fill, default limit 7 days.** For the day `t - k` (k = 7, 14, 28 and the window days) the feature uses the latest real price on or before that day, at most 7 consecutive missing days old. If there is none, the value is NaN and the row is kept (it is not dropped). The 7 days is a setting (`FILL_LIMIT_DAYS`), not a value derived from the data. A fill never looks forward, so it uses only information known on day `t`.
- **Measured on 19 sets (2026-10-30, a cloud re-implementation of the 04 rules, TCGplayer retail, 1,758,987 candidate rows for h = 7, not the output of a full 04 run).** Two consecutive real prices are 1 day apart in 97.66% of the cases, 2 to 7 days apart in 2.34% and more than 7 days apart in about 0.00%. The share of rows whose `ret_14` start day is still NaN is 0.04% with a fill limit of 3 days, 0.04% with 7 days and 0.03% with 14 days, so 3 to 14 days make no practical difference. The mean absolute change between two real prices is 0.83% at a 1 day gap and 1.45% at a 2 day gap, so a longer fill is less exact.
- **Rows lost by the rule (same sample, against filling everything).** Real `t` and `t + h`: 6.1% (h = 7) and 6.6% (h = 14). Real `t`, `t + 7` and `t + 14`: 9.9%. The same plus real `t - 7`, `t - 14`, `t - 28`: 16.6%. A fully real 28 day window: 63.5% (h = 7) and 60.6% (h = 14), so it is not used. Three source holes (2026-08-06, 08-29, 10-14) sit inside most 28 day windows.
- **Unchanged prices are not missing values.** A card that shows the same price every day for weeks has real records, no fill happens and the row is kept. It is handled by the staleness features (`days_since_change`, `unchanged_share_k`, `never_changed`) and reported as its own group. When the price did not change between `t` and `t + h`, `y` is exactly 0 (never NaN: 0 NaN in 1,650,818 rows). In the 19 set sample `y` was 0 in 31.7% of the rows (the 02 age table gives 48.6% for cards a year or older). The earlier note "about 89 percent of 7 day targets are zero" came from a two set scratch test and is not used.
- **Days since the last price change (h = 7, 1,650,818 rows).** Changed today 27.9% of the rows (next 7 days unchanged 15.5%), 1 to 6 days 45.2% (28.5%), 7 to 13 days 13.4% (44.3%), 14 to 20 days 5.3% (53.0%), 21 to 27 days 2.6% (59.2%), 28 days or more 5.5% (76.6%). The longer a price has been still, the more likely it stays still, so `days_since_change` carries signal.
- **Selection effect to state in every report.** Only rows with a real target are kept, so the results describe cards that will have a price at `t + h`. Report the number of rows removed and the removal by price band, set type and filled share.

