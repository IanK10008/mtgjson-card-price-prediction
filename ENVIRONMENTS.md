# Environments

The notebooks did not all run in the same place. Heavy fits ran on a cloud GPU, everything
else ran on a local Windows machine. This file says which is which, because the Python and
library versions differ between them and a reader will see that in the saved outputs.

Every notebook writes a `run_info.json` next to its results with the versions of the run.
Where a number below is missing, that run recorded the environment but not the version.

## The three places

| Place | Used for | Python | Key libraries |
|---|---|---|---|
| Local Windows | data build, EDA, reports, the final test scoring | 3.15.2 (earlier runs 3.13.18) | xgboost 3.4.1, lightgbm 4.7.0, pandas 3.1.0, numpy 2.5.4, pyarrow 26.0.0 |
| Google Colab (GPU) | XGBoost fits on the full data (`device: cuda`) | 3.13.16 | xgboost 3.4.1 |
| Kaggle | LightGBM fits and some walk-forward folds | 3.13.18 | lightgbm 4.7.0, pandas 2.3.3, numpy 2.1.3 |

The local target is Python 3.15 (`requirements/requirements.txt`, pinned on 2026-10-28, with
Python 3.14 as the fallback: `requirements/requirements_py314.txt`). Colab and Kaggle supply
their own runtime, so their versions are whatever those services ran on the day. The versions
are therefore not identical across notebooks, and that is expected, not an error. The model
files record the library version they were fitted with.

## Which notebook ran where

| Notebook group | Place | Note |
|---|---|---|
| `pipelines/` | Local | Daily download and the bronze, silver, gold layers |
| `forecasting/notebooks/01_01` to `04B` | Local | TCGplayer line: rules, card age, lags, dataset, feature EDA |
| `forecasting/notebooks/modelling/05*`, `06*` | Local and Kaggle | Baselines and classifiers; `*_kaggle*` names are the Kaggle copies |
| `forecasting/notebooks/modelling/07`, `08*` | Local and Kaggle | Gate, one-time test, walk-forward |
| `forecasting/notebooks/ck/01_data_rules` to `04_model_dataset` (CK01 to CK04C) | Local | Card Kingdom line: rules, card age, lags, dataset |
| `forecasting/notebooks/ck/modelling/05*`, `06*` | Kaggle and Colab | Classifier and regressor fits |
| `forecasting/notebooks/ck/modelling/07*`, `08*` | Local and Colab | Gate and intervals local, refit and scoring on Colab |
| `forecasting/notebooks/ck_with_tcg/09*` | Local | Series matching and cross-vendor features |
| `forecasting/notebooks/ck_with_tcg/10*`, `11*`, `12A`, `12C`, `12D1` | Colab (GPU) | All model fits |
| `forecasting/notebooks/ck_with_tcg/12B`, `12D2`, `12D3` | Local | Reports and the final test scoring |

A folder named `colab_kaggle_runs/` or `kaggle_runs/` holds the copy that came back from the
cloud service with its outputs, unchanged.

## How a cloud run was fed

A `*_prepare_zip` notebook builds one zip of the columns a fit needs, the zip is uploaded to
Google Drive, the Colab or Kaggle notebook reads it, and the results come back as one zip that
is unpacked under `forecasting/reports/`. The test block was never part of those zips except in
the one notebook that was allowed to score it.

## What a reader cannot rerun

The data is not in this repository (see the README). The notebooks are published with the
outputs of the runs that produced the results, so the numbers can be read without the data.
