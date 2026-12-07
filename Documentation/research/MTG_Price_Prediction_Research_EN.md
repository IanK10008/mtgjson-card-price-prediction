# MTG Price Prediction: Research Notes (English)

**Date:** 2026-10-27. **Prepared for:** the MTG 90 days price data project (MTGJSON plus tcgcsv/TCGplayer).
**How it was made:** four research agents and my own searches, using web search and opening every link. No code was run on your computer.
**Link status:** VERIFIED = the page was opened and says what is written here. PARTIAL = opened, but only the abstract or part of it could be read. FAILED = could not be opened, so only the title is known. Nothing in this file is invented. When a number comes from a draft or a student project, it says so.
**Chinese version:** `MTG_Price_Prediction_Research_ZH.md` (same content).

---

## 1. Your questions, sorted out

You asked many things at once, so here they are in order, each with a short answer. Section 2 turns them into a plan. Section 3 lists every link.

### Q1. What features did other people use?

MTG work is thin. It is mostly student projects, one hobby model on Hugging Face and one unreviewed working paper. The features they used:

| Group | Features seen | Where |
|---|---|---|
| Price history | price of the last 7 days, daily differences, 7 day variance, rolling means, lags | CS229 2014 [M1], CS229 2015 [M2], Evans [M6] |
| Market activity | sales volume changes | CS229 2014 [M1] |
| Tournament use | share of cards used in decks over 7 days (MTGTop8), Pro Tour top 8 decklists | [M1], [M2], Evans [M6] |
| Format timing | days until the card loses Standard legality (rotation) | [M1] |
| Card attributes | rarity, mana cost, colours, types, keywords, words from the rules text, set | [M2], Demontigny [M5], Jaffe [M8] |
| Popularity | EDHREC rank, which was by far the most important input of the deep GP model (+95% error when removed) | [M4] |
| Supply | reprint and age history, booster pull rates, set price level | [M4], Mota draft [M10] |

Main lesson: price history plus activity plus tournament use carried the signal. Card attributes alone predict the price level of a card, not where it moves next ([M2] found attribute only and tournament only models scored "near a score of 0" for future price).

### Q2. Neural networks and pretrained language models (weights updated by the authors?)

* **No MTG work fine-tunes a pretrained language model.** The only MTG model that uses one is the Hugging Face deep GP model [M4]. It uses frozen sentence-transformers (all-mpnet-base-v2) for rules text and frozen CLIP for the art. The weights were **not** updated. Removing the text made the error only about 4% worse and removing the art about 3%, against 95% for EDHREC rank. Its own boosted tree comparator was more accurate (log MAE 0.43 against 0.54, on a different split).
* A 2025 NCI master's thesis (SPELLS) used Sentence-BERT and ResNet50 embeddings to predict card **power**, not price [M12]. XGBoost was close to the neural net.
* The only MTG LSTM is a 2017 blog post on **synthetic** data with no score [M3].
* Outside MTG: Pokémon CNN on images and text [A13] and an NFT model with image, text and price history [A15], but neither says the weights were pretrained and fine-tuned.
* General time series foundation models exist (Chronos, TimesFM, Moirai, Lag-Llama [G11 to G14]). They can be used **zero-shot** as a baseline on each card's price series. They do not know card attributes.

Conclusion: a fine-tuned LM on card text would be new. The evidence so far says text matters much less than popularity and price history, so it is a later experiment, not a first step.

### Q3. How do they measure accuracy? Does a correct up/down count as a hit?

What MTG work used: R² ([M2], [M8]), RMSE and MAE ([M6], [M8]), classification error of a "will it rise" label and **percentage of maximum possible profit** ([M1], logistic regression 93% on test), price tier accuracy ([M5]), interval coverage ([M4], 80.5% of 80% intervals). **Nobody** reported directional accuracy, MASE, Spearman or a trading backtest.

Yes, "predict up and it goes up = hit" is a real, named method:

| Method | What it answers | Source |
|---|---|---|
| Directional accuracy (hit rate) plus the **Pesaran-Timmermann test** | Is the share of correct up/down calls better than luck? | [E1], statsmodels [E2] |
| MASE / RMSSE | Error divided by the error of "no change". Below 1 means better than doing nothing | Hyndman and Koehler [E3], FPP3 [E5] |
| Out-of-sample R² against zero | Skill against the "price stays the same" forecast | Gu, Kelly, Xiu [E10] |
| **Spearman IC per day** | Did the model rank the cards correctly (which rise most)? Best fit for a "global" model | Gu, Kelly, Xiu [E10], IC docs [E11] |
| Top decile return | If you bought the top 10% predicted cards, what did they do? | [E10] |
| Pinball loss, interval coverage, Winkler, CRPS | Are the ranges (not just the point) right? | FPP3 [E6] |
| Diebold-Mariano test (panel version) | Is model A really better than model B? | Diebold [E8], [E10] |
| Profit after costs ($0.50 margin) | Would it make money after fees and postage? | [M1] |

Warning from the research: stable cards inflate scores ([M2] says its R² was "partly inflated by stable-priced cards"). The random walk ("no change") is very hard to beat in prices: Meese and Rogoff [E9] for exchange rates, and the MTG master's project by Sanches [M9], where the random walk had the best MAPE among base models for Reserved List cards.

### Q4. Has anyone used decision trees?

Yes.
* Demontigny 2014: random forest on about 330 card attributes to classify price tier, 67.5% accuracy for 3 tiers [M5].
* Evans: decision tree against linear regression on one card, the tree was worse (RMSE $0.353 against $0.125) [M6].
* Hugging Face deep GP author: boosted trees beat the deep model (log MAE 0.43 against 0.54) [M4].
* npiguet repo: gradient boosting chosen over a from-scratch transformer [M7].
* NFL cards: XGBoost best single model [A8].
* Outside cards: LightGBM dominated the M5 retail forecasting competition [G4], and trees "remain state-of-the-art on medium-sized" tabular data [G15]. Gu, Kelly, Xiu found trees and neural nets both beat linear models on stocks [E10].

