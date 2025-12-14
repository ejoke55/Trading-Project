# GitHub Systematic Trading Repositories Research

## Executive Summary

After researching public GitHub repositories for systematic forex and indices trading, I've identified several **genuinely useful** resources. However, a critical finding: **most repositories provide frameworks and tools rather than profitable "copy-paste" strategies**. Successful trading requires adapting these tools to your own tested approach.

---

## Top Tier Repositories (Highly Recommended)

### 1. Awesome Systematic Trading (Curated Lists)
| Repository | Stars | Description |
|------------|-------|-------------|
| [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) | 3.2k+ | Comprehensive list covering Crypto, Stocks, Futures, Options, CFDs, and **FX** |
| [paperswithbacktest/awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading) | 600+ | Strategies, books, and tutorials with regular updates |
| [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) | High | Quantitative finance libraries and resources |

**Why useful:** These are meta-resources that point you to the best tools. Start here to discover what's available.

---

### 2. Backtesting Frameworks (Essential for Validation)

| Repository | Stars | Best For |
|------------|-------|----------|
| [Backtesting.py](https://github.com/kernc/backtesting.py) | 7.6k+ | Forex, stocks, crypto - any OHLC data |
| [Backtrader](https://github.com/mementum/backtrader) | 20k+ | Event-driven backtesting with live trading |
| [VectorBT](https://github.com/polakowo/vectorbt) | 4k+ | High-performance vectorized backtesting |

**Why essential:** Never trade a strategy without backtesting. These are battle-tested frameworks.

---

### 3. Complete Trading Strategy Implementations

#### [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) - Python Strategies
**Forex-Relevant Strategies:**
- **London Breakout** - Specifically designed for FX, exploits timezone information gaps
- **MACD Oscillator** - Classic momentum strategy
- **RSI** - Overbought/oversold momentum
- **Bollinger Bands** - Volatility-based entries/exits
- **Parabolic SAR** - Trend following with stop-and-reverse
- **Dual Thrust** - Opening range breakout with dynamic thresholds
- **Heikin-Ashi** - Noise-filtered trend identification

**Indices-Relevant Strategies:**
- **Pair Trading** - Statistical arbitrage (works with correlated indices)
- **VIX Calculator** - Volatility index for any options market
- **Monte Carlo Simulation** - Risk modeling

**Warning from author:** "All scripts contain assumptions of frictionless trades" - real spreads/slippage will impact results significantly.

---

#### [robcarver17/pysystemtrade](https://github.com/robcarver17/pysystemtrade) - Professional Futures Trading
- Open-source version of the engine from the book "Systematic Trading" by Rob Carver
- Designed specifically for **futures trading** (indices like S&P 500, etc.)
- Interactive Brokers integration for live trading
- Framework for building your own systematic strategies
- **Best for:** Serious traders willing to learn the system

---

### 4. MetaTrader Integration (Forex-Specific)

| Repository | Description | Verdict |
|------------|-------------|---------|
| [EA31337/EA31337](https://github.com/EA31337/EA31337) | Multi-strategy robot for MT4/MT5 | **Most complete** - ships with optimized EURUSD parameters |
| [Zsunflower/Monn](https://github.com/Zsunflower/Monn) | Python MT5 bot with multiple strategies | Good for custom strategy development |
| [mhallsmoore/qsforex](https://github.com/mhallsmoore/qsforex) | Event-driven forex backtesting via OANDA | Tick-resolution backtesting |

---

### 5. Professional-Grade Platforms

| Repository | Language | Best For |
|------------|----------|----------|
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | C#/Python | Full algorithmic trading platform |
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | Python/Rust | High-performance, low-latency |
| [StockSharp/StockSharp](https://github.com/StockSharp/StockSharp) | C# | Stocks, forex, crypto, options |

---

## Strategy-Specific Recommendations

### For Forex Trading

1. **Start with:** [Backtesting.py](https://github.com/kernc/backtesting.py) for quick prototyping
2. **Study strategies from:** [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) (London Breakout, etc.)
3. **For MT4/MT5 automation:** [EA31337](https://github.com/EA31337/EA31337)
4. **For OANDA integration:** [qsforex](https://github.com/mhallsmoore/qsforex)

### For Indices Trading (S&P 500, etc.)

1. **Framework:** [pysystemtrade](https://github.com/robcarver17/pysystemtrade) - built for futures
2. **Strategies:** Trend-following, momentum, mean-reversion from curated lists
3. **Data:** Use Interactive Brokers or Polygon.io for quality data

---

## Critical Warnings

### What GitHub Repos WON'T Give You:
- **A guaranteed profitable strategy** - markets are competitive
- **Optimized parameters for current markets** - conditions change
- **Risk management tailored to your capital** - this is personal

### Common Pitfalls:
1. **Overfitting** - Strategies that look great in backtests often fail live
2. **Survivorship bias** - Only "successful" strategies get published
3. **Frictionless assumptions** - Real spreads, slippage, and commissions matter
4. **Curve fitting** - Parameters optimized on past data may not work forward

### From EA31337 Documentation:
> "We strongly advise thorough demo testing or backtesting before attempting live trading with new settings. Each symbol and broker combination can behave differently."

---

## Recommended Learning Path

### Phase 1: Foundation (Weeks 1-4)
1. Study [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) Jupyter notebooks
2. Install [Backtesting.py](https://github.com/kernc/backtesting.py) and run examples
3. Read Robert Carver's "Systematic Trading" book (pairs with pysystemtrade)

### Phase 2: Development (Weeks 5-12)
1. Pick 2-3 strategies from research
2. Backtest on forex pairs and index CFDs/futures
3. Walk-forward test (train on old data, test on new)
4. Paper trade for at least 1-3 months

### Phase 3: Live Trading
1. Start with minimum position sizes
2. Track actual vs. expected performance
3. Iterate and improve

---

## Quick Start Commands

```bash
# Clone essential repositories
git clone https://github.com/kernc/backtesting.py.git
git clone https://github.com/je-suis-tm/quant-trading.git
git clone https://github.com/robcarver17/pysystemtrade.git

# Install backtesting framework
pip install backtesting

# For MT5 integration
pip install MetaTrader5
```

---

## Sources

- [awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading)
- [quant-trading strategies](https://github.com/je-suis-tm/quant-trading)
- [pysystemtrade](https://github.com/robcarver17/pysystemtrade)
- [Backtesting.py](https://github.com/kernc/backtesting.py)
- [EA31337 Forex Robot](https://github.com/EA31337/EA31337)
- [StockSharp Platform](https://github.com/StockSharp/StockSharp)
- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant)
- [GitHub systematic-trading topic](https://github.com/topics/systematic-trading)
- [GitHub algorithmic-trading topic](https://github.com/topics/algorithmic-trading)
