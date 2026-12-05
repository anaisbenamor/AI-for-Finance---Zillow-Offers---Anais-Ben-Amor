# Lessons from Zillow Offers: Machine Learning for a Capital-Constrained iBuyer in the 100 Largest US Cities

**AI for Finance – Final Capstone Project (Type A, Free Application)**
Anaïs Ben Amor · Professor Josep Gisbert · IE Business School, MiF · December 2026

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anaisbenamor/Capstone-Project---Zillow-Offers---Anais-Ben-Amor/blob/main/AI_for_Finance_Capstone_Project_Zillow_Offers.ipynb)

## The question

In November 2021 Zillow closed its iBuying division, Zillow Offers, after its pricing algorithm overpaid for homes as the market cooled. This project studies the market-forecasting part of that problem (not house-level pricing or operations) and answers three questions:

1. Can machine learning forecast 12-month metro house-price growth better than a naive momentum benchmark?
2. Do better forecasts make a **capital-constrained** iBuyer, paying transaction and financing costs, more profitable and less risky, especially in 2021–2023?
3. What do the models recommend today?

Success criterion, fixed before the results: machine learning adds value if it reduces the marked-to-market drawdown without lowering profit relative to the naive rule.

## Key results

Every figure below is taken from the outputs saved in the notebook.

| | |
|---|---|
| Out-of-sample forecasts | 18,900 city-months per model, 2010–2025, purged walk-forward validation |
| Best forecaster | MLP (five-seed average): RMSE 5.73 pp vs 6.54 pp for the naive rule (23% skill). No gain is significant: Diebold-Mariano p ≥ 0.157; SPA test p = 0.447; the Model Confidence Set keeps 10 of 12 models |
| Economic value (6 homes per city, 5% cost + financing at the mortgage rate) | Ensemble: profit 51.7 vs 33.6 homes' value, marked-to-market drawdown −10.2 vs −30.9, annualised Sharpe 0.64 vs 0.39. Not significant (bootstrap 95% CI of the profit gain −31.3 to 74.9; SPA p = 0.548) |
| Profit vs risk | Plain OLS earns as much as any non-linear model (53.1) but with a drawdown of −23.1 and Sharpe 0.57: the case for the flexible models is about risk, not return |
| Where the value comes from | Timing, not selection: +9.26 pp timing vs +0.84 pp selection per home (ensemble) |
| The Zillow moment | After the 2022 rate shock the naive rule bought 107 homes, all at a loss; the ensemble, ridge, MLP and LSTM bought none |
| Robustness | Holds with the FHFA repeat-sales target (99 cities), with cities ranked 101–200, and with a 6-month holding period |
| Reinforcement learning | Q-learning agent (from 2013): −16.4 ± 7.2 homes' value vs +51.7 for the threshold rule under the same capital limit |
| Today (data to Oct 2026) | Hurdle 12.3%; best forecast 2.6% (Bridgeport); buy in none of the 100 cities |

## Repository contents

| File | Description |
|---|---|
| `AI_for_Finance_Capstone_Project_Zillow_Offers.ipynb` | The full analysis, saved with all outputs from the run behind the manuscript |
| `zillow_zhvi_metro.csv`, `freddie_mac_mortgage30.csv`, `fhfa_hpi_master.csv` | The exact data behind the results (checked by SHA-256 in the notebook). Keep them in the repository root, or in a `data/` folder next to the notebook |
| `requirements.txt` | Library versions used for the reported results |

Running the notebook creates two folders: `results/` (every table as CSV, plus the out-of-sample forecasts) and `figures/` (every figure as PNG).

## How to reproduce

1. Click **Open in Colab** above and choose **Runtime → Run all**. No manual steps are needed: the notebook installs `chronos-forecasting` and `arch`, loads the data from this repository, checks their SHA-256 fingerprints and retrains every model from scratch.
2. **Run time:** about an hour on a Colab CPU runtime. In the saved run the timed steps were the walk-forward training (2,619 s), Chronos forecasts (248 s), yearly unsupervised refits (43 s) and the second-universe and six-month robustness checks (199 s and 200 s).

**Running locally:** `pip install -r requirements.txt`, then run the notebook with Jupyter (Python 3.13).

**Determinism:** `SEED = 42`, `DATA_END = "2026-10-31"` and TensorFlow op determinism. Naive, linear, tree-based and Chronos results reproduce exactly. The neural networks (and the ensemble and RL agent built on them) can differ slightly across hardware, so the outputs saved in the notebook are the reference for every number in the manuscript.

**Data provenance:** files downloaded after the November 2026 releases (last observations: Zillow and Freddie Mac October 2026, FHFA September 2026) and frozen by SHA-256 fingerprints in the notebook. If a file is missing, the notebook downloads it from the official source and reports whether its fingerprint still matches.

## Where each manuscript item comes from

| Manuscript | Notebook |
|---|---|
| Table 1 (model inputs) | Section 4 |
| Table 2 (forecast accuracy) | Sections 6 and 6.2: `table5_accuracy.csv`, `table6_rmse_by_period.csv`, `table11b_mcs_forecasts.csv` |
| Table 3 (capital-limited iBuyer) | Section 7: `table16_ibuyer.csv`; bootstrap `table19`, SPA `table20`, decomposition `table21` |
| Table 4 (market turn) | Section 9: `table24_zillow_windows.csv` |
| Tables A1–A3 (robustness, ensemble, sensitivity) | Sections 12, 6.1 and 7: `table29`–`table30`, `table8`–`table10`, `table17`–`table18` |
| Figures 1–4 | `fig3_forecasts`, `fig5_ibuyer_pnl`, `fig6_zillow_moment`, `fig7_importance` |
| Today's decision | Section 11: `table28_decision_today.csv` |

## Data sources

| Data | Publisher | Official link |
|---|---|---|
| Zillow Home Value Index (ZHVI), metro | Zillow Research | https://www.zillow.com/research/data/ |
| 30-year fixed mortgage rate (PMMS) | Freddie Mac | https://www.freddiemac.com/pmms/docs/PMMS_history.csv |
| FHFA House Price Index | Federal Housing Finance Agency | https://www.fhfa.gov/hpi/download/monthly/hpi_master.csv |

## Use of generative AI

Claude (Anthropic) was used for Python implementation and debugging, and for revising the manuscript so that every reported number matches the notebook. ChatGPT (OpenAI) was used for methodological review and proofreading. The author remains responsible for all content. Chronos-Bolt is separately evaluated as a forecasting model.

## Disclaimer

Academic project. The outputs of the decision tool are not investment advice.
