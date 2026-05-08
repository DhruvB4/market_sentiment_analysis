# Market Sentiment vs Trader Behavior — Summary

## Methodology

The project analyzed the relationship between Bitcoin market sentiment and trader behavior on Hyperliquid. Two datasets were used: the Bitcoin Fear & Greed Index dataset and historical Hyperliquid trader data.

The datasets were cleaned, standardized, and merged using daily date values. Feature engineering was performed to create key metrics such as:
- daily trader PnL
- win rate
- trade frequency
- average position size
- leverage proxy
- long vs short ratio

Exploratory data analysis and visualizations were used to compare trader behavior across different sentiment conditions.

---

## Key Insights

The analysis showed that market sentiment strongly influences trader behavior and performance.

Fear periods showed:
- the highest trading participation,
- the largest average position sizes,
- and significantly higher volatility.

Greed periods demonstrated:
- increased trading activity,
- strong bullish participation,
- but also larger loss outliers.

BUY orders slightly exceeded SELL orders across all market conditions, indicating a persistent bullish bias among traders.

The results also suggested that emotional market conditions increase both opportunity and trading risk.

---

## Strategy Recommendations

### 1. Reduce Risk During Fear Markets
Traders should lower leverage and reduce position sizes during Fear periods because volatility and drawdown risk increase significantly.

### 2. Use Controlled Momentum Strategies During Greed
Momentum trading may perform better during Greed phases, but traders should maintain strict risk controls to avoid losses from sudden reversals.

### 3. Adapt Trading Based on Trader Type
Experienced traders may benefit more from volatile market conditions, while inconsistent traders should reduce activity during emotionally driven periods.
