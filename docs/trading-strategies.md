# Trading Strategies - v204 Enhanced

## Overview
Multi-factor adaptive strategies tailored per asset class. Combines trend, momentum, volatility, volume, and regime information into a scored signal (buy/sell/hold).

## Key Indicators (implemented)
- RSI, MACD histogram, Bollinger %B, Stochastic, ATR, ADX, MFI, AO, AC, Chaikin, EOM, Force Index, Mass Index, TRIX, DPO, VWAP proxy
- Stochastic RSI, Ultimate Oscillator, Supertrend proxy, Hull MA, TEMA
- Ichimoku cloud proxy, Parabolic SAR proxy, TSI proxy (from earlier)
- Keltner Channel proxy, Williams %R, Commodity Channel Index (CCI) proxy (from v203)
- **New in v204:** Supertrend proxy, Donchian Channel proxy, Stochastic oscillator
- Multi-horizon trend (5/10/20/50/100/200) with SMA/EMA + adaptive weighting per regime/asset class
- Regime classification (trending / volatile_trending / high_vol / ranging)
- Anomaly detection with z-score, mass, extremes across indicators including new ones

## Asset-Class Specific Weighting
Refined weights emphasizing:
- Higher trend + Supertrend/Donchian for major/perp/layer
- Higher momentum + Stochastic / Williams for high_vol/meme
- Higher mean-reversion for stable

## Scoring & Signals
Composite tanh-normalized score with adaptive thresholds and anomaly dampening (now including Supertrend/Donchian/Stochastic extremes).

All signals informational only. Paper-trading focused. No execution.
