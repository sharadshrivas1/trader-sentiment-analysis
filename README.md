# 📊 Trader Performance vs Market Sentiment Analysis

## 📌 Overview
This project analyzes the relationship between Bitcoin market sentiment (Fear/Greed) and trader performance on Hyperliquid.

## 📂 Datasets
- Bitcoin Market Sentiment Dataset
- Historical Trader Data (Hyperliquid)

## ⚙️ Methodology
- Data cleaning and preprocessing
- Timestamp conversion and dataset merging
- Feature engineering (PnL, win rate, trade size)
- Segmentation of traders (winners/losers, frequent/rare, high/low size)

## 📊 Key Insights
- Higher average PnL observed during Greed market conditions
- Traders take larger positions during Greed periods
- Lower win rates during Fear conditions indicate higher uncertainty

## 💡 Strategy Recommendations
- Reduce risk exposure during Fear markets
- Increase exposure cautiously during Greed markets
- Avoid overtrading in volatile conditions

## ▶️ How to Run
1. Install dependencies:
   pip install pandas numpy matplotlib seaborn scikit-learn
2. Open `analysis.ipynb`
3. Run all cells