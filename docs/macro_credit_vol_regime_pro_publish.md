# TradingView Publish Pack

**Macro Credit & Volatility Regime Engine**  
File: `indicators/macro_credit_vol_regime_pro.pine`  
Short title: `Macro Regime`

Copy the fenced description block only. Paste that text into TradingView’s description field. Leave the surrounding headings, chart setup, release notes, and checklist out of the paste.

---

## Publish Fields

| Field | Value |
| --- | --- |
| **Title** | Macro Credit & Volatility Regime Engine |
| **Visibility** | Open-source |
| **Categories** | Fundamental Analysis, Volatility, Oscillators |
| **Tags** | `macro`, `regime`, `credit-spreads`, `vix`, `volatility`, `drawdown`, `risk-on`, `risk-off`, `spx`, `etf` |

---

## TradingView Publication Description

Click Copy on the block below, then paste into the TradingView description box. Headings use TradingView bold tags so they render after paste.

```text
Macro Credit & Volatility Regime Engine is a lower-pane regime tool for daily and weekly equity and ETF charts. It compresses four independent macro-market pillars into one 0–100 Risk-On Regime Score, then classifies that score into three exposure states. The score is a reading of current conditions. It is not a forecast and not an order ticket.

The engine is built for charts such as SPX, SPY, QQQ, VT, and other broad equity indices. The fourth pillar uses the chart symbol’s own volatility-adjusted trend, so the same macro backdrop can read differently on a strong tape than on a weak one.

█ [b]FOUR PILLARS[/b]

Each pillar is scaled so that 100 is the most risk-on reading and 0 is the most stressed reading. Default weights are 35 / 25 / 20 / 20. If you change the weights, the script renormalizes them so they still sum to 100%. A missing pillar is dropped and the remaining weights are renormalized for that bar.

[b]1. Credit stress (35%)[/b]
US high-yield option-adjusted spread, level and 20-day change, from the published FRED high-yield OAS series. Because that series can print with a lag, the pillar also reads live credit appetite from the high-yield ETF versus the 7–10 year Treasury ETF. If the OAS series is not yet available, the credit pillar falls back to that market ratio alone.

[b]2. Volatility term structure (25%)[/b]
VIX divided by VIX 3-month. Contango below 0.92 is treated as calm, 0.92 to 1.00 as flattening / caution, and 1.00 or higher as backwardation and acute hedging stress. A smaller share of the pillar also reflects the VIX level versus its own recent history.

[b]3. Real rates and curve pressure (20%)[/b]
20-day momentum in the 10-year TIPS real yield, plus the 10-year minus 2-year Treasury slope and the 20-day change in that slope. Rising real yields and a flattening or inverted curve pull the pillar lower.

[b]4. Defensive rotation and asset trend (20%)[/b]
20-day relative momentum of consumer discretionary versus consumer staples, blended with the chart symbol’s volatility-adjusted 20-day return and its position versus a 50-day average.

Most level and momentum inputs are converted with a rolling percentile rank (default 252 daily bars) so the score adapts as the historical range of each series changes. The VIX term-structure map uses the fixed 0.92 / 1.00 breakpoints above. The curve-level map is a simple linear scale around a flat 2s10s slope.

The blended composite is then passed through a light EMA (default length 5). Regime classification, labels, and the panel score use that smoothed series. The raw composite remains available in the data window.

█ [b]REGIME STATES[/b]

Default thresholds:

• Risk-On: enter when the smoothed score is at or above 60. Stay Risk-On until the score closes below 52. Suggested equity exposure 100%.
• Defensive: the band between the Risk-On exit and the Risk-Off threshold. Suggested equity exposure 50%.
• Risk-Off: score below 35. Leave Risk-Off only after the score clears 35 by the Risk-Off hysteresis band (default 3 points). Suggested equity exposure 0%.

Confirmation bars (default 2) require a candidate state to persist on consecutive confirmed bars before the regime actually changes. The enter / exit levels, Risk-Off threshold, hysteresis band, EMA length, and confirmation count are inputs.

When a transition is waiting on confirmation, the panel header shows the current regime plus the pending state and count, for example DEFENSIVE · → ON 1/2.

State-change pills use compact labels (ON, DEF, OFF) and print only on confirmed regime changes. A minimum spacing input (default 12 bars) keeps consecutive pills from overlapping. Every confirmed change still prints a small marker, even when the pill is skipped for spacing.

█ [b]DRAWDOWN SHIELD[/b]

On confirmed daily or weekly bars of the chart symbol, the panel compares:

• Buy-and-hold maximum drawdown
• Regime-filtered maximum drawdown, using the prior bar’s suggested exposure (100% / 50% / 0%)
• Total return of both paths
• Share of bars spent in each regime

The filtered path holds cash at a 0% yield when exposure is reduced. No financing, tax, or transaction-cost model is applied. Figures are computed from the loaded chart history after the metrics start date; nothing is hardcoded. The comparison is a historical illustration of how the regime filter would have scaled exposure on that symbol, not a performance claim.

█ [b]DATA NOTES[/b]

Default feeds, all replaceable in the inputs:

• US high-yield OAS
• High-yield credit ETF and 7–10 year Treasury ETF
• VIX and VIX 3-month
• 10-year TIPS real yield
• US 10-year and 2-year yields
• Consumer discretionary and consumer staples sector ETFs

FRED series publish on their own calendar and can lag the live tape by a session or more. The HYG / IEF cross-check is there so a stale OAS print does not freeze the credit pillar. Early bars, before a FRED series exists, resolve to empty values and are skipped. The script does not stop with a runtime error when a feed is missing.

Every external request uses non-repainting daily data. On timeframes below daily, realtime bars use the last confirmed daily value. Regime changes, labels, and alerts wait for a confirmed bar.

Designed for the daily chart. Weekly charts are supported: pillar features stay on daily data, and the drawdown shield uses confirmed weekly closes. Other timeframes keep the pane visible and show a warning banner instead of stopping the script. Regime labels and alerts stay off until the chart is daily or weekly.

█ [b]HOW TO READ THE PANE[/b]

The line is the smoothed composite score. Dashed lines mark the Risk-On enter level and the Risk-Off threshold. A dotted line marks the Risk-On exit level. Optional bands and a light background tint follow the active regime. The panel defaults to the bottom-right corner in Compact mode: regime, score, four pillars, suggested exposure, and one combined line for max drawdown, return, and time spent in each state. Full mode restores the separate drawdown-shield rows. Panel position and HUD mode are inputs.

Alerts are available for Risk-On, Defensive, Risk-Off, VIX backwardation, and credit-pillar stress. All alerts require a confirmed daily or weekly bar.

█ [b]LIMITS[/b]

This is an analytical overlay. It does not place orders. Credit, volatility, and rates can stay stressed or calm for longer than a rules-based filter expects. Percentile ranks depend on the lookback you choose. Drawdown-shield results change with the chart symbol, the loaded history, and the metrics start date. Past regime behavior is not a guide to future results.

Analysis and education only. Not financial, investment, or tax advice.
```

