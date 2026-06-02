# TJ Essentials - Daily Swing V4.6 Pro

A Pine Script v5 indicator for TradingView built for daily swing trading. It combines volume analysis, trend structure, relative strength, and VCP squeeze detection into a single panel with a live HUD table.

---

## How It Works

The indicator reads volume character on each bar and assigns it a color state. It also tracks whether the stock is in a healthy trend, leading the market, and whether price is compressing before a potential breakout.

### Volume States (bar colors)

| Color | Meaning |
|---|---|
| Bright Blue | Institutional accumulation. High volume, strong close, full trend stack aligned. |
| Strong Green | Accumulation without full trend alignment. Early stage buying. |
| Green | Normal up day. Nothing notable. |
| Bright Red | Institutional distribution. High volume, weak close, red body. |
| Red | Above average volume selling. |
| Dark Red | Low volume down day. Weak selling. |
| Purple | Dry Up. Volume contracting inside a VCP squeeze. |
| Bright Purple | Strong Dry Up. Very tight price action, low volume. Coiling. |
| Gold | Climax Volume. Extreme volume spike. Can mean exhaustion or breakout. |

---

## HUD Table (top right)

| Row | What It Shows |
|---|---|
| Trend Stack | ALIGNED = price above 10/20/50/200 MAs in order. DISRUPTED = structure broken. |
| RS vs SPY | Whether the stock is outperforming or underperforming the benchmark. |
| 52W High | How far price is from the 52 week high. |
| Rel Vol | Current volume vs the 50 bar average. |
| ATR Expansion | Current bar range vs the 14 period ATR. |
| Vol State | The current volume color label in text. |
| Bias | Bullish / Bearish / Neutral based on trend + RS + volume state combined. |

---

## Signal Markers

- **B label** (white): Vol Burst. Bright Blue bar breaking out of a squeeze. Highest quality daily swing setup.
- **Blue triangle up**: Bright Blue accumulation bar.
- **Small purple circle**: Strong Dry Up. Watch for breakout.
- **Red triangle down**: Bright Red distribution bar. Potential exit signal.
- **Gold diamond**: Climax volume event. Assess context before acting.

---

## How to Use

1. Add the indicator to any daily chart in TradingView.
2. Look for **Bright Blue** bars where the trend stack is ALIGNED and RS is LEADING.
3. The best setups are **Vol Burst** signals (B label) where a Bright Blue bar breaks out of a squeeze.
4. Use **Dry Up / Strong Dry Up** bars to identify stocks coiling before a move.
5. Avoid longs when **Bright Red** or **Climax Volume** appears on a extended stock.
6. Set alerts via TradingView's alert system using the built in alert conditions.

---

## Settings

| Setting | Default | Description |
|---|---|---|
| Volume Baseline Length | 50 | Bars used to calculate average volume. |
| Institutional Volume Threshold | 2.0x | Minimum relative volume for Bright Blue. |
| Breakout Volume Threshold | 1.25x | Minimum relative volume for Strong Green. |
| Climax Volume Threshold | 3.5x | Above this triggers Climax Vol state. |
| Dry Up Volume Max | 0.85x | Below this qualifies as a dry up bar. |
| Narrow Range Lookback | 10 | Bars used to detect range compression. |
| RS Benchmark | SPY | Change to QQQ for tech focused stocks. |
| Use Dollar Volume Blend | On | Blends share volume and dollar volume to reduce noise on low priced stocks. |

---

## Installation

1. Open TradingView and go to Pine Script Editor.
2. Paste the contents of `volume_analysis.pine`.
3. Click Add to chart.

---

*Not financial advice. For educational and analytical use only.*
