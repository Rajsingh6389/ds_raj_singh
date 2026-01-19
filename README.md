
# Trader Behavior vs Market Sentiment Analysis

## Project Overview
This project analyzes how trader performance and behavior vary under different
market sentiment conditions (Fear vs Greed) in the cryptocurrency market.

By combining historical trader transaction data with the Bitcoin Fear & Greed Index,
the analysis uncovers behavioral patterns related to profitability, risk-taking,
and trading activity.

---

## Objective
- Analyze trader profitability across Fear and Greed market regimes
- Study risk behavior using trade size and fee patterns
- Identify behavioral biases influenced by market sentiment
- Provide actionable insights for sentiment-aware trading strategies

---

## Datasets Used
1. **Bitcoin Fear & Greed Index**
   - Columns: date, classification (Fear / Greed / Extreme Fear)
2. **Historical Trader Data (Hyperliquid)**
   - Columns include account, symbol, execution price, size (USD),
     side, timestamp, closed PnL, fee

---

## Project Structure

---

## Methodology
- Cleaned and standardized both datasets
- Aligned trader data with sentiment data by date
- Performed exploratory data analysis (EDA)
- Compared profitability, trade size, and win/loss rates
  across sentiment regimes
- Visualized trends using statistical plots

---

## Key Findings
- Greed periods exhibit higher trade sizes and higher PnL volatility
- Fear periods show more controlled risk-taking behavior
- Overtrading signals are stronger during Greed phases
- Risk-adjusted behavior improves during Fear-driven markets

---

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Google Colab

---

## Author
**Raj Singh**  
Junior Data Scientist Candidate
