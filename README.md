# MTG card price prediction (MTGJSON)

A forecasting project for Magic: The Gathering (MTG) card prices. It asks whether the price of a
card will move in the next 7 or 14 days, and by how much, to support a collector or small store
buyer deciding whether to buy a card now or wait. Sites such as MTGStocks and MTGGoldfish already
show price history well. This project asks whether a collector can own the price data and forecast
short-term movement from it. The final model reduces the average error by 16.0% (7 days) and
14.1% (14 days) against a "no change" forecast. When it forecast a fall, the price fell in 64.0%
(7 days) and 64.3% (14 days) of those cases.

**Tools:** Python, pandas, pyarrow (Parquet), XGBoost, LightGBM, scikit-learn, matplotlib,
Google Colab (GPU) and Kaggle.

The work ran from September to December 2026. This repository holds the notebooks with the
outputs of the runs that produced the results, the documentation written alongside them, and
the result tables and charts of the final test. It does not hold the data.

## The two vendors

The prices come from two US vendors, both read through MTGJSON:

- **TCGplayer** is an online marketplace where many sellers list cards, so its prices change
  often and in small steps. From 2026-07-16 to 2026-09-09, a card's TCGplayer price differed
  from the day before in 25.3% of cases (one case is one card's price on one day).
- **Card Kingdom** is a large card store that sets its own prices, which change less often but
  in larger steps. Over the same period, a card's Card Kingdom price differed from the day before
  in 4.9% of cases.

## Three models, built in order

Each model has a classifier that gives P(move). Where P(move) is below a cutoff the forecast is
set to 0 (no change), and otherwise a regressor gives the size and direction of the move. This
two-part design is called the gate. Each model is compared with a "no change" forecast on the
same test block.

| | TCGplayer line | Card Kingdom line | Final model |
|---|:---:|:---:|:---:|
| Classifier and gate | ✓ | ✓ | ✓ |
| Regressor trained only on cases where the price moved | ✗ (tried, did not help) | ✗ | ✓ |
| TCGplayer signals used as features | ✗ (own prices only) | ✗ | ✓ |
| Walk-forward validation run | ✓ | ✓ | ✓ |
| Settings chosen with walk-forward validation | ✗ | ✗ | ✓ |
| Number of features | 78 | 63 | 129 |
| Average error against "no change", 7 days | 1.1% smaller | 10.9% smaller | **16.0% smaller** |
| Average error against "no change", 14 days | 1.5% smaller | 9.8% smaller | **14.1% smaller** |

How to read the table:

- **Gate.** The TCGplayer line first tried a plain regressor, which did not beat "no change", so
  the gate was added. The Card Kingdom line was built with the gate from the start.
- **Moved-cases regressor.** Training the regressor only on cases where the price moved was tried
  on the TCGplayer line and did not improve any of the 5 validation folds, so that line keeps its
  original regressor. It was adopted for the final model after a small gain on Card Kingdom.
- **Walk-forward validation.** Run for all three models. For the TCGplayer and Card Kingdom lines
  it was a check made after the model existed. For the final model it chose the feature set, the
  cutoff and the number of trees.
- **Where the final gain comes from.** The TCGplayer signals improved the Card Kingdom result in
  all 5 validation folds, and the moved-cases regressor added a smaller gain. Together they do not
  explain the whole step from 10.9% to 16.0%, so the table should not be read as a split of it.

The TCGplayer line barely beats "no change" because TCGplayer prices move so often. The lines
forecast different prices, so each number is compared with its own "no change" forecast and the
columns are not a ranking.

## The result of the final model

Scored once on a locked test block of 13 base days (7 days ahead: 2026-10-08 to 10-21, 14 days
ahead: 2026-10-01 to 10-13):

| | 7 days | 14 days |
|---|---|---|
| `MAE_vs_zero` of the gate (below 1 beats "no change") | **0.8405** | **0.8586** |
| the same gate with the real answer (the ceiling) | 0.5502 | 0.6263 |
| share of that possible gain the gate collects | 35.5% | 37.8% |
| classifier ROC AUC | 0.9351 | 0.9223 |

`MAE_vs_zero` is the mean absolute error of the forecast divided by the mean absolute error of
forecasting no change at all, so 0.8405 means the average error is 16.0% smaller. The regressor
on its own is far worse than "no change" (`MAE_vs_zero` 4.76 and 2.63), because it is fitted on
moved rows only. The classifier gate is what brings the score below 1.

Read as a decision (test block, about 1.8 million cases):

| | 7 days | 14 days |
|---|---|---|
| Share of all test cases where the price fell | 13.0% | 21.2% |
| When the model forecast a fall, share that really fell | 64.0% | 64.3% |
| Of the cases that really fell, share the model had flagged | 63.7% | 64.4% |
| Of the cases that really rose, share the model had flagged | 25.9% | 34.2% |

The model catches falls more often than rises, so it is better suited as a warning to wait than
as a signal to buy.

![Direction of the forecast on the test block](results/CK12D3_report/chart_05_direction.png)

Full numbers, findings and limits are in the last two cells of
`forecasting/notebooks/ck_with_tcg/12_walkforward/CK12D3_report_all129.ipynb` and in
`results/`.

## What is honest about this result

- The test block had been scored once before with a smaller feature set, so it is a second look,
  not a clean out of sample claim.
- The feature set, the cutoff and the number of trees were chosen on walk forward validation
  folds, not on the test block.
- No hyperparameter search and no overfitting remedy were run. That was a limit of time and
  compute, not a finding.
- The price history is about four months long. Whether more data would move the result is not
  measured.
- The gain is smallest on the most expensive cards, which is where the money is.
- The forecasts are indicative only and are not financial advice.

## Layout

```
pipelines/                Daily price collection (bronze, silver, gold layers) and the card table
forecasting/notebooks/
    01_01 ... 04B         TCGplayer line: source rules, card age, lags and splits,
                          model dataset, feature EDA
    modelling/            TCGplayer line: baselines (05), classifiers and the gate (06),
                          the one time test (07), walk forward (08)
    ck/                   Card Kingdom line:
        01_data_rules/    CK01, source rules
        02_card_age/      CK02, card age cutoff
        03_lag_and_split/ CK03, lags and splits
        04_model_dataset/ CK04A to CK04C, model dataset, feature EDA, no move threshold
        modelling/        CK05 to CK08
    ck_with_tcg/          Card Kingdom with TCGplayer features:
                          09 series matching and cross vendor features,
                          10 classifier, 11 regressor,
                          12 walk forward, refit and the final test
Documentation/            A selection of the specifications and rules written during the work
requirements/             Pinned local environment
results/                  Tables and charts of the final test (CK12D2 and CK12D3)
ENVIRONMENTS.md           Which notebook ran where, and with which versions
```

Notebooks whose name ends in `_dataend_20261028` are the rebuild of the same step on the data
cut used by the modelling. The notebook without the suffix is the earlier build of that step.
A folder named `colab_kaggle_runs/` or `kaggle_runs/` holds the copy that came back from Colab
or Kaggle with its outputs.

## Where to start reading

| If you want | Open |
|---|---|
| The final result and what it means | `forecasting/notebooks/ck_with_tcg/12_walkforward/CK12D3_report_all129.ipynb` (last two cells) |
| How the test was scored, once, under a lock file | `.../12_walkforward/CK12D2_final_test_all129.ipynb` |
| Why this feature set and this cutoff | `.../12_walkforward/CK12B_walkforward_results_report_v2.ipynb` |
| How the data was built | `pipelines/MTGJSON_Price_Pipeline.ipynb`, then `forecasting/notebooks/ck/04_model_dataset/CK04A_build_model_dataset_dataend_20261028.ipynb` |
| The rules the project followed | `Documentation/forecasting/LEAKAGE_AND_VALIDATION.md`, `Documentation/forecasting/MODEL_EVALUATION_RULES.md` |

Some notebooks are several megabytes because the charts are saved inside them. If GitHub will
not render one in the browser, open it through nbviewer or download it.

## The pipeline notebooks

`pipelines/MTGJSON_Price_Pipeline.ipynb` is the collector that feeds everything in this
repository. All prices used by the models, for Card Kingdom and for TCGplayer alike, come from
it, read out of the gold layer with a vendor filter.

`pipelines/MTGJSON_Card_Attributes_TEMP.ipynb` builds the card table (set type, promo types,
reprint flag, basic land flag, parent set and similar card details) from the raw MTGJSON set
files. The model dataset notebooks read this table, so the card attribute features of the models
come from it. The name says temporary because the plan was to fold it into the main pipeline.
That has not been done, so it is still part of the data build.

`pipelines/TCGCSV_Price_Pipeline.ipynb` is a second collector for tcgcsv, a mirror of
TCGplayer prices. It was built and it ran, and it collected data, but **no modelling notebook
reads it**: the TCGplayer prices in the models come through MTGJSON. It is published here as
part of the data work, not as an input to the result.

## How the data was built

MTGJSON publishes `AllPrices.json`, which holds only the most recent days of daily prices. The
pipeline downloads it repeatedly and keeps every day it has ever seen, in three layers: bronze
(exactly as the source sent it), silver (one row per price point, one file per download) and
gold (all downloads combined, one row per card, vendor, finish and day, the newest download
winning, never edited by hand). The rule of the project is that a past run is never overwritten.

The modelling dataset covers price days 2026-06-18 to 2026-10-28, about 12.9 million card days
for the Card Kingdom line after the card age and price floor rules.

## Reproducing

The data is not in this repository, so the notebooks cannot be rerun as they stand. To rebuild
from scratch you would run the pipeline notebooks daily for several months, because the source
only publishes a rolling window. The notebooks are published with their outputs so the results
can be read and checked without the data.

Every modelling notebook ends with a check cell that tests each claim it makes against the
saved tables and stops with an error if one fails. The counts in the outputs (for example
"23 of 23 checks PASS") are those cells.

## Sources and terms

- MTGJSON, `AllPrices.json`: see `Documentation/sources/MTGJSON.md`
- tcgcsv, a mirror of TCGplayer prices: see `Documentation/sources/TCGCSV.md`
- Prices for Card Kingdom, TCGplayer and Manapool come through MTGJSON

No price data is redistributed here. Vendor prices appear only inside notebook outputs and in
summary tables, as the evidence for the findings. Check the terms of each source before reusing
any of it.

Magic: The Gathering is a trademark of Wizards of the Coast. This project is not affiliated
with Wizards of the Coast, MTGJSON, Card Kingdom, TCGplayer or Manapool.

## About this repository

This repository is a simplified version of the work. It shows the kind of working and the steps
that were gone through so far. The more detailed and more complex documentation stays on the
author's local machine and is not published here. Some documentation and some folders are
therefore missing, and a few of the included documents point to local files that are not part of
this copy (for example the running decision log and the runbook).

Anyone who wants to build on this work is recommended to fork the repository and reverse build
their own version with AI assistance, in the way this project was built. A good order is to start
from the final report, work back through the modelling notebooks, and finish at the pipeline that
builds the data. The missing documentation is best rebuilt along the way, not searched for.

## Notes on this copy

- The notebook outputs are from the real runs. Local file paths in those outputs have been
  replaced with `<project root>`, so a printed path reads
  `<project root>\forecasting\reports\...` instead of the original Windows path.
- Working notes, drafts, plans, handover files and the running decision log are not included.
  What is here is the finished line of work, and `Documentation/` holds only the specifications
  and rules a reader needs to judge it.
- See "AI assistance" below for how this work was produced.

## AI assistance

This project was built with Claude Code used as an assistant throughout. It helped write the
notebook code, the data processing and the modelling flow, the check cells, and most of the
written documentation, including this README.

What that does not cover: every run was started and executed by the author, on the author's
machine or in the author's Colab and Kaggle accounts. The outputs in the notebooks are those
real runs. The decisions are the author's, including the label rule, the feature set, the
gate cutoff, which block the final test was allowed to score, and when to stop. Where the
assistant made a recommendation that was then adopted, some notebooks record it that way next
to the decision, so the two can be told apart.

## Status

The modelling line is finished. Open items, written up at the end of
`CK12D3_report_all129.ipynb`: a learning curve to test whether more data is the lever, a clean
test on the days after 2026-10-21, simple rule baselines, a price range for a product, and a
hyperparameter search once the data question is answered. Before any rerun on newer days, the
card table step needs a fix for cards that MTGJSON moved from one set to another.

Potential next steps: longer forecast horizons, a closer look at the price gap between the two
vendors, and a local MTG price chart.
