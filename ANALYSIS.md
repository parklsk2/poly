# Polymarket AI 트레이딩 툴 분석 보고서

> 작성일: 2026-07-07 · 요청: "imnotmiller의 글 분석 + Polymarket 거래 툴 구현 가능성 검토"

## 0. 전제: 분석 대상에 대해

요청하신 **imnotmiller** 계정은 26개 이상의 검색 변형(영/한, X·Threads·Instagram·Bluesky·Reddit·YouTube·GitHub·네이버·티스토리·디시인사이드 등)으로 추적했지만 **웹 색인에 전혀 존재하지 않았습니다.** 이 분석 환경은 클라우드 원격 컨테이너라서 사용자의 브라우저 탭에 접근할 수 없고, X(트위터)는 비로그인 크롤링이 차단되어 있으며 네이버는 검색 크롤러를 차단하므로, **소규모·신규 계정이라면 흔적 없이 존재할 수 있습니다** (가장 유력한 설명).

다만 "Polymarket에서 거래하는 툴"이라는 설명과 정확히 일치하는, 2026년 상반기 X에서 크게 바이럴된 **"AI 에이전트 폴리마켓 자동매매" 글 생태계**가 특정되었고, imnotmiller의 글은 이 계열의 원문·번역·요약일 가능성이 매우 높습니다. 본 보고서는 이 생태계 전체를 분석 대상으로 삼았습니다. 원문 링크를 주시면 해당 글 기준으로 재검증 가능합니다.

