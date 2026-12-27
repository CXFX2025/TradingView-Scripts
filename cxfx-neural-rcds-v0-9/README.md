# cxfx Neural RCDS v0.9

A Pine Script™ v6 hybrid momentum and neural-confluence indicator for TradingView that pairs the **RCDS oscillator engine** with a **tanh neural network** fed by macro drivers (`DXY`, `VIX`, `US10Y`), **NY Midnight Open** deviation, **1H RCDS**, and rolling Pearson correlation weights—complete with a Fibonacci-smoothed overlay ribbon, alternating signal gate, floating action widget, and multi-timeframe dashboard.

![cxfx Neural RCDS v0.9](./Neural_RCDS_v0.9.PNG)

## Features

- **RCDS Engine + Risk Profiles:** Calculates RSI equilibrium distance, amplified RSI-to-SMA momentum, and Bollinger Band extreme adjustments with selectable thresholds:
  - **High Risk:** `±5.0`
  - **Medium Risk (default):** `±8.5`
  - **Low Risk:** `±10.0`
  - **Perfect:** `±12.5`
- **Hybrid Neural Network & Macro Drivers:** Standardizes 7 z-scored features (`RCDS`, `DXY` ROC, `VIX`, `US10Y` ROC, daily open ATR deviation, 20-bar range midpoint proximity, and `1H RCDS`), weights them dynamically via 30-bar Pearson correlation, and propagates through a `tanh` hidden layer to output a `-1.0` to `+1.0` score.
- **NN Directional Cloud & Anchor:** Plots a 5-line Fibonacci-EMA ribbon (`3, 5, 8, 13, 21`) shifted by `ATR * nn_output * 1.5` alongside the daily open anchor line.
- **Dual-Tier Signals & Alternating Gate:** Enforces a `master_gate` state machine so signals alternate between long and short, separating **NN BUY / NN SELL** confluence signals from standalone **RCDS BUY / RCDS SELL** labels.
- **Dual Dashboards & Alerts:** Displays a top-right floating confluence gate (`BUY NOW` / `SELL NOW` / `WAIT`), a bottom-right 7-timeframe table (`1m` to `1D`) with RCDS, RSI, status, and OB/OS bias, plus 4 `alertcondition()` hooks.

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`cxfx-neural-rcds-v0-9.pine`](./cxfx-neural-rcds-v0-9.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and name it `cxfx Neural RCDS v0.9`.
6. Click **Add to chart**.

## Configuration Options

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **RCDS Oscillator Engine** | Risk Profile | `Medium Risk (8.5)` | Sets symmetric RCDS trigger threshold (`5.0`, `8.5`, `10.0`, or `12.5`). |
| | RSI / SMA / BB Settings | `14` / `5` / `20` (`2.0`) | Core RSI, smoothing SMA, and Bollinger Band parameters. |
| **Neural Network & Macro Drivers** | Show NN Directional Ribbon & Cloud | `true` | Toggle the 5-line Fibonacci cloud and fill. |
| | Show NY Midnight Open Anchor | `true` | Toggle the daily open reference plot. |
| | Session Timezone | `SAST (UTC+2)` | Timezone selector (`SAST (UTC+2)` or `NY (UTC-5)`). |
| | DXY / VIX / US10Y Symbols | `TVC:DXY` / `CBOE:VIX` / `TVC:US10Y` | External macro symbols used for feature extraction. |
| **Higher Timeframe RSI Bias** | Higher Timeframe (HTF) | `D` | Reference timeframe for RSI overbought/oversold bias. |
| | Overbought / Oversold (%) | `80.0` / `20.0` | Thresholds for `OB` and `OS` bias badges. |
| **Multi-Timeframe Dashboard** | Show Multi-Timeframe Dashboard | `true` | Toggle the top-right widget and bottom-right MTF table. |
| | Dashboard Text Size | `Small` | `Tiny`, `Small`, or `Normal`. |

## Alerts Setup

Four built-in `alertcondition()` hooks are available in TradingView's **Create Alert** dialog:
- **NN Buy Signal**
- **NN Sell Signal**
- **RCDS Buy Signal**
- **RCDS Sell Signal**

## Notes

- Built for **Pine Script™ v6** (`overlay = true`, short title `NNRCDS_0.9`).
- Signals evaluate intrabar (`ta.crossover` / `ta.crossunder`) with a strict alternating gate—verify behavior on your target symbol and timeframe before live execution.
- If you upload a screenshot under a different filename, update the image line at the top of this README to match its exact name and capitalization.

## License

This Pine Script™ code is subject to the terms of the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/). © shamleytitus.
