# Data Dictionary

**Status:** Final v3.1. Built from the notebook code and the files on disk (2026-10-27). The tcgcsv part comes from the notebook code and mock tests. It has not been checked against live tcgcsv files yet.

## 1. The silver price table (MTGJSON)

One row = one price point for one card, vendor, price type and finish on one date. Only cards that have price data are included. A set with no priced cards produces no silver file and is logged as `empty`.

| Column | Meaning |
|---|---|
| `uuid` | MTGJSON card printing id. Links to `AllPrices.json`. |
| `card_name` | Card name. |
| `collector_number` | Number in set (foil printings can carry a star, for example `1★`). |
| `rarity` | common, uncommon, rare, mythic and so on. |
| `finishes` | Finishes the card exists in, comma separated. |
| `platform` | `paper` or `mtgo`. |
| `vendor` | For example tcgplayer, cardkingdom, cardmarket, manapool, cardhoarder. |
| `price_type` | `retail` or `buylist`. |
| `finish` | `normal` or `foil` (`etched` where present). |
| `currency` | Currency of `price`. |
| `date` | **Price date**, `YYYY-MM-DD`. |
| `price` | Price value. |

## 2. The gold table (every source)

Gold has almost the same shape for every source (the tcgcsv price column is called `market_price`, see section 7). For MTGJSON these are the 12 silver columns plus the added ones, in this order:

`uuid, card_name, collector_number, set_code, set_name, rarity, version, finishes, platform, vendor, price_type, finish, currency, date, price, source, pulled_at`

| Added column | Meaning |
|---|---|
| `set_code` | Set code, taken from the file name. |
| `set_name` | Set name, from the newest bronze file of the set. |
| `version` | Which printing of the card this is. See below. |
| `source` | Where the row came from. `mtgjson` for this notebook. |
| `pulled_at` | Pull date (`YYYY-MM-DD`) of the run this row came from, taken from the silver file name. |

**Version and finish.** A card has a **version** first (the printing) and a **finish** second (normal, foil or etched). The `uuid` stays the real identifier of one printing. `version` is a readable label worked out from MTGJSON's own fields in the newest bronze file:

| Value | Meaning |
|---|---|
| `regular` | None of the markers below apply. |
| `borderless` | Border colour is borderless. |
| `showcase`, `extendedart`, `inverted`, `shatteredglass`, `textless` | Frame effects of the same name. |
| `retro` | The card uses an older frame (1993 or 1997) while most cards in its set use a newer one. |
| a promo type such as `release`, `bundle`, `buyabox`, `textured` | The card's promo types, except `boosterfun`. |
| `fullart` | Full art, with none of the markers above. |
| `boosterfun` | Only marked as a booster fun card, with none of the markers above. |
| `unknown` | The uuid was not found in the newest bronze file. |

Several markers can be joined with `+`, for example `borderless+inverted`. Checked on real data: Zur the Enchanter in Dominaria Remastered is `regular` for number 206 and `retro` for number 374.

**Unique key (one row per key in gold):** `uuid + platform + vendor + price_type + finish + currency + date`.
If the same key appears in two runs (the overlap days), gold keeps the row with the newest `pulled_at`.

## 3. Files

| File | Where | Description |
|---|---|---|
| `SetList.csv` | `mtgjson/bronze/manifests/run_<date>/` | MTGJSON's `SetList.json` as it was on that day (one row per set, 878 on 2026-10-27). Key columns: `code`, `name`, `releaseDate`, `type`, `totalSetSize`, `tcgplayerGroupId`, `mcmId`. |
| `PriceDateRanges.csv` | `mtgjson/bronze/manifests/run_<date>/` | `code, min_date, max_date`: the first and last price date MTGJSON gave us for each set in that run. Sets with no price data are absent. |
| `run_summary.json` | `mtgjson/bronze/manifests/run_<date>/` | One-file summary of a run: source, pull date, counts by status, price window, previous run's last date, delta cutoff, gap-check result, MTGJSON `meta`, gold totals. |
| `<SET>_<date>.json` | `mtgjson/bronze/raw_json/<date>/` | Raw set JSON, unchanged. |
| `<SET>_<date>.parquet` | `mtgjson/silver/parquet/<date>/` | Price table for one set from one run (new days plus overlap in delta mode). |
| `<SET>_gold.parquet` | `mtgjson/gold/parquet/` | Full de-duplicated history for one set. |
| `RUN_LOG.csv` | `mtgjson/` | One row per set per run. See below. |

## 4. RUN_LOG.csv

Append-only: each run adds rows. A row for the same `(run_date, set_code)` is replaced, so re-running a day never duplicates. Each source has its own `RUN_LOG.csv`.

