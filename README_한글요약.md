# 트레이딩 레포 README 핵심 번역

---

## Vibe-Trading ⭐ 25.9k

**한 줄**: AI 개인 트레이딩 에이전트. 자연어 질문 → 리서치 → 전략 백테스트 → 선택적 자율 거래.

### 핵심 기능
- 자연어로 시장 질문하면 데이터 로드→전략 생성→백테스트→리포트까지 자동
- 멀티 에이전트 스웜: 투자위원회, 퀀트데스크, 리스크위원회 등 30개 팀 프리셋
- Shadow Account: 실제 브로커 거래 기록 업로드 → 전략 규칙 추출 → 섀도우 백테스트 → 규칙 위반/놓친 신호 리포트
- 알파 461개 내장 → 한 줄로 벤치마크
- 16개 메신저 연동: 텔레그램, 슬랙, 디스코드, 웹소켓, 이메일 등
- MCP 54개 도구 → Claude Desktop, Cursor 등에서 바로 호출
- 정기 리서치/백테스트 스케줄링

### 지원 시장
- A주, 홍콩/미국 주식, crypto, 선물, 외환, 인도 NSE/BSE

### 데이터 소스
- 무료 19개 소스 fallback 체인: yfinance, CCXT, OKX, Binance, Tushare, Eastmoney, mootdx 등
- 유료 QVeris 옵션

### 보안/안전
- 자금 보관 안함, 사용자가 설정한 한도 내에서만 거래
- instant kill switch, pre-trade advisory, audit ledger
- Docker 기본 non-root, API auth key 필수(원격 접속 시)

### 최신 업데이트 (2026-07)
- 2026-07-21: 데이터 로더 개선, OKX 심볼 fallback, MCP guard IPv6 대응
- 2026-07-20: Anthropic / SiliconFlow / iFlytek LLM 추가, MetaTrader 5 브로커 추가
- 2026-07-15: 10-PR 백테스트 정확성 패스, Portfolio Studio core
- 2026-07-14: Longbridge 데이터 소스, Streamable HTTP MCP, Windows 패치

### 빠른 시작 예시
```bash
pip install vibe-trading-ai

vibe-trading run -p "2024년 BTC-USDT 20/50 이동평균 교차 전략 백테스트하고 수익/낙폭 요약"

vibe-trading alpha bench --zoo gtja191 --universe csi300 --period 2018-2025 --top 20
```

---

## backtesting.py ⭐ 8.7k

**한 줄**: Python으로 트레이딩 전략 백테스트하는 단순한 라이브러리.

### 핵심 기능
- 10분 안에 SMA 전략 작성 가능
-Built-in optimizer (SAMBO 기반)
- OHLCV 데이터만 있으면 어떤 금융 상관도 가능
- 상세한 결과 지표: Sharpe, Sortino, Calmar, Max Drawdown, Kelly 등
- 인터랙티브 차트

### 설치
```bash
pip install backtesting
```

### 사용 예
```python
from backtesting import Backtest, Strategy
from backtesting.lib import crossover

class SmaCross(Strategy):
    def init(self):
        price = self.data.Close
        self.ma1 = self.I(SMA, price, 10)
        self.ma2 = self.I(SMA, price, 20)

    def next(self):
        if crossover(self.ma1, self.ma2):
            self.buy()
        elif crossover(self.ma2, self.ma1):
            self.sell()

bt = Backtest(GOOG, SmaCross, commission=.002, exclusive_orders=True)
stats = bt.run()
bt.plot()
```

### 최근 업데이트
- 2026-07-20: 갭 정지 손실 값 보존 버그 픽스
- 2025-08-15: v0.9.7 릴리즈

### 특징
- 단순한 Public API
- 빠른 실행
- pip로 바로 설치
- 복잡한 설정 없이 전략 아이디어 검증용으로 최적

---

## hftbacktest ⭐ 4.3k

**한 줄**: HFT/마켓메이킹 백테스트 및 라이브 트레이딩 봇. Level-2/3 오더북 기반.

### 핵심 기능
- Tick-by-tick 전체 시뮬레이션
- Level-2/3 오더북 재구성
- Feed·주문 latency 모델링
- 큐 위치 기반 주문 체결 시뮬레이션
- 다중 자산/거래소 백테스트
- 실제 Binance Futures / Bybit 라이브 트레이딩 가능 (Rust)
- Python 전략은 Numba JIT 컴파일

### 철학
> 백테스트가 실제 라이브 결과와 가까워야 다음 단계로 넘어갈 수 있다.  
> 과도하게 낙관적이거나 비관적인 시뮬레이션은 신뢰할 수 없다.

### 설치
```bash
pip install hftbacktest
```

### 샘플 전략 (마켓메이킹)
```python
@njit
def market_making_algo(hbt):
    asset_no = 0
    while hbt.elapse(10_000_000) == 0:
        depth = hbt.depth(asset_no)
        mid_price = (depth.best_bid + depth.best_ask) / 2.0
        # 예약 가격 = mid + alpha - risk
        reservation_price = mid_price + a * forecast - b * risk
        new_bid = reservation_price - half_spread
        new_ask = reservation_price + half_spread
        # 주문 수량 계산
        order_qty = np.round(notional_qty / mid_price / lot_size) * lot_size
```

### 최신 업데이트
- 2025-12-10: rust-v0.9.4 & py-v2.4.4 릴리즈
- 2026년 이후 커밋 없음

### 특징
- 가장 정밀한 HFT 시뮬레이터
- 복잡하지만 실제 시장 미시구조 반영
- Python 전략 + Rust 라이브 트레이딩

---

## 비교 요약

| 레포 | 별 | 복잡도 | 암호화폐 | 용도 |
|---|---|---|---|---|
| Vibe-Trading | 25.9k | 높음 | ✅ | AI 에이전트 자동 거래 + 리서치 |
| backtesting.py | 8.7k | 낮음 | ⚠️ 가능 | 전략 아이디어 빠른 검증 |
| hftbacktest | 4.3k | 매우 높음 | ✅ | HFT/마켓메이킹 정밀 시뮬레이션 |

### 당신에게
- **단순히 전략 검증**: backtesting.py
- **AI로 자동 거래 + 멀티에이전트**: Vibe-Trading
- **HFT/호가 기반 정밀 실험**: hftbacktest