So a gradient boosted tree (LightGBM or XGBoost) is the sensible first model.

### Q5. How to handle stale prices (no change for one or two weeks)?

No MTG paper handles this. Finance and medicine do:
* **Count the no-change days.** The share of zero-return days is a known liquidity and trading-cost measure (Lesmond, Ogden, Trzcinka [S1]). Price staleness probability is "driven mainly by transaction volume" (Kolokolov, Livieri, Pirino [S3]). "Excess idle time" is an illiquidity proxy (Bandi, Pirino, Renò [S2]).
* **Smoothed prices fake low risk.** Illiquid prices look smoother than reality, which understates volatility and inflates Sharpe ratios (Getmansky, Lo, Makarov [S4]).
* **A stale price can be predicted from a fresher one.** Fund prices built from old closing prices could be predicted from the S&P 500 (Goetzmann et al. [S6]). For MTG: a vendor that moved today can predict a vendor that has not moved yet.
* **Tell the model how fresh each value is.** GRU-D adds a mask and "time since last observation". Most of the gain over forward fill came just from adding those two inputs (AUC 0.8091 forward fill, 0.8249 with mask and interval, 0.8370 full GRU-D) [S7]. Lipton et al. found binary missing indicators work well [S8].
* **Rare changes look like intermittent demand.** Croston splits "does it happen" and "how big", and TSB updates the probability every period [S10 to S12]. For cards: one model for "will the price change in h days", one for "how much if it changes".
* M5 third place used "zero-sales periods" as a feature [G4].

Important: a stale card price is **not** a missing value. The vendor still prints a number, it just carries no new information. Keep two signals: an `is_observed` mask for rows you filled yourself, and `days_since_last_change` for real prices that did not move.

TCGplayer detail: Market Price "is compiled from recent sales" and Listed Median comes from listings [T1]. So when nothing sells, market stays flat while low and median can still move. The gap between them is an activity signal.

### Q6. Is "vendor plus date" enough, or should I add activity features (like how much it moved today)?

(I read your "activation system feature" as activity features. Tell me if you meant something else.)

Vendor plus date is **not** enough. Every staleness paper above treats how often a price moves as information, and M5 winners used many price features. Add, for each card, finish and vendor:
* today's change and a `changed_today` flag
* `days_since_last_change`, and the share of no-change days in the last 7 and 28 days
* number of changes in the last 28 days
* returns over 1, 7 and 28 days, rolling volatility, distance from the 28 and 90 day mean, max and min
* cross-vendor spread and which vendor moved first
* TCGplayer market/low and mid/low ratios, buylist/retail ratio (MTGJSON has Card Kingdom buylist)

All of these come from the data you already save. Full list in section 2.5.

### Q7. What horizon makes sense, and how to evaluate a global model with about 2.7 years of TCGplayer?

* tcgcsv archives start on 2024-02-08, so by today there are about **992 days** (2.7 years). MTGJSON gives 90 days per pull, so multi-vendor data only exists from the day you started saving (2026-06-18).
* Accuracy falls as the horizon grows ([M2]: "accuracy for all methods decreases the greater the prediction time span", best in the "20 to 50 day range", stated without numbers). M5 used 28 days [G4]. The 2014 MTG project used 7 days [M1]. A 2024 MTG master's project used 12 weeks, matching the gap between set releases [M9].
* **Recommendation:** main horizon **7 days**, second **28 days**. Run **1 day** only as a check (if 1 day looks very good, suspect stale prices or leakage). 56 to 90 days only as an experiment, because 992 days gives only about 35 separate 28 day windows.
* **Global model** (one model for all cards) is supported by the research: global methods "are not more restrictive than local methods" and can reach the same accuracy with far fewer parameters [G1]. DeepAR shows how to handle cheap and expensive series in one model by scaling [G3].
* Predict the **log return** over h days, not the price. Then "no change" is exactly 0 and cards of different prices are comparable.
* Split **by date only**, never randomly by card, because all cards on one day share the same market. Leave a gap equal to the horizon between train and test (purging and embargo [E12], [E18]). Details in section 2.3.

### Q8. Unreasonable spikes (for example $80 jumping to $1,000+)

* TCGplayer does not publish the Market Price window or outlier rule. An older help page says it averages "multiple recent transactions", "ignoring outliers" [T2]. Low, Mid, High and Direct Low have no official definition [T1, T3].
* tcgcsv warns that **highPrice** is useless because of "price parking": sellers list at thousands of dollars so nobody buys [T5]. Drop it.
* **Buyouts** are real in MTG: buyers take all cheap copies and relist higher. Reparations went from about $4 to $32 in two weeks, then back to about $16 [C9]. Moat's TCG Mid rose 74% while the buylist stayed near $290 and Market Price was about $355 [C10]. MTGGoldfish switched from Mid to Market because listings are easy to move [T7].
* **Fake sales** exist in sports and Pokémon cards: eBay removed more than 71,000 PWCC listings over shill bidding [C12]. eBay Best Offer sales show the asking price, not the accepted price [T11].
* What price indexes do: Case-Shiller **down-weights** extreme pairs instead of deleting them and drops records where "the order of magnitude in values appears unrealistic" [R1]. PriceCharting flags "abnormally high or low prices" automatically [T8]. Card Ladder publishes which sales it accepted and excluded [T10].
* Manipulation research in thin markets (crypto pump and dump [R4 to R6], NFT wash trading [R7, R8]) all use **two conditions plus a reversal**: price jumps together with another signal, and then falls back.
* Robust filters: **Hampel filter** (rolling median plus 1.4826 × MAD, flag when the distance is more than t times that, t about 3 to 6) [F1], use median and MAD instead of mean and SD [F2], Hyndman's tsoutliers [F3], tick data cleaning with a minimum move floor so flat series do not flag every cent [F6].
* Nobody has published a spike filter for TCG prices, so the rules in section 2.4 are built from these sources and need tuning on your own cases.

