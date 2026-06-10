# European Defense Spending & Equity Markets — An Event Study

**Status:** In design phase — implementation planned for Summer 2026

## Motivation

Since February 2022, European defense policy has undergone a structural shift: Germany's *Zeitenwende*, successive NATO spending commitments, and EU-level rearmament initiatives have repriced the entire European defense sector. This project asks a simple question with a non-trivial answer:

> **How strongly, and how consistently, do European defense equities react to major defense spending announcements — and has this reaction changed over time?**

The hypothesis is that pre-2022 spending news produced little to no market reaction, while post-2022 announcements generate significant abnormal returns — and that the magnitude of this reaction may itself be evolving as markets "price in" the new regime.

## Why an Event Study?

The naive approach — regressing stock returns on defense spending levels — fails for a structural reason: spending data (SIPRI, NATO) is published **annually**, while equity prices move **daily**. A handful of annual observations cannot support meaningful inference.

The event study methodology resolves this frequency mismatch by treating spending policy not as a continuous variable but as a series of **announcement shocks**, measuring the market's abnormal reaction in a narrow window around each event.

## Methodology

### 1. Custom Defense Basket (Dependent Variable)

Rather than using an existing ETF (which has a short price history), this project constructs an **equal-weighted basket** of major listed European defense companies:

| Company | Ticker | Country |
|---|---|---|
| Rheinmetall AG | RHM.DE | Germany |
| Hensoldt AG | HAG.DE | Germany |
| BAE Systems | BA.L | United Kingdom |
| Thales | HO.PA | France |
| Dassault Aviation | AM.PA | France |
| Leonardo | LDO.MI | Italy |
| Saab AB | SAAB-B.ST | Sweden |
| Kongsberg Gruppen | KOG.OL | Norway |

*Basket composition may be adjusted during implementation (data availability, listing history, currency handling).*

### 2. Market Model (Normal Performance Benchmark)

For each event, a market model is estimated over a **pre-event estimation window** (~120 trading days):

```
R_basket,t = α + β · R_market,t + ε_t
```

where the market benchmark is the **STOXX Europe 600**. This isolates defense-specific reactions from broad market movements — without this control, a general market rally on an announcement day would be misattributed to the defense sector.

### 3. Abnormal Returns & CAR

For each trading day in the **event window** (planned: −1 to +5 days around the announcement):

```
AR_t  = R_basket,t − (α̂ + β̂ · R_market,t)
CAR   = Σ AR_t  over the event window
```

A significantly positive CAR indicates the market repriced the defense sector in response to the announcement.

### 4. Candidate Events (to be verified before implementation)

Exact dates and intraday timing (pre/post market close) will be confirmed from primary sources during implementation:

- **Feb 2022** — German *Zeitenwende* speech (Chancellor Scholz, special Bundestag session)
- **Mid-2022** — NATO Madrid Summit spending commitments
- **Mar 2025** — EU *ReArm Europe* / defense readiness package announcement
- **2025** — NATO summit, elevated spending target announcement
- *Pre-2022 placebo events* — earlier spending announcements expected to show weak/no reaction, serving as the regime contrast

> ⚠️ Announcement timing matters: if news breaks after market close, the event day shifts to the next trading day.

### 5. Sample Period & Regime Contrast

**2015 – present.** The pre-2022 period is not filler — it is the **contrast baseline**. Demonstrating that comparable announcements produced no abnormal returns before 2022 is what makes the post-2022 effect a finding rather than an assumption. A post-2022 regime dummy will be used in supplementary regressions.

## Roadmap

- **v1 (current scope):** Basket construction → market model → event study → CAR analysis per event → discussion of results
- **v2 (planned extension):** Company-level **panel analysis** (≈8 firms × 10 years) using home-country spending data, fixed effects — examining cross-sectional differences in announcement sensitivity

## Tech Stack

- Python: `pandas`, `yfinance`, `statsmodels`, `matplotlib`
- Data: Yahoo Finance (prices), SIPRI / NATO publications (spending context), primary news sources (event dates)

## Known Limitations

- Equal weighting overweights smaller firms relative to a cap-weighted index
- Multi-currency basket (EUR, GBP, SEK, NOK) — returns computed in local currency or converted to EUR (decision documented in notebook)
- Event selection involves judgment; confounding news within event windows cannot be fully excluded
- Small number of events limits formal statistical testing; results are interpreted accordingly

## Author

**Berk Embel** — B.Sc. Business Informatics, Frankfurt University of Applied Sciences
Focus: finance & quantitative analysis · [GitHub](https://github.com/berkembel)
