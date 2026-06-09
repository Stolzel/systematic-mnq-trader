# UT Bot v6 — Automated MNQ Futures Trading System

![Pine Script](https://img.shields.io/badge/Pine%20Script-v6-blue)
![Platform](https://img.shields.io/badge/Platform-TradingView-orange)
![Broker](https://img.shields.io/badge/Broker-Tradovate%20%7C%20Apex-green)
![Status](https://img.shields.io/badge/Status-Live%20Testing-brightgreen)

Fully automated systematic trading system for **MNQ (Micro E-mini Nasdaq)** futures, built in Pine Script v6 with TradingView webhook integration to PMT → Tradovate for live execution on Apex Trader Funding prop firm accounts.

---

## Performance Summary (14 months, 554 trades)

| Period | Trades | WR | PF | PnL | Passes | Blown | Net PnL |
|--------|--------|----|----|-----|--------|-------|---------|
| Apr–Jul 2025 | 148 | 59% | 1.43 | +$8,250 | 3 | 2 | +$8,730 |
| Jul–Nov 2025 | 115 | 48% | 0.92 | -$4,007 | 0 | 2 | -$135 |
| Nov 2025–Feb 2026 | 131 | 60% | 1.47 | +$10,367 | 4 | 1 | +$11,730 |
| Feb–Jun 2026 | 160 | 68% | 2.14 | +$26,591 | 8 | 0 | +$23,595 |
| **TOTAL** | **554** | **59%** | | | **15** | **5** | **+$43,920** |

> Risk: $300 base / $600 scaled | TP: 1R | SL: 35–50pts structural

---

## Architecture

```
TradingView (Pine v6)
    └── UT Bot v6 indicator
        ├── Signal Engine
        │   ├── UT trailing stop crossover (Key 2/3 dynamic)
        │   ├── Multi-factor filters (ATR, VWAP, CVD, regime, bias)
        │   └── Anti-repainting (barstate.isconfirmed + frozen trail)
        ├── Risk Manager
        │   ├── Dynamic position sizing ($300/$600 scaled)
        │   └── Max 2 losses per session rule
        ├── Backtester (4 independent slots)
        ├── Apex Funding Simulator
        └── PA Tracker (up to 10 Profit Accounts)
            └── EOD trailing drawdown logic
                └── Webhook → PMT → Tradovate → MNQ
```

---

## Key Features

### Anti-Repainting Engine
No ghost signals in live trading — trailing stop and nLoss are frozen at bar close using `barstate.isconfirmed`. Crossovers use confirmed values only:

```pine
if barstate.isconfirmed
    nLoss_buy  := nLoss_buy_rt
    trailStop_c := trailStop

crossUp = close[2] < trailStop_p and close[1] > trailStop_c
```

### Dynamic Key Value
Automatically switches between Key=2 (trend) and Key=3 (range) based on real-time market regime detection:

```
TREND  regime → Key=2 (tighter trail, faster signals)
RANGE  regime → Key=3 (wider trail, filters whipsaws)
```

### Multi-Factor Signal Filter
Every signal passes through:
- ATR ratio filter (blocks when volatility > 1.5x average)
- Market regime filter (VWAP slope + crosses)
- Period bias filter (daily/weekly directional bias)
- Candle consistency filter (2 bull candles for BUY, 1 bear for SELL)
- CVD filter (cumulative volume delta confirmation)
- Cooldown filter (minimum bars between signals)
- Session loss limit (max 2 losses per 18:00–17:00 ET session)

### Apex EOD Trailing Drawdown Simulation
Accurately replicates Apex's EOD trailing drawdown rules:

```
PA starts at $50,000
EOD floor starts at $48,000 (−$2,000)
Floor trails up as balance rises
Floor freezes at $50,000 once balance reaches $52,000+
DD hit = balance drops below EOD floor → account frozen
Daily limit = balance_at_session_open − $1,000
```

### PMT Webhook Integration
Dynamic JSON alerts with real-time contract quantity, SL and TP:

```json
{
  "symbol": "MNQ1!",
  "data": "buy",
  "quantity": "4",
  "price": "21000",
  "tp": 21040.00,
  "sl": 20960.00,
  "token": "YOUR_TOKEN",
  "multiple_accounts": [{"token": "...", "account_id": "..."}]
}
```

---

## Dashboards

| Dashboard | Position | Content |
|-----------|----------|---------|
| **LIVE** | Top Left | Regime, bias, VWAP, ATR, losses, risk, pre-signal, trail |
| **BACKTEST** | Top Right | WR, PF, PnL, max DD with dates, T1/T2 analysis |
| **APEX FUNDING** | Bottom Left | Balance, DD%, daily P&L, passes, blown, net PnL |
| **PROFIT ACCOUNTS** | Bottom Right | Up to 10 PAs with EOD trailing, daily lock, frozen balance |

---

## Setup

### Requirements
- TradingView Pro+ (webhooks required)
- PMT (PickMyTrade) account connected to Tradovate
- Apex Trader Funding evaluation account

### Configuration
1. Load `pine/UT_Bot_v6.pine` in TradingView on `MNQ1!` M5
2. Configure PMT inputs in indicator settings:
   ```
   Symbol:     MNQ1!
   Token:      YOUR_PMT_TOKEN
   Account ID: YOUR_TRADOVATE_ACCOUNT_ID
   ```
3. Create TradingView alert:
   - Condition: `UT Bot v6` → `Any alert() function call`
   - Webhook URL: `https://api.pickmytrade.trade/v2/add-trade-data-latest?t=YOUR_TOKEN`
4. Set alert expiry to open-ended

### Recommended Settings
```
Key BUY trend:    2
Key BUY range:    3
ATR Period:       10
SL min:           35pts
SL max:           50pts
TP gate:          1R
Risk base:        $300
Risk scaled:      $600
Max losses/day:   2
Dynamic Key:      ON
ATR filter:       ON (1.5x)
```

---

## Risk Warning

This system is provided for educational purposes. Past performance does not guarantee future results. Futures trading involves substantial risk of loss. Only trade with capital you can afford to lose.

---

## Tech Stack

- **Pine Script v6** — indicator, backtester, simulators
- **Python** — signal analysis, XGBoost feature importance, WR by hour
- **MQL5** — parallel EA development (Larry Williams XGBoost)
- **JSON webhooks** — TradingView → PMT → Tradovate automation

---

## License

MIT License — see [LICENSE](LICENSE) for details.