### Q9. What else goes wrong in MTG data (why it feels chaotic)

| Problem | Effect | Source |
|---|---|---|
| Reprint announcements | announcement day about −12.5%, about −40% by 30 days after release, and drift before the announcement (draft, not reviewed) | [M10] |
| Bans and unbans | sharp jumps on announcement day (Uro −51% after the Feb 2021 ban) | [M11], official announcements [D1], [D2] |
| Standard rotation | demand drops for rotating sets. Sets stay legal three years [D3], and Standard rotates with the calendar year from 2027 [D4], next rotation early 2027 [D5] | [D3], [D4], [D5] |
| New sets | no history (cold start). One MTG study chose its 12 week horizon to match the gap between set releases | [M9] |
| Direct minimum price | listings below the floor sell at $0.40 while Direct stock exists, so cheap cards sit on a floor | [T4] |
| Price parking | highPrice is fake | [T5] |
| Market Price with no sales | stays flat, looks stable but is just old | [T1] |
| Buyouts and fake sales | spikes that may or may not stay | [C9], [C10], [C12] |
| tcgcsv delay | data "might be ~24 hours old" | [T5] |
| MTGJSON window | only 90 days, older days disappear | [T6] |
| Cheap cards | tick size dominates returns. [M2] removed cards at or below $1 | [M2] |
| Foil and etched labels | tcgcsv shows only Normal and Foil, etched is set by matching MTGJSON | project notes |
| Different vendor definitions | TCGplayer market is sales based, Card Kingdom is a shop price, buylist is what a shop pays | [T1], [T7] |
| Survivorship | cards that disappear must stay in the test set | general practice |
| Terms | TCGplayer API terms forbid combining TCGplayer prices with other price data | project notes, `sources/TCGCSV.md` |

### Q10. LinkedIn

I searched LinkedIn several ways. Search found **no LinkedIn post about MTG or Pokémon price prediction models**. It found only general posts (Pokémon ETL pipeline, Pokémon card economics, Pokéflation, stock price ML). LinkedIn **blocks automated reading** (robots rule), so I could not open any of them and I did not try to get around that. They are listed as FAILED in section 3.8. If you want, open them yourself while signed in.

---

## 2. Suggested plan for this project

### 2.1 Data base
* **tcgcsv (TCGplayer, 2024-02-08 onwards)** is the backbone: targets, long lags, backtests.
* **MTGJSON** adds other vendors and buylists, but only from 2026-06-18. Build two models: a core model on tcgcsv features for the full period, and a second one with vendor features on the shorter period. Report both so you can see what the extra vendors add.
* Reminder: TCGplayer API terms forbid combining its prices with other price data. Keep this personal and non-commercial until that is cleared.

### 2.2 Target and horizons
* Target: `log(P[t+h]) − log(P[t])` per card, finish and vendor series.
* Price: TCGplayer **marketPrice**, after the spike check in 2.4. Optionally the median across vendors.
* Horizons: 7 days (main), 28 days (second), 1 day (check only). Use a separate model per horizon (direct strategy), not a 1 day model repeated.
* Optional second target for stale cards (hurdle): "will it change in h days" (classifier) plus "by how much if it changes" (regressor).

### 2.3 Split and evaluation
* Expanding window by date (rolling origin) [E4, E5].
* Example: train 2024-02-08 to 2025-06-30, monthly validation folds 2025-07 to 2026-04, **locked test** 2026-04-27 to 2026-10-27 scored once.
* Gap between last training date and first test date at least h days (7 or 28) [E12], [E18].
* All features computed only with data up to the forecast date.
* Baselines: no change (return 0), rolling mean return, set or rarity average return, a zero-shot foundation model (Chronos or TimesFM).
* Metrics: MAE of log return, MASE or RMSSE, R² against zero, hit rate with Pesaran-Timmermann, Spearman IC per day (mean, SD and mean/SD), top 10% return after a cost margin, pinball loss and 80% interval coverage, panel Diebold-Mariano for model comparison.
* Report three views: equal weight, weighted by price, and by price band (under $1, $1 to $5, $5 to $20, $20 to $100, over $100). Also report stale cards (no-change share above 0.8) separately.

### 2.4 Spike check (keep raw, add a cleaned column)
1. Never overwrite raw values. Add `price_clean`, `spike_flag`, `spike_reason`.
2. Drop `highPrice` from modelling.
3. Hampel on log price with a **trailing** window (7 to 15 days), t between 3 and 6, plus a minimum move floor.
4. Cross-field check: market jumps but low and listed median stay put → likely one odd sale, flag it. Low, mid and market all jump and stay → possible buyout or real repricing.
5. Cross-vendor check: compare with Card Kingdom and Cardmarket on the same day. A move on one vendor only is suspect.
6. Persistence: accept a level change only if it holds for N days (start with 3 to 7) and listings move too.
7. Winsorize returns for training, use Huber, L1 or quantile loss in LightGBM. Report results on unwinsorized returns.

### 2.5 Feature list
Cheap = from data you already have. External = needs a new source.

