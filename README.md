> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# SMT Divergence EA

A MetaTrader 5 Expert Advisor — an institutional Smart Money Concepts trading system for **XAUUSD / XAGUSD** (default M15), organized as a set of composable engines instead of a single monolithic script.

## Engine architecture

| Engine | Role |
|---|---|
| `SMTDetectionEngine` | Detects SMT (smart-money divergence) between correlated symbols |
| `CorrelationEngine` | Tracks correlation between symbol pairs |
| `LiquidityEngine` | Liquidity sweep/pool logic |
| `DisplacementEngine` | Detects displacement legs |
| `MarketStructureEngine` | Tracks BOS/CHoCH structure |
| `FVGEngine` | Identifies fair-value gaps |
| `OrderBlockEngine` | Maps order blocks |
| `PremiumDiscountEngine` | Premium/discount zone pricing |
| `MarketRegimeEngine` | Classifies market regimes |
| `ScoringEngine` | Scores confluence for entries |
| `RiskManager` / `TradeManager` | Sizing, exposure, and trade lifecycle |
| `StatisticsManager` / `VisualizationManager` / `LoggingManager` | Reporting, on-chart visualization, and logs |

Asian/London/NY session windows can be configured in UTC through input groups.

## Status

**Research** — strategy research software. No live-performance claims are made; validate independently before any real-money use.

## Stack

- MQL5 (MetaTrader 5)
- Modular `.mqh` engine includes under `Include/`

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