| Column | Meaning |
|---|---|
| `run_date` | Pull date, `YYYYMMDD`. |
| `set_code` | Set code (`ALL` for the baseline row). |
| `rows_written` | Rows saved to silver for this set in this run. |
| `min_price_date`, `max_price_date` | First and last price date MTGJSON provided for this set in this run (the full window, measured before the delta filter). |
| `status` | `done`, `empty` (no priced cards), `failed`, or `baseline_complete`. |
| `notes` | Reason for `empty` or `failed`, or other remarks. |

Used for resuming a crashed run (sets already `done` or `empty` are skipped), finding the previous run's last day, and the gap check.

## 5. Notebook objects

| Object | Type | What it holds |
|---|---|---|
| `SOURCE`, `SOURCE_DIR` | str | Source name (`mtgjson`) and its folder. |
| `PULL_DATE` | str | Pull date `YYYYMMDD`, decided once in Step 0. |
| `GOLD_COLUMNS` | list | The gold column order above. |
| `derive_version` | function | Works out the `version` label of one card. |
| `df_sets` | DataFrame | The set list. One row per set (or only `TEST_SET_CODES`). |
| `run_log` | DataFrame | `RUN_LOG.csv` in memory. |
| `prev_max_date`, `delta_cutoff` | str | Previous run's last price date. First day kept in delta mode. |
| `all_prices_data` | dict | `AllPrices.json` `data`: `uuid -> platform -> vendor -> price_type -> finish -> {date: price}`. Very large, held in memory. Not loaded when every set is already finished. |
| `card_lookup` | dict | `uuid -> {name, number, rarity, finishes}` for one set. |
| `bronze_failed`, `silver_failed` | list | Sets that errored (`code`, `name`, `error`). |
| `set_card_counts` and `df_set_card_counts` | list and DataFrame | Cards, priced cards and rows per set. |
| `df_date_ranges` | DataFrame | Per-set price windows (from the log), saved as `PriceDateRanges.csv`. |
| `gap_status` | str | `first_run`, `pass`, `GAP` or `not_checked`. |
| `gold_summary` and `df_gold_summary` | list and DataFrame | Per set: files stacked, rows in and out, duplicates removed, date range, missing days. |

## 6. Known data facts and quirks

- Window: MTGJSON keeps about 90 days. The baseline covers 2026-06-18 to 2026-09-16 and the 2026-10-27 run covers 2026-07-28 to 2026-10-26.
- Some sets have no priced cards (tokens, memorabilia, boxes). They are logged `empty`.
- `CON` is a Windows reserved name. See `NAMING_AND_FOLDERS.md`.
- The first notebook's text said unpriced cards were kept as one blank row, but its code only kept cards with prices. The code is what the data follows, and the current notebook does the same.
- Old `walkthrough.md` row counts (617,855 rows, 70.9 MB for 7ED) did not match the first notebook (about 370K) or the file on disk (44.5 MB). Re-check any figure before relying on it.
- Prices MTGJSON later revises: the newest pull wins in gold. Older values stay in silver. In the check of set 7ED between the 2026-09-17 and 2026-10-27 runs, none of the 31,365 overlapping rows had a different price.
- Missing days between a set's first and last date are reported (not repaired) by Step 10. They can be genuine gaps in MTGJSON. In 7ED, 3 days are missing between 2026-06-18 and 2026-10-26.

### Gold rule columns (gold rules version 2)

Gold has 20 columns. The last three were added by the vendor product rule and no row is removed by them.

| Column | Meaning |
|---|---|
| `vendor_product_id` | Id of the vendor product for that finish (TCGplayer `tcgplayerProductId` or `tcgplayerEtchedProductId`, Card Kingdom `cardKingdomId`, `cardKingdomFoilId` or `cardKingdomEtchedId`, Cardhoarder `mtgoId` or `mtgoFoilId`, Manapool `scryfallId` as an assumption). Empty when MTGJSON has no id. |
| `finish_valid` | `True` when the price finish exists on the uuid. `finishes` is split into words and `normal` is matched with `nonfoil`. |
| `is_canonical` | `True` for the one row to use per vendor product and day. Rows of a uuid whose finishes contain the finish win, then the lowest uuid. The price never decides. A row with `finish_valid = False` stays canonical when it is the only copy (for example a Card Kingdom foil price that sits on the plain uuid). |

Models read `is_canonical == True`. Cardmarket is not written to gold (`GOLD_EXCLUDE_VENDORS = ["cardmarket"]`), it stays in silver. Reasons: European market in EUR, statistic not confirmed, unreliable series found. Because the same card can have its TCGplayer foil on one uuid and its Card Kingdom foil on another, join vendors by set, base collector number and finish, not by uuid.

