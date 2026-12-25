# TradingView Indicators (`bweinerth`)

Open-source, **non-repainting Pine Script v6** indicators built for systematic medium- to long-term investors across equities, ETFs, macro, and crypto.

**TradingView Profile:** [tradingview.com/u/bweinerth](https://www.tradingview.com/u/bweinerth/)

## Indicators

| Indicator | File | Focus | Live on TradingView |
| --- | --- | --- | --- |
| **BTC Regime & Drawdown Hedge (SMA + Stretch)** | `indicators/btc_hedge_public_indicator.pine` | Daily regime filter (50D SMA), +20% stretch trim, and optional realized-volatility brake (`100%` / `50%` / `0%` net exposure states) | [View Script](https://www.tradingview.com/script/mYyxm04t-BTC-Regime-Drawdown-Hedge-SMA-Stretch/) |
| **DOGE MVRV Z-Score** | `indicators/doge_mvrv_zscore_pro.pine` | Long-term on-chain valuation oscillator comparing free-float market cap vs. realized cap (`COINMETRICS`) with dynamic value & overheated zones | [View Script](https://www.tradingview.com/script/q6YeWqQx-DOGE-MVRV-Z-Score/) |
| **USDT: Market Cap Change** | `indicators/usdt_mcap_change_pro.pine` | Stablecoin liquidity flow tracker (`USDT`, `USDC`, `DAI` via `GLASSNODE`) showing rolling net issuance/redemption momentum | [View Script](https://www.tradingview.com/script/8jrtaBtj-USDT-Market-cap-change/) |
| **Macro Credit & Volatility Regime Engine** | `indicators/macro_credit_vol_regime_pro.pine` | Daily/weekly 0–100 risk-on regime score from HY credit, VIX term structure, real rates/curve, and defensive rotation, with EMA smoothing, Risk-On / Defensive / Risk-Off exposure states, and a live drawdown-shield comparison | [View Script](https://www.tradingview.com/script/quKY8ujQ-Macro-Credit-Volatility-Regime-Engine/) |

## Design Standards
- **Strict Non-Repainting:** All higher-timeframe and external series requests use `barmerge.lookahead_off`, intraday live-bar guards, and `barstate.isconfirmed` for signals and alerts.
- **Pine Script v6:** Clean, warning-free v6 implementations with Dark/Light Pro-HUD tables and configurable alert conditions.

## Usage
1. Open any `.pine` file in this repository and copy its contents.
2. In TradingView, open **Pine Editor** → paste the code → click **Add to chart** (or open the live script directly from the table above).

## License
Released under the [Mozilla Public License 2.0 (MPL-2.0)](./LICENSE), the standard open-source license for TradingView Pine Script publications.

## Disclaimer
All scripts in this repository are analytical and educational tools only — not financial, investment, or tax advice.
