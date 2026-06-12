<div align="center">

# 🧭 Unit Economics Distilled

**"전사 매출이 크는 것과, 고객 한 단위의 경제가 양수이고 그 양수가 규모에서 유지되는 것은 다르다"**

<br/>

> *"대시보드 지표를 보는 것과, 이 사업이 구조적으로 돈을 버는 기계인지 단위 수준에서 판정하는 것은 다르다"*

LTV = m/c가 이탈률에서 어떻게 유도되는지, CAC에 무엇을 넣고 빼는지가 만드는 조작 여지,
코호트가 평균의 거짓말을 어떻게 잡아내는지, 런웨이 계산이 왜 비선형인지 —
**유도와 깨지는 경계까지** 해부해, 한 명 팔 때마다 버는지 잃는지를 판정하는 렌즈를 손에 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-Layer_2-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Docs](https://img.shields.io/badge/Docs-33개-C9A227?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Verify](https://img.shields.io/badge/검증-코호트_시뮬레이션-B8860B?style=flat-square&logo=jupyter&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

단위경제 지표는 어디서나 인용됩니다. 하지만 대부분은 **"공식을 외우는"** 데서 멈춥니다.
LTV/CAC 3배를 주문처럼 외우는데, 그 숫자가 어디서 왔고 언제 무의미한지는 모릅니다.

이 레포는 암기가 아니라 **유도**와 **깨지는 경계**, 그리고 **정의의 조작 여지**를 지표와 한 몸으로 다룹니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "LTV = m/c를 쓰라" | 생존 확률 등비급수에서 LTV = m/c가 *유도되는 과정*을 코드로 재현하고, 할인을 넣은 m/(c+r)까지 — 이탈률이 코호트 연령에 따라 변하면 *공식이 깨지는 지점*을 명시 |
| "CAC를 낮춰라" | CAC 분자에 무엇을 넣나(인건비·툴·브랜드)가 만드는 *조작 여지*, 혼합 CAC가 한계 CAC를 숨기는 정도를 측정 |
| "LTV/CAC 3배면 건강하다" | 3배 규칙이 *어디서 왔고 언제 무의미한가* — 회수 기간이 길면 5배여도 성장이 현금을 태운다는 것을 시뮬레이션으로 |
| "평균 리텐션을 보라" | 채널별 리텐션이 *불변인데* 전체 평균이 악화되는 심슨의 사업 버전을 재현 — 코호트 분해 전엔 평균 추세는 정보가 아니다 |
| "매출이 크면 좋다" | 단위경제 양수의 *성장 적자*와 음수의 *구조 적자*를 판별하는 절차 — 같은 손익계산서 적자가 정반대 의사결정(증액 vs 피벗)을 요구 |
| "런웨이 = 현금/번레이트" | 단순 나눗셈의 함정 — 성장·이탈 가정에 따라 Default Alive/Dead 판정이 *뒤집히는 지점*을 시나리오로 |
| 지표 정의 카탈로그 | 깊게 다룬 33개 + pandas 시뮬레이션 + **공개 기업 단위경제 역산** + **단위경제로 거짓말하는 법** 방어용 카탈로그 |

> **이 레포의 존재 이유**: 단위경제는 정의 한 줄만 바꿔도 좋아 보인다. 이 레포는 모든 지표를 "이 숫자를 좋아 보이게 만드는 법"과 함께 다룬다 — *방어가 목적*이다.

> **함께 보면 좋은 레포**: [statistics-literacy-distilled](https://github.com/phronesis-lab) — 코호트=심슨 방어, 귀인=인과 추론을 병행하면 Chapter 3·5가 깊어집니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Ch1](https://img.shields.io/badge/🧭_Ch1-단위경제라는_질문-D4AF37?style=for-the-badge)](./the-unit-question/01-what-the-whole-hides.md)
[![Ch2](https://img.shields.io/badge/🧭_Ch2-공헌이익-C9A227?style=for-the-badge)](./contribution-margin/01-fixed-vs-variable.md)
[![Ch3](https://img.shields.io/badge/🧭_Ch3-CAC-B8860B?style=for-the-badge)](./customer-acquisition-cost/01-cac-accounting.md)
[![Ch4](https://img.shields.io/badge/🧭_Ch4-LTV-CD853F?style=for-the-badge)](./lifetime-value/01-ltv-derivation.md)
[![Ch5](https://img.shields.io/badge/🧭_Ch5-코호트_분석-DAA520?style=for-the-badge)](./cohort-analysis/01-cohort-beats-average.md)
[![Ch6](https://img.shields.io/badge/🧭_Ch6-번레이트와_런웨이-BDB76B?style=for-the-badge)](./burn-and-runway/01-gross-vs-net-burn.md)
[![Ch7](https://img.shields.io/badge/🧭_Ch7-실전-8B7500?style=for-the-badge)](./unit-economics-in-practice/01-models-unit-economics.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🧭 Chapter 1: 단위경제라는 질문

> **핵심 질문:** 전체 손익이 숨기는 단위의 진실은 무엇이고, 어떻게 쪼개야 보이는가?

<details>
<summary><b>전체가 숨기는 것, 단위의 정의, 두 종류의 적자, 규모의 심문까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 전체가 숨기는 것](./the-unit-question/01-what-the-whole-hides.md) | 흑자 사업 + 적자 사업의 합산이 가리는 진실, *단위로 쪼개야* 보이는 구조 |
| [02. 단위의 정의](./the-unit-question/02-defining-the-unit.md) | 고객·주문·좌석·기사 — *단위 선택이 결론을 바꾼다*, 마켓플레이스의 양면 |
| [03. 두 종류의 적자](./the-unit-question/03-two-kinds-of-loss.md) | 단위경제 양수의 *성장 적자* vs 음수의 *구조 적자*, 성숙 코호트로 판별하는 법 |
| [04. 규모의 가정 심문](./the-unit-question/04-interrogating-scale.md) | "커지면 좋아진다"가 참인 구조(고정비 희석)와 거짓인 구조(한계비용 상승)의 구분 |

</details>

<br/>

### 🧭 Chapter 2: 공헌이익

> **핵심 질문:** 한 단위를 팔 때 고정비를 갚는 속도는 얼마이고, 무엇이 이익을 제일 움직이는가?

<details>
<summary><b>고정·변동비, 공헌이익, 손익분기점, 영업 레버리지, 민감도까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 고정비 vs 변동비](./contribution-margin/01-fixed-vs-variable.md) | 회계 분류와 다른 *행동 기준 분류*, 준변동비의 처리 |
| [02. 공헌이익](./contribution-margin/02-contribution-margin.md) | 단위당 가격 − 변동비, *고정비 회수 속도*의 의미 |
| [03. 손익분기점 유도](./contribution-margin/03-breakeven.md) | BEP = 고정비/공헌이익률 *유도*, 가격·원가 변화의 BEP 민감도 |
| [04. 영업 레버리지](./contribution-margin/04-operating-leverage.md) | 고정비 구조가 *이익 변동을 증폭*하는 수학 (`leverage-everywhere` 예고) |
| [05. 민감도 분석](./contribution-margin/05-sensitivity.md) | 가격·물량·변동비 ±1% 중 무엇이 이익을 제일 움직이나 (`pricing` 예고) |

</details>

<br/>

### 🧭 Chapter 3: CAC (고객 획득 비용)

> **핵심 질문:** 분자에 무엇을 넣고 분모에 누구를 세느냐가 만드는 조작 여지는 어디까지인가?

<details>
<summary><b>CAC의 회계, 혼합 vs 채널별, 한계 CAC, 귀인, 회수 기간까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. CAC의 회계](./customer-acquisition-cost/01-cac-accounting.md) | 분자(광고비만? 인건비·툴·콘텐츠?)와 분모(신규? 복귀 포함?)의 *선택지가 만드는 격차* |
| [02. 혼합 vs 채널별 CAC](./customer-acquisition-cost/02-blended-vs-channel.md) | 평균이 숨기는 *채널 간 격차*, 한계 채널의 식별 |
| [03. 한계 CAC](./customer-acquisition-cost/03-marginal-cac.md) | 채널 포화로 *다음 고객이 더 비싸지는 곡선*, 성장 계획의 핵심 가정 |
| [04. 귀인 문제](./customer-acquisition-cost/04-attribution.md) | 유료가 유기적을 가로채는 구조, *라스트클릭의 거짓말* (`stat` 인과 직결) |
| [05. CAC Payback](./customer-acquisition-cost/05-cac-payback.md) | 회수 기간이 *현금 압박을 정한다* (`fs` 운전자본 직결), 기준선과 업종 차 |

</details>

<br/>

### 🧭 Chapter 4: LTV (고객 생애 가치)

> **핵심 질문:** LTV = m/c는 어디서 유도되며, 어떤 가정이 깨지면 이 공식을 버려야 하는가?

<details>
<summary><b>LTV 유도, 리텐션 곡선, 할인된 LTV, 3배 규칙, 과대평가, 확장 수익까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. LTV 유도](./lifetime-value/01-ltv-derivation.md) | 등비급수에서 *LTV = m/c까지의 유도*, 일정 이탈률 가정의 명시 |
| [02. 리텐션 곡선과 LTV](./lifetime-value/02-retention-curve.md) | 곡선 모양(평탄화 vs 지수 감소)이 *공식 적용 가능성*을 정한다 (`funnel` 예고) |
| [03. 할인된 LTV](./lifetime-value/03-discounted-ltv.md) | m/(c+r), 미래 마진의 현재가치 — **`money` 할인의 재등장** |
| [04. LTV/CAC 3배 규칙](./lifetime-value/04-ltv-cac-rule.md) | 어디서 왔고 *언제 무의미한가* (회수 기간·성장률에 따라) |
| [05. LTV 과대평가의 전형](./lifetime-value/05-ltv-overestimation.md) | 초기 코호트 외삽·매출(마진 아님) 사용·이탈률 낙관 — *사례 해부* |
| [06. 확장 수익](./lifetime-value/06-expansion-revenue.md) | NRR(순매출유지율), 기존 고객이 자라는 *복리* 구조 (`compounding` 예고) |

</details>

<br/>

### 🧭 Chapter 5: 코호트 분석

> **핵심 질문:** 평균 지표가 거짓말을 할 때, 코호트 테이블은 진실을 어떻게 되찾아 오는가?

<details>
<summary><b>코호트가 평균을 이긴다, 코호트 테이블, 성숙과 외삽, 세그먼트까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 코호트가 평균을 이긴다](./cohort-analysis/01-cohort-beats-average.md) | 코호트 혼합 변화가 만드는 *가짜 추세* (`stat` 심슨의 사업 버전) |
| [02. 코호트 테이블](./cohort-analysis/02-cohort-table.md) | 만들기·읽기 — *대각선·세로·가로*가 각각 말하는 것 |
| [03. 성숙과 외삽](./cohort-analysis/03-maturity-extrapolation.md) | 미성숙 코호트의 *외삽 위험*, 안전한 외삽 절차 |
| [04. 세그먼트 단위경제](./cohort-analysis/04-segment-unit-economics.md) | 어떤 고객·채널·플랜이 돈이 되나 — *평균 고객은 없다* |

</details>

<br/>

### 🧭 Chapter 6: 번레이트와 런웨이

> **핵심 질문:** 현금이 몇 달 남았는가는 왜 단순 나눗셈으로 답할 수 없는가?

<details>
<summary><b>그로스/넷 번, 런웨이의 비선형, Default Alive/Dead, Burn Multiple까지 (4개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 그로스 번 vs 넷 번](./burn-and-runway/01-gross-vs-net-burn.md) | 정의와 용도, *매출 성장이 넷 번을 바꾸는* 구조 |
| [02. 런웨이의 비선형](./burn-and-runway/02-nonlinear-runway.md) | 단순 나눗셈의 함정, 성장·이탈 가정에 따른 *시나리오 런웨이* |
| [03. Default Alive/Dead](./burn-and-runway/03-default-alive-dead.md) | 폴 그레이엄의 질문 — 현재 성장률로 *흑자 도달 전 현금이 버티나* |
| [04. Burn Multiple](./burn-and-runway/04-burn-multiple.md) | 태운 돈 대비 늘린 매출 — *자본 효율의 단일 지표*와 그 한계 |

</details>

<br/>

### 🧭 Chapter 7: 실전

> **핵심 질문:** 모델마다 다른 단위경제를, 가상 스타트업 하나에서 정의→런웨이까지 어떻게 끝까지 모델링하는가?

<details>
<summary><b>모델별 단위경제, 개선 우선순위, 투자자의 질문, 거짓말하는 법, 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 모델별 단위경제](./unit-economics-in-practice/01-models-unit-economics.md) | SaaS·커머스·마켓플레이스·구독의 *단위 정의와 핵심 지표 차이* |
| [02. 개선의 우선순위](./unit-economics-in-practice/02-improvement-priority.md) | CAC↓·LTV↑·마진↑·회수 단축 — *민감도로 순서를 정하는* 절차 |
| [03. 투자자의 질문](./unit-economics-in-practice/03-investor-questions.md) | 단위경제 슬라이드에 오는 질문과 *그 의도* (`valuation` 직결) |
| [04. 단위경제로 거짓말하는 법](./unit-economics-in-practice/04-lying-with-unit-economics.md) | 정의 조작·코호트 체리피킹·혼합 CAC — *방어용 카탈로그* |
| [05. 종합](./unit-economics-in-practice/05-synthesis.md) | 가상 스타트업 1개의 *풀 모델*: 정의→공헌이익→CAC/LTV→코호트→런웨이 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "매출은 크는데 적자도 같이 큰다"를 설명해야 하는 창업가 (2주)</b></summary>

<br/>

**Week 1 — 단위의 진실과 두 종류의 적자**
```
Ch1-01  전체가 숨기는 것
Ch1-03  두 종류의 적자        (성장 적자 vs 구조 적자 판별)
Ch2-02  공헌이익
Ch4-01  LTV 유도 (m/c)
```

**Week 2 — CAC·코호트·런웨이로 판정**
```
Ch3-01  CAC의 회계
Ch3-05  CAC Payback
Ch5-01  코호트가 평균을 이긴다
Ch6-03  Default Alive/Dead   (현재 구조로 살아남는가)
```

</details>

<details>
<summary><b>🔵 단위경제를 1차 원리부터 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 단위경제라는 질문
Week 2  Chapter 2 전체 — 공헌이익
Week 3  Chapter 3 전체 — CAC
Week 4  Chapter 4 전체 — LTV
Week 5  Chapter 5 전체 — 코호트 분석
Week 6  Chapter 6 전체 — 번레이트와 런웨이
Week 7  Chapter 7 전체 — 실전
```

</details>

<details>
<summary><b>🔴 투자자 미팅에서 단위경제 질문에 막히는 예비 창업가 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (시뮬레이션을 손으로 돌리며 진행)

Step 1  Ch4-01  LTV 유도          — m/c가 어디서 오는지 직접 유도
Step 2  Ch4-04  LTV/CAC 3배 규칙   — 언제 무의미한가
Step 3  Ch3-05  CAC Payback       — 회수가 현금을 정한다
Step 4  Ch5-01  코호트가 평균을 이긴다
Step 5  Ch6-02  런웨이의 비선형
Step 6  Ch7-03  투자자의 질문      — 질문의 의도 읽기
Step 7  Ch7-05  종합              — 가상 스타트업 풀 모델

각 문서의 "📜 사례"와 "🔨 반례" 섹션에서 지표가 좋아 보이는데 망하는 구조를 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *결정* |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 왜 그렇게 작동하는가 — *공식 유도·스프레드시트 재현 가능한 수치 예제* |
| 📜 **사례** | 공개된 스타트업 지표(S-1·IR 자료)로 검증된 기록 |
| 🔨 **반례** | *지표가 좋아 보이는데 망하는 구조* — 경계는 어디인가 (이 레포의 심장) |
| 🧬 **횡단 연결** | 다른 레이어에서 반복되는 같은 구조 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포에서 **모든 지표 문서는 "이 지표를 좋아 보이게 만드는 법"을 포함합니다.** 방어가 목적이기 때문입니다. **🔨 반례**는 회수 기간 긴 고LTV처럼 *숫자가 건강해 보이는데 무너지는 구조*가 중심입니다.

### 🔨 반례 데이터베이스 (맛보기)

각 챕터는 *지표가 좋아 보이는데 망하는 구조*를 함께 봅니다. 건강한 숫자와 같은 비중으로 그 숫자가 깨지는 경계를 칩니다.

| 챕터 | 숫자가 좋아 보이는데 무너지는 구조 |
|------|----------------------------------|
| 1. 단위경제라는 질문 | 변동비를 고정비로 옮긴 "단위 흑자" 위장 · 임계점 없는 사업의 "곧 규모의 경제" 신기루 |
| 2. 공헌이익 | 공헌이익 양수인데 용량 제약(병목 단위당 이익)으로 팔수록 손해 · BEP 넘었는데 현금 부족(회계 vs 현금) |
| 3. CAC | 라스트클릭이 어차피 올 고객을 유료 공으로(eBay 브랜드검색 증분 0) · 혼합 CAC가 한계 CAC 상승을 은폐 |
| 4. LTV | 매출×초기코호트×미할인 3중 낙관이 곱해져 LTV 8배 부풀림 · 평탄화처럼 보이는 느린 하락 |
| 5. 코호트 | 모든 코호트가 악화되는데 믹스 효과로 평균은 개선(심슨) · 사후 성과로 "핵심 고객" 정의(과적합) |
| 6. 번레이트·런웨이 | LTV/CAC 5배인데 회수 30개월이라 현금 먼저 소진 · 넷 번 착시(매출이 비용 구조 가림) |
| 7. 실전 | 정직한 사슬도 시장 작으면 무가치 · 일회성 흑자가 구조 적자(음수 단위경제) 은폐 |

---

## 🔬 검증 프로토콜

> 공식 유도 + 코호트 시뮬레이션 + 공개 기업 단위경제 역산. 핵심은 **"공식을 코드로 유도하고, 반례로 경계를 친다"** 입니다.
>
> 각 문서의 코드는 `pip install pandas numpy` 환경(또는 스프레드시트)에서 위에서부터 순서대로 실행됩니다.

```python
# 환경: Python 3 + pandas (또는 스프레드시트)

# 1) LTV 유도 검증  ── 이 레포의 척추
#    월마진 1만원, 이탈률 5%: 등비급수 합 시뮬레이션 vs m/c = 20만 대조
#    → 할인율 1% 추가: m/(c+r) ≈ 16.7만 확인
#    → 이탈률이 코호트 연령에 따라 변하면 공식이 깨지는 것 확인

# 2) 코호트 혼합의 가짜 추세 (심슨 재현)
#    채널A(리텐션 좋음)·채널B(나쁨) 코호트 생성, B 비중 점증
#    → 채널별 리텐션 불변인데 전체 평균 리텐션 악화 재현

# 3) 한계 CAC 곡선
#    채널 포화 모델(CAC = a + b·지출): 예산 2배 시 신규 고객 증가율 계산
#    → 혼합 CAC가 한계 CAC를 숨기는 정도 측정

# 4) 런웨이 시나리오
#    단순(현금/번) vs 성장 반영 vs 이탈 악화 시나리오 3종
#    → Default Alive/Dead 판정이 가정에 따라 뒤집히는 지점

# 5) 공개 기업 역산
#    상장 SaaS·커머스 S-1/IR 1개: 공개 숫자로 CAC·LTV·payback 역산
#    → 회사 발표 지표와의 차이 = 정의 선택의 효과 측정

# 6) 민감도 토네이도
#    가상 모델: 가격/이탈률/CAC/변동비 ±10% → 이익 영향 순위 산출
#    → "다음 분기에 무엇을 개선할 것인가"의 정량 근거
```

---

## 🧠 핵심 분석 대상

```
LTV 유도 (등비급수 → m/c, 이 레포의 척추):
  생존 확률 : 1, (1-c), (1-c)², ...        (c = 월 이탈률)
  LTV = m · Σ(1-c)^t = m/c                  (월마진 m, 일정 이탈 가정)
  할인 포함 : LTV = m/(c+r)                  ← money의 할인이 여기 재등장
  깨지는 조건: 이탈률이 일정하지 않으면(초기 급락 후 평탄)
              공식 대신 코호트 곡선 적분으로 — 공식은 곡선의 요약일 뿐

두 종류의 적자 (구분이 생사를 가른다):
  성장 적자 : 단위경제 양수 + CAC 선투자 → 코호트가 익으면 흑자
  구조 적자 : 단위경제 음수 → 클수록 더 잃는다 ("볼륨으로 만회" 불가)
  판별      : 성숙 코호트의 누적 공헌이익 − CAC > 0 인가?
  → 같은 손익계산서 적자가 정반대 의사결정(증액 vs 피벗)을 요구

코호트 혼합의 가짜 추세 (심슨의 사업 버전):
  채널A 리텐션 60%, 채널B 40% — 둘 다 불변
  B 비중 30% → 70% 로 증가
  → 전체 평균 리텐션 54% → 46% "악화" (아무것도 나빠지지 않았는데)
  → 평균 지표의 추세는 코호트 분해 전엔 정보가 아니다

회수 기간이 현금을 정한다:
  CAC 12만, 월 공헌이익 1만 → payback 12개월
  월 신규 1000명 성장 시: 매월 1.2억이 12개월간 묶인다
  → LTV/CAC가 5배여도 회수가 길면 성장이 현금을 태운다 (fs 운전자본의 쌍둥이)

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 성장 투자는 성숙 코호트의 단위경제가 양수일 때만 증액한다
  Boundary  : 네트워크 효과·규모 임계가 명시적 전략인 사업(마켓플레이스
              초기)은 단위경제 음수 구간이 계획일 수 있다 — 단, 임계
              도달의 가설과 시한이 문서화된 경우에 한한다
  Rule      : 분기마다 최신 성숙 코호트의 [누적 공헌이익 − 한계 CAC]를
              계산한다. 양수면 한계 채널까지 증액, 음수면 마케팅 증액을
              동결하고 가격·이탈·원가 중 민감도 1위부터 고친다
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  money-and-interest-distilled     → 할인 (LTV의 분모, m/(c+r)의 r)
  financial-statements-distilled   → 고정·변동비, 마진의 회계적 출처

🤝 시너지
  statistics-literacy-distilled    → 코호트 = 심슨 방어, 귀인 = 인과 추론
  pricing-distilled (L2)           → 가격은 단위경제의 가장 민감한 레버

🧬 수렴
  funnel-growth-distilled (L2)     → 리텐션 곡선이 LTV를 정한다
  valuation-distilled              → 단위경제가 스타트업 가치의 미시 기초
  compounding-everywhere           → NRR > 100% 는 고객 기반의 복리
```

---

## 🙏 Reference

- David Skok, *"SaaS Metrics 2.0"* (forEntrepreneurs) — SaaS 단위경제의 표준
- a16z, *"16 Startup Metrics"* / *"16 More"* — 지표 정의의 함정 카탈로그
- Bill Gurley, *"All Revenue Is Not Created Equal"* — 수익의 질
- *Lean Analytics* — Croll & Yoskovitz (모델별 핵심 지표)
- Paul Graham, *"Default Alive or Default Dead?"*
- 공개 S-1 문서들(쿠팡 등) — 단위경제 공시 실례

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 🧭 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"지표를 보는 것과, 이 사업이 돈 버는 기계인지 단위 수준에서 판정하는 것은 다르다"**

</div>
