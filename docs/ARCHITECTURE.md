# Architecture Overview - v204 Enhanced

## High-Level Design
Modular paper-only system with enhanced strategy (Supertrend, Donchian, Stochastic proxies) and security layers (per-event key rotation, expanded redaction, stronger integrity and validation).

## Security Principles
Zero-trust: no hardcoded secrets, comprehensive redaction (exchanges, wallets, AI keys, L2/L3, modular DA, hardware, wallet connect), HMAC-Merkle audit logs with sequence integrity, rate limiting, circuit breakers, enhanced OHLC validation, input sanitization.

Synthetic data default. Educational/research only.
