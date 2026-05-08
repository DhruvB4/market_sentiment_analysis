# Market Sentiment vs Trader Behavior Analysis

## Objective

This project analyzes how Bitcoin market sentiment (Fear/Greed Index) affects trader behavior and performance on Hyperliquid.

The analysis focuses on:
- trader profitability
- trading frequency
- position sizing
- market participation
- long/short behavior
- sentiment-driven trading patterns

---

## Datasets Used

### 1. Bitcoin Fear & Greed Index
Contains:
- Date
- Market sentiment classification
  - Fear
  - Extreme Fear
  - Greed
  - Extreme Greed
  - Neutral

### 2. Hyperliquid Historical Trader Data
Contains:
- account information
- trade execution price
- position size
- side (BUY/SELL)
- timestamps
- closed PnL
- position details

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## How to Run

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```text
analysis.ipynb
```

---

## Analysis Performed

### Data Preparation
- cleaned column names
- handled datetime conversion
- merged datasets by daily date
- checked missing values and duplicates

### Feature Engineering
Created:
- daily PnL
- win rate
- trade frequency
- leverage proxy
- average position size
- long vs short ratio

### Behavioral Analysis
Compared trader behavior during:
- Fear
- Greed
- Extreme Fear
- Extreme Greed
- Neutral periods

### Trader Segmentation
Analyzed:
- high vs low leverage traders
- frequent vs infrequent traders

---

## Key Insights

- Fear periods showed the highest trading activity and largest average position sizes.
- Greed periods displayed higher market participation but also larger loss outliers.
- BUY orders slightly dominated SELL orders across all sentiment categories.
- Emotional market conditions increased both opportunity and risk.

---

## Strategy Recommendations

### 1. Reduce Risk During Fear Markets
Use smaller positions and lower leverage during Fear periods due to increased volatility.

### 2. Controlled Momentum Trading During Greed
Momentum trading may perform better during Greed phases, but leverage should remain controlled.

### 3. Segment-Based Trading
Experienced traders may benefit from volatile sentiment periods, while inconsistent traders should reduce activity during emotional markets.

---

## Output Charts

The repository includes:
- PnL distribution charts
- position size analysis
- trading frequency visualization
- long vs short sentiment comparison
