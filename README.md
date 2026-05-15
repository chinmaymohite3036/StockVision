# StockVision — Exploratory Stock Market Analysis

## Overview
This project performs Exploratory Data Analysis (EDA) on Apple stock market data using Python. The analysis focuses on stock price trends, daily returns, volatility, trading activity, and correlations between stock features.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- yfinance

## Dataset
The dataset was collected using the yfinance library and contains:
- Open Price
- High Price
- Low Price
- Close Price
- Trading Volume

## Key Analyses Performed
- Closing Price Trend Analysis
- Daily Return Analysis
- Correlation Heatmap
- High Trading Volume Analysis
- Moving Average Analysis
- Volatility Analysis

## Key Insights
- Apple stock showed an overall upward trend during 2024.
- Daily returns mostly remained within a moderate range.
- Some periods experienced higher market volatility.
- Strong correlations existed between Open, High, Low, and Close prices.

## Sample Visualizations

### Closing Price Trend
![Closing Price Trend](images/closing_price_trend.png)

### Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

## Project Structure
```text
StockVision/
│
├── StockVision.ipynb
├── README.md
├── requirements.txt
├── images/
```

## Future Improvements
- Multi-stock comparison
- Interactive dashboards
- Live stock tracking
- Basic prediction models
