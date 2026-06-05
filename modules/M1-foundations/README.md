# M1 · Foundations: The Macro Dashboard & the Yield Curve

> **Goal:** read the economy's vital signs without being fooled, and understand the yield curve —
> the single object every other asset is priced against, and the market's best recession alarm.
>
> **Prereqs:** none. **Checkpoint:** `notebook.ipynb` produces (1) a macro dashboard and (2) a
> yield-curve chart with recession shading.

This is the only required foundation before the cross-asset core. Two parts: first the **data**
(so you can read the machine's gauges), then the **yield curve** (the machine's master signal).

---

## Part A — The Macro Dashboard

Macroeconomics, stripped down, answers four questions about an economy. Each has a few canonical
data series. You don't need 50 indicators; you need to know what these handful actually mean.

### A.1 The four questions and their gauges

| Question | What it measures | Headline series (FRED ID) | Frequency / lag |
|---|---|---|---|
| **Is the economy growing?** | Output | Real GDP (`GDPC1`), Industrial Production (`INDPRO`) | GDP quarterly, ~1mo lag; IP monthly |
| **Is it overheating or cooling?** | Inflation | Core PCE (`PCEPILFE`) ← *Fed's preferred*; CPI (`CPIAUCSL`), Core CPI (`CPILFESL`) | Monthly, ~2-4wk lag |
| **Are people working?** | Labor | Unemployment rate (`UNRATE`), Nonfarm payrolls (`PAYEMS`), Initial claims (`ICSA`) | Monthly; claims **weekly** |
| **How tight is money?** | Policy & financial conditions | Fed funds (`FEDFUNDS`/`DFF`), Treasury yields (`DGS2`,`DGS10`), spreads | Daily |

A few things to internalize immediately:

- **Growth and inflation are the two axes of everything.** Almost the entire program reduces to:
  *is growth rising or falling, and is inflation rising or falling?* (You'll meet the formal
  "four-quadrant" version in M3.) Labor and money are how you read and explain those two.
- **The Fed watches Core PCE, not CPI.** "Core" strips out food and energy (volatile, noisy);
  PCE differs from CPI in weighting and substitution. When the Fed says "2% target," it means
  **Core PCE ≈ 2% annualized**. Markets trade CPI because it prints first, but policy is anchored
  to PCE. Know both.
- **Claims are your fastest labor read.** Initial jobless claims come *weekly* and turn early —
  they're a leading-ish indicator, while the unemployment rate is lagging (it peaks *after*
  recessions end).

### A.2 Real vs. nominal — the mistake that fools beginners

Every dollar figure comes in two flavors. **Nominal** = actual current dollars. **Real** =
adjusted for inflation, so you're comparing apples to apples across time.

> **Worked example.** Suppose nominal GDP grew **6%** last year while inflation (the GDP deflator)
> ran **4%**.
> Real growth ≈ nominal − inflation = **6% − 4% = 2%**.
> The economy *physically produced* about 2% more stuff. A headline screaming "GDP up 6%!" is
> mostly price increases, not real activity. **Always ask: is this nominal or real?**

The same trap appears with **interest rates**, and it's the most important version for this whole
program:

> **Real interest rate ≈ nominal rate − expected inflation.**
>
> If the 10-year Treasury yields **4.5%** (nominal) and expected inflation is **2.5%**, the *real*
> yield is about **2.0%**. That 2.0% is what actually matters for the economy and for assets like
> gold — because it's the true, inflation-adjusted cost of money. FRED even publishes market-based
> real yields directly: `DFII10` (10-yr TIPS yield) and the implied expected inflation, the
> "breakeven," as `T10YIE`. Note the identity: **nominal `DGS10` ≈ real `DFII10` + breakeven
> `T10YIE`.**

Hold onto this. In M2 you'll see that *rising real rates are a structural headwind for gold* —
that statement is meaningless unless you already separate real from nominal.

### A.3 Reading the data honestly — four traps

The numbers lie to you in predictable ways. Professionals are paranoid about these:

1. **Revisions.** Most series are estimates that get revised — sometimes a lot. GDP has three
   estimates (advance → second → third), and payrolls get revised for months. A "strong" first
   print can become a "weak" final number. For honest backtests you need **vintage data** (what
   was actually *known* on a date) — that's why `fredapi` matters. Don't build a trading rule on
   numbers nobody had in real time (this is *look-ahead bias*).
2. **Lags.** GDP describes a quarter that *already ended*. By the time you read it, you're driving
   by the rear-view mirror. This is exactly why the yield curve (Part B) and weekly claims are
   prized — they're more forward-looking.
3. **Frequency & annualization.** US GDP is reported as a *quarter-over-quarter annualized rate* —
   a 0.5% quarterly gain is reported as ~2.0% ("if this pace continued for a year"). Inflation is
   often quoted both **YoY** (vs. 12 months ago, smooth but laggy) and **MoM annualized** (fast
   but noisy). They can tell opposite stories at turning points — know which you're looking at.
4. **Seasonal adjustment.** Retail sales spike every December; SA strips the predictable seasonal
   pattern so you see the *underlying* trend. Almost all headline series are SA. Don't compare an
   SA series to a non-SA one.

> **The discipline:** every time you cite a number, silently tag it — *nominal or real? which
> vintage? what frequency? leading or lagging?* This habit is 80% of what separates someone who
> "follows the economy" from someone who can actually forecast it.

---

## Part B — The Yield Curve: the market's master signal

If you learn one object cold in this entire program, make it this one. The yield curve is the
spine of cross-asset macro for two reasons: (1) **every asset is priced relative to the risk-free
Treasury curve**, and (2) **the curve is the single best recession predictor we have.**

### B.1 What a yield is, and what the curve is

