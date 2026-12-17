# AIxTech Crypto Trading System v204-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Supertrend proxy, Donchian Channel proxy, Stochastic oscillator, enhanced volume profile awareness, refined multi-horizon adaptive weighting), advanced anomaly detection, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v203 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v203:

- Added Supertrend proxy for trend-following direction and position signals
- Added Donchian Channel proxy for breakout and range detection
- Added Stochastic oscillator for momentum extremes
- Refined multi-horizon trend confluence with further adaptive weighting based on regime and asset class
- Improved anomaly detection incorporating new indicators (Supertrend extremes, Donchian breaks, Stochastic extremes)
- Strengthened zero-trust security: expanded secret redaction (more exchange APIs, wallet connect), additional OHLC gap checks, refined AuditLog key rotation
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility, inspired by zeekiankok92 AI harness patterns

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
