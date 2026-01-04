1-Day-Swing-Bot 🔄
Automated cryptocurrency swing trading bot for 1-day timeframe. Captures medium-term price swings with technical analysis and risk management.

📊 Features
Trading Strategy
Swing Detection: Identifies trend pullbacks on daily charts

Multi-Indicator: EMA, MACD, RSI, volume confirmation

Risk Management: ATR-based stops, position sizing

Exchange Ready: OKX integration via CCXT

🚀 Quick Start
Installation
bash
git clone https://github.com/Allan1128/1-Day-Swing-Bot.git
cd 1-Day-Swing-Bot
pip install ccxt pandas numpy
cp config.example.json config.json
# Edit config.json with your API keys
Configuration
json
{
  "api_key": "your_okx_api_key",
  "api_secret": "your_okx_api_secret",
  "symbols": ["BTC/USDT", "ETH/USDT"],
  "test_mode": true,
  "risk_per_trade": 0.02
}
Run
bash
python swing_bot.py
📈 Strategy Logic
Entry Conditions:

Uptrend confirmed (Price > EMA20 > SMA50)

Pullback to support (3-8% retracement)

RSI 40-60 range (momentum reversal)

Volume spike on reversal

MACD histogram turning positive

Exit Rules:

Profit Target: 15%

Stop Loss: ATR-based (2.5x ATR)

Trailing Stop: 5% after 8% profit

Max Hold: 14 days

⚙️ Customization
Modify parameters in swing_bot.py:

python
SWING_PERIOD = 5      # Swing detection days
PROFIT_TARGET = 1.15  # 15% target
MIN_SWING = 0.03      # 3% minimum swing
📊 Monitoring
Trade logs: trades.json

Real-time console output

Daily performance summary

⚠️ Risk Warning
Test thoroughly with small amounts

Monitor regularly

Cryptocurrency trading involves substantial risk

Past performance ≠ future results

👤 Author
Allan1128
X: @HoxonAllan
OKX Invite: https://www.growthnode.systems/join/59892411

📝 License
MIT License - See LICENSE file

Follow @HoxonAllan for trading insights. Use OKX invitation code for fee discounts.
