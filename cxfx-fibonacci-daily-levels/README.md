# cxfx Fibonacci & Daily Levels

A Pine Script™ v6 indicator for TradingView that combines an auto- or manually anchored **Fibonacci / OTE (Optimal Trade Entry) box**, **daily liquidity levels** (PDH, PDL, DH, DL, and 50% equilibrium), and **Fair Value Gap (FVG)** detection with opposite-polarity overlap significance zones.

[![cxfx Fibonacci & Daily Levels](./Fibonacci_Daily_Levels.PNG)](https://github.com/CXFX2025/TradingView-Scripts/blob/main/cxfx-fibonacci-daily-levels/cxfx%20Fibonacci%20%26%20Daily%20Levels.PNG)

## Features

- **Fibonacci & OTE Box:** Plots key retracement levels (`0`, `0.62`, `0.705`, `0.785`, `1`) with an optional shaded range box, dashed diagonal swing line, and highlighted **OTE zone** (`0.62 – 0.785`).
  - **Auto Swing Mode:** Dynamically anchors to the highest high and lowest low over a configurable lookback window.
  - **Manual Anchors Mode:** Pin custom high/low prices and bar span directly from inputs.
- **Daily Levels (SAST / NY):** Tracks **PDH**, **PDL**, **DH** (current day high), **DL** (current day low), and **50% DH-DL** midpoint in either `Africa/Johannesburg` (SAST) or `America/New_York` (NY), drawn right-to-left with clean price labels.
- **FVG & Overlap Significance Zones:**
  - Detects bullish and bearish Fair Value Gaps over a configurable lookback period (in days) and trims/mitigates them dynamically as price fills them.
  - Labels unmitigated FVGs with their exact High (`H`) and Low (`L`) boundaries.
  - Highlights **Overlap Significance Zones** where an unmitigated FVG overlaps a previously mitigated opposite-polarity FVG with clean void space in between.

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`cxfx-fibonacci-daily-levels.pine`](./cxfx-fibonacci-daily-levels.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and name it `cxfx Fibonacci & Daily Levels`.
6. Click **Add to chart**.

## Configuration Options

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Session Timezone** | Active Timezone | `SAST` | Switch daily resets between `SAST` (`Africa/Johannesburg`) and `NY` (`America/New_York`). |
| **Fibonacci & OTE Box** | Show Fib / OTE Box & Levels | `true` | Toggle the entire Fibonacci and OTE overlay. |
| | Fib Anchor Mode | `Auto Swing` | Choose between `Auto Swing` or `Manual Anchors`. |
| | Auto Swing Lookback Bars | `25` | Number of bars scanned for swing high/low in Auto mode (2–200). |
| | Manual Low / High / Span | `3570.54` / `3778.13` / `40` | Custom price anchors and bar span for Manual mode. |
| | Diagonal / Range Box / OTE Fill | `true` | Toggle individual visual components of the Fib setup. |
| **Daily Levels** | Show PDH / PDL / DH / 50% / DL | `true` | Toggle each daily reference level independently. |
| | Daily Line Length | `45` | Length of daily level lines extending left from the right edge (5–300 bars). |
| | Right Edge / Text Offset | `2` / `2` | Horizontal spacing for lines and labels past the current bar. |
| **FVG & Overlap Significance** | Enable FVG & Overlap Zones | `true` | Toggle FVG detection and overlap significance boxes. |
| | FVG Lookback Days | `14` | Historical window scanned for FVGs (1–365 days). |
| | Show High & Bottom Labels | `true` | Display `H:` / `L:` price labels on unmitigated FVGs. |
| | Bullish / Bearish Colors | Blue / Red | Customize border and fill colors for FVGs. |
| | Overlap Box Color / Width / Padding | Yellow / `2` / `20` ticks | Style and padding for overlap significance zones. |
| **Line & Label Styling** | Daily Line Color / Width / Text | Yellow / `2` / Black | Customize daily level line and label appearance. |

## Notes

- Built for **Pine Script™ v6** (`max_lines_count = 500`, `max_labels_count = 500`, `max_boxes_count = 500`).
- FVG history is buffered on confirmed bars and evaluated on `barstate.islast` for cleaner performance.
- If you upload a screenshot under a different filename, update the image line at the top of this README to match its exact name and capitalization.

## License

This Pine Script™ code is subject to the terms of the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/). © shamleytitus.
