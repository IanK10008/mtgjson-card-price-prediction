# MTG card price prediction (MTGJSON)

Forecasting the 7 day and 14 day price change of Magic: The Gathering cards from a daily price
history built out of MTGJSON, for two vendors: Card Kingdom and TCGplayer.

The work ran from October to December 2026. This repository holds the notebooks with the
outputs of the runs that produced the results, the documentation written alongside them, and
the result tables and charts of the final test. It does not hold the data.

## About this repository

This repository is a simplified version of the work. It shows the kind of working and the steps
that were gone through so far. The more detailed and more complex documentation stays on the
author's local machine and is not published here. Some documentation and some folders are
therefore missing, and a few of the included documents point to local files that are not part of
this copy (for example the running decision log and the runbook).

The notebooks cannot be rerun without the data. Anyone who wants to build on this work is
recommended to fork the repository and reverse build their own version with AI assistance, in the
way this project was built. A good order is to start from the final report, work back through the
modelling notebooks, and finish at the pipeline that builds the data. The missing documentation is
best rebuilt along the way, not searched for.

## The result

The final model is a two part gate on the Card Kingdom line: a classifier gives P(move) and a
regressor gives the size and direction. Where P(move) is below a cutoff the forecast is set to 0.

Scored once on a held out block of 13 base days (h = 7: 2026-10-08 to 10-21, h = 14:
2026-10-01 to 10-13), with 129 features:

| | h = 7 | h = 14 |
|---|---|---|
| `MAE_vs_zero` of the gate (below 1 beats "no change") | **0.8405** | **0.8586** |
| fewer absolute errors than forecasting "no change" | 16.0% | 14.1% |
| the same gate with the real answer (the ceiling) | 0.5502 | 0.6263 |
| share of that possible gain the gate collects | 35.5% | 37.8% |
| classifier ROC AUC | 0.9351 | 0.9223 |

`MAE_vs_zero` is the mean absolute error of the forecast divided by the mean absolute error of
forecasting no change at all. The regressor on its own is far worse than "no change"
(`MAE_vs_zero` 4.76 and 2.63), because it is fitted on moved rows only. The classifier gate is
what brings the score below 1.

Read as a decision: when the gate forecasts a fall, 64% of those rows really fell, against a
base rate of 13% (h = 7) and 21% (h = 14). A forecast of a rise is much weaker, about 50%.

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

## Layout

```
pipelines/                Daily price collection (bronze, silver, gold layers)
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

## The two collectors

`pipelines/MTGJSON_Price_Pipeline.ipynb` is the collector that feeds everything in this
repository. All prices used by the models, for Card Kingdom and for TCGplayer alike, come from
it, read out of the gold layer with a vendor filter.

`pipelines/TCGCSV_Price_Pipeline.ipynb` is a second collector for tcgcsv, a mirror of
TCGplayer prices. It was built and it ran, and it collected data, but **no modelling notebook
reads it**: the TCGplayer prices in the models come through MTGJSON. It is published here as
part of the data work, not as an input to the result.

## How the data was built

MTGJSON publishes `AllPrices.json`, which holds only the most recent days of daily prices. The
pipeline downloads it repeatedly and keeps every day it has ever seen, in three layers: bronze
(exactly as the source sent it), silver, gold (the combined history, always rebuilt, never
edited by hand). The rule of the project is that a past run is never overwritten.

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
hyperparameter search once the data question is answered.
