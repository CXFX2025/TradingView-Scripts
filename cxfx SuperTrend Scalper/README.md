# cxfx Supertrend Scalper

A Pine Script™ v6 trend-following and scalping indicator for TradingView that plots a 6-layer **T3 Moving Average gradient ribbon** with customizable smoothing (**Kaufman / AMA / T3**), extensive price source options (including standard and smoothed Heikin-Ashi), bar coloring, and crossover Buy/Sell signals with alerts.

![cxfx Supertrend Scalper](./SuperTrend_Scalper.PNG)

## Features

- **6-Layer T3 Gradient Ribbon:** Computes and plots all 6 internal T3 EMA stages (`Level 0` through `Level 5`) with stepped transparency fills to clearly visualize trend strength, expansion, and consolidation (turns gray during pullback/neutral alignment).
- **Flexible Source Selection:** Supports **26 price sources**, including standard OHLC, Median/Typical/Weighted/Average, Trend Biased, Heikin-Ashi (`HA`), and smoothed Heikin-Ashi Better (`HAB`).
- **Configurable Smoothing Engine:** Choose between **Kaufman**, **AMA**, or **T3** smoothing for HAB calculations, plus toggle between **T3 New** and **T3 Original** formulas.
- **Scalping Signals & Alerts:** Plots `Buy` and `Sell` triangle markers on `Level 0` / `Level 5` crossovers and crossunders, with built-in `alertcondition()` alerts for both Long and Short setups.
- **Customizable Styling:** Full control over uptrend/downtrend ribbon colors, line and fill transparency, optional chart bar coloring, and visibility toggles.

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`cxfx-supertrend-scalper.pine`](https://github.com/knysnafx/TradingView-Scripts/blob/main/cxfx%20SuperTrend%20Scalper/cxfx-supertrend-scalper.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and name it `cxfx Supertrend Scalper`.
6. Click **Add to chart**.

## Configuration Options

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Source Settings** | Heikin-Ashi Better Calculation Type | `Kaufman` | Choose `AMA`, `T3`, or `Kaufman` smoothing for HAB sources. |
| | Source | `Close` | Select from 26 price sources (Standard, Trend Biased, HA, or HAB). |
| **Smoothing Settings** | AMA Fast / Slow Length | `2` / `30` | Fast and slow lengths used when smoothing type is `AMA`. |
| | Kaufman Fast / Slow Length | `10` / `30` | Fast and slow lengths used when smoothing type is `Kaufman`. |
| **T3 Settings** | Period | `5` | Core T3 calculation period. |
| | Hot | `0.7` | T3 volume/smoothing factor (`0.0` – `1.0`). |
| | T3 Calculation Type | `T3 New` | Switch between `T3 Original` and `T3 New` alpha formulas. |
| **UI Settings** | Show T3 Trend | `true` | Toggle the ribbon, lines, and signals. |
| | Color Bars? | `false` | Color chart candles to match the ribbon trend state. |
| | Show Signals? | `true` | Display `Buy` / `Sell` crossover triangle markers. |
| | Uptrend / Downtrend Ribbon Color | Cyan / Magenta | Customize bullish and bearish ribbon colors. |
| | Ribbon Base / Line Transparency | `50` / `50` | Adjust fill and line opacity (`0` = opaque, `100` = invisible). |

## Alerts Setup

Two built-in alert conditions are available under TradingView's **Add Alert** menu:
- **Long:** Triggers when `Level 0` crosses above `Level 5`.
- **Short:** Triggers when `Level 0` crosses below `Level 5`.

## Notes

- Built for **Pine Script™ v6**.
- If you upload a screenshot under a different filename, update the image line at the top of this README (keeping URL encoding like `%20` for spaces if needed) to match its exact name and capitalization.

## License

This Pine Script™ code is subject to the terms of the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/).


Credits to the Original Creator of the Script, as I have added a few small tweaks. found the script online, but cant seem to source the exact location again. 
