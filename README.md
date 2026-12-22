# Sports Prediction Models: NBA, MLB, NFL, NCAAF

Automated prediction models written in R for four sports, running on a daily schedule. Each model produces game and
player predictions, compares them with the betting market, and tracks every prediction through to a graded result and a
closing-line comparison. This repository describes the system, how it is tested, and how it has performed. It holds no model
code.

## Overview

| Sport | Prediction targets | Training data (rows) | Seasons covered |
|---|---|---|---|
| NBA | Player props (points, rebounds, assists) | 117,519 player-games (6,810 games) | 2021-22 to 2026-27 |
| MLB | Totals, run lines and moneylines | 9,416 games | 2023 to 2026 |
| NCAAF | Spreads, totals and moneylines | 10,308 games | 2014 to 2026 |
| NFL | Spreads, totals and moneylines | 5,703 games | 2006 to 2026 |
| **Total** | | **142,946 rows** | |

All four share one pipeline design. Each model refreshes its own data, predicts, and hands its output to shared tracking,
grading and reporting tools.

## Architecture

```mermaid
flowchart LR
    A[Data refresh] --> B[Feature build]
    B --> C[Model]
    C --> D[Market anchor]
    D --> E[Daily card]
    E --> F[Odds and closing-line capture]
    F --> G[Grading]
    G --> H[Ledger]
    H --> I[CLV report]
    I -.->|weekly review| C
```

| Stage | What it does |
|---|---|
| **Data refresh** | Pulls the latest results, box scores and schedules from public sources and appends them to a date-ordered training store. A staleness alarm fires if the store falls behind the last completed game. |
| **Feature build** | Turns the raw store into model inputs using only information available before the game starts, so nothing from the future leaks into a prediction. |
| **Model** | Gradient-boosted and statistical models trained on earlier games only, producing a probability for each outcome. |
| **Market anchor** | Blends the model's probability with the no-vig market probability, so the output reflects where the model disagrees with the market and by how much. |
| **Daily card** | Ranks the candidates, applies selection rules and writes the day's predictions to a timestamped log. Re-runs are numbered, and only the latest run counts. |
| **Odds and closing-line capture** | Records the market price when each prediction is made, then captures the closing line just before the game starts. All odds requests go through one key pool that logs usage and keeps a reserve for closing lines. |
| **Grading** | Grades each prediction once against the official result. Games a player did not play are voided and excluded. |
| **Ledger** | Appends graded results to a single record. Pending or ungraded rows are never written, so the record holds only final outcomes. |
| **CLV report** | Compares each prediction with the closing market: whether the market moved toward it, and whether the price taken beat the no-vig close. |

## Automation

The pipeline runs unattended through Windows Task Scheduler:

- **Daily run:** data refresh, model, market anchor and the day's card, once a day before games start.
- **Closing-line capture:** repeated snapshots through game windows, keeping the last one before each game starts.
- **Grading:** the next day, once official results are final. Results are graded and appended to the Ledger, and the CLV report is rebuilt.
- **Weekly review:** a summary of hit rate, CLV and data health, plus a check that every scheduled job ran.

Each job writes a health record. Anything that would publish output, write to the live record or spend API credits runs as
a dry run unless it is explicitly switched to live.

## Testing method

No change reaches a production model without passing these checks, with pass bars written down **before** the test runs.

1. **Walk-forward evaluation:** an expanding monthly window. Each month is predicted by a model trained only on earlier
   games, and the run is repeated across 5 random seeds to measure seed noise.
2. **Shuffled-label controls:** the same pipeline retrained on scrambled outcomes. This no-information baseline shows how much
   apparent "edge" the selection process produces on its own.
3. **Leakage checks:** posting-time inputs only (injury news known at prediction time), date-sorted training data, and audits
   for features built from the same game they predict.
4. **Market regression:** `outcome ~ logit(market no-vig) + logit(model)`, bootstrapped by date. The model has real signal
   only if its coefficient stays positive with the market already in the regression. Log loss against the no-vig line is
   also checked.
5. **Closing-line value (CLV):** tracked per prediction, with the test, sample size and pass rule fixed in advance. A
   scrambled control model runs alongside production, so CLV is always compared with a baseline.
6. **Identity checks for plumbing changes:** any change to scheduling, logging or I/O must reproduce the current production
   output exactly on frozen historical slates before it ships.
7. **Independent QA before promotion:** a separate review session re-runs the harness and checks every goal against
   evidence files. Production files are versioned and checksummed, never edited in place, so a rollback means copying the
   old file back.

Every test runs in a sandbox mode that blocks network posting, email, record writes and paid API calls.

## Results

*As of Dec 22, 2026.*

These figures measure the models as forecasters: how often a prediction was right compared with the probability implied by
the market price. They do not report staking or profit.

**Hit rate** = wins / (wins + losses), with pushes and voids excluded. **Market break-even** = the average probability
implied by the market price when the prediction was made, so a hit rate above it means the predictions did better than the
market expected.

### All graded predictions (Ledger)

| Sport | Graded predictions | Hit rate | Market break-even | Difference | Date range |
|---|---|---|---|---|---|
| NBA | 343 | 54.5% | 53.8% | +0.7 pts | Apr 2026 to Dec 2026 |
| MLB | 939 | 55.0% | 51.9% | +3.1 pts | Jul 2025 to Oct 2026 |
| NFL | 138 | 52.2% | 52.6% | -0.4 pts | Oct 2025 to Dec 2026 |
| NCAAF | 147 | 45.1% | 51.9% | -6.8 pts | Aug 2025 to Dec 2026 |
| **Overall** | **1,567** | **53.7%** | **52.4%** | **+1.3 pts** | Jul 2025 to Dec 2026 |

### Closing-line value (where tracked)

| Sport | Predictions with a captured close | Market moved toward the prediction | Mean CLV (no-vig probability) | Price vs. no-vig close | Dates |
|---|---|---|---|---|---|
| NBA | 79 | 70.9% | +2.4 pts | -1.7% | Dec 2026 |
| NFL | 6 | 16.7% | -1.3 pts | -2.4% | Dec 2026 |

CLV is not yet tracked for MLB or NCAAF.

![Hit rate vs. market break-even by sport](images/hit_rate_by_sport.png)

![Cumulative graded predictions](images/cumulative_graded.png)

![Closing-line value distribution](images/clv_distribution.png)

### Limitations

- **Sample sizes are small.** With about 140 to 340 predictions per sport (NBA, NFL, NCAAF), a 95% interval on a hit rate is
  roughly ±5 to 8 points. No difference in the table clears that bar. MLB's +3.1 points over 920 decided predictions is the
  strongest result, at about 1.9 standard errors. That is suggestive, not conclusive.
- **NFL and NCAAF show no edge.** The NFL hit rate sits at the market break-even. NCAAF is 6.8 points below it (about 1.6
  standard errors).
- **No sport has beaten the closing price yet.** The NBA market moves toward the model's predictions most of the time, which
  is evidence of real signal. After the vig, though, the price taken is still slightly worse than the no-vig close (-1.7%).
  The pre-registered 150-prediction CLV test is about half complete. NFL CLV has only 6 data points.
- **Not all history is tagged.** Ledger rows from before December 2026 were not tagged by prediction source, so the figures
  above cover all graded predictions.
- **Pricing differs by market.** Break-even is computed from the price recorded at prediction time, and closing-line capture
  covers one book's close, so results across books may differ slightly.

## My role

I designed and built the pipelines, testing framework and tracking.

## Note

Model code is private. Happy to walk through the approach in an interview.
