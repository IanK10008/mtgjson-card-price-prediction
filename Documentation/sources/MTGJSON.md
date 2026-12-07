# Source: MTGJSON

**Status:** Live. Notebook `MTGJSON_Price_Pipeline.ipynb`. Folder `mtgjson/`.

## What it is

MTGJSON publishes open card data for Magic: The Gathering, including daily prices from several vendors. We use its price file because it is the only place that gives a daily history for many vendors in one download.

Downloads page: https://mtgjson.com/downloads/all-files/

## Files we use

| File | Address | Used for |
|---|---|---|
| Set list | `https://mtgjson.com/api/v5/SetList.json` | One row per set, saved as `SetList.csv` for each run |
| One file per set | `https://mtgjson.com/api/v5/<SET_CODE>.json` | Card details, saved unchanged as bronze |
| All prices | `https://mtgjson.com/api/v5/AllPrices.json` | Prices, flattened into silver. Several GB, so it is downloaded once per run and not kept |

## Shape of the price file

`AllPrices.json` has a `meta` block and a `data` block. Inside `data` the path is `uuid > platform > vendor > price_type (retail or buylist) > finish > {date: price}`, with a `currency` next to the price types. The notebook flattens this into the 12 silver columns described in `DATA_DICTIONARY.md`.

## Things to know

- **Window:** only about 90 days of daily prices. Older days are dropped on every refresh, which is why every run is kept.
- **Update rhythm:** every 2 to 4 weeks, and always before about 90 days have passed since the last price day.
- **Join keys to other sources:** each card has `identifiers.tcgplayerProductId` (and `tcgplayerEtchedProductId` for etched printings), `scryfallId`, `mcmId`, `cardKingdomId` and others. Each set has `tcgplayerGroupId` in `SetList.json`.
- **Set code `CON`** is a Windows reserved name. See `NAMING_AND_FOLDERS.md`.
- **Card versions:** one name can have several printings in one set (regular, showcase, borderless, retro and so on). Each printing has its own `uuid` and number. The notebook adds a readable `version` label in gold.

## Terms

The licence and attribution terms of MTGJSON have not been reviewed in this project yet. Check https://mtgjson.com before sharing the data or any result built from it with other people.
