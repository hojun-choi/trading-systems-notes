# trading-systems-notes

A documentation repository for lessons learned while designing and operating automated trading systems.

The goal of this repository is not to publish profitable strategies or complete production trading bot implementations.  
Instead, it records the architecture, execution structure, operational trade-offs, and design decisions that mattered most while building and experimenting with automated trading systems.

## What this repository covers

- Design notes on automated trading systems
- Operational lessons and failure modes observed in practice
- Execution structure and control flow
- Risk control and failure handling
- Observability, logging, and operator intervention
- Why certain systems were designed conservatively
- Why some strategy implementations are intentionally kept private

## What this repository does not include

- Live trading credentials
- Proprietary strategy logic
- Production trading code
- Venue-specific operational details that materially lower replication cost

## Why I maintain this repository

Many trading ideas are easy to describe on paper.  
Turning them into something that can run reliably, fail safely in unexpected states, and stay understandable to the operator is a very different problem.

This repository records the **engineering side of automated trading systems**.

Rather than simply saying "I built strategy X," I wanted to leave clear answers to questions like:

- Why did I choose a simpler architecture at a given stage?
- Why did I prioritize conservative control over faster reactions?
- Why did execution feasibility matter more than headline price conditions?
- Why did I treat observability as part of the design rather than an afterthought?
- Why did some projects teach me more through bottlenecks and failures than through profit?

## Notes

### cex-arbitrage
- [English](docs/cex-arbitrage_EN.md)
- [한국어](docs/cex-arbitrage_KR.md)

### binance-flash-bot
- [English](docs/binance-flash-bot_EN.md)
- [한국어](docs/binance-flash-bot_KR.md)

### crosscarry-lab
- [English](docs/crosscarry-lab_EN.md)
- [한국어](docs/crosscarry-lab_KR.md)
- Public architecture & UI showcase: [hojun-choi/crosscarry-lab-public](https://github.com/hojun-choi/crosscarry-lab-public)

### hyper-trade
- [English](docs/hyper-trade_EN.md)
- [한국어](docs/hyper-trade_KR.md)
- Public architecture & UI showcase: [hojun-choi/hyper-trade-public](https://github.com/hojun-choi/hyper-trade-public)
