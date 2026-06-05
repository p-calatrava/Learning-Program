# M1 Case Study — The 2022–23 Hiking Cycle & the Great Inversion

The best classroom for M1 is recent history: the most aggressive Fed tightening in 40 years and
the deepest yield-curve inversion since the early 1980s. Every concept from the module is here.

## The setup (2021)

Post-COVID, inflation took off. CPI went from ~1.4% (Jan 2021) to **9.1% YoY by June 2022** — a
40-year high. Crucially, watch the *gauges*: Core PCE (the Fed's preferred measure) also blew past
its 2% target. The Fed initially called it "transitory," then capitulated.

> **M1 concept in action — frequency matters.** Through late 2021, *YoY* CPI looked alarming but
> some *MoM annualized* prints were already cooling and re-accelerating. Watchers who only saw the
> smooth YoY line were slow; those reading the noisier monthly pace saw the turn earlier — in both
> directions.

## The tightening (2022–23)

The Fed hiked the funds rate from **~0% to ~5.25–5.5%** in about 18 months — including four
straight 75bp moves, historically enormous. The **front end** of the curve (2yr, 3mo) shot up to
track expected policy.

But the **long end** (10yr) rose far less, because the market believed those high rates would
eventually break growth and force cuts. Short up a lot + long up a little =

> **`T10Y2Y` inverted in July 2022** and reached roughly **−1.0% to −1.1%** by mid-2023 — the
> deepest inversion since 1981. `T10Y3M` inverted even more deeply.

This is *exactly* the mechanism from §B.4: the curve was the market saying "policy is now tight
enough to cause a downturn that will force cuts."

## What the curve got right — and the lesson in its caveats

Here's the part that makes you a better forecaster:

- The inversion **correctly flagged** that the economy was under serious monetary pressure, and
  it preceded a real growth slowdown and a regional-banking scare (SVB, March 2023 — a direct
  symptom of the "borrow short, lend long" squeeze in §B.4).
- **But** the widely-forecast 2023 recession *did not arrive on schedule.* Growth stayed
  resilient. This is §B.5 in the flesh: **inversion signals risk, not timing.** Anyone who shorted
  stocks the day the curve inverted (July 2022) sat through a strong 2023–24 equity rally.

The honest takeaway isn't "the curve was wrong." It's "the curve told you the *risk* was elevated
and the *cost of money* was punishing — and you size your views accordingly, while watching the
rest of the dashboard for confirmation that never fully came."

## Trace it yourself

In the notebook, plot `T10Y2Y` from 2021 to today with `USREC` shading. Pin the dates:
- The 2022 inversion onset.
- The mid-2023 trough (~−1%).
- The 2024 re-steepening back toward zero — and ask the §B.5 question: *does un-inversion mean
  safety, or is it the part of the cycle to watch most closely?*

## Questions to lock it in

1. Why did the 10-year rise so much less than the 2-year during 2022? (Answer in terms of "average
   of expected future short rates.")
2. The SVB failure is a textbook illustration of which transmission mechanism from §B.4?
3. If you'd treated the July 2022 inversion as a "sell stocks now" signal, what would §B.5 have
   warned you about?
