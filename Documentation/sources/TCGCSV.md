# Source: tcgcsv (TCGplayer prices)

**Status:** Notebook built and tested on mock data (2026-10-27). Not run on the live site yet. Notebook `TCGCSV_Price_Pipeline.ipynb`, folder `tcgcsv/`.

This page is not legal advice. It collects the facts found so far.

## What it is

https://tcgcsv.com is a one-person mirror of the TCGplayer API. The data is plain JSON and CSV and needs no key. Magic is category 1.

| Endpoint | Content |
|---|---|
| `/last-updated.txt` | Time of the latest daily update, for example `2026-10-25T20:05:50+0000` |
| `/tcgplayer/categories` | All TCGplayer categories |
| `/tcgplayer/1/groups` | The Magic groups (456 on 2026-10-27), roughly one per set |
| `/tcgplayer/1/<groupId>/products` | Products of one group: product id, name, url and an `extendedData` list with rarity, card number and more |
| `/tcgplayer/1/<groupId>/prices` | Current prices per product and sub type: low, mid, high, market and direct low |

Responses are wrapped as `success`, `errors` and `results` (groups and products also carry `totalItems`). Details of the fields are in `DATA_DICTIONARY.md`, section 7.

**Daily archives (removed).** The site's FAQ still says "You can download price history from February 8, 2024 and onwards", but on 2026-10-27 the archive address (`prices-2024-02-08.ppmd.7z`) showed a message from the site owner: the price archive "has been temporarily removed due to rising server costs", prices are still archived behind the scenes, and there are "no workarounds or ways to appeal". The owner asks users to process categories, groups and prices with normal requests and not to request the same price file more than once in 24 hours. So the only history we can collect is what we download ourselves, one snapshot per day.

## How it joins to MTGJSON

| tcgcsv | MTGJSON |
|---|---|
| `productId` | `identifiers.tcgplayerProductId` of a card (checked on the Conflux file, for example Aerie Mystics = 28495) |
| `productId` of an etched product | `identifiers.tcgplayerEtchedProductId` (present in 38 of 869 set files on 2026-09-17) |
| `groupId` | `tcgplayerGroupId` of a set in `SetList.json` (820 of 869 sets had one) |

## Differences from the MTGJSON table

- **One snapshot per day, not a window.** The price date is the date of the snapshot, taken from `last-updated.txt`.
- **One vendor, retail only.** TCGplayer in USD. No buylist.
- **More price fields.** Low, mid, high, market and direct low. Market goes into `market_price`, the others into their own columns.
- **Sealed products are mixed in** with single cards. They have no `Number` in `extendedData` and are skipped.
- **Printings are separate products.** A regular and a retro frame printing of the same card are two product ids, and TCGplayer adds a suffix such as `(Retro Frame)` or `(Borderless)` to the name. This is why the table has `version`, `collector_number` and the product id.
- **Groups and sets are not one to one.** 456 groups against 878 MTGJSON sets, so files are named by group id.
- **Etched is not labelled by tcgcsv.** Only Normal and Foil were seen. Etched is set by matching MTGJSON's etched product id.

## Layout and behaviour of the notebook

