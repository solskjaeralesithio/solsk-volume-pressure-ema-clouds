# Volume Pressure & EMA Clouds

A standalone **TradingView Pine Script v6** indicator combining an upgraded **volume-pressure & smart trap filter** (with hollow delta candles, ATR-spaced markers, and 4 alert hooks) directly with **Intraday & Swing EMA Clouds**.

---

## Features

* **100% Clean Chart Legend:** Uses `display=display.none` on all inputs and `display=display.pane` on `plotcandle()` calls so only **`Volume Pressure & EMA Clouds`** appears in the legend.
* **Volume-Pressure Scanner & Smart Trap Filter:**
  * Triggers when `volume > SMA(volume, 20)` and directional candle pressure exceeds the threshold (default **`80%`**).
  * Compares against the configurable lookback trend (`close > close[10]` by default) to separate **valid trend-aligned signals** from **counter-trend traps** (marked with a cross `✕`).
  * Includes division-by-zero protection for flat doji candles.
* **Hollow White Candle Mask & Delta Fill:** Optional candle overlay (ON by default) showing estimated buy/sell pressure fill inside each bar.
* **ATR-Spaced Markers & Custom Labels:**
  * Universal size dropdowns (**`Tiny`** default) and customizable colors for **Buy Dot** (green), **Sell Dot** (red), and **X (Trap)** (white).
  * Adjustable ATR multipliers (default **`1.0` ATR** for dot/cross and **`1.6` ATR** for labels) to keep everything cleanly spaced away from wicks.
  * **Active Side Only** label mode (default) displays only `B: XX%` below the green dot or `S: XX%` above the red dot to prevent overlap during signal clusters. Switchable to `Both (B & S)`.
* **Projected Entry Lines & Zones (Valid Signals Only):** Plots a solid invalidation line (`low`/`high`), dashed 50% midpoint line, and shaded body box projecting forward (default **`5`** bars).
* **Merged Intraday & Swing EMA Clouds:**
  * Switchable between `EMA` (default) and `SMA` with selectable source.
  * **Intraday Clouds (ON by default):** `9 / 21` (transparency `75`) and `34 / 50` (transparency `58`).
  * **Swing Clouds (OFF by default):** `12 / 20` and `34 / 50`.
* **Structure Panel:** English `STRUCTURE [TF]` | `BULLISH` / `BEARISH` panel supporting all 9 screen positions, **`Small`** default size, and **hidden by default**.
* **Confirmed-Bar Lock:** Optional `barstate.isconfirmed` toggle (default **OFF** for live updates, turn **ON** to eliminate intra-bar flickering).
* **4 Alert Conditions:** `Valid Buy Signal`, `Valid Sell Signal`, `False Buy Trap Signal`, and `False Sell Trap Signal`.

---

## Installation

1. Open **TradingView** and go to the **Pine Editor** tab at the bottom of your chart.
2. Copy the contents of `volume_pressure_ema_clouds.pine` from this repository.
3. Paste the code into the Pine Editor and click **Save** → **Add to chart**.

---

## Note on Volume Data

On Forex and CFD symbols (such as `XAUUSD`), TradingView provides **tick volume** (the number of price updates per bar), not centralized exchange order-flow volume.

---

## Disclaimer

This indicator is provided for educational and informational purposes only and does not constitute financial or trading advice. Always backtest and manage risk appropriately.

---

## License & Attribution

Licensed under the **MIT License**. If you share, modify, or build upon this script, please retain the original copyright notice and credit **Solsk (@Solsk)**.