---

## Recommended Flagship Chart Setup

Use this layout for the publication screenshot.

| Item | Setting |
| --- | --- |
| Symbol | `SP:SPX` (S&P 500 cash index). `AMEX:SPY` is an acceptable substitute if the cash index is unavailable. |
| Timeframe | 1D |
| Date range | About 2018-01-01 through the latest confirmed daily bar, so 2020 and 2022 both appear on the pane. |
| Chart type | Candles |
| Theme | Dark chart, indicator Color theme = Dark |
| Indicator pane | Lower pane, roughly 35–40% of the window height so the 0–100 score, threshold lines, and the panel are readable. |
| Panel | Default bottom-right, HUD Mode = Compact, Show info panel on |
| Bands / tint / labels | On |
| Weights and thresholds | Defaults (35 / 25 / 20 / 20, EMA 5, Risk-On enter 60, Risk-On exit 52, Risk-Off 35, Risk-Off hysteresis 3, confirmation 2, badge spacing 12) |
| Metrics start | Default 2008-01-01, or the first bar where the composite is available |

Screenshot checklist:

- Price chart visible above the pane, with at least one Risk-Off episode in view.
- Composite score, Risk-On enter / exit lines, Risk-Off threshold, and one or more compact regime-change pills visible.
- Panel on the bottom right in Compact mode, showing regime, score, all four pillars, suggested exposure, and the combined drawdown / return / time-in-state line. The panel should clear the top-left pane title and the bottom-left TradingView mark.
- No other indicators on the chart.
- No account-identifying drawings or watchlist panels in the crop.

Optional second shot: same symbol on 1W, to show the weekly note in the panel footer.

---

## Release Notes

**v1.0 — first publication**

- First non-crypto flagship in this suite: macro credit, volatility term structure, real rates / curve, and defensive rotation.
- Composite 0–100 Risk-On Regime Score with configurable, auto-normalized pillar weights and a default EMA length of 5.
- Ten default external feeds, all replaceable from the inputs.
- Risk-On / Defensive / Risk-Off classification with asymmetric Risk-On hysteresis (enter 60, exit 52), a Risk-Off hysteresis band, and confirmation bars.
- Suggested equity exposure 100% / 50% / 0%.
- Live buy-and-hold vs regime-filtered max drawdown, return, and regime time-share on the chart symbol.
- Dark / Light Pro-HUD, default Compact mode at bottom right, pending-confirmation cue in the header, compact ON / DEF / OFF pills, and confirmed-bar transition markers.
- Alerts: Risk-On, Defensive, Risk-Off, VIX Backwardation, Credit Stress.
- Non-repainting daily requests, confirmed-bar signals, and a warning banner on unsupported timeframes.

---

## Pre-Publish Checklist

- [ ] Paste `indicators/macro_credit_vol_regime_pro.pine` into the Pine Editor and confirm it compiles on Pine Script v6 with no errors and no warnings.
- [ ] Add the script to `SP:SPX`, 1D, Dark theme. Confirm the pane, threshold lines, and panel render.
- [ ] Confirm the panel shows all four pillars, suggested exposure, and both max-drawdown figures after the score has warmed up.
- [ ] Switch to 1W and confirm the weekly footer note and that the script still runs.
- [ ] Switch to 60 or 15 and confirm the warning banner appears and the script does not stop.
- [ ] Confirm compact ON / DEF / OFF pills appear only on confirmed regime changes, with a marker on every change and no overlapping pills.
- [ ] Confirm the default panel sits bottom-right in Compact mode, clears the pane title, and keeps a ● status dot in the header for every regime.
- [ ] If a transition is pending, confirm the header shows the current regime and the confirmation count.
- [ ] Create each of the five alert conditions on a daily chart and confirm they are selectable.
- [ ] Toggle Light theme and confirm panel contrast.
- [ ] Change one pillar weight and confirm the score still prints (weights renormalize).
- [ ] Publication title matches the Publish Fields table.
- [ ] Publication description is the fenced TradingView Publication Description block, with no links, ads, or promotional lines.
- [ ] Screenshot follows the flagship chart setup.
- [ ] Visibility, categories, and tags match the Publish Fields table. No performance promises.
- [ ] After publication, add the live script URL to the repository README table.
