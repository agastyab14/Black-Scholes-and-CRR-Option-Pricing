# European Option Pricing: Black-Scholes vs CRR Binomial Tree

Pricing European call and put options on four US equities (AAPL, JPM, KO, XOM)
using the Black-Scholes closed-form model and the Cox-Ross-Rubinstein (CRR)
binomial tree, benchmarked against observed market option prices.


## What it does

1. Pulls 5 years of daily prices for AAPL, JPM, KO, XOM via `yfinance`
2. Computes log returns and two volatility estimates: equally-weighted
   historical volatility and EWMA (RiskMetrics, λ=0.94)
3. Prices European calls/puts with **Black-Scholes** (closed-form) and
   **CRR binomial trees** (250 steps), using both volatility estimates —
   4 model specifications per option
4. Compares theoretical prices against real market option-chain prices
   (mid-price, or last trade when no two-sided quote exists)
5. Checks **put-call parity** on market prices
6. Demonstrates CRR → Black-Scholes convergence as the number of tree
   steps N increases

## Key findings

- **Model accuracy (avg. absolute pricing error vs market, across all strikes/types):**
  BS-Hist ≈ 1.29, CRR-Hist ≈ 1.29, BS-EWMA ≈ 1.67, CRR-EWMA ≈ 1.67 — the
  **historical-volatility models track the market more closely than EWMA**
  ones, and BS/CRR agree closely with each other once N is large.
- **CRR converges to Black-Scholes** as N grows, with the known odd/even-N
  oscillation shrinking roughly monotonically — see `figures/graph5_crr_convergence_error.png`.
- **Put-call parity** holds only approximately on market prices (mean
  deviation ≈ 0.25, up to ≈ 0.59), consistent with bid-ask spreads,
  unmodeled dividends, and the early-exercise premium on the underlying
  American-style listed contracts (this project prices European options).
- Both model classes tend to **overprice relative to the market**,
  especially further OTM — see `figures/graph6_*_price_vs_strike.png`.

## Repo structure

```
.
├── notebooks/
│   └── main.ipynb                  # full analysis, end to end
├── pricing.py                      # BS / CRR / volatility functions, importable
├── tests/
│   └── test_pricing.py             # sanity checks (parity, convergence, non-negativity)
├── figures/                        # exported charts (PNG)
├── data/                           # snapshot of pulled data (see below)
├── requirements.txt
└── README.md
```

## Methodology

- **Volatility:** historical (5y, equally weighted, `ddof=1`) and EWMA
  (λ=0.94, RiskMetrics convention), both annualized with the 252-trading-day
  convention.
- **Risk-free rate:** 13-week US T-bill yield (`^IRX`), most recent close.
- **Maturity:** target 25 Sept 2026, or the nearest listed expiry per stock;
  T computed as calendar days to expiry / 365.
- **Strikes:** 3 ITM, 1 ATM, 3 OTM per stock, chosen from strikes actually
  listed on that stock's live option chain.
- **Market price:** mid-price (bid+ask)/2 when both are positive and quoted,
  else last traded price.
- **CRR tree:** 250 steps for the main pricing comparison; a separate
  convergence study sweeps N ∈ {10, 25, 50, 100, 250, 500}.

## Reproducibility note

Prices and option chains are pulled **live** from Yahoo Finance. Re-running
`notebooks/main.ipynb` today will not reproduce the exact numbers in this
README or in `data/` / `figures/` — those are a snapshot as of the valuation
date noted inside the notebook. To reproduce the original run's numbers
exactly, load from the CSVs in `data/` instead of re-fetching.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook notebooks/main.ipynb
```

Run the sanity-check tests:

```bash
pytest tests/
```

## Limitations

- Options are priced as **European**, but the listed contracts compared
  against are American-style — this partly explains parity deviations and
  the market's tendency to price below the theoretical benchmarks (early
  exercise premium, plus dividends not modeled here).
- Volatility is assumed constant over the option's life (Black-Scholes
  assumption); no smile/skew is fit.
- No dividend yield is subtracted from the spot price.
