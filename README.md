# 📈 Cross-Asset Volatility Analysis: NVDA × S&P 500 × Bitcoin

> What happens when you put a hyper-growth chip stock, the broadest benchmark in the market, and an asset that never sleeps... in the same chart?

## 🔍 The Idea

NVDA, the S&P 500, and Bitcoin don't just have different prices — they live by different rules. One trades on earnings and AI hype cycles, one *is* the market's heartbeat, and one trades 24/7 with no weekends, no circuit breakers, and no closing bell.

This project pulls all three onto the same trading calendar and asks: how do they actually move together — or fall apart — through COVID, the 2022 rate-hike selloff, and the 2023-24 AI rally? Every step, from data pull to methodology choice, is documented here so the reasoning is as visible as the results.

## ❓ Questions I'm Chasing

- Does correlation between these three assets hold steady, or does it shift depending on the regime?
- In a stress period, does NVDA move with the market — or on its own?
- Once BTC is aligned to the same calendar as equities, does its "extra" volatility survive — or was it just weekend noise all along?
- Can regime shifts be caught systematically, instead of just eyeballed on a price chart?

## 🧠 Key Methodology Calls

| Decision | Choice | Reasoning |
|---|---|---|
| Price field | *(fill in — Adj Close or auto-adjusted Close)* | Avoids NVDA's price series being distorted by stock splits |
| Date range | *(fill in your chosen range)* | Wide enough to span COVID, the 2022 selloff, and the AI rally in one window |
| Calendar alignment | Aligned to the NVDA / S&P 500 trading calendar | Stops BTC's weekend moves from inflating its volatility next to assets that simply can't trade on those days |
| Random seed | `RANDOM_STATE = 42` | Keeps results reproducible across every split, cluster, and model run later |

## 🗂️ What's in Here

```
cross-asset-volatility-analysis/
├── cross-asset-volatility-analysis.ipynb   # single running notebook, updated day by day
├── data/              # raw data excluded — re-pull anytime via yfinance
├── .gitignore
└── README.md
```

This is one notebook that grows section by section as the project progresses — each day's work is added as a new, clearly headed section rather than split into separate files. Scroll to the matching header for whichever day you're looking for.

## ▶️ How to Follow Along

This project is built and run in **Kaggle Notebooks** — no local setup needed to reproduce it.

1. Open the notebook: [`cross-asset-volatility-analysis.ipynb`](cross-asset-volatility-analysis.ipynb)
2. Fork it on Kaggle, or copy the cells into your own environment
3. It pulls fresh NVDA / S&P 500 / BTC data live via `yfinance`, so no static files to download first

## 🗓️ Progress

- [x] **Day 1** — Data acquisition, validation, and trading-calendar alignment
- [ ] **Day 2** — Returns calculation and rolling volatility
- [ ] **Day 3** — *(coming soon)*
- [ ] **Day 4** — *(coming soon)*
- [ ] **Day 5** — *(coming soon)*
- [ ] **Day 6** — *(coming soon)*
- [ ] **Day 7** — *(coming soon)*
- [ ] **Day 8** — *(coming soon)*
- [ ] **Day 9** — *(coming soon)*

*This project is being built day by day, not dumped all at once — commits reflect real progress, not a single upload.*

## 🛠️ Built With

`pandas` · `numpy` · `yfinance` · `matplotlib` · `seaborn` · `scikit-learn`

## 📌 Findings So Far

Day 1 is data acquisition and validation only — no findings yet. Come back after Day 2 for the first real look at how these three assets move relative to each other.
