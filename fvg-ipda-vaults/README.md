[# FVG & IPDA 20/40/60 Vaults

A Pine Script™ v6 indicator for TradingView that combines **dynamic Fair Value Gap (FVG) tracking** with **overlap zones**, **IPDA 20/40/60-day liquidity vaults** (High, Low, and 50% Equilibrium), and a configurable **Daily Opening Price** line (`SAST` or `New York` reset).

![cxfx27 FVG & IPDA 20/40/60 Vaults](./FVG_IPDA.PNG)

## Features

- **Fair Value Gaps (FVGs):**
  - Detects bullish and bearish FVGs on confirmed bars within a configurable lookback window (`1–60` days).
  - Dynamically shrinks unmitigated FVGs as price fills into them and locks them (transparent fill) once closed through.
  - Includes an optional **50% dotted midline** and directional price labels (`H:` for bullish, `L:` for bearish, with overrides for High, Mid, and Low labels).
- **FVG Overlap Zones:** Highlights overlapping regions between active unmitigated FVGs (either all directions or same-direction only) with customizable border color, width, and optional fill.
- **IPDA 20 / 40 / 60 Data Ranges:**
  - Pulls non-repainting closed daily values (`[1]`) for the **20-day** (customizable), **40-day**, and **60-day** High, Low, and 50% Equilibrium (`EQ`) levels.
  - Lifts labels cleanly above each line with automatic collision spacing so text never obstructs price levels.
  - Displays timestamps formatted for `SAST (UTC+2)`, `New York (America/New_York)`, or `Exchange / Chart` time.
- **Daily Opening Price:** Plots a solid horizontal line from either `00:00 SAST (UTC+2)` or `00:00 New York` extending past the current candle, labeled `SAST DO:` or `NY DO:`.

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`cxfx27-fvg-ipda-vaults.pine`](./cxfx27-fvg-ipda-vaults.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and name it `cxfx27 FVG & IPDA 20/40/60 Vaults`.
6. Click **Add to chart**.

## Configuration Options

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Timezone & UI Size** | Timezone Focus | `SAST (UTC+2)` | Timezone used for IPDA timestamps (`SAST`, `New York`, or `Exchange / Chart`). |
| | Label Text Size | `Normal` | `Tiny`, `Small`, `Normal`, or `Large`. |
| **Fair Value Gaps & Overlap** | Enable Fair Value Gaps | `true` | Toggle FVG detection and tracking. |
| | FVG Scan History Days | `14` | Historical lookback window for FVGs (`1–60` days). |
| | Bullish / Bearish Colors | Blue / Red | Customize FVG border and unmitigated fill colors. |
| | Show FVG 50% Midline | `true` | Draw dotted equilibrium line inside each FVG. |
| | Force Show High / Mid / Low Label | `false` | Override directional defaults to show specific FVG price labels. |
| | Enable FVG Overlap Zones | `true` | Highlight overlapping unmitigated FVG zones. |
| | Overlap Same-Direction Only | `false` | Restrict overlap detection to matching-polarity FVGs. |
| | Overlap Color / Width / Fill | Yellow / `2` / `false` | Customize overlap zone border and optional fill. |
| **IPDA 20/40/60 Ranges** | Enable IPDA Ranges | `true` | Toggle 20-, 40-, and 60-day vault levels. |
| | IPDA Vault 1 Period (Days) | `20` | Customize the first IPDA vault lookback (`5–100` days). |
| | IPDA Line & Label Color | RGB `(165, 42, 42)` | Color for IPDA lines and labels. |
| **Daily Opening Price** | Enable Daily Opening Price | `true` | Toggle the daily open reference line. |
| | Daily Open Reset | `00:00 SAST (UTC+2)` | Choose `00:00 SAST (UTC+2)` or `00:00 New York`. |
| | Color / Width / Extend Bars | Purple / `2` / `2` | Line appearance and extension past the current candle (`0–20` bars). |

## Notes

- Built for **Pine Script™ v6** (`max_boxes_count = 500`, `max_lines_count = 500`, `max_labels_count = 500`).
- IPDA daily vaults use `request.security(..., "D", ..., lookahead = barmerge.lookahead_on)` with `[1]` indexing to prevent intraday repainting.
- If you upload a screenshot under a different filename, update the image line at the top of this README to match its exact name and capitalization.

## License

Feel free to use, modify, and share with attribution.
](https://github.com/CXFX2025/TradingView-Scripts/tree/main/fvg-ipda-vaults)
