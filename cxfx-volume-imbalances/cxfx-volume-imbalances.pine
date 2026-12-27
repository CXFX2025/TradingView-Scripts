# cxfx Volume Imbalances

A Pine Script™ v6 indicator for TradingView that automatically detects, extends, and tracks **Bullish and Bearish Volume Imbalances (VIs)**—price gaps between consecutive candle bodies (`open` vs. previous `close`)—with optional mitigation retention and clean labeling.

![cxfx Volume Imbalances](./Volume_Imbalances.PNG)

## Features

- **Automatic VI Detection:** Identifies gaps between consecutive bar closes and opens:
  - **Bullish VI:** `open > close[1]` (green box, labeled `Bull VI`)
  - **Bearish VI:** `open < close[1]` (magenta box, labeled `Bear VI`)
- **Live Zone Extension:** Unmitigated volume imbalance boxes and their labels automatically extend forward (`bar_index + 2`) as new candles form.
- **Flexible Mitigation Handling:**
  - **Delete Mode (default):** Automatically removes filled VIs to keep the chart clean (`low <= bottom` for Bullish VIs, `high >= top` for Bearish VIs).
  - **Retain Mode:** Optionally keep rebalanced/mitigated VIs locked at the fill candle with faded fill and border opacity.
- **Customizable Styling & Labels:** Configure fill/border colors, label visibility, vertical label clearance (in ticks), and label size (`Tiny`, `Small`, `Normal`).

## How to Install

1. Open [TradingView](https://www.tradingview.com/) and load any chart.
2. Open the **Pine Editor** panel at the bottom of the screen.
3. Click **Open** → **New blank indicator**.
4. Copy the contents of [`cxfx-volume-imbalances.pine`](https://github.com/knysnafx/TradingView-Scripts/blob/main/cxfx-volume-imbalances/cxfx-volume-imbalances.pine) and paste it into the editor, replacing any existing code.
5. Click **Save** and name it `cxfx Volume Imbalances`.
6. Click **Add to chart**.

## Configuration Options

| Group | Setting | Default | Description |
| :--- | :--- | :--- | :--- |
| **Volume Imbalance Settings** | Show Rebalanced / Mitigated VIs | `false` | `false` deletes filled VIs; `true` locks and fades them at the fill bar. |
| | Show Labels | `true` | Toggle `Bull VI` / `Bear VI` text labels. |
| | Vertical Clearance (Ticks) | `100` | Vertical offset distance between the box and label (0–500 ticks). |
| **Colors & Style** | Bullish VI Fill / Border | `#15ff00` | Fill and border colors for bullish volume imbalances. |
| | Bearish VI Fill / Border | `#ff00cc` | Fill and border colors for bearish volume imbalances. |
| | Label Size | `Small` | `Tiny`, `Small`, or `Normal`. |

## Notes

- Built for **Pine Script™ v6** (`max_boxes_count = 500`, `max_labels_count = 500`).
- Automatically caps the active buffer at **400** zones, removing the oldest boxes/labels to stay within TradingView limits.
- If you upload a screenshot under a different filename, update the image line at the top of this README to match its exact name and capitalization.

## License

This Pine Script™ code is subject to the terms of the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/).