| Block | Features | Cost |
|---|---|---|
| Price history | log price lags 1, 2, 3, 7, 14, 28. Returns over 1, 7, 28 days. Rolling mean 7/28/90 and price/mean. Rolling volatility 7/28. Max/min 28/90 and price/max, price/min. Same at set and rarity level | Cheap |
| Staleness and activity | changed_today, abs change today, days_since_last_change (cap 90), is_observed mask, share of no-change days 7/28, number of changes in 28 days, length of current flat run, smoothed change probability (alpha about 0.1), mean size of change, lag 1 autocorrelation | Cheap |
| TCGplayer structure | market/low, mid/low, directLow/low, days since market changed minus days since low changed | Cheap |
| Cross-vendor | spread between vendors and its 7 day change, which vendor moved first, number of vendors that moved today, buylist/retail ratio and its change, foil/normal ratio, paper/MTGO ratio | Cheap (MTGJSON period only) |
| Card | rarity, version, finish, set age, reprint count, days since last other printing, Reserved List flag, legalities, long run price tier | Cheap (MTGJSON card files) |
| Events | days to and since last ban announcement and whether the card was named, days to and since set release and next set, days until rotation, reprint announcement date | External, small manual table |
| Popularity and play | EDHREC rank, tournament usage share (MTGTop8, MTGGoldfish) | External |

### 2.6 Models in order
1. Baselines (no change, rolling mean).
2. LightGBM global model per horizon with the cheap features.
3. Add the spike check and staleness features, compare with and without (ablation).
4. Add vendor features (MTGJSON period).
5. Zero-shot Chronos or TimesFM as a modern baseline.
6. Later: a neural global model (DeepAR, TFT, N-BEATS), and frozen or fine-tuned text embeddings.

---

## 3. All links

### 3.1 MTG price work
| ID | Title (authors, year) | URL | Status |
|---|---|---|---|
| M1 | Prediction of Price Increase for MTG Cards (Pawlicki, Polin, Zhang, Stanford CS229, c. 2014) | https://cs229.stanford.edu/proj2014/Matt%20Pawlicki,%20Joe%20Polin,%20Jesse%20Zhang,%20Prediction%20of%20Price%20Increase%20for%20MTG%20Cards.pdf | VERIFIED |
| M2 | Financial Magic (Perkhounkov, Frye, Franklin, Stanford CS229, c. 2015) | https://cs229.stanford.edu/proj2015/190_report.pdf | VERIFIED |
| M3 | Predicting the price of MTG cards after they are reprinted (E. Davidson, 2017, LSTM on synthetic data) | https://erlendd.github.io/2017/03/20/predicting-mtg-card-prices-neural-network.html | VERIFIED |
| M4 | mtg-price-deep-gp (CXu0630, Hugging Face, 2026) | https://huggingface.co/CXu0630/mtg-price-deep-gp | VERIFIED |
| M5 | Using Decision Trees to Predict the Price of MTG Singles (Demontigny, 2014) | https://phdemontigny.github.io/PhilippeDemontigny_MtgPricePredictingProject_Fall2014.pdf | VERIFIED |
| M6 | MTGForecasting (C. W. Evans, GitHub) | https://github.com/ChrisWeldon/MTGForecasting | VERIFIED |
| M7 | price-predictor (npiguet, GitHub, 2026, example outputs only) | https://github.com/npiguet/price-predictor | VERIFIED |
| M8 | Using Linear Regression to Predict MTG Prices (N. Jaffe, Medium, 2020) | https://medium.com/swlh/using-linear-regression-to-predict-the-price-of-magic-the-gathering-cards-56634ab5e926 | VERIFIED |
| M9 | Collectible Asset Valuation and Forecasting: Insights from MTG (R. P. C. Sanches, TRU MSc, 2024) | https://tru.arcabc.ca/node/3151 | VERIFIED |
| M10 | Reprint Supply Shocks and Secondary Market Price Discovery in MTG (A. Mota, 2026 draft, not reviewed) | https://macroconvexity.github.io/arthurmota/papers/Mota%20(2026)%20-%20Reprint%20Supply%20Shocks.pdf | VERIFIED (draft) |
| M11 | Exploring Markets: Magic the Gathering (D. Weber, IUBH discussion paper, 2021) | https://res.cloudinary.com/iubh/image/upload/v1616410093/Presse%20und%20Forschung/Discussion%20Papers/Business%20and%20Management/DP_BUS_3_4_2021_Weber_cwn7tp.pdf | VERIFIED |
| M12 | SPELLS: latent power prediction for MTG (S. Conneely, NCI MSc, 2025, power not price) | https://norma.ncirl.ie/9752/ | VERIFIED |
| M13 | MTGTrader (thomasperrot, GitHub, no results) | https://github.com/thomasperrot/MTGTrader | VERIFIED |
| M14 | OLS Price Analysis of MTG (S. Harsanyi, CMC thesis, 2023) | https://scholarship.claremont.edu/cmc_theses/3277/ | PARTIAL |
| M15 | MTG-price-predictor (Tsukalos, GitHub, no details) | https://github.com/Tsukalos/MTG-price-predictor | PARTIAL |
| M16 | Card Price Prediction of Trading Cards Using ML Methods (Sakaji et al., 2019) | https://link.springer.com/chapter/10.1007/978-3-030-29029-0_70 | PARTIAL |
| M17 | Predicting market price trends of MTG cards (Masaryk thesis) | https://is.muni.cz/th/jk7zd/PredictingThePriceOfMTGCards_Archive.pdf | FAILED |

