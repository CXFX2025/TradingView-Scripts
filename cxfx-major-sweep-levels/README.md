# cxfx Major Sweep Levels

A Pine Script™ v6 indicator for TradingView that tracks key daily and session liquidity levels—Previous Day High/Low (PDH/PDL) along with Asia, London, and New York session highs and lows—and flags liquidity sweeps in real time.

[cxfx-major-sweep-levels/Major_Sweep_Levels.PNG](https://github.com/CXFX2025/TradingView-Scripts/blob/main/cxfx-major-sweep-levels/Major_Sweep_Levels.PNG)

## Features

- **Key Liquidity Levels:** Automatically plots and extends:
  - **PDH / PDL** (Previous Day High & Low — solid lines)
  - **Asia Session** High & Low (dashed lines)
  - **London Session** High & Low (dotted lines)
  - **New York Session** High & Low (solid lines)
- **Sweep Detection:** Flags bullish (`triangleup`) and bearish (`triangledown`) sweeps once a level is taken out after its session closes (or on a new day for PDH/PDL).
  - Supports **True Sweep** mode (requires candle close back inside the level) or immediate **wick break** detection.
- **Timezone Presets:** Built-in presets for `SAST (UTC+2)`, `America/New_York`, `UTC`, or any custom IANA timezone.
- **Clean Labeling:** Displays level title, exact price (above or below the title), and the time the level was formed, positioned either at the center or right edge of the line.
- **Comprehensive Alerts:** Includes both static `alertcondition()` alerts for individual or combined sweeps and dynamic `alert()` messages with ticker, timeframe, swept price, and timestamp.

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any intraday chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`cxfx-major-sweep-levels.pine`](./cxfx-major-sweep-levels.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and give it a name (e.g., `cxfx Major Sweep Levels`).
6. Click **Add to chart**.

## Configuration Options

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Visibility & Labels** | Show PDH / PDL, Asia, London, NY | `true` | Toggle each level set independently. |
| | Show Sweep Markers | `true` | Displays `SWP` triangle markers on swept bars. |
| | Level Label Position | `Center` | Place labels at the `Center` or `Right` of the line. |
| | Level Label Size | `Small` | `Tiny`, `Small`, `Normal`, or `Large`. |
| | Show Price / Price Above | `true` / `true` | Display price above or below the level name. |
| | Show Triggered Time | `true` | Include the `HH:mm` timestamp when the high/low formed. |
| | Extend Level Lines Right | `2` | Number of bars to extend lines past the current candle (0–50). |
| **Session Times** | Timezone Preset | `SAST (UTC+2)` | `SAST (UTC+2)`, `America/New_York`, `UTC`, or `Custom`. |
| | Asia / London / NY Sessions | `0000-0800` / `0800-1600` / `1300-2100` | Session windows evaluated in the selected timezone. |
| **Colors & Widths** | Level & Sweep Colors | Navy / Purple / Blue / Indigo | Customizable colors for lines, sweep markers, and label text. |
| | PDH/PDL & Session Width | `2` | Line thickness (1–4). |
| **Alerts** | Alert Timezone | Blank (chart TZ) | Override the timezone used in dynamic `alert()` timestamps. |
| | Enable Sweep Dynamic `alert()` | `true` | Triggers detailed runtime alert messages. |
| | Require Close Back Inside | `true` | `true` = true sweep (close back inside); `false` = wick break. |

## Alerts Setup

You can set alerts in two ways:
1. **Individual / Combined Conditions:** Select any of the built-in conditions (e.g., *PDH Swept (Bearish)*, *London Low Swept (Bullish)*, *Any High Swept (Bearish)*, or *Any Low Swept (Bullish)*).
2. **Dynamic Alerts:** Select **Any alert() function call** under the indicator condition to receive formatted messages like:
   ```text
   EURUSD (15): London High Swept @ 1.08450 | 2026-12-27 14:30:00
   ```

## Notes

- Session levels and sweep markers operate on **intraday timeframes only**.
- PDH/PDL are fetched via `request.security()` using the previous daily bar's high and low (`lookahead_on`).
- Built for **Pine Script™ v6**.

## License

Feel free to use, modify, and share with attribution.
