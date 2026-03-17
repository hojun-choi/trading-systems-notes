# trading-systems-notes

Notes on designing, operating, and reflecting on automated trading systems.

This repository is not meant to open-source profitable strategies or production live trading bots.  
Instead, it documents the architectural decisions, operational trade-offs, and execution lessons I learned while building and experimenting with automated trading systems.

## What this repository focuses on

- design notes for automated trading systems
- operational lessons from running trading bots
- execution structure and control flow
- risk controls and failure handling
- observability, logging, and operator intervention
- why some systems were designed conservatively
- why some strategy implementations remain private

## What this repository does not include

- live trading credentials
- proprietary strategy logic
- production trading code
- venue-specific operational details that would significantly reduce replication cost

## Why this repository exists

Many trading ideas are easy to describe.  
Building them into systems that can actually run, fail safely, and remain understandable under real operating conditions is much harder.

The purpose of this repository is to document that engineering side of trading systems.

Rather than focusing on strategy claims, I wanted to leave behind notes on questions such as:

- why a simpler structure was chosen at a given stage
- why some systems were built around conservative control
- why execution feasibility mattered more than headline conditions
- why observability was treated as part of the design rather than an afterthought
- why some projects taught more through failure than through profit

## Documents

### cex-arbitrage
- [Korean](docs/cex-arbitrage_KR.md)
- [English](docs/cex-arbitrage_EN.md)

### binance-flash-bot
- [Korean](docs/binance-flash-bot_KR.md)
- [English](docs/binance-flash-bot_EN.md)