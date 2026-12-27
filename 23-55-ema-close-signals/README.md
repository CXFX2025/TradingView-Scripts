# 23 & 55 EMA Close Signals

A clean, non-repainting Pine Script™ v6 indicator for TradingView that plots the **23 EMA** and **55 EMA**, marks **confirmed closed-bar** crossovers with `BUY` / `SELL` signals, and optionally requires the candle to close beyond both moving averages for added confirmation.

![23 & 55 EMA Close Signals](./23-55%20EMA%20Crossover.PNG)

## Features

- **Dual EMA Crossover Engine:** Plots the customizable fast (`23 EMA`, cyan) and slow (`55 EMA`, orange) exponential moving averages.
- **Close Confirmation Filter:** Optional toggle requiring price to close strictly above both EMAs for a `BUY` signal and strictly below both EMAs for a `SELL` signal.
- **Non-Repainting Closed-Bar Logic:** Evaluates crossovers at global scope (avoiding Pine Script™ v6 lazy-evaluation issues) and fires signals strictly on `barstate.isconfirmed`.
- **Chart Markers:** Plots clean green upward triangles (`BUY`) below the bar and red downward triangles (`SELL`) above the bar.
- **Dual Alerts:** Provides both static `alertcondition()` alerts and dynamic `alert()` calls triggered once per bar close.

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`cxfx-23-55-ema-close-signals.pine`](./cxfx-23-55-ema-close-signals.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and name it `23 & 55 EMA Close Signals`.
6. Click **Add to chart**.

## Configuration Options

| Setting | Default | Description |
| :--- | :--- | :--- |
| **Fast EMA Length** | `23` | Lookback period for the fast exponential moving average (min `1`). |
| **Slow EMA Length** | `55` | Lookback period for the slow exponential moving average (min `1`). |
| **Require Close Beyond Both EMAs** | `true` | `true` requires the candle close to be above both EMAs (Buy) or below both (Sell). |

## Alerts Setup

You can configure alerts in two ways on **closed bars only**:
1. **Standard Alert Conditions:** Select `23/55 EMA Buy (Close)` or `23/55 EMA Sell (Close)` in TradingView's **Create Alert** dialog.
2. **Dynamic Alerts:** Select **Any alert() function call** under the indicator to receive messages like:
   ```text
   BUY EURUSD (15) at close 1.08450
   ```

## Notes

- Built for **Pine Script™ v6**.
- If you upload a screenshot under a different filename, update the image line at the top of this README to match its exact name and capitalization.

## License

Feel free to use, modify, and share with attribution.