A **Treasury yield** is the annualized return you earn holding a US government bond to maturity.
Because the US government prints its own currency, Treasuries are treated as the **risk-free**
benchmark — the floor that every riskier asset must beat.

The **yield curve** plots yield against maturity: 3-month, 2-year, 5-year, 10-year, 30-year. Its
*shape* encodes the market's collective forecast of growth, inflation, and Fed policy.

Why does shape matter? A long-term yield is, roughly, the **average of expected future short-term
rates** (plus a "term premium" for tying up money). So:

> The 10-year yield ≈ average of what the market expects the overnight rate to be over the next 10
> years, + a term premium.

That single idea unlocks everything below.

### B.2 The four shapes

| Shape | Looks like | What the market is saying |
|---|---|---|
| **Normal (upward)** | short < long | Healthy expansion: growth and some inflation ahead, so future short rates ≥ current. The default. |
| **Steep** | big gap, short ≪ long | Early-cycle / reflation: Fed is easy *now*, growth & inflation expected to accelerate. Often follows a recession as the Fed cuts hard. |
| **Flat** | short ≈ long | Transition / late-cycle: market unsure; Fed near the end of a hiking or cutting path. |
| **Inverted (downward)** | short > long | **Warning.** Market expects the Fed to *cut* sharply in the future — which it only does when it expects the economy to weaken. |

### B.3 Term spreads — the curve in one number

To track the curve over time you compress it to a **term spread** = long yield − short yield. Two
canonical versions, both on FRED:

- **`T10Y2Y` = 10-year − 2-year.** The most-watched. The 2-year captures near-term Fed
  expectations; the 10-year captures medium-term growth/inflation. Daily since 1976.
- **`T10Y3M` = 10-year − 3-month.** Academics and the Fed prefer this one; its recession-predictive
  power is strongest at roughly a **one-year (4-quarter) horizon.**

**Inversion** = spread goes *negative* (short yield above long yield).

> **Worked example.** On a given day: 3-month bill = 5.4%, 2-year = 4.9%, 10-year = 4.3%.
> - `T10Y2Y` = 4.3 − 4.9 = **−0.6%** → inverted.
> - `T10Y3M` = 4.3 − 5.4 = **−1.1%** → deeply inverted.
> Reading: the market expects the overnight rate (now ~5.4%) to be *much lower* on average over
> the next decade — i.e., it's pricing significant Fed cuts, which the Fed delivers when it sees
> the economy slowing. Both signals are flashing.

### B.4 Why inversion predicts recessions (the mechanism)

This isn't astrology — there's a causal chain:

1. The Fed fights inflation by raising the **short** rate (front end of the curve goes up).
2. If markets believe those high rates will **slow the economy**, they expect the Fed to *cut*
   later → expected future short rates fall → the **long** rate stays down or falls.
3. Short up + long down = **inversion**. The curve is literally the market saying *"current policy
   is tight enough to cause a downturn that will force cuts."*
4. Separately, an inverted curve **squeezes banks**: they borrow short and lend long, so when
   short rates exceed long rates, lending becomes unprofitable, credit tightens, and the slowdown
   becomes self-fulfilling. This is part of *monetary transmission* — you'll go deeper in M4.

The track record is genuinely striking: **the `T10Y2Y` spread has inverted before every US
recession since the 1950s, with essentially one false signal (mid-1960s).** That's why this one
indicator earns its own module slot.

### B.5 The caveats that keep you honest

The curve is the best single signal, *not* a crystal ball:

- **Long and variable lead time.** Inversion has preceded recessions by anywhere from ~6 to ~24
  months. It tells you a recession is *likely coming*, not *when*. Markets can keep rising for a
  year-plus after inversion.
- **The un-inversion often matters more.** Recessions frequently start *after* the curve
  re-steepens back to positive — as the Fed begins actually cutting. So "it un-inverted, we're
  safe" is often exactly backwards.
- **Term premium distortion.** The "average of expected short rates" story ignores the term
  premium, which moves for reasons unrelated to growth (QE, foreign demand for Treasuries). A low
  term premium can make the curve invert more easily, muddying the signal.
- **One signal, not the whole dashboard.** Confirm it against the rest of your gauges (claims,
  spreads, PMIs). Never trade a single indicator.

---

## The M1 cheat-sheet

| Concept | The one-liner to remember |
|---|---|
| Real vs. nominal | Real = nominal − inflation. *Always ask which one.* |
| Real rate | Nominal yield − expected inflation; `DGS10 ≈ DFII10 + T10YIE`. |
| Fed's inflation gauge | **Core PCE** (`PCEPILFE`), target ~2%. |
| Fastest labor read | Weekly initial claims (`ICSA`). |
| Yield curve | Long yield ≈ avg expected future short rates + term premium. |
| Term spread | `T10Y2Y` (most-watched), `T10Y3M` (Fed's favorite, ~1yr horizon). |
| Inversion | Short > long → market pricing future Fed cuts → recession warning. |
| Lead time | 6–24 months; recession often starts *after* re-steepening. |

---

## Do this now

1. **Read** the [case study](case-study.md) — the 2022–23 hiking cycle and the deepest curve
   inversion in 40 years — to see every concept above play out in real time.
2. **Apply** the [current-markets prompts](current-markets.md) to *today's* curve.
3. **Run** [`notebook.ipynb`](notebook.ipynb). When it produces your macro dashboard and a
   yield-curve chart with recession shading, mark M1 ✅ in [`PROGRESS.md`](../../PROGRESS.md).

**Then → [M2 · The Cross-Asset Web](../M2-cross-asset-web/),** where the risk-free curve you just
learned becomes the anchor that everything else — the dollar, gold, equities, credit — is priced
against.
