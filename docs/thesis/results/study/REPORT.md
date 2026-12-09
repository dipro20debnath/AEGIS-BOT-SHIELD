# Study results

Grouped 5-fold CV by participant; 95% CIs from a cluster bootstrap over participants. Recall is measured at the threshold that flags at most 2% of human page views.

## Data

- Participants: 35 human, 35 bot runs
- Page views (final reports): 893 human, 646 bot; 3123 telemetry snapshots in total
- Bot runs per tool: playwright-fast 5, playwright-human 5, playwright-stealth 5, puppeteer-fast 5, puppeteer-human 5, puppeteer-stealth 5, requests-forger 5
- Humans with self-made tickets: 35; human sessions flagged in the closing survey: 6

## Subset `all`

| Model | AUC-ROC | PR-AUC | Recall @ 2% FPR |
|---|---|---|---|
| logistic_regression | 0.998 (0.994–1.000) | 0.983 (0.963–1.000) | 1.000 (1.000–1.000) |
| random_forest | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) |
| xgboost | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) |
| stacked_ensemble | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) |
| live AEGIS score (synthetic-trained) | 0.998 (0.994–1.000) | 0.998 (0.992–1.000) | 0.977 (0.911–1.000) |

Recall per bot tool (xgboost, 2% FPR): playwright-fast 1.00, playwright-human 1.00, playwright-stealth 1.00, puppeteer-fast 1.00, puppeteer-human 1.00, puppeteer-stealth 1.00, requests-forger 1.00

## Subset `researcher_codes`

Skipped: only one class.

## Subset `unflagged`

| Model | AUC-ROC | PR-AUC | Recall @ 2% FPR |
|---|---|---|---|
| logistic_regression | 0.997 (0.992–1.000) | 0.983 (0.963–1.000) | 1.000 (1.000–1.000) |
| random_forest | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) |
| xgboost | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) |
| stacked_ensemble | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) | 1.000 (1.000–1.000) |
| live AEGIS score (synthetic-trained) | 0.998 (0.993–1.000) | 0.998 (0.992–1.000) | 0.977 (0.869–0.997) |

Recall per bot tool (xgboost, 2% FPR): playwright-fast 1.00, playwright-human 1.00, playwright-stealth 1.00, puppeteer-fast 1.00, puppeteer-human 1.00, puppeteer-stealth 1.00, requests-forger 1.00

## Feature-group ablation (xgboost, subset `all`)

| Features | AUC-ROC | Recall @ 2% FPR |
|---|---|---|
| all_features | 1.000 | 1.000 |
| without_mouse | 1.000 | 1.000 |
| without_keyboard | 1.000 | 1.000 |
| without_scroll | 1.000 | 1.000 |
| without_touch | 1.000 | 1.000 |
| without_session | 1.000 | 1.000 |
| without_network | 1.000 | 1.000 |
| without_fingerprint | 1.000 | 1.000 |

## Unseen bot tools (leave one tool out)

| Held-out tool | AUC-ROC | Recall @ 2% FPR |
|---|---|---|
| playwright-fast | 1.000 | 1.000 |
| playwright-human | 1.000 | 1.000 |
| playwright-stealth | 1.000 | 1.000 |
| puppeteer-fast | 1.000 | 1.000 |
| puppeteer-human | 1.000 | 1.000 |
| puppeteer-stealth | 1.000 | 1.000 |
| requests-forger | 1.000 | 1.000 |

## Time to detection (15-second snapshots)

| By | 5s | 15s | 30s | 60s | 120s | 300s |
|---|---|---|---|---|---|---|
| Bot sessions detected | 0.86 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |

Bot sessions ever detected: 1.00. Human sessions flagged at least once: 0.13.