The layout is the same as MTGJSON: `tcgcsv/bronze`, `tcgcsv/silver`, `tcgcsv/gold` and `tcgcsv/RUN_LOG.csv`. Raw responses are compressed. Prices are downloaded on every run. Products change rarely, so they are downloaded again only after `PRODUCTS_REFRESH_DAYS` days (7 by default). Every request is followed by a pause of `REQUEST_PAUSE` seconds (0.25, the value the site's own sample code uses) and carries a clear `USER_AGENT`. The notebook stops in Step 0 until `I_HAVE_READ_THE_TERMS = True`.

## What has and has not been checked

- **Read on the live site:** the home page, docs, FAQ, `last-updated.txt`, the repository README, the group list (in parts), and products and prices of four groups (Conflux, Alpha, Foundations and Dominaria Remastered, the last one in part).
- **Tested:** the notebook on mock data shaped like these responses. The tests cover a first run, a same-day re-run, a failed group, a new snapshot, a repeated snapshot, a gap, the weekly products refresh, a local work folder, etched and unmatched products, and a large synthetic group.
- **Not done:** any download with the notebook from the live site, and a crawl of all groups. A full audit should run on the user's own computer with the notebook itself.
- **Not verified:** the exact raw card number format (expected like `206/261`, the notebook keeps the part before the slash), whether etched products appear under Foil, the archive file layout, and how late `last-updated.txt` can lag. On the evening of 2026-10-27 in Sydney it still showed 2026-10-25.

## Loading time

These are estimates built from measurements on mock or synthetic data. The live site has not been timed.

**tcgcsv**
- The group with the most products was not identified. The group list could only be read in parts, and the likely candidates are Secret Lair or promo groups. Dominaria Remastered has 516 products, and the biggest group probably has a few thousand.
- Local work is small. A synthetic group of 3,000 single cards with two finishes and 300 sealed products was saved and flattened into silver in about 0.2 seconds in total (about 65 KB of compressed bronze, 148 KB of silver). Real files are bigger because real products carry card text, but the local work stays far below one second.
- Waiting for the website is the real time. Each group needs a prices request and sometimes a products request, each followed by a 0.25 second pause. For the biggest group, assume about 2 to 6 seconds.
- A full daily run is about 457 requests (one for groups plus one for prices per group, and products only every 7 days). Assume about 6 to 13 minutes. The first run, which also downloads every products file, doubles that to about 12 to 26 minutes. Step 3, the product lookup, reads the MTGJSON bronze files once per MTGJSON run, about one minute.
- The notebook records the real numbers. Step 5 and Step 6 print the time taken and the five slowest groups, and `run_summary.json` stores them, so the first live run answers this question.

**MTGJSON (for comparison)**
- The set with the most information is Secret Lair Drop (`SLD`), followed by The List (`PLST`). Its silver file from the 2026-10-27 run is 1.34 MB, about six times Dominaria Remastered.
- Flattening a synthetic price tree of 1.19 million price points took 2.8 seconds in the cloud, so the 90 day window of SLD (about 2.4 million points) should take about 6 seconds. Rebuilding gold for 7ED and DMR together (1.17 million stacked rows) took 2.5 seconds, so SLD should take about 6 seconds. A slower computer may need two to three times as long.
- The long parts of a MTGJSON run are the one-time `AllPrices.json` download and its memory use (a few minutes), the 878 set downloads (a few minutes) and gold for all sets (a few minutes).

## Terms and legitimacy

- **tcgcsv itself** states no licence and no terms of use. The author says the data is shared freely but attracts trouble, calls the permission implicit, treats image copyright as a grey area, and blocks abusive users. The FAQ does not state a rate limit and points to usage guidelines that should be read before a full run. It looks like a genuine hobby mirror, not a scam, but it has no formal standing.
- **TCGplayer API terms** require written approval, forbid commercialising or storing the content, forbid combining TCGplayer pricing with other pricing data, require an attribution text, allow automated collection only through the API, and require deleting the content when the agreement ends. The clause on combining prices matters for this project, because the plan is to blend sources for forecasting.
- **TCGplayer terms of service** forbid crawling or scraping without permission and state that the pricing information and card database belong to TCGplayer. They are governed by New York law.
- **Case law** on scraping public data is mixed. In hiQ v LinkedIn the court leaned towards allowing the scraping of public pages under the US computer fraud law, but the case ended with a contract finding against the scraper. Contract and terms-of-service risk stays even where criminal law may not apply.

**Working rules until this is cleared:** personal, non-commercial analysis only. Keep attribution. Do not redistribute the data. Seek TCGplayer API approval or proper legal advice before any public or commercial use. The exact attribution wording must be copied from the TCGplayer API terms before anything is shown to other people.

## Open items

1. Run the trial with `TEST_GROUP_IDS = [17670, 26]` and check the match report, the number format and the etched labelling against real rows.
2. Run a full first run and read the real timings from `run_summary.json`.
3. Run `TCGCSV_Price_Pipeline.ipynb` once a day. The price archive was removed (see above), so there is no backfill. Look for another source of older TCGplayer history if it is needed.
4. Decide what to do about the terms before the data is used for anything beyond personal analysis.
