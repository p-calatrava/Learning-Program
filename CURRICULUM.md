# Curriculum Catalog

The full module catalog — objectives, prerequisites, key concepts, and the canonical resources
behind each. The sequence is a synthesis of how leading programs (Yale/Shiller, MIT, Chicago
Booth, Mishkin's *Money & Banking*, Mankiw's macro) and top practitioners (Dalio, Bridgewater,
Marks, Fidelity, John Murphy) teach this material — compressed and reordered to get to
cross-asset linkages fast.

> **Status legend:** ✅ authored · 🟡 scaffold (stub) · ⬜ not started

---

## Tier 0 — Required pre-work

### M1 · Foundations: The Macro Dashboard & Yield Curve  ✅
**Prereqs:** none · **Status:** authored
The only required foundation. The handful of data series that describe the economy, how to read
them honestly (real vs. nominal, revisions, lags), and the **yield curve** — the single most
important cross-asset object, because every other asset is priced off the risk-free curve.
- *Concepts:* GDP/PCE/CPI/payrolls/claims, real vs. nominal, the Treasury curve, term spreads
  (`T10Y2Y`, `T10Y3M`), inversion as a recession signal.
- *Resources:* FRED; Fed "The Fed Explained"; Chicago Fed yield-curve letter.

---

## Tier 1 — The Cross-Asset Core (start here by M2)

### M2 · The Cross-Asset Web  🟡  ← your core interest
**Prereqs:** M1 · **Status:** scaffold
The directional linkages that *are* the macro machine: rates ↔ dollar ↔ commodities, equities ↔
bonds ↔ credit spreads, gold ↔ real rates, and Murphy's intermarket sequencing (bonds peak →
stocks peak → commodities peak).
- *Resources:* Murphy *Intermarket Analysis*; PIMCO/World Gold Council on real rates & gold;
  StockCharts intermarket ChartSchool.

### M3 · Regimes & the Cycle  🟡
**Prereqs:** M1, M2 · **Status:** scaffold
The growth/inflation **four-quadrant** map (reflation / goldilocks / stagflation / deflation) and
**business-cycle sector rotation** (what leads early / mid / late / recession).
- *Resources:* Dalio All-Weather logic; Fidelity Business Cycle framework.

---

## Tier 2 — The Engine (compressed, just-in-time theory)

### M4 · The Engine: Fed, Credit & Inflation  🟡
**Prereqs:** M1 (M2/M3 helpful) · **Status:** scaffold
The mechanism under the linkages: the Fed's dual mandate and **monetary transmission**, Dalio's
short- and long-term **debt cycles**, and the **Phillips curve / inflation** dynamics — all
compressed to what a forecaster actually needs.
- *Resources:* Mishkin *Money, Banking & Financial Markets*; Fed monetary-policy explainers;
  Dalio *How the Economic Machine Works* + *Big Debt Crises*.

---

## Tier 3 — Forecasting & Positioning

### M5 · Forecasting: Indicators, Nowcasting & Cycle Psychology  🟡
**Prereqs:** M1–M4 · **Status:** scaffold
Leading vs. lagging indicators, building a simple recession/regime **nowcast**, and Howard Marks
on **positioning, not prediction** — calibrating posture to where we are in the cycle.
- *Resources:* Estrella–Mishkin yield-curve probit; Marks *Mastering the Market Cycle*.

### M6 · Politics, Policy & the Macro Thesis  🟡
**Prereqs:** M1–M5 · **Status:** scaffold
Fiscal policy, tariffs, the election/presidential cycle and their market footprint — then the
capstone skill: **writing and defending a macro thesis**.
- *Resources:* CFA economics (fiscal vs. monetary policy); presidential-cycle studies.

### M7 · Cycle-Aware Positioning  🟡
**Prereqs:** M1–M6 · **Status:** scaffold
Translating a macro view into a portfolio: All-Weather / risk-parity logic, regime tilts, and
sizing to the confidence of your view.
- *Resources:* Bridgewater "All Weather Story"; Dalio risk-parity writing.

---

## Tier 4 — Optional academic depth

### M8 · (Optional) Asset Pricing & Behavioral Foundations  ⬜
**Prereqs:** none (take any time) · **Status:** not started
The formal "why" under prices: risk/return, diversification, CAPM/factor models, market
efficiency — and Shiller's behavioral critique (excess volatility, bubbles).
- *Resources:* MIT 15.401 Finance Theory (OCW); Bodie-Kane-Marcus *Investments*; Yale ECON 252
  (Shiller); Cochrane *Asset Pricing*.

---

## The free resource shelf

Everything you need is free. Texts (Mishkin, BKM) are optional references.

| Resource | Use |
|---|---|
| **FRED** (fred.stlouisfed.org) | All macro data; `fredapi` / `pandas-datareader` |
| **Dalio — How the Economic Machine Works** (PDF/essay) | The practitioner cycle framework |
| **Dalio — Principles for Navigating Big Debt Crises** (free PDF) | Debt-cycle archetypes |
| **Fed — "The Fed Explained"** | Authoritative monetary policy |
| **Fidelity Business Cycle PDFs** | Sector rotation by phase |
| **Chicago Fed yield-curve letter** | Why the curve predicts recessions |
| **StockCharts Intermarket ChartSchool** | Murphy's linkages |
| **QuantEcon** (quantecon.org) | Python + economics, when you want to go deeper on code |

> **A note on the research behind this:** the sequence above is the *common backbone* that
> recurs across academic and practitioner curricula. Where they disagree — efficient-markets
> (MIT/Booth) vs. behavioral (Shiller/Marks), formal models vs. historical pattern-matching
> (Dalio) — the program keeps both: theory as the baseline, behavior and history as the edge at
> cycle extremes. Directional rules of thumb (e.g. "rising real rates → headwind for gold") are
> stated as tendencies, not laws, and you'll test several of them yourself in the notebooks.
