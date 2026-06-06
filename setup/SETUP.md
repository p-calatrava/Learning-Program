# Setup (~10 minutes)

You need Python, a few libraries, and a free FRED API key. That's it.

## 1. Python environment

Use Python 3.10+. From the repo root:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r setup/requirements.txt
```

## 2. FRED data — no key needed

FRED (Federal Reserve Economic Data) is the St. Louis Fed's free repository of 800,000+ economic
time series. It's the data backbone of this whole program.

The notebooks pull FRED series **straight from its public CSV endpoint** with plain pandas — no
API key, no extra library. (We deliberately avoid `pandas-datareader`, which currently breaks on
import against pandas 2.x.) Nothing to set up here.

> **Optional upgrade:** later modules' backtests benefit from *vintage* data (what was actually
> known on a given date, before revisions). For that, get a free key and install `fredapi`:
> 1. Account: <https://fred.stlouisfed.org/>
> 2. Key: <https://fredservices.stlouisfed.org/webservices/registration/api-key-request>
> 3. `export FRED_API_KEY="your_key_here"` and `pip install fredapi`
>
> You don't need this for M1.

## 3. Run a notebook

```bash
jupyter lab        # or: jupyter notebook, or open the .ipynb in VS Code / Cursor
```

Open `modules/M1-foundations/notebook.ipynb` and run all cells. If you see a macro dashboard and
a yield-curve chart, you're set.

## 4. Market data (no key needed)

Equity/ETF/commodity/FX prices come from `yfinance` (Yahoo Finance), which needs no key. Tickers
you'll use a lot: `SPY` (equities), `TLT` (long Treasuries), `GLD` (gold), `UUP` (US dollar),
`HYG`/`LQD` (credit), `^GSPC`, `DX-Y.NYB` (dollar index), `GC=F` (gold futures), `CL=F` (crude).

---

### A note on the "minimal coding" philosophy

You asked to keep coding light — AI handles most of it now. So: **let it.** When a notebook needs
a tweak or a new chart, describe what you want and let your AI assistant write the cell. Your job
is to *read the output and connect it to the lesson*, not to fight with pandas. The notebooks are
checkpoints, not coding exercises.