### 3.2 Other card games and collectibles
| ID | Title (authors, year) | URL | Status |
|---|---|---|---|
| A1 | Sales characteristics of Pokémon trading cards: a one-year field study (Heck et al., PLOS ONE, 2026) | https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0334289 | VERIFIED |
| A2 | Can AI predict the price of Yu-Gi-Oh! cards? (c. 2017) | https://linuxtut.com/en/474cd81ff2c3f14bb2ac/ | VERIFIED |
| A3 | Predicción de Precios de Cartas Pokémon (M. Pedrosa Scola, Univ. Oviedo, 2026) | https://digibuo.uniovi.es/dspace/bitstream/handle/10651/85412/TFM_MartaPedrosaScola.pdf?sequence=4 | VERIFIED |
| A4 | Stock market anomalies and baseball cards (Engelberg, Thompson, Williams, 2020) | https://ideas.repec.org/a/bla/finrev/v55y2020i3p461-479.html | PARTIAL |
| A5 | Do Price Guides Guide eBay Prices: baseball cards (Highfill, O'Brien, 2008) | https://ideas.repec.org/a/sae/amerec/v52y2008i1p58-65.html | PARTIAL |
| A6 | The determinants of sales on eBay: baseball cards (Highfill, O'Brien, 2009) | https://ideas.repec.org/a/taf/apeclt/v16y2009i14p1421-1424.html | PARTIAL |
| A7 | LEGO: The Toy of Smart Investors (Dobrynskaya, Kishilova, 2020) | https://wp.hse.ru/data/2020/09/16/1583081489/80FE2020.pdf | VERIFIED |
| A8 | Creating a Predictive Pricing Model for NFL Trading Cards (S. A. Lucas, ECU MS thesis, 2025) | https://thescholarship.ecu.edu/server/api/core/bitstreams/1b22a189-c5ef-496d-8da3-5d17d8916f96/content | VERIFIED |
| A9 | Playground to Portfolio (T. Hilbert, Wooster thesis, 2024) | https://openworks.wooster.edu/independentstudy/10979/ | PARTIAL |
| A13 | Neural Networks for Automated Valuation Prediction for Collectible Cards (Wood et al., IJSRM, 2024) | https://ijsrm.net/index.php/ijsrm/article/view/5762 | PARTIAL (abstract) |
| A14 | cse151a-pokemon-project (UCSD, predicts rarity not price) | https://github.com/charvishukla/cse151a-pokemon-project | VERIFIED |
| A15 | MEID: multimodal deep learning for NFT investment (He, Liu, Feng, Financial Innovation, 2025) | https://link.springer.com/article/10.1186/s40854-025-00873-x | PARTIAL |
| A16 | Building a Pokémon Card Price Estimator with Claude Code (D. Lopes, 2026, no model or metrics) | https://didierlopes.beehiiv.com/p/building-a-pokemon-card-price-estimator-with-claude-code | VERIFIED |
| A17 | NBA sport card price prediction based on Transformer (2025) | https://www.researchgate.net/publication/388245757_Research_on_NBA_Sport_Card_Price_Prediction_Technology_Based_on_the_Transformer_Architecture | FAILED |
| A18 | Digital Grading Company: deep neural networks for alternative asset portfolios | https://www.researchgate.net/publication/385073191_Digital_Grading_Company_Deep_Neural_Networks_for_Predictive_Analytics_for_Alternative_Asset_Portfolio_Management | FAILED |
| A19 | NFT primary and secondary sale prediction via deep learning (ACM, 2023) | https://dl.acm.org/doi/10.1145/3604237.3626896 | FAILED |
| A20 | Forecast model of the price of a product with a cold start (S. Drin, Örebro WP, 2024, LightGBM vs XGBoost) | https://swopec.hhs.se/oruesi/abs/oruesi2024_002.htm | VERIFIED (abstract) |

### 3.3 Price guide definitions and data sources
| ID | Title | URL | Status |
|---|---|---|---|
| T1 | What do the different price points on TCGplayer.com mean? | https://help.tcgplayer.com/hc/en-us/articles/222376867-What-do-the-different-price-points-on-TCGplayer-com-mean | VERIFIED |
| T2 | TCGplayer Market Price (older help page) | https://help.tcgplayer.com/hc/en-us/articles/213588017 | VERIFIED |
| T3 | TCGplayer API: List Product Market Prices | https://docs.tcgplayer.com/reference/pricing_getproductprices-1 | VERIFIED (field names only) |
| T4 | TCGplayer Direct Minimum Price Update FAQ | https://help.tcgplayer.com/hc/en-us/articles/37516205020311 | VERIFIED |
| T5 | tcgcsv FAQ | https://tcgcsv.com/faq | VERIFIED |
| T6 | MTGJSON All Files | https://mtgjson.com/downloads/all-files/ | VERIFIED |
| T7 | MTGGoldfish: More Accurate Paper Prices | https://beta.mtggoldfish.com/articles/website-update-more-accurate-paper-prices | VERIFIED |
| T8 | PriceCharting methodology | https://www.pricecharting.com/page/methodology | VERIFIED |
| T9 | PriceCharting: TCGPlayer sales data added (Dec 2025) | https://blog.pricecharting.com/2025/12/ | VERIFIED |
| T10 | About Card Ladder | https://cardladder.com/about | VERIFIED |
| T11 | hobbyDB: eBay Best Offer price points | https://help.hobbydb.com/support/solutions/articles/36000343715-adding-ebay-best-offer-price-points | VERIFIED |
| T12 | Low, Mid, and High: Then vs. Now (D. Johnson, MTGPrice blog, 2016) | https://blog.mtgprice.com/?p=16041 | VERIFIED |
| T13 | Understanding TCGplayer pricing (Storepass, unofficial) | https://store.storepass.co/blog/understanding-tcgplayer-pricing-market-price-low-listed-median-and-direct-low | VERIFIED (unofficial) |
| T14 | eBay shill bidding policy | https://www.ebay.com/help/policies/selling-policies/selling-practices-policy/shill-bidding-policy?id=4353 | VERIFIED |
| T15 | Cardmarket prices explained (third party) | https://www.cardsense.pro/guides/cardmarket-prices-europe | PARTIAL |
| T16 | Cardmarket Lowest Price, Trend and Entry Price explained (third party, 2026) | https://tcg-pricetracker.com/en/blog/cardmarket-lowest-price | PARTIAL |

### 3.4 MTG buyouts, manipulation and events
| ID | Title | URL | Status |
|---|---|---|---|
| C9 | Understanding Buyouts in Magic (H. McGuinness, MTGStocks, 2024) | https://www.mtgstocks.com/news/13403-understanding-buyouts-in-magic | VERIFIED |
| C10 | Bridging the Moat (Q. Keast, 2016) | https://quinnkeast.com/writing/bridging-the-moat-what-buyouts-in-magic-the-gathering-can-teach-us-about-user-experience | VERIFIED |
| C12 | eBay boots PWCC over shill bidding (Axios, 2021) | https://www.axios.com/2021/08/20/ebay-suspends-pwcc-shill-bidding-trading-cards | VERIFIED |
| C13 | Fanatics Collect: sellers manipulating BINs (forum, allegations only) | https://www.elitefourum.com/t/fanatics-collect-sellers-manipulating-bins/52723 | VERIFIED (forum) |
| D1 | Banned and Restricted Announcement, 9 Feb 2026 (Wizards of the Coast) | https://magic.wizards.com/en/news/announcements/banned-and-restricted-february-9-2026 | VERIFIED |
| D2 | Banned and Restricted Announcement, 12 Oct 2026 (Wizards of the Coast, Competitive Brawl only) | https://magic.wizards.com/en/news/announcements/banned-and-restricted-october-12-2026 | VERIFIED |
| D3 | Revitalizing Standard (Wizards of the Coast, 7 May 2023, rotation every three years) | https://magic.wizards.com/en/news/announcements/revitalizing-standard | VERIFIED |
| D4 | The Foundations of Magic's Next Era (Wizards of the Coast, 25 Oct 2024, rotation with the calendar year from 2027) | https://magic.wizards.com/en/news/announcements/the-foundations-of-magics-next-era | VERIFIED |
| D5 | MTG Arena State of the Formats 2026 (Wizards of the Coast, 11 Sep 2026, next rotation early 2027) | https://magic.wizards.com/en/news/mtg-arena/state-of-the-formats-2026 | VERIFIED |
| D7 | Banned & Restricted (Wizards of the Coast, current list per format, no archive of past announcements) | https://magic.wizards.com/en/banned-restricted-list | VERIFIED |
| D4 | MTG Top 8 | https://www.mtgtop8.com/ | VERIFIED |
| D5 | MTGGoldfish Modern metagame | https://www.mtggoldfish.com/metagame/modern | VERIFIED |
| D6 | Getting the Most Out of EDHREC | https://edhrec.com/articles/getting-the-most-out-of-edhrec | VERIFIED |

### 3.5 Spikes, outliers and manipulation (methods)
| ID | Title (authors, year) | URL | Status |
|---|---|---|---|
| F1 | Generalized Hampel Filters (Pearson et al., 2016) | https://asp-eurasipjournals.springeropen.com/track/pdf/10.1186/s13634-016-0383-6 | VERIFIED |
| F2 | Detecting outliers: use absolute deviation around the median (Leys et al., 2013) | https://orbilu.uni.lu/handle/10993/59204 | VERIFIED (abstract) |
| F3 | Detecting time series outliers (R. J. Hyndman, 2021) | https://www.r-bloggers.com/2021/08/detecting-time-series-outliers/ | VERIFIED |
| F4 | tsoutliers reference (forecast package) | https://pkg.robjhyndman.com/forecast/reference/tsoutliers.html | VERIFIED |
| F5 | STL decomposition (R docs) | https://rdrr.io/r/stats/stl.html | VERIFIED |
| F6 | Financial econometric analysis at ultra-high frequency: data handling (Brownlees, Gallo, 2006) | https://labdisia.disia.unifi.it/area01/pubblicazioni_DS/wp/2006/wp2006_03.pdf | VERIFIED |
| F7 | Realised kernels in practice: trades and quotes (Barndorff-Nielsen et al., 2008) | https://scholar.harvard.edu/sites/scholar.harvard.edu/files/RKpractice-ECTJ.pdf | VERIFIED |
| F8 | Isolation Forest (scikit-learn) | https://scikit-learn.org/1.7/modules/generated/sklearn.ensemble.IsolationForest.html | VERIFIED |
| F9 | HuberRegressor (scikit-learn) | https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.HuberRegressor.html | VERIFIED |
| F10 | LightGBM parameters (huber, l1, quantile objectives) | https://lightgbm.readthedocs.io/en/stable/Parameters.html | VERIFIED |
| F11 | Identifying and treating outliers in finance (Adams et al., 2019) | https://ideas.repec.org/a/bla/finmgt/v48y2019i2p345-384.html | PARTIAL |
| F12 | Anomaly detection for an e-commerce pricing system (Walmart, 2019) | https://arxiv.org/abs/1902.09566v4 | VERIFIED (abstract) |
| R1 | S&P Case-Shiller home price indices methodology | https://www.spglobal.com/spdji/tc/documents/methodologies/methodology-sp-cotality-cs-home-price-indices.pdf | VERIFIED |
| R2 | Constructing the true art market index (Kräussl, van Elsland, 2008) | https://gfk-cfs.de/media//08_11.pdf | VERIFIED |
| R3 | Art as an investment (Mei, Moses, 2001) | https://archive.nyu.edu/handle/2451/26539 | PARTIAL |
| R4 | To the moon: crypto pump and dumps (Kamps, Kleinberg, 2018) | https://discovery.ucl.ac.uk/id/eprint/10069142/ | VERIFIED |
| R5 | Pump and dumps in the Bitcoin era (La Morgia et al., 2020) | https://arxiv.org/html/2005.06610v2 | VERIFIED |
| R6 | The Doge of Wall Street (La Morgia et al., 2021) | https://arxiv.org/abs/2105.00733v2 | VERIFIED |
| R7 | NFT wash trading (von Wachter et al., 2022) | https://arxiv.org/abs/2202.03866v1 | VERIFIED |
| R8 | Can AI detect wash trading? Evidence from NFTs (Falk, Tsoukalas, Zhang, 2023) | https://arxiv.org/html/2311.18717v3 | VERIFIED |

### 3.6 Stale prices, missing data and features
| ID | Title (authors, year) | URL | Status |
|---|---|---|---|
| S1 | A new estimate of transaction costs (Lesmond, Ogden, Trzcinka, 1999) | https://ideas.repec.org/a/oup/rfinst/v12y1999i5p1113-41.html | VERIFIED |
| S2 | EXcess Idle Time (Bandi, Pirino, Renò, 2017) | https://ideas.repec.org/a/wly/emetrp/v85y2017i6p1793-1846.html | VERIFIED (abstract) |
| S3 | Statistical inferences for price staleness (Kolokolov, Livieri, Pirino, 2018) | https://fif.safe-frankfurt.de/xmlui/handle/123456789/2339?show=full | VERIFIED |
| S4 | Serial correlation and illiquidity in hedge fund returns (Getmansky, Lo, Makarov, 2004) | https://www.nber.org/papers/w9571 | VERIFIED |
| S5 | Illiquidity and stock returns (Amihud, 2002) | https://www.cis.upenn.edu/~mkearns/finread/amihud.pdf | VERIFIED |
| S6 | Day trading international mutual funds (Goetzmann, Ivković, Rouwenhorst, 2000) | https://depot.som.yale.edu/icf/papers/fileuploads/2447/original/00-03.pdf | VERIFIED |
| S7 | GRU-D: RNNs for multivariate time series with missing values (Che et al., 2016/2018) | https://arxiv.org/abs/1606.01865 | VERIFIED |
| S8 | Directly modeling missing data in sequences with RNNs (Lipton, Kale, Wetzel, 2016) | https://proceedings.mlr.press/v56/Lipton16.html | VERIFIED (abstract) |
| S9 | BRITS (Cao et al., 2018) | https://papers.nips.cc/paper/2018/hash/734e6bfcd358e25ac1db0a4241b95651-Abstract.html | VERIFIED |
| S10 | Croston method (R forecast docs, cites Croston 1972) | https://pkg.robjhyndman.com/forecast/reference/forecast.croston_model.html | PARTIAL |
| S11 | The accuracy of intermittent demand estimates (Syntetos, Boylan, 2005) | https://orca.cardiff.ac.uk/id/eprint/65452/ | PARTIAL |
| S12 | Intermittent demand: linking forecasting to inventory obsolescence, TSB (Teunter, Syntetos, Babai, 2011) | https://ideas.repec.org/a/eee/ejores/v214y2011i3p606-615.html | VERIFIED |
| S13 | Estimating illiquid asset class alpha and beta (A. Godwin, 2022, stale pricing indicator) | https://mpra.ub.uni-muenchen.de/112546/1/MPRA_paper_112546.pdf | VERIFIED |
| S14 | kaggle-m5 solution (btrotta, top 3 to 4%) | https://github.com/btrotta/kaggle-m5 | VERIFIED |
| S15 | tsfresh list of features | https://tsfresh.readthedocs.io/en/v0.17.0/text/list_of_features.html | VERIFIED |
| S16 | Kats (Meta) | https://pypi.org/project/kats | VERIFIED |
| S17 | Statistical inferences for price staleness (Frankfurt repository copy) | https://publikationen.ub.uni-frankfurt.de/frontdoor/index/index/docId/48376 | FAILED (bot check) |

### 3.7 Global models, horizons and evaluation
| ID | Title (authors, year) | URL | Status |
|---|---|---|---|
| G1 | Forecasting groups of time series: locality and globality (Montero-Manso, Hyndman, 2020) | https://arxiv.org/abs/2008.00444 | VERIFIED |
| G2 | Criteria for classifying forecasting methods (Januschowski et al., 2022) | https://arxiv.org/pdf/2212.03523 | VERIFIED |
| G3 | DeepAR (Salinas, Flunkert, Gasthaus, 2017) | https://arxiv.org/abs/1704.04110 | VERIFIED |
| G4 | The M5 accuracy competition: results, findings and conclusions (Makridakis et al., 2022) | https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf | VERIFIED |
| G5 | Accuracy of cross-learning methods (Semenoglou et al., 2021) | https://ideas.repec.org/a/eee/intfor/v37y2021i3p1072-1084.html | VERIFIED (abstract) |
| G6 | N-BEATS (Oreshkin et al., 2019) | https://arxiv.org/abs/1905.10437 | VERIFIED |
| G7 | Temporal Fusion Transformers (Lim et al., 2019) | https://arxiv.org/abs/1912.09363 | VERIFIED |
| G8 | Multi-step ahead strategies, NN5 (Ben Taieb et al., 2011) | https://www.arxiv.org/abs/1108.3259 | PARTIAL |
| G9 | The Label Horizon Paradox (Song, Liu, Chen, 2026) | https://arxiv.org/abs/2602.03395 | VERIFIED (abstract) |
| G11 | Chronos (Ansari et al., 2024) | https://arxiv.org/abs/2403.07815 | VERIFIED |
| G12 | TimesFM (Das et al., 2024) | https://research.google/blog/a-decoder-only-foundation-model-for-time-series-forecasting/ | VERIFIED |
| G13 | Moirai (Woo et al., 2024) | https://arxiv.org/html/2402.02592v2 | VERIFIED |
| G14 | Lag-Llama (Rasul et al., 2023) | https://arxiv.org/abs/2310.08278v3 | VERIFIED |
| G15 | Why do tree-based models still outperform deep learning on tabular data? (Grinsztajn et al., 2022) | https://arxiv.org/abs/2207.08815 | VERIFIED |
| E1 | A simple nonparametric test of predictive performance (Pesaran, Timmermann, 1992) | https://ideas.repec.org/a/bes/jnlbes/v10y1992i4p561-65.html | VERIFIED (abstract) |
| E2 | statsmodels pesaran_timmermann | https://www.statsmodels.org/stable/generated/statsmodels.stats.diagnostic.pesaran_timmermann.html | VERIFIED |
| E3 | Another look at measures of forecast accuracy (Hyndman, Koehler, 2005/2006) | https://econpapers.repec.org/paper/mshebswps/2005-13.htm | VERIFIED |
| E4 | FPP3 5.10 Time series cross-validation | https://otexts.com/fpp3/tscv.html | VERIFIED |
| E5 | FPP3 5.8 Evaluating point forecast accuracy | https://otexts.com/fpp3/accuracy.html | VERIFIED |
| E6 | FPP3 5.9 Evaluating distributional forecast accuracy | https://otexts.com/fpp3/distaccuracy.html | VERIFIED |
| E7 | FPP3 5.2 Simple forecasting methods | https://otexts.com/fpp3/simple-methods.html | VERIFIED |
| E8 | Comparing predictive accuracy, twenty years later (Diebold, 2012) | https://www.nber.org/papers/w18391.pdf | VERIFIED |
| E9 | Empirical exchange rate models of the seventies (Meese, Rogoff, 1983) | https://users.ssc.wisc.edu/~behansen/390/MeeseRogoff.pdf | VERIFIED |
| E10 | Empirical asset pricing via machine learning (Gu, Kelly, Xiu, 2018/2020) | https://www.nber.org/papers/w25398.pdf | VERIFIED |
| E11 | Information coefficient (fynance docs) | https://fynance.readthedocs.io/en/master/generated/fynance.metrics.information_coefficient.html | VERIFIED |
| E12 | Advances in Financial Machine Learning (M. López de Prado, Wiley, 2018, chapter 7 Cross-validation in Finance) | https://www.wiley.com/en-us/Advances+in+Financial+Machine+Learning-p-9781119482086 | PARTIAL (publisher page shows the chapter, the page itself does not mention purging or embargo) |
| E18 | CombinatorialPurgedCV (skfolio documentation, cites López de Prado 2018, defines purging and embargo) | https://skfolio.org/generated/skfolio.model_selection.CombinatorialPurgedCV.html | VERIFIED (software documentation) |
| E13 | On the use of cross-validation for time series (Bergmeir, Benítez, 2012) | https://research.monash.edu/en/publications/on-the-use-of-cross-validation-for-time-series-predictor-evaluati/ | VERIFIED |
| E14 | Cross-validation for directional forecast evaluation (Bergmeir, Costantini, Benítez, 2014) | https://research.monash.edu/en/publications/on-the-usefulness-of-cross-validation-for-directional-forecast-ev/ | VERIFIED |
| E15 | Validity of cross-validation for time series (Bergmeir, Hyndman, Koo) | https://ideas.repec.org/p/msh/ebswps/2015-10.html | VERIFIED |
| E16 | Out-of-sample tests of forecasting accuracy (Tashman, 2000) | https://ideas.repec.org:443/a/eee/intfor/v16y2000i4p437-450.html | PARTIAL |
| E17 | dm.test (R forecast package) | https://rdrr.io/cran/forecast/man/dm.test.html | VERIFIED |

### 3.8 LinkedIn (found by search, could not be opened)
| Title | URL | Status |
|---|---|---|
| The Pokémon Trading Card Game ETL Pipeline (Andrew Dang) | https://www.linkedin.com/pulse/pokemon-trading-card-game-etl-pipeline-andrew-dang | FAILED (LinkedIn blocks reading) |
| The Economics of Nostalgia Part 1: Pokémon Cards (Drew Hall) | https://www.linkedin.com/pulse/economics-nostalgia-part-1-pokemon-cards-dr-drew-hall-dba | FAILED |
| Revisiting the Pokéflation (Pete Earle) | https://www.linkedin.com/posts/petercearle_revisiting-the-pok%C3%A9flation-activity-6980166274211291136-9UG0 | FAILED |
| Magic is relevant (Maxime Fages) | https://www.linkedin.com/pulse/magic-relevant-maxime-fages | FAILED |

---

## 4. Gaps and cautions
* There is no official archive page of past ban announcements. Build the event table from the dated announcement pages (for example D1, D2) and the current list [D7].
* No published MTG study uses a time ordered, many card, walk-forward test with numbers per horizon. Your backtest would be new.
* No paper applies spike filters to TCG prices, and no source measures how much staleness features help for cards. Test both on your own data (with and without).
* TCGplayer does not publish how Market Price is computed or how Low, Mid and Direct Low are defined.
* The M5 claim that the winner used one global LightGBM with lag and rolling features was **not** confirmed. The winner pooled LightGBM models by store and department.
* Some sources are drafts, student projects or abstract only. They are marked in the tables. Treat their numbers as indications, not proof.
* The two MPRA links once listed for Kolokolov et al. are actually a different paper (Godwin 2022, S13).