참고: 2026년 폴리마켓 뉴스에서 유일하게 유명한 "Miller"는 **CFTC 신임 집행국장 David Miller**(2026-03-02 취임, 예측시장 내부자거래 단속 선언 — [Fortune](https://fortune.com/2026/04/01/cftc-insider-trading-polymarket-kalshi-david-miller/))입니다. "imnotmiller"(나는 밀러가 아니다)는 이에 대한 농담성 핸들일 가능성이 있으나 근거는 없는 추정입니다.

---

## 1. 요점 정리: 바이럴 글들이 말하는 "툴"의 실체

### 1-1. 대표 글 3개

| 글 | 저자 | 핵심 주장 |
|---|---|---|
| "Hermes + Polymarket — how i built a self-learning BTC up/down trading agent" ([Substack](https://movez.substack.com/p/hermes-polymarket-how-i-built-a-self), 2026-04-30) | @0xMovez (팔로워 ~3만) | Hermes 에이전트 + Claude Opus 4.7로 BTC 업다운 마켓 자동매매, "$100 → $5,000" |
| "28 tools under the hood of bot that made $1M on Polymarket" (X 아티클, 2026-04-21) | @antpalkin | 폴리마켓에서 $1M 번 봇(@coinman2)의 6-레이어/28개 툴 스택 역설계 |
| @0xPhilanthrop 스레드 | @0xPhilanthrop | "$5.99 Hetzner VPS + Hermes CLI + Opus 4.7 + Binance/Polymarket API + 텔레그램"으로 $100 → $797,186 (3일, +363%) |

### 1-2. 툴의 구조 (글들이 공통으로 설명하는 아키텍처)

**전략 핵심 — 레이턴시(지연) 아비트리지:**
1. Binance 현물 WebSocket으로 BTC/ETH 실시간 가격 구독
2. 가격이 움직이면 폴리마켓 5분/15분 "Up/Down" 바이너리 마켓의 이론 확률을 재계산
3. 폴리마켓 오더북 가격이 아직 반영 전(지연)이면 그 괴리를 계산
4. Kelly 기준(주로 ¼ Kelly)으로 베팅 사이즈 결정 → CLOB API에 서명된 GTC 주문 발사
5. 수 초 뒤 오더북이 따라잡으면 청산. 하루 200~600회 반복

**6-레이어 스택 (@antpalkin 글 기준):**
- ① 데이터: Polymarket CLOB API, py-clob-client, Gamma API, 오더북 WebSocket, Polygon RPC, Binance WebSocket
- ② AI 두뇌: Claude API + 구조화 프롬프트 (httpx 비동기 호출)
- ③ 수학: 기대값(EV), Kelly 기준, 베이즈, 로그수익률, NumPy
- ④ 실행: GTC 주문, 잔고 체크, SQLite, web3.py
- ⑤ 모니터링: 텔레그램 봇, 로깅, 에러 복구
- ⑥ 인프라: Python/asyncio, $5/월 VPS, systemd, Git
- ("28개 툴"은 EV·Kelly 같은 *개념*까지 툴로 세어 부풀린 숫자)

**"자가학습(self-learning)"의 실체:** 그래디언트 학습/ML이 아닙니다. Hermes 에이전트가 (a) 거래 후 결과를 일지로 기록하고, (b) 스킬 파일(SKILL.md)을 스스로 작성/수정하고, (c) 파라미터를 조정하는 **LLM 기반 사후 저널링**입니다. 기반이 된 오픈소스 봇(JLowo/gengar_polymarket_bot)의 README조차 "진짜 머신러닝은 없다"고 인정합니다.

**Movez 가이드의 실제 제작 방식:** 코드를 직접 짜지 않고, 기존 GitHub 봇 레포(gengar_polymarket_bot 등)를 Hermes에 먹여서 "CLOB v2에 맞게 로직을 다시 쓰게" 시킨 것. 즉 **LLM 에이전트로 오픈소스 봇을 리팩토링한 것**이 툴의 본체입니다.

---

## 2. 사실 검증: 진짜인 것 vs 과장/거짓

### ✅ 검증된 사실 (온체인/복수 출처)

- **@coinman2 지갑($1.1M 수익)은 실존.** 폴리마켓 공식 크립토 리더보드 6위, **+$1,127,138 수익 / 거래대금 $79.4M / 승률 54.8%** (predictparity.com 교차 확인). 약 90일간 BTC/ETH 5분·15분 업다운 마켓 초단타.
- **레이턴시 아비트리지는 실재했던 수익 엔진.** 2024-04~2025-04 아비트리지 봇 누적 수익 ~$40M (Yahoo Finance/Finance Magnates). $313 → $414,000 사례 등 보도 다수. 폴리마켓이 이를 죽이려고 수수료 구조를 바꿀 만큼 실재했음.
- **기술 스택 자체는 평범하고 실현 가능** (아래 3장).

### ❌ 과장/반박된 것

- **승률 부풀리기:** 바이럴 글들의 "85~98% 승률"은 coinman2의 검증된 **54.8%** 와 정면 모순. 실체는 얇은 엣지(수익/거래대금 ≈ 1.4%)의 대량 반복.
- **"$5 → $570만 (Claude로 축구 7만 회 예측)"** — Cybernews가 반박. 실체는 스포츠 중계 지연(15~40초) 아비트리지 봇 이야기가 와전된 것.
- **"Claude에게 $1,000 줬더니 48시간에 $14,216 (+1,322%)"** — 스크린샷 외 어떤 검증도 없음. 지갑 공개·전략 공개 전무.
- **학술적 반증 (가장 중요):** Prediction Arena 벤치마크([arXiv:2604.07355](https://arxiv.org/abs/2604.07355), Arcada Labs+Harvard) — 프론티어 LLM 6개에 각 $10,000을 주고 57일간(2026-01~03) Kalshi/Polymarket 실거래를 시켰더니 **전 모델이 손실** (Kalshi -16~-31%, Polymarket 평균 -1.1%). 유일한 플러스는 페이퍼 트레이딩이었음.
- **222M 거래 분석(Della Vedova 2026, Bloomberg 인용):** 예측을 잘 맞히는 트레이더가 오히려 **마이너스** 수익 (늦게 진입해 나쁜 가격을 받음). 수익은 예측력이 아니라 **실행 속도**(자동화 봇이 계약당 2.52센트 가격 개선)에서 나옴.
- **수익 집중:** WSJ — 상위 0.1% 계정(2,000개 미만)이 전체 수익의 67%(~$5억) 독식, 유저 70%+ 손실. 학술 연구(SSRN 6443103) — 68.8% 손실, 상위 1%가 수익의 76.5%. 상위 20개 지갑 중 14개가 봇 (Bloomberg).
- **폴리마켓 가짜 마케팅 스캔들 (WSJ 2026-06-23):** 폴리마켓이 크리에이터들에게 월 $2,000~3,000을 주고 **가짜 대박 영상 ~$1.9M어치**를 연출 (약 70%는 가짜 복제 사이트 'poiymarket.com'·테스트 서버에서 촬영). 영상 속 "$90만 수익" 베팅을 실제로 했다면 $16.6만 손실이었음. CFTC 조사 진행 중. → **"폴리마켓으로 쉽게 번다" 콘텐츠 생태계 자체가 오염되어 있음.**

### ⚠️ 결정적 구조 변화: 그 전략은 이미 막혔다

- **2026-01-05~08: 폴리마켓이 15분 크립토 마켓에 동적 테이커 수수료 도입** — 목적이 명시적으로 "레이턴시 아비트리지 무력화". 수수료가 50¢ 부근(아비트리지가 작동하는 바로 그 지점)에서 최대 ~1.6~3%로 정점 → 전형적 아비트리지 마진을 초과. 수수료의 20%는 메이커 리베이트로 재분배되어 기존 봇(메이커)을 더 유리하게 만듦.
- 이후 2026-02~03에 스포츠·전 크립토 시간대·정치 등 10개 카테고리로 수수료 확대 (메이커는 0%).
- 아비트리지 기회 지속시간: ~12초(2024) → ~2.7초(2026 Q1) 수준으로 압축 (블로그발 통계라 정확도는 낮지만 방향성은 복수 출처 일치). 수익의 73%는 100ms 미만 실행 봇이 가져감 — **$5 VPS + LLM 호출(수백 ms~수 초)로는 속도 경쟁 자체가 불가능.**
- **2026-04-28: CLOB V2 전면 업그레이드** — 매칭 엔진 재작성으로 고스트 필/지연 추가 제거. 담보도 USDC.e → pUSD로 교체.

**요약: 글들이 파는 꿈(레이턴시 아비트리지)은 2024~25년에는 진짜였고, 2026년 1월 수수료 도입 + 4월 V2 업그레이드로 신규 진입자에게는 사실상 닫혔습니다. "지금도 열려 있다"는 글들은 대부분 VPS·툴·API 판매용 콘텐츠 마케팅입니다.**

---

## 3. 구현 가능성 (기술): 결론 — **구현 자체는 충분히 가능**

### 3-1. 공식 API/SDK (2026-07 기준, 검증 완료)

| 구성요소 | 내용 |
|---|---|
| CLOB API | `https://clob.polymarket.com` — 주문 생성/취소, 오더북. 읽기는 공개, 거래는 인증 필요 |
| Gamma API | `https://gamma-api.polymarket.com` — 마켓/이벤트 검색 (무인증, limit 500) |
| Data API | `https://data-api.polymarket.com` — 포지션·체결·리더보드 (무인증) |
| WebSocket | `wss://ws-subscriptions-clob.polymarket.com/ws/` (오더북), RTDS `wss://ws-live-data.polymarket.com` (**Binance/Chainlink 가격까지 폴리마켓이 직접 스트리밍**) |
| SDK | `py-clob-client-v2`(Python), `@polymarket/clob-client-v2`(TS), 통합 `Polymarket/py-sdk`(신규 권장). **구 py-clob-client(V1)는 4/28 이후 프로덕션에서 작동 불가** |
| 인증 | L1: 지갑 개인키 EIP-712 서명 → L2: API key/secret/passphrase HMAC. 무료 발급 |
| 주문 | GTC/GTD/FOK/FAK (전부 리밋 주문). 시장가성 주문 최소 $1, 지정가 잔량 최소 5주 |
| 정산 | 5분/15분/시간 단위 크립토 업다운은 Chainlink Data Streams + Automation으로 온체인 자동 정산 |
| 레이트리밋 | POST /order 기준 3,500회/10초 버스트 — 개인 봇에는 충분 |

에이전트 프레임워크 옵션:
- **Hermes Agent** (NousResearch, MIT, 2026-02-25 출시, ~19만 스타): `curl ... | bash` 원라인 설치, 텔레그램 게이트웨이·크론·스킬 시스템 내장. 글들이 쓰는 바로 그 툴. 폴리마켓 연동은 `hermes-pmxt`(pmxt = "예측시장의 CCXT", 17개 거래소 지원) 또는 공식 `Polymarket/agent-skills` 문서로.
- **OpenClaw** (구 Clawdbot/Moltbot): 폴리마켓 스킬(chainstacklabs/polyclaw) 존재하나 **보안 이력 최악** — 63일간 CVE 138개, 마켓플레이스에서 악성 크립토 스킬 341개 적발(~12%가 멀웨어, 지갑 키 탈취). 비추천.
- **직접 구현**: py-sdk + asyncio로 2장의 6-레이어 스택을 그대로 재현 가능. 공식 `Polymarket/agents` 프레임워크는 2026-05-11 아카이브됨 → 후속은 `Polymarket/agent-skills`.

### 3-2. 예상 비용

- VPS $4~7/월 (1vCPU/2GB면 충분) + Claude API $20~60/월 (경량 사용, 프롬프트 캐싱 전제. 매 사이클 LLM 호출하는 상시 스캐닝은 훨씬 비쌈 — 무료 기술지표 필터를 앞단에 두고 LLM은 최종 판단만 하게 하는 구조가 정석) + 폴리마켓 API 무료
- **함정 1:** 폴리마켓 CLOB의 Cloudflare가 **데이터센터 IP의 주문 POST를 차단** → VPS에서 실주문을 내려면 주거용(residential) 프록시가 사실상 필요 (Chainstack 공식 문서 명시)
- **함정 2:** 자율 LLM 에이전트가 도는 VPS에 지갑 개인키를 두는 것 자체가 공격면 (프롬프트 인젝션, 악성 스킬). 전용 소액 지갑 + 주문 확인 게이트 필수

### 3-3. 하지만: "구현 가능" ≠ "수익 가능"

- 글들이 묘사하는 수준(공개 API + 오픈소스 봇 + LLM 리팩토링)은 **주말 프로젝트로 충분히 구현 가능**
- 그러나 그 코드가 벌던 돈의 원천(레이턴시 아비트리지)은 수수료 도입으로 닫혔고, 남은 엣지는 서브-100ms 인프라를 가진 기존 봇들이 점유
- LLM의 "예측"으로 이기는 길은 학술 벤치마크에서 전 모델 손실로 반증됨
- 현실적 기대치: **잘 만들어도 수수료+스프레드만큼 서서히 잃는 봇**이 기본값. 검증된 수익자(coinman2)조차 승률 54.8%의 박리다매였음

---

## 4. 한국 사용자 관점의 중대 리스크 (임계 정보)

기술보다 이쪽이 훨씬 큰 문제입니다 (2026-07-07 기준):

1. **경찰 수사 진행 중:** 강원경찰청 사이버수사과가 경찰청 본청 의뢰로 **국내 폴리마켓 이용자를 도박죄(형법 246조)로 전국 단위 입건·소환 중** (한경 2026-06 단독). 국내 거래소의 USDC 입출금 기록 역추적으로 이용자를 특정 — 업비트→폴리마켓 자금 경로는 수사기관에 전부 보임. 단순도박 벌금 1천만원 이하, **상습도박(봇 자동매매는 상습성 입증에 불리하게 작용할 소지) 3년 이하 징역**. 아직 기소·판례는 없어 법리 다툼 여지는 있음.
2. **방송미디어통신심의위원회(방미심위)가 사행성 심의 중:** 2026-05 심의 착수, **2026-07-06 통신소위에서 즉시 차단 대신 의견진술 기회 부여 결정** — 접속차단(시정요구) 여부 결정이 임박한 상태. 현재는 지오블록 없음(한국어 페이지까지 운영 중).
3. **트래블룰 강화:** 2026-08-20부터 100만원 미만 포함 **모든** 거래소 출금에 트래블룰 적용. 업비트 USDC 출금은 이더리움/솔라나만 지원(폴리곤 미지원) → 등록된 개인지갑(메타마스크 등) 경유 후 폴리마켓 브리지 입금.
4. **VPN:** 현재 불필요하나, 폴리마켓 ToS 2.1.4가 우회 금지(적발 시 계정 정지·출금 동결). 향후 국내 차단 시 VPN 접속 자체는 죄가 아니지만 베팅은 여전히 도박죄 리스크.
5. **세금/몰수:** 가상자산 과세는 2027-01-01로 유예. 단, 도박으로 판정되면 수익금 몰수·추징 대상.

**→ 실거래 봇을 한국에서 돌리는 것은 기술 문제가 아니라 형사 리스크 문제입니다.**

---

## 5. 종합 결론 및 권고

1. **글의 요점**: "오픈소스 봇 + Hermes/Claude 에이전트 + $5 VPS로 폴리마켓 업다운 마켓 자동매매 → 소액이 수천 배" — 스택 설명은 대체로 사실이지만, 수익 주장은 검증된 사례(coinman2, 승률 54.8%)를 제외하면 과장·미검증·마케팅이 대부분이고, 핵심 전략은 2026년 수수료 개편으로 이미 막혔습니다.
2. **구현 가능성**: 기술적으로는 **가능** — 공식 API·SDK·문서·참고 오픈소스가 모두 공개되어 있고 비용도 월 3~10만원 수준. 다만 데이터센터 IP 차단, 개인키 보안, LLM 비용 구조 같은 실무 함정이 있습니다.
3. **수익성**: 신규 진입자가 이 글들의 전략을 그대로 구현해 돈을 벌 확률은 낮습니다. 학술 데이터가 일관되게 보여주는 결론: 이기는 것은 예측력이 아니라 인프라 속도이며, 그 자리는 이미 점유되어 있습니다.
4. **한국에서의 실거래는 현재 진행형인 경찰 수사·차단 심의 때문에 비권장.** 만들고 싶다면 **페이퍼 트레이딩(모의투자) 모드**로 구현하는 것이 합법적이고 안전한 경로입니다 — 실제로 이 장르에서 유일하게 정직했던 글(learnwithmeai, 18일 2.1x)도 가상 자금 페이퍼 트레이딩이었습니다. Kalshi(미국 CFTC 규제, 한국인 가입 불가)나 향후 국내 규제 동향을 지켜보는 것도 방법입니다.

## 부록: 주요 출처

- 기술: [docs.polymarket.com](https://docs.polymarket.com/) · [py-sdk](https://github.com/Polymarket/py-sdk) · [agent-skills](https://github.com/Polymarket/agent-skills) · [parlay.run API 가이드](https://www.parlay.run/polymarket-api) · [Hermes Agent](https://github.com/NousResearch/hermes-agent) · [hermes-pmxt](https://github.com/0xharryriddle/hermes-pmxt) · [polyclaw](https://github.com/chainstacklabs/polyclaw)
- 바이럴 원문: [Movez Substack](https://movez.substack.com/p/hermes-polymarket-how-i-built-a-self) · [antpalkin X 아티클](https://x.com/antpalkin/article/2046654122892403188) · [MEXC "I Rebuilt It"](https://www.mexc.com/news/1143310)
- 반증: [Prediction Arena (arXiv:2604.07355)](https://arxiv.org/abs/2604.07355) · [Cybernews 반박](https://cybernews.com/ai-news/viral-ai-trading-debunk-model-lost-money-polymarket-kalshi/) · [Debunking the Polymarket Dream](https://fglancszpigel.medium.com/debunking-the-polymarket-dream-d67ba3922e4b) · [SSRN 6443103](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6443103) · Bloomberg 2026-04-28 · WSJ 2026-06-23 (가짜 베팅)
- 수수료/구조 변화: [The Block — 테이커 수수료](https://www.theblock.co/post/384461/polymarket-adds-taker-fees-to-15-minute-crypto-markets-to-fund-liquidity-rebates) · [V2 마이그레이션](https://docs.polymarket.com/v2-migration)
- 한국: [시사저널 — 방미심위 심의](https://www.sisajournal.com/news/articleView.html?idxno=378820) · 한국경제 2026-05-21, 2026-06-05 · [법률사무소 번화 칼럼](https://bh-law.kr/ko/news/column/polymarket-korea-legal-issues-defense) · 업비트 공지 (USDC 네트워크/트래블룰)
