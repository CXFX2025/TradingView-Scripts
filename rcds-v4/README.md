# RCDS v4

A Pine Script™ v6 multi-timeframe momentum and confluence indicator for TradingView. **RCDS** combines RSI deviation from equilibrium, RSI-to-SMA momentum, and Bollinger Band extremes into a single normalized oscillator across **7 timeframes** (`1m` to `1D`), displaying a live dashboard and firing confirmed closed-bar Buy/Sell signals and alerts.

![RCDS v4](./RCDS_v4.PNG)

## Features

- **Core RCDS Engine:** Computes momentum from:
  - RSI distance from 50 (`RSI - 50`)
  - Amplified RSI-to-SMA spread (`(RSI - SMA) * 2`)
  - Bollinger Band extreme adjustment (`+10` when below lower band, `-10` when above upper band)
- **Preset Trigger Modes:** Switch between four confluence profiles that automatically adjust both the symmetric threshold and the required timeframe alignment:
  - **Pro:** `±3.5` across **2 TFs** (`5m`, `15m`)
  - **New:** `±5.5` across **3 TFs** (`5m`, `15m`, `30m`)
  - **Beginner:** `±8.5` across **4 TFs** (`1m`, `5m`, `15m`, `30m`)
  - **Manual:** Custom `±` threshold across **2 TFs** (`5m`, `15m`)
- **Non-Repainting Closed-Bar Signals:** Prints `BUY` / `SELL` chart labels (with trigger mode, timestamp, and price) only on confirmed bar closes when all required timeframes align freshly.
- **Multi-Timeframe Dashboard:** Live table in the bottom-right corner tracking `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, and `1D` with exact RCDS values, directional arrows (`▲` / `▼`), color-coded status (`Bull` / `Bear` / `Wait`), and a footer displaying the active trigger level and TF scope.
- **Dual Alert System:** Includes both static `alertcondition()` hooks and rich dynamic `alert()` messages with ticker, timeframe, level profile, aligned TF scope, price, and timestamp.

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`rcds-v4.pine`](./rcds-v4.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and name it `RCDS v4`.
6. Click **Add to chart**.

## Configuration Options

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **RCDS Settings** | Trigger Mode | `Pro` | Choose `Pro` (`±3.5`), `New` (`±5.5`), `Beginner` (`±8.5`), or `Manual`. |
| | Manual Threshold (+/-) | `3.5` | Symmetric Buy/Sell threshold used when Trigger Mode is `Manual`. |
| | RSI Length | `14` | Lookback period for the base RSI calculation. |
| | SMA Length (of RSI) | `5` | Moving average length applied to the RSI. |
| | BB Length (of RSI) | `20` | Bollinger Band length applied to the RSI. |
| | BB StdDev Multiplier | `2.0` | Standard deviation multiplier for the RSI Bollinger Bands. |
| **Alert Settings** | Enable Dynamic Alerts | `true` | Sends detailed `alert()` messages on confirmed bar closes. |
| **Display & Dashboard** | Show Multi-Timeframe Dashboard | `true` | Toggle the bottom-right MTF dashboard table. |
| | Dashboard Text Size | `Small` | `Tiny`, `Small`, or `Normal`. |

## Alerts Setup

You can configure alerts in two ways on **closed bars only**:
1. **Standard Alert Conditions:** Select `RCDS MTF Buy (Closed Bar)` or `RCDS MTF Sell (Closed Bar)` in TradingView's **Create Alert** dialog.
2. **Dynamic Alerts:** Select **Any alert() function call** under the indicator to receive detailed messages including the active level, TF scope, price, and time.

## Notes

- Built for **Pine Script™ v6** (`max_lines_count = 500`, `max_labels_count = 500`, `max_boxes_count = 100`).
- Uses 7 `request.security()` calls (`lookahead = barmerge.lookahead_off`) to fetch each dashboard timeframe cleanly.
- If you upload a screenshot under a different filename, update the image line at the top of this README to match its exact name and capitalization.

## License

This Pine Script™ code is subject to the terms of the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/). © shamleytitus.
