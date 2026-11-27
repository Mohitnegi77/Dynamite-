# INSTITUTIONAL EDGE PRO

TradingView multi-market technical-analysis indicator, Pine Script v6.

## Contents

- `INSTITUTIONAL_EDGE_PRO.pine` — indicator source.

## Install in TradingView

1. Open TradingView and a chart.
2. Open **Pine Editor**.
3. Choose **New indicator**.
4. Paste the complete contents of `INSTITUTIONAL_EDGE_PRO.pine`.
5. Save as `INSTITUTIONAL EDGE PRO` and select **Add to chart**.
6. Configure the trading mode and inputs in the indicator settings.

## Modes

- **Aggressive** — faster EMA/early triggers; higher noise and risk.
- **Balanced** — trend, momentum, structure and score filters.
- **Institutional** — stricter confluence conditions. “Institutional” describes a technical rule set, not verified institutional orders.

## Important limitations

This script uses chart OHLCV-derived proxies. It cannot identify actual institutional orders, stop placements, or trader positions. It does not directly retrieve a complete options chain or reliably provide option Greeks, strike-wise OI, or bid/ask order flow. Do not infer these values when unavailable.

The current file is an indicator, not a `strategy()` backtesting script. TradingView strategy testing requires a separate Pine strategy implementation. Trade plans use the signal bar's confirmed close as the reference entry and are not broker execution instructions.

## Validation status

The source was reviewed and a Pine v6 API issue in the previous file was corrected: OBV is referenced as `ta.obv` (a built-in series), not called as `ta.obv(close, volume)`. This project has **not** been compiled in TradingView's proprietary Pine Editor in this environment. Please compile it there and report the exact error text/line if any remain.

## Risk notice

Technical confluence scores are not win probabilities. Backtest results, if developed separately, are historical simulations and do not guarantee future performance. Test on paper before live use.