### Gold rules version 3 (2026-10-29)

Gold reads silver only and has 24 columns. Four columns are added after `is_canonical`, all text in `YYYY-MM-DD` except the last.

| Column | Meaning |
|---|---|
| `set_release_date` | `releaseDate` of the set, the same for every card of the set |
| `original_release_date` | The card's own `originalReleaseDate` (Secret Lair, promos, The List, championship cards). Empty when MTGJSON has none |
| `card_release_date` | The own date when it exists, otherwise the set date. Used by the 120 day young card rule |
| `release_source` | `card_originalReleaseDate`, `set_releaseDate` or `unknown` |

`GOLD_EXCLUDE_VENDORS = ["cardmarket", "cardhoarder"]`. Gold holds the US paper market only: TCGplayer retail, Card Kingdom retail and buylist, Manapool retail. A set whose silver only has excluded vendors (MTGO only sets) has no gold file.

**Silver card table (new).** `mtgjson/silver/cards/<date>/<SET>_cards_<date>.parquet`, one row per card, all columns text: `uuid, card_name, collector_number, rarity, finishes, set_code, set_name, set_type, set_release_date, original_release_date, version` and the vendor ids `cardKingdomEtchedId, cardKingdomFoilId, cardKingdomId, mcmId, mtgoFoilId, mtgoId, scryfallId, tcgplayerEtchedProductId, tcgplayerProductId`. Built by pipeline Step 6b from the bronze set JSON. Gold takes its card details from the newest table of the set.

**Temporary card attribute table (2026-10-30).** `mtgjson/silver/card_attributes/<YYYYMMDD>/<SET>_card_attributes_TEMP_<YYYYMMDD>.parquet`, one row per card (`uuid`), one folder per pull date, and a `summary_TEMP_<YYYYMMDD>.json` in the same folder. Built by `MTGJSON_Card_Attributes_TEMP.ipynb` from the bronze set JSON, only for sets that have a gold file. Columns: `uuid, set_code, card_name, collector_number, set_type, base_set_size, total_set_size, block, set_release_date, side, promo_types, frame_effects, is_reprint, pull_date`. `promo_types` and `frame_effects` are sorted values joined with commas (empty text when there are none), `side` is `a` or `b` for a two faced card and empty otherwise, and `is_reprint` is `True` or `False` (MTGJSON leaves the field out for a card that is not a reprint, which is read as `False`). The parquet footer carries `status = temporary`, `source`, `pull_date` and `replaced_by`. The table is replaced by gold rules version 4, which will carry `set_type`, `side`, `promo_types` and `is_reprint` itself. Then the notebook and the folder are deleted. Only analysis notebooks read it, the modelling notebooks (03, 04, 05) read gold only. Run of 2026-10-30 on pull 20261029: 691 files, all checks passed.

**Bronze raw prices (new).** `mtgjson/bronze/raw_prices/<date>/<SET>_prices_<date>.json.gz`: `{"meta": AllPrices meta, "data": {uuid: price tree}}`, exactly as `AllPrices.json` gave it, gzipped. Written by Step 6 from the 2026-10-29 run on. Runs before that have no raw price file.

**Model dataset (forecasting).** `forecasting/data/processed/model_dataset_v1/model_dataset.parquet`, one row per TCGplayer series (`uuid` + `finish`) and base day. Columns and rules are listed in `features.csv` and `metadata.json` next to it and in `forecasting/notebooks/04_build_model_dataset.ipynb`.

## 7. The tcgcsv tables

The tcgcsv notebook has the same three layers. One row = one TCGplayer product, one sub type (Normal or Foil) and one snapshot day. Only single cards are included (products with a card number). Sealed products are skipped.

### Silver (one Parquet file per group per run)

