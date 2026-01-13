# 🚀 Real-Time TCS Trading Simulation with Liquid Neural Networks

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-red.svg)](https://pytorch.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28%2B-FF4B4B.svg)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A CPU-optimized real-time trading simulation system using **Liquid Neural Networks (LNN)** for TCS stock prediction and automated trading. This project demonstrates the application of bio-inspired neural architectures for financial time series prediction.

![Trading Dashboard Preview](https://via.placeholder.com/800x400?text=Trading+Dashboard+Preview)

## 📋 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Usage](#-usage)
- [Configuration](#️-configuration)
- [Project Structure](#-project-structure)
- [Model Details](#-model-details)
- [Contributing](#-contributing)
- [License](#-license)
- [Disclaimer](#️-disclaimer)

## ✨ Features

- **🧠 Liquid Neural Network**: Bio-inspired architecture with adaptive time constants for temporal data processing
- **📊 Real-time Dashboard**: Interactive Streamlit interface with live charts, metrics, and analytics
- **⚡ CPU-Optimized**: Efficient performance without requiring GPU resources
- **📈 Technical Analysis**: Built-in indicators (SMA, RSI, Bollinger Bands, MACD, etc.)
- **🔄 Backtesting**: Comprehensive backtesting framework with performance metrics
- **📉 Performance Monitoring**: Real-time CPU/memory tracking and optimization recommendations
- **🎛️ Configurable Parameters**: Easy customization of trading thresholds and simulation settings
- **💾 Data Export**: Export trading history and performance reports

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Streamlit)                      │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────────┐   │
│  │Overview │ │Analytics│ │Trading │ │    Reports      │   │
│  └────┬────┘ └────┬────┘ └────┬────┘ └───────┬─────────┘   │
└───────┼───────────┼───────────┼───────────────┼─────────────┘
        │           │           │               │
┌───────▼───────────▼───────────▼───────────────▼─────────────┐
│                     Backend (Python)                         │
│  ┌──────────────┐  ┌─────────────┐  ┌───────────────────┐  │
│  │Trading Engine│  │ Data Manager│  │Performance Monitor│  │
│  └──────┬───────┘  └──────┬──────┘  └─────────┬─────────┘  │
└─────────┼─────────────────┼───────────────────┼─────────────┘
          │                 │                   │
┌─────────▼─────────────────▼───────────────────▼─────────────┐
│                   LNN Model (PyTorch)                        │
│  ┌────────────────────────────────────────────────────────┐ │
│  │        Stacked Liquid Time Constant Layers             │ │
│  │  [Input] → [LTC Layer 1] → [LTC Layer 2] → [Output]   │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## 📦 Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/Trading_using_LNNs.git
cd Trading_using_LNNs
```

### Step 2: Create Virtual Environment (Recommended)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Environment Variables (Optional)

For live trading integration with Tradetron, create a `.env` file:

```bash
# .env
TRADETRON_WEBHOOK_URL=your_webhook_url_here
```

## 🚀 Quick Start

### Option 1: Using the Launcher Script

```bash
python run_simulation.py
```

### Option 2: Direct Streamlit Launch

```bash
streamlit run frontend.py --server.port 8508
```

Then open your browser to `http://localhost:8508`

### Option 3: Test the System

```bash
python test_system.py
```

## 📖 Usage

### Interactive Dashboard

1. **Start the simulation** using the ▶️ button in the sidebar
2. **Adjust speed** (1x-10x) for faster results
3. **Monitor** real-time charts and portfolio metrics
4. **Analyze** performance in the Analytics tab
5. **Export** data from the Reports tab

### Backtesting

Run historical backtesting:

```bash
python backtesting.py
```

Or use the advanced backtesting with Backtrader:

```bash
python backtesting01.py
```

### Data Preprocessing

Preprocess your own data:

```bash
python preprocess.py
```

### Model Training

Train the LNN model using the Jupyter notebook:

```bash
jupyter notebook model4.ipynb
```

## ⚙️ Configuration

All configurations are centralized in `config.py`:

```python
# Trading Configuration
TRADING_CONFIG = {
    'initial_cash': 100000,      # Starting capital in ₹
    'window_size': 30,           # Lookback window for predictions
    'buy_threshold': 0.03,       # Signal threshold for buying
    'sell_threshold': -0.03,     # Signal threshold for selling
}

# Model Configuration
MODEL_CONFIG = {
    'input_size': 5,             # OHLCV features
    'hidden_size': 64,           # Hidden layer size
    'num_layers': 2,             # Number of LTC layers
}

# Performance Configuration
PERFORMANCE_CONFIG = {
    'update_interval': 0.1,      # Minimum seconds between updates
    'refresh_interval': 1.0,     # Dashboard refresh rate
}
```

## 📁 Project Structure

```
Trading_using_LNNs/
├── 📄 backend.py              # Core trading engine and LNN model
├── 📄 frontend.py             # Streamlit dashboard interface
├── 📄 config.py               # Centralized configuration
├── 📄 data.py                 # Data fetching from Yahoo Finance
├── 📄 preprocess.py           # Data preprocessing with indicators
├── 📄 trading.py              # Live trading integration
├── 📄 trading2.py             # Alternative trading interface
├── 📄 backtesting.py          # Simple backtesting framework
├── 📄 backtesting01.py        # Advanced backtesting with Backtrader
├── 📄 performance_monitor.py  # System performance monitoring
├── 📄 run_simulation.py       # Launcher script
├── 📄 test_system.py          # System testing utilities
├── 📓 model4.ipynb            # Model training notebook
├── 📓 backtesting.ipynb       # Backtesting analysis notebook
├── 📊 TCS_2020_present.csv    # Historical TCS stock data
├── 🧠 lnn_final_model.pth     # Trained LNN model weights
├── 📋 requirements.txt        # Python dependencies
├── 📋 .gitignore              # Git ignore rules
└── 📖 README.md               # This file
```

## 🧠 Model Details

### Liquid Neural Network (LNN)

The model uses **Liquid Time Constant (LTC)** cells, which are bio-inspired neural units with adaptive temporal dynamics:

```python
class LiquidTimeConstantLayer(nn.Module):
    def __init__(self, input_size, hidden_size):
        self.time_constant = nn.Parameter(torch.randn(hidden_size))
        self.W = nn.Linear(input_size + hidden_size, hidden_size)
    
    def forward(self, x, hidden):
        combined = torch.cat([x, hidden], dim=-1)
        new_hidden = torch.tanh(self.W(combined))
        tau = torch.sigmoid(self.time_constant)
        hidden = (1 - tau) * hidden + tau * new_hidden
        return hidden
```

### Key Features:

- **Adaptive Time Constants**: Each neuron learns its own temporal dynamics
- **Recurrent Architecture**: Maintains hidden state across time steps
- **Stacked Layers**: Multiple LTC layers for hierarchical feature extraction

### Technical Indicators Used:

| Indicator | Description |
|-----------|-------------|
| SMA | Simple Moving Average (14-day) |
| EMA | Exponential Moving Average (14-day) |
| RSI | Relative Strength Index (14-day) |
| MACD | Moving Average Convergence Divergence |
| Bollinger Bands | Volatility indicator |
| ATR | Average True Range |
| OBV | On-Balance Volume |

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

**This software is for educational and research purposes only.**

- This is NOT financial advice
- Past performance does not guarantee future results
- Trading stocks involves substantial risk of loss
- The authors are not responsible for any financial losses incurred

Always do your own research and consult with a qualified financial advisor before making investment decisions.

---

<p align="center">
  Made with ❤️ using PyTorch and Streamlit
</p>

