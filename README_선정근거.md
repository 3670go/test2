# 트레이딩퀀트 레포 묶음

목적: 우리 prebuy/postbuy 관측기, orderbook 상태계산, replay/label 검증 참고용.

저장 기준:
- orderbook/microstructure/imbalance
- replay/backtest/label
- agent-based market simulation
- crypto/orderflow 참고

포함 레포:
- hftbacktest: L2/L3 orderbook replay, queue position, latency, fill simulation 기준선
- example-hftish: order book imbalance 기반 간단 예제
- HFT-Orderbook: limit order book 자료구조 참고
- vectorbt: first-hit/breakout label 및 대량 replay 참고
- freqtrade: crypto bot 구조 중 orderflow/public trades 문서와 데이터프레임 구조 참고
- abides: agent-based discrete event market simulation 참고
- pyziabm: zero-intelligence agent-based limit order book 모델 참고

제외/보류:
- mlfinlab: 개념은 참고 가능하지만 현재 GitHub labeling 핵심 함수가 stub/pass라 즉시 코드 의존 대상 아님
- hummingbot: 완성형 자동매매 프레임워크라 현재 관측기 목적에는 과대함. 필요 시 connector/orderbook 구조만 나중에 별도 확인

주의:
- 우리 수식 중 관측변수는 유지하되, 손가중치 결정식은 이 레포들로도 정당화되지 않는다.
- 이 폴더는 참고용 외부 레포다. 우리 실제 코드는 여기서 수정하지 않는다.
