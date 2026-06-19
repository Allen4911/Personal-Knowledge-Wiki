---
draft: false
tags:
  - investment
  - ai
  - stock
  - semiconductor
---
# AI Stock

AI 관련 주식 투자를 위한 핵심 기업 분석 및 섹터 동향 정리 노트.

## 섹터 개요

AI 주식은 크게 세 계층으로 구분된다.

- **인프라 계층**: GPU·칩 설계, 데이터센터, 전력 인프라
- **플랫폼 계층**: 클라우드 AI 서비스(IaaS/PaaS), LLM API 제공
- **애플리케이션 계층**: AI SaaS, 엔터프라이즈 AI 도구, 수직 AI

투자 전략은 계층별 성숙도와 경쟁 구도에 따라 달라진다. 인프라 계층은 현재 가장 명확한 수익 모델을 갖고 있으며, 애플리케이션 계층은 고위험·고수익 구조다.

## 핵심 기업 분석

### NVIDIA (NVDA)

- **포지션**: AI 인프라의 사실상 표준 GPU 공급자
- **핵심 제품**: H100/H200/B200 GPU, CUDA 에코시스템, NIM 마이크로서비스
- **모아트**: CUDA 생태계 락인이 핵심. 소프트웨어 전환 비용이 하드웨어보다 높음
- **리스크**: AMD MI300X 경쟁, 중국 수출 규제, 고객(MSFT·META·GOOGL)의 자체 칩 개발
- **밸류에이션 관점**: PER 50~60배 구간에서 성장 프리미엄 정당성 재검토 필요

### Microsoft (MSFT)

- **포지션**: OpenAI 파트너십 기반 플랫폼 AI 공세
- **핵심 드라이버**: Azure AI 서비스, Copilot 상용화, GitHub Copilot 수익화
- **주목 지표**: Azure 성장률 내 AI 기여분(AI accelerated growth 항목)
- **리스크**: OpenAI 의존도, Copilot 실질 ROI 논란

### Meta Platforms (META)

- **포지션**: 오픈소스 LLaMA 전략으로 AI 생태계 주도권 확보 시도
- **핵심 드라이버**: 광고 최적화 AI(높은 즉각 ROI), Ray-Ban AI 안경, Llama 생태계
- **강점**: 광고 수익 모델이 AI 투자를 자체 조달 — 단기 현금흐름 훼손 제한적
- **관련 노트**: [[AI/LLM]]

### Alphabet (GOOGL)

- **포지션**: Gemini·TPU·클라우드 삼각 구조
- **리스크**: 검색 광고 잠식 우려(AI Overviews 도입 후 클릭률 변화 모니터링 필요)
- **기회**: TPU v5로 GPU 의존도 감소, Waymo 옵션 가치

### TSMC (TSM)

- **포지션**: AI 칩 제조의 유일한 첨단 파운드리
- **핵심**: N3/N2 공정 독점적 선도, CoWoS 패키징 기술
- **지정학 리스크**: 대만 리스크 프리미엄 — 포트폴리오 비중 상한선 설정 권장

### 반도체 소부장

| 기업 | 역할 | 핵심 포인트 |
|------|------|------------|
| ASML | EUV 장비 독점 | 장비 사이클 선행 지표 |
| Applied Materials | 증착·식각 장비 | 파운드리 CapEx와 직결 |
| SK하이닉스 | HBM3E 공급 | NVDA GPU당 HBM 탑재량 증가 수혜 |

## 투자 체크리스트

AI 주식 매수 전 확인 항목:

1. **실질 AI 매출 비중** — 전체 매출에서 AI가 차지하는 비중과 성장률 분리
2. **CapEx 방향** — 빅테크 CapEx 컨센서스 vs 실제 발표 (예: 메타 2025 $60~65B)
3. **GPU 수요 선행 지표** — CoreWeave·Lambda Labs 등 AI 클라우드 스타트업 대기 주문
4. **전력 인프라 병목** — 데이터센터 전력 확보 여부 (Vistra·Constellation Energy 연동)
5. **규제 리스크** — 미·중 반도체 수출통제 업데이트, EU AI Act 영향

## 섹터 전망 시나리오

**강세 시나리오**: 추론(inference) 수요가 훈련 수요를 초과하면서 엣지 AI 칩 수요 폭발. NVDA Blackwell 수주 지속, 전력 인프라 기업 동반 상승.

**약세 시나리오**: AI 투자 ROI 불확실성으로 빅테크 CapEx 삭감. 공급 과잉 전환 시 GPU 가격 하락 → NVDA 마진 압박.

**중립 시나리오**: 인프라 CapEx는 유지되나 애플리케이션 레이어 수익화 지연 → 밸류에이션 조정 국면.

## 관련 노트

- [[Investment/Market Analysis]] — 거시 환경과 AI 섹터 연동
- [[Investment/Portfolio]] — AI 비중 조절 전략
- [[Investment/US Stock]] — 미국 시장 전반 맥락
- [[Investment/ETF]] — AI 테마 ETF(QQQ, SOXX, BOTZ 등)
- [[AI/LLM]] — LLM 기술 동향이 투자 판단에 미치는 영향
- [[AI/AI Tools & Reviews]] — AI 도구 실사용 관점 참고
