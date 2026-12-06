# trading-systems-notes

자동매매 시스템을 설계하고 운영하면서 배운 점을 정리하는 문서 저장소입니다.

이 저장소는 수익 전략이나 production live trading bot의 전체 구현을 공개하는 목적이 아닙니다.  
대신 자동매매 시스템을 만들고 실험하는 과정에서 중요하게 느꼈던 architecture, execution structure, operational trade-off, design decision을 문서로 남깁니다.

## 이 저장소가 다루는 것

- 자동매매 시스템 설계 노트
- 봇 운영 과정에서의 시행착오와 운영 관점
- execution structure와 control flow
- risk control과 failure handling
- observability, logging, operator intervention
- 왜 어떤 시스템은 보수적으로 설계했는지
- 왜 일부 전략 구현은 공개하지 않기로 했는지

## 이 저장소에 포함하지 않는 것

- live trading credential
- proprietary strategy logic
- production trading code
- replication cost를 크게 낮출 수 있는 venue-specific operational detail

## 왜 이 저장소를 만드는가

많은 trading idea는 설명 자체는 어렵지 않습니다.  
하지만 그것을 실제로 돌아가게 만들고, 예상치 못한 상황에서 안전하게 실패하게 만들고, 운영자가 계속 이해할 수 있는 구조로 만드는 것은 전혀 다른 문제였습니다.

이 저장소의 목적은 그런 **자동매매 시스템의 엔지니어링 측면**을 기록하는 것입니다.

즉, 단순히 “어떤 전략이 있었다”보다 아래와 같은 질문에 대한 답을 남기고 싶었습니다.

- 왜 어떤 시점에는 더 단순한 구조를 선택했는가
- 왜 어떤 시스템은 보수적인 제어를 중심으로 설계했는가
- 왜 headline condition보다 execution feasibility를 더 중요하게 봤는가
- 왜 observability를 부가 기능이 아니라 설계 요소로 취급했는가
- 왜 어떤 프로젝트는 수익보다 실패와 실험을 통해 더 많은 것을 가르쳐줬는가

## 문서

### cex-arbitrage
- [한국어](docs/cex-arbitrage_KR.md)
- [English](docs/cex-arbitrage_EN.md)

### binance-flash-bot
- [한국어](docs/binance-flash-bot_KR.md)
- [English](docs/binance-flash-bot_EN.md)

### crosscarry-lab
- [한국어](docs/crosscarry-lab_KR.md)
- [English](docs/crosscarry-lab_EN.md)
- 공개 아키텍처·화면 저장소: [hojun-choi/crosscarry-lab-public](https://github.com/hojun-choi/crosscarry-lab-public)

### hyper-trade
- [한국어](docs/hyper-trade_KR.md)
- [English](docs/hyper-trade_EN.md)
- 공개 아키텍처·화면 저장소: [hojun-choi/hyper-trade-public](https://github.com/hojun-choi/hyper-trade-public)
