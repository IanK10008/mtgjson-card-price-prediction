# Naming and Folder Rules

**Status:** Final v3

## 1. Folder layout

```
MTG 90 days price data/
├── MTGJSON_Price_Pipeline.ipynb
├── TCGCSV_Price_Pipeline.ipynb
├── memory.md
├── Documentation/
│   ├── README.md, RUNBOOK.md, DATA_DICTIONARY.md, NAMING_AND_FOLDERS.md
│   ├── sources/                        MTGJSON.md, TCGCSV.md
│   └── archive/                        old 7ED test, first full-load notebook, first pipeline notebook
├── mtgjson/
│   ├── RUN_LOG.csv                     append-only run ledger for this source
│   ├── bronze/                         raw data, never edited
│   │   ├── raw_json/<YYYYMMDD>/<SET>_<YYYYMMDD>.json
│   │   └── manifests/run_<YYYYMMDD>/   SetList.csv, PriceDateRanges.csv, run_summary.json
│   ├── silver/                         cleaned, one file per set per run, never edited
│   │   └── parquet/<YYYYMMDD>/<SET>_<YYYYMMDD>.parquet
│   │   └── card_attributes/<YYYYMMDD>/<SET>_card_attributes_TEMP_<YYYYMMDD>.parquet   temporary, until gold rules version 4
│   └── gold/                           rebuildable from silver and bronze
│       └── parquet/<SET>_gold.parquet
├── tcgcsv/                             same inner layout as mtgjson/
│   ├── RUN_LOG.csv                     one row per group per run
│   ├── bronze/
│   │   ├── raw_json/<YYYYMMDD>/<GROUPID>_<YYYYMMDD>_prices.json.gz and ..._products.json.gz
│   │   └── manifests/run_<YYYYMMDD>/   Groups.csv, GroupMap.csv, MatchReport.csv, run_summary.json
│   ├── silver/
│   │   ├── parquet/<YYYYMMDD>/<GROUPID>_<YYYYMMDD>.parquet
│   │   └── lookup/ProductMap_<MTGJSON pull date>.parquet
│   └── gold/parquet/<GROUPID>_gold.parquet
├── combined/                           (planned) both sources joined for forecasting
└── AllSets_Data/                       LEGACY (2026-09-17 load). Not used by the notebook any more
```

Every source folder has the same inner layout. There is one folder per run (`<YYYYMMDD>`) in `bronze/raw_json/` and `silver/parquet/`. Do not create folders named after set codes, because a folder called `CON` is rejected by Windows.

## 2. File naming

| Layer | Pattern | Example |
|---|---|---|
| Bronze raw JSON | `<SETCODE>_<YYYYMMDD>.json` | `7ED_20261028.json` |
| Silver | `<SETCODE>_<YYYYMMDD>.parquet` | `CON_20261028.parquet` |
| Temporary card attributes | `<SETCODE>_card_attributes_TEMP_<YYYYMMDD>.parquet` | `7ED_card_attributes_TEMP_20261029.parquet` |
| Gold | `<SETCODE>_gold.parquet` | `7ED_gold.parquet` |
| Manifests | fixed names inside `run_<YYYYMMDD>/` | `SetList.csv` |
| tcgcsv bronze prices | `<GROUPID>_<YYYYMMDD>_prices.json.gz` | `17670_20261028_prices.json.gz` |
| tcgcsv bronze products | `<GROUPID>_<YYYYMMDD>_products.json.gz` (only on days when refreshed) | `17670_20261028_products.json.gz` |
| tcgcsv silver | `<GROUPID>_<YYYYMMDD>.parquet` | `17670_20261028.parquet` |
| tcgcsv gold | `<GROUPID>_gold.parquet` | `17670_gold.parquet` |
| tcgcsv product lookup | `ProductMap_<MTGJSON pull date>.parquet` | `ProductMap_20261027.parquet` |

- **SETCODE** is the MTGJSON set **code**, not the set name (names contain spaces and symbols).
- **YYYYMMDD** is the **pull date** (the day the data was downloaded), year first so files sort by date. It is not a price date. Price dates live in the `date` column.
- The pull date is decided once at the top of the notebook (`PULL_DATE`) and never typed by hand.
- tcgcsv names its files by TCGplayer group ID instead of set code, for example `17670_20261028.parquet`, because a group does not always match one MTGJSON set. The set code is added in the data through the link to MTGJSON. In a tcgcsv `RUN_LOG.csv` the column `set_code` holds the group ID.
- For tcgcsv the pull date is the day the notebook ran. The price date (the `date` column) is the snapshot date from tcgcsv's `last-updated.txt`, which can be a day earlier.

## 3. Why `CON` is not a problem now

Windows (and Google Drive for desktop) reject a few names as the base name of a file or folder: `CON`, `PRN`, `AUX`, `NUL`, `COM0-9`, `LPT0-9`. Of the 869 MTGJSON set codes checked on 2026-10-27, only **`CON`** (Conflux) is affected. The first notebook worked around it by renaming the file `_CON`. The current rules avoid the problem instead:

1. Every file name ends in `_<date>` or `_gold`, so `CON_20261028.parquet` is not a reserved name.
2. No folder is named after a set code.
3. The real code is stored inside the data (the JSON `data.code` and the gold `set_code` column), so a file name is only a label.
4. Step 4 of the notebook checks every set code before anything is downloaded and stops if any code would give an unsafe name (illegal characters `< > : " / \ | ? *`, trailing dot or space, or codes that differ only by upper or lower case).

Old baseline files named `_CON.json` and `_CON.parquet` were renamed to `CON_20260917.*` by the first migration.

## 4. Rules

1. Files in `bronze/` and `silver/` are written once. Re-running the **same pull date** replaces that date's small record files and skips finished sets. An earlier date is never touched.
2. Every file is written under a temporary name (`.tmp`) and renamed when complete, so a crash or a sync never leaves a half-written file. A leftover `.tmp` file means a crashed run and can be deleted.
3. Gold can be deleted at any time and rebuilt from silver and bronze.
4. Dates in manifests and logs use ISO format `YYYY-MM-DD`. Dates in file names use `YYYYMMDD`.
5. One run = one `PULL_DATE` = one `run_<YYYYMMDD>` manifest folder.
6. Moving files between folders is done by the notebook (Step 1) by renaming, never by hand, and a file is never overwritten.
