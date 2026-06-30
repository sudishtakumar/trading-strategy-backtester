# Trading Strategy Backtester

![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.3.3-green.svg)
![Plotly](https://img.shields.io/badge/Plotly-5.16.1-blue.svg)
![Status](https://img.shields.io/badge/Status-Active-green.svg)

## ✨ Features

- **Interactive Web Interface:** Modern, responsive design with Bootstrap 5
- **Strategy Customization:** Configure all aspects of your trading strategy
- **Real-time Visualization:** Interactive charts with Plotly
- **Comprehensive Analysis:** Detailed performance metrics and trade history


## 📋 Prerequisites

- Python 3.7+
- Flask 2.3.3+
- NumPy 1.25.2+
- pandas 2.1.0+
- Plotly 5.16.1+

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone :______
   cd trading-strategy-backtester
   ```

2. **Create and activate a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   
   # Windows
   venv\Scripts\activate
   
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Open your browser**
   Navigate to `http://localhost:5000`

## 🔍 Usage

1. **Configure Strategy Parameters**
   - Set the number of days to simulate
   - Adjust price volatility and starting price
   - Choose between Simple and Exponential Moving Averages
   - Set short-term and long-term MA periods
   - Configure initial capital and stop-loss percentage

2. **Run the Backtest**
   - Click "Run Backtest" to execute the simulation
   - View the results in the interactive dashboard

3. **Analyze Performance**
   - Check key metrics like total return, win rate, and drawdown
   - Examine the trade history for detailed analysis
   - Visualize price movements and portfolio value over time

## 📊 Technical Implementation:

- **Conditional Statements:** Using if/elif/else structures to make trading decisions
- **Loops:** Using while loops to simulate day-by-day trading
- **Logical Operators:** Combining conditions to trigger buy/sell signals
- **Nested Control Structures:** Creating complex decision trees for trading logic

The web application extends these concepts with:

- **Flask Backend:** Provides API endpoints and serves web pages
- **Plotly Visualizations:** Creates interactive trading charts
- **Bootstrap Frontend:** Delivers a responsive, modern user interface


## 🔧 Extending the Project

The backtester can be extended in several ways:

1. **Add New Strategy Types**
   - Implement RSI, MACD, or Bollinger Bands strategies
   - Create custom indicator combinations

2. **Connect to Real Market Data**
   - Integrate with Yahoo Finance, Alpha Vantage, or other data providers
   - Test strategies on historical market data

3. **Implement Parameter Optimization**
   - Add grid search functionality to find optimal parameters
   - Include walk-forward testing to prevent overfitting

4. **Enhance Risk Management**
   - Add trailing stops
   - Implement position sizing based on volatility
   - Add portfolio-level risk controls

.