| Column | Meaning |
|---|---|
| `uuid` | MTGJSON card printing id, found through the product id. Empty when the product is not in the MTGJSON lookup. |
| `card_name` | MTGJSON name when linked, otherwise the name TCGplayer shows. |
| `collector_number` | MTGJSON number when linked, otherwise the part of TCGplayer's number before a slash (`206/261` becomes `206`). |
| `set_code`, `set_name` | MTGJSON set code and name when linked. Otherwise the code of the only MTGJSON set that shares the group id (or empty) and the group name. |
| `rarity` | MTGJSON rarity when linked, otherwise TCGplayer's rarity in lower case. |
| `version` | Printing label from `derive_version`, the same function as in the MTGJSON notebook. `unknown` when not linked. |
| `finishes` | MTGJSON finishes of the card. Empty when not linked. |
| `platform`, `vendor`, `price_type`, `currency` | Always `paper`, `tcgplayer`, `retail` and `USD`. |
| `finish` | `normal` for Normal, `foil` for Foil, `etched` when the product id is an etched id in MTGJSON. |
| `date` | **Price date**: the snapshot date from `last-updated.txt`, `YYYY-MM-DD`. |
| `market_price` | TCGplayer market price (called `price` in MTGJSON gold). Left empty (NaN, never filled) when only low, mid or high exist. The feature builder drops those rows. |
| `source` | `tcgcsv_tcgplayer`. |
| `tcg_product_id`, `tcg_group_id` | TCGplayer product and group ids. |
| `tcg_product_name`, `tcg_number_raw`, `tcg_sub_type` | The raw name, card number and sub type as TCGplayer shows them. Kept for checking. |
| `low_price`, `mid_price`, `high_price`, `direct_low_price` | The other TCGplayer price fields. `direct_low_price` is often empty. |
| `product_url` | TCGplayer page of the product. |
| `source_file` | The tcgcsv address the row came from. |

### Gold (one Parquet file per group)

The first 17 columns have the same names and order as the MTGJSON gold table, except that the price column is called `market_price` here: `uuid, card_name, collector_number, set_code, set_name, rarity, version, finishes, platform, vendor, price_type, finish, currency, date, market_price, source, pulled_at`. The TCGplayer columns follow: `tcg_product_id, tcg_group_id, tcg_product_name, tcg_number_raw, tcg_sub_type, low_price, mid_price, high_price, direct_low_price, product_url, source_file`. To stack gold rows of both sources, rename `market_price` to `price` first.

**Unique key in gold:** `tcg_product_id + tcg_sub_type + date`. If the same key appears in two runs (for example when tcgcsv had not updated between two runs), gold keeps the row with the newest `pulled_at`. The key does not use `uuid`, because some products may have no MTGJSON match.

### Files

| File | Where | Description |
|---|---|---|
| `Groups.csv` | `tcgcsv/bronze/manifests/run_<date>/` | tcgcsv's group list as it was on that day: `groupId, name, abbreviation, isSupplemental, publishedOn, modifiedOn, categoryId`. |
| `GroupMap.csv` | same | Each group with the MTGJSON set codes that share its id: `group_id, group_name, abbreviation, published_on, mtgjson_set_codes, mtgjson_set_count`. |
| `MatchReport.csv` | same | Per group: rows, rows linked to MTGJSON, unmatched rows and products, sealed products skipped, entries without any price. |
| `run_summary.json` | same | Pull date, snapshot date and where it came from, counts by status, gap result, requests made, seconds by layer, slowest groups, gold totals. |
| `<GROUPID>_<date>_prices.json.gz` | `tcgcsv/bronze/raw_json/<date>/` | The prices response exactly as tcgcsv sent it. |
| `<GROUPID>_<date>_products.json.gz` | same | The products response. Only saved when missing or at least `PRODUCTS_REFRESH_DAYS` days old. |
| `<GROUPID>_<date>.parquet` | `tcgcsv/silver/parquet/<date>/` | Price table for one group from one run. |
| `ProductMap_<MTGJSON date>.parquet` | `tcgcsv/silver/lookup/` | Product id to MTGJSON card: `product_id, kind, uuid, card_name, collector_number, set_code, set_name, rarity, finishes, version`. `kind` is `standard` or `etched`. |
| `<GROUPID>_gold.parquet` | `tcgcsv/gold/parquet/` | Full de-duplicated history for one group. |
| `RUN_LOG.csv` | `tcgcsv/` | Same columns as the MTGJSON log. `set_code` holds the group id and both price dates hold the snapshot date. |

### Facts seen on the live site on 2026-10-27

- A groups response has the keys `totalItems`, `success`, `errors` and `results`, and a group has `groupId, name, abbreviation, isSupplemental, publishedOn, modifiedOn, categoryId`. There were 456 Magic groups.
- A product has an `extendedData` list. The names seen were `OracleText, UPC, Rarity, Number, SubType, FlavorText, P, T`. Sealed products have no `Number`.
- Printings appear in the product name, for example `(Retro Frame)` and `(Borderless)`. Basic lands can also carry the number, for example `Plains (402) (Retro Frame)`.
- Dominaria Remastered (group 17670) has 516 products in total, against 467 cards in MTGJSON.
- A prices response has the keys `success`, `errors` and `results`. The sub types seen were `Normal` and `Foil`, and `directLowPrice` is often `null`.
- `last-updated.txt` held `2026-10-25T20:05:50+0000` when it was read on the evening of 2026-10-27 in Sydney. The update may lag behind the schedule, which is why the notebook checks for a repeated snapshot.
