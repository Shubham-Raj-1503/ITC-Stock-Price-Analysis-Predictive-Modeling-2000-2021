# 📈 ITC Stock Analysis & Price Prediction

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Prediction-orange?style=for-the-badge)

**A comprehensive analysis and machine learning prediction model for ITC Limited stock using 19+ years of historical data (2002-2021)**

[Overview](#-overview) • [Key Findings](#-key-findings) • [ML Models](#-machine-learning-models) • [Getting Started](#-getting-started)

</div>

---

## 🎯 Overview

This project performs an **end-to-end stock market analysis** on ITC Limited, one of India's largest conglomerates. The analysis spans from exploratory data analysis to building predictive models using multiple machine learning algorithms.

### 📊 Dataset Summary

| Attribute | Value |
|-----------|-------|
| **Company** | ITC Limited (NSE: ITC) |
| **Period** | Jan 2002 - Apr 2021 |
| **Trading Days** | 5,306 records |
| **Features** | 15 columns |

---

## 🔍 Analysis Pipeline

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  Data Loading   │ -> │  Data Cleaning  │ -> │    EDA &        │ -> │   ML Models &   │
│  & Exploration  │    │  & Processing   │    │  Visualization  │    │   Prediction    │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
```

### 1️⃣ Data Exploration & Cleaning
- Missing value analysis & imputation
- Statistical summary & distribution analysis
- Data type conversions & feature engineering
- Removal of constant columns (Symbol, Series)

### 2️⃣ Feature Engineering
- **Technical Indicators**: SMA (20, 50), RSI, MACD, Bollinger Bands
- **Lag Features**: Close price lag (1-3 days)
- **Volatility Metrics**: 5-day rolling volatility
- **Turnover Conversion**: Scientific notation to Billions

### 3️⃣ Visualization & Pattern Analysis
- VWAP price trend analysis
- Moving averages overlay
- Correlation heatmaps
- Consecutive upward pattern detection

### 4️⃣ Predictive Modeling
- Classification (Price Direction)
- Regression (Price Prediction)

---

## 📌 Key Findings

### Price Statistics

| Metric | Value |
|--------|-------|
| **Average VWAP** | ₹384.85 |
| **Highest VWAP** | ₹1,933.79 |
| **Lowest VWAP** | ₹115.39 |
| **Avg Daily Volume** | 7.85M shares |
| **Avg Deliverable %** | 59.2% |

### 📉 Notable Event: Stock Split (Sep 2005)

> The dramatic price drop from ₹1,964.8 to ₹114.4 between September-October 2005 was due to:
> - **Stock Split (1:10)**: Face value reduced from ₹10 to ₹1
> - **Bonus Issue (1:2)**: One additional share for every two held

*This reflects corporate action adjustments, not actual market value loss.*

### 🔥 Pattern Analysis

```
✅ Found 89 instances of 3 consecutive days where VWAP increased by ≥1% daily
✅ Higher trading volumes correlate with significant price movements
✅ Long-term stability observed in 2015-2021 period
```

---

## 🤖 Machine Learning Models

### Classification Models (Direction Prediction)

Predicting whether the stock price will go **UP** or **DOWN** the next day.

| Model | Accuracy |
|-------|----------|
| XGBoost | **Best** |
| Random Forest | High |
| Decision Tree | Moderate |
| Logistic Regression | Baseline |

### Regression Models (Price Prediction)

Predicting the actual **closing price**.

| Model | MAE | RMSE | R² Score |
|-------|-----|------|----------|
| **Random Forest** | Best | Best | **Highest** |
| XGBoost | Good | Good | High |
| Decision Tree | Moderate | Moderate | Moderate |
| Linear Regression | Baseline | Baseline | Baseline |

### 🎯 Features Used for Prediction

```python
features = [
    # Price Data
    'Prev Close', 'Open', 'High', 'Low', 'Last', 'Close', 'VWAP',
    
    # Volume Data
    'Volume', 'Turnover', 'Trades', 'Deliverable Volume', '%Deliverble',
    
    # Technical Indicators
    'SMA_20', 'SMA_50', 'RSI', 'MACD', 'MACD_signal', 
    'BB_high', 'BB_low',
    
    # Engineered Features
    'Return_1d', 'Volatility_5d', 'Close_lag1', 'Close_lag2', 'Close_lag3'
]
```

---

## 📊 Visualizations

| Chart | Purpose |
|-------|---------|
| 📈 **VWAP Trend** | Long-term price movement |
| 📉 **Closing Price Distribution** | Price frequency analysis |
| 🔄 **Moving Averages** | 20-day & 50-day SMA overlay |
| 🔥 **Correlation Heatmap** | Feature relationships |
| 📦 **Box Plot** | Outlier detection |
| 🎯 **Pattern Highlights** | Consecutive upward trends |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost ta
```

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Shubham-Raj-1503//itc-stock-analysis.git
   cd itc-stock-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook "ITC stock analysis and Prediction.ipynb"
   ```

### Dataset Columns

| Column | Description |
|--------|-------------|
| `Date` | Trading date |
| `Prev Close` | Previous day's closing price |
| `Open` | Opening price |
| `High` | Highest price of the day |
| `Low` | Lowest price of the day |
| `Last` | Last traded price |
| `Close` | Official closing price |
| `VWAP` | Volume Weighted Average Price |
| `Volume` | Total shares traded |
| `Turnover` | Total monetary value traded |
| `Trades` | Number of trades executed |
| `Deliverable Volume` | Shares actually delivered |
| `%Deliverble` | Delivery percentage |

---

## 🛠️ Tech Stack

<div align="center">

| Library | Purpose |
|---------|---------|
| **Pandas** | Data manipulation |
| **NumPy** | Numerical computing |
| **Matplotlib/Seaborn** | Visualization |
| **Scikit-learn** | ML models & evaluation |
| **XGBoost** | Gradient boosting |
| **TA-Lib** | Technical indicators |

</div>

---

## 📈 Future Improvements

- [ ] LSTM/GRU deep learning models for time series
- [ ] Sentiment analysis from news data
- [ ] Real-time prediction dashboard
- [ ] Backtesting framework for strategy validation
- [ ] Integration with live market data APIs

---

## ⚠️ Disclaimer

> **This project is for educational purposes only.** Stock market investments carry risk. Past performance does not guarantee future results. Always do your own research before making investment decisions.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**⭐ Star this repository if you found it helpful!**

Made with ❤️ using Python & Machine Learning

[![ITC Limited](https://img.shields.io/badge/Company-ITC%20Limited-green?style=flat-square)](https://www.itcportal.com/)

</div>
