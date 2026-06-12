# 04. Burn Multiple

> **"태운 돈 ÷ 늘린 매출. 이 한 비율이 '성장의 질'을 측정한다. 같은 성장률이라도 1억을 태워 1억의 신규 매출을 만든 회사와 5억을 태운 회사는 전혀 다르다. Burn Multiple은 성장의 가격표다."**

---

## 🎯 핵심 질문

두 스타트업이 똑같이 연 매출을 100억 늘렸다. 한 회사는 그 성장에 80억을 태웠고, 다른 회사는 300억을 태웠다. 성장률은 같지만 자본 효율은 4배 가깝게 다르다. 매출 성장률만 보면 둘은 똑같이 "고성장"이지만, 태운 돈을 함께 보면 한쪽은 효율적 기계이고 다른 쪽은 돈 먹는 하마다.

이 문서가 바꾸려는 결정은 **성장의 질을 어떻게 평가하고, 자본을 얼마나 효율적으로 쓰고 있는지 판단하는가**다. Burn Multiple(번 멀티플)은 순소모현금을 순신규ARR(연환산순매출)로 나눈 단일 비율로, "1원의 신규 매출을 만드는 데 몇 원을 태웠나"를 보여준다. 성장률(얼마나 빨리)과 Burn Multiple(얼마나 효율적으로)을 함께 봐야 성장의 전체 그림이 나온다 — 특히 자본이 비싸지는 환경에서 이 효율 지표의 중요성이 커진다.

---

## 🌍 어디서 마주치나

Burn Multiple이 결정을 가르는 장면들.

투자 심사: 두 고성장 스타트업 중 누구에 투자할까? 같은 성장률이라도 Burn Multiple이 낮은(효율적인) 쪽이 자본을 덜 태우고 성장한다 — 미래 희석이 적고 생존력이 높다. 성장률만으로는 이 차이가 안 보인다.

자본 효율 추세: Burn Multiple이 시간에 따라 개선되는지(성장이 점점 효율적) 악화되는지(성장에 점점 더 많은 돈)가 사업의 건강 추세다. 악화는 한계 CAC 상승·단위경제 악화의 신호.

성장 vs 효율 균형: "더 빨리 클까, 더 효율적으로 클까?" Burn Multiple은 성장에 드는 비용을 정량화해 이 트레이드오프를 보이게 한다.

침체기 평가: 자본이 비싸지면 "효율적 성장"의 가치가 커진다. Burn Multiple이 낮은 회사가 같은 성장에 자본을 덜 필요로 해 살아남는다. 침체기에 투자자가 Burn Multiple을 중시하는 이유다.

---

## 🔍 통념

**통념 1: "성장률이 높으면 좋은 회사다."**

성장률은 "얼마나 빨리"만 말하고 "얼마의 비용으로"는 말하지 않는다. 무한한 자본을 태우면 거의 모든 사업이 빠르게 성장할 수 있다 — 보조금·할인·과도한 마케팅으로. 그 성장이 효율적인지(적은 번으로)는 Burn Multiple이 본다. 성장률만 높은 비효율 성장은 자본이 끊기면 무너진다.

**통념 2: "Burn Multiple은 LTV/CAC와 같다."**

둘은 관련되지만 다르다. LTV/CAC는 고객 단위의 미래 수익성(생애 가치 대비 획득비)을 보고, Burn Multiple은 전사 수준의 자본 효율(태운 총현금 대비 늘린 총매출)을 본다. Burn Multiple은 마케팅뿐 아니라 모든 번(R&D·운영·관리)을 포함해, 회사 전체가 성장을 만드는 효율을 본다. LTV/CAC가 미시라면 Burn Multiple은 거시다.

**통념 3: "Burn Multiple은 낮을수록 무조건 좋다."**

매우 낮은 Burn Multiple(또는 음수 = 번을 안 하며 성장)은 자본 효율적이지만, 성장 기회에 과소 투자하고 있다는 신호일 수 있다. 거대한 시장을 잡아야 할 때 너무 낮은 Burn Multiple은 지나친 보수를 의미할 수 있다. 적정 Burn Multiple은 시장 기회와 자본 비용에 따라 다르다 — 무조건 최소화가 아니다.

---

## ⚙️ 메커니즘

Burn Multiple을 정의하고 해석한다.

```
정의 (David Sacks):
  Burn Multiple = 순소모현금(Net Burn) / 순신규 ARR(Net New ARR)
                = "1원의 신규 연매출을 만드는 데 태운 현금"

  Net New ARR = 기말 ARR − 기초 ARR (신규+확장−이탈−다운그레이드)
  → 분모가 "순" — 이탈을 뺀 진짜 순증 매출.
    이탈이 크면 분모가 작아져 Burn Multiple이 나빠진다.

해석 기준 (Sacks의 경험칙, 성장 단계 의존):
  < 1배   : 최고 (Amazing) — 태운 것보다 많은 신규 매출
  1~1.5배 : 훌륭 (Great)
  1.5~2배 : 양호 (Good)
  2~3배   : 의심 (Suspect)
  > 3배   : 나쁨 (Bad) — 성장에 과도한 현금
```

수치로 본다.

```python
def burn_multiple(net_burn, net_new_arr):
    return net_burn / net_new_arr if net_new_arr > 0 else float('inf')

회사들 = {
  #          순번(연)      순신규ARR(연)
  "A (효율)":  (80_0000_0000, 100_0000_0000),   # 80억 태워 100억 신규
  "B (보통)":  (150_0000_0000, 100_0000_0000),  # 150억 태워 100억
  "C (비효율)":(300_0000_0000, 100_0000_0000),  # 300억 태워 100억
}
for 이름, (번, arr) in 회사들.items():
    bm = burn_multiple(번, arr)
    등급 = ("최고" if bm<1 else "훌륭" if bm<1.5 else "양호" if bm<2
            else "의심" if bm<3 else "나쁨")
    print(f"{이름}: Burn Multiple {bm:.1f}배 → {등급}")
# A (효율):   Burn Multiple 0.8배 → 최고  (같은 성장, 최소 번)
# B (보통):   Burn Multiple 1.5배 → 양호
# C (비효율): Burn Multiple 3.0배 → 의심/나쁨 (같은 성장, 4배 번)
# → 세 회사 모두 "100억 신규 매출"의 같은 성장. 그러나 자본 효율
#   3.75배 차이. 성장률만 보면 셋이 똑같아 보인다.
```

핵심: **같은 매출 성장이라도 Burn Multiple은 자본 효율을 4배 가까이 구분한다.** 성장률은 분자(늘린 매출)만 보지만, Burn Multiple은 분모에 비용(태운 현금)을 넣어 "성장의 가격"을 드러낸다. 그리고 분모가 순신규 ARR(이탈 차감)이라, 이탈이 크면 Burn Multiple이 나빠진다 — 새는 양동이에 물을 부으며 성장하는 사업을 잡아낸다.

Burn Multiple이 다른 지표를 종합하는 방식:

```
Burn Multiple은 단위경제 전체의 거시 요약:

  Burn Multiple이 나빠지는(높아지는) 원인들:
   - CAC 상승 / 한계 CAC 상승 (3장)  → 번↑
   - 이탈 악화 (4장)                 → 순신규 ARR↓
   - 마진 압박 (2장)                 → 번 대비 가치↓
   - 비효율 지출(과도한 인력·번) → 번↑

  → Burn Multiple 하나가 CAC·이탈·마진·운영 효율을 종합.
    악화되면 어느 요인인지 단위경제로 분해해 진단.
  → 거시 신호(Burn Multiple) → 미시 진단(CAC·이탈·세그먼트).
```

---

## 📜 사례

**David Sacks의 Burn Multiple 정립**

벤처 투자자 David Sacks가 대중화한 Burn Multiple은 "성장의 효율"을 한 숫자로 본다는 점에서 빠르게 표준이 됐다. 그의 핵심 주장은, 성장률만으로는 회사를 평가할 수 없고 — 무한 자본으로 산 성장과 효율적 성장을 구분하지 못하므로 — 태운 현금 대비 늘린 ARR을 봐야 한다는 것이다. 특히 그는 Burn Multiple이 단계가 진행될수록(회사가 성숙할수록) 개선되어야 하며, 악화되면 성장이 점점 비싸지고 있다는 경고로 봤다. 단일 지표지만 그 안에 CAC·이탈·마진·운영 효율이 모두 반영된다.

**침체기의 효율 회귀 — "성장 만능"에서 "효율적 성장"으로**

호황기에는 성장률이 거의 유일한 척도였고 Burn Multiple은 덜 주목받았다. 그러나 자본이 비싸진 침체기에 Burn Multiple(과 "Rule of 40" 같은 효율 지표)이 전면에 나섰다. 같은 성장이라도 적은 번으로 달성하는 회사가 자본을 덜 필요로 해 생존력이 높았기 때문이다. 투자자들이 "어떤 비용으로 성장했나"를 묻기 시작하면서, 비효율적 성장(높은 Burn Multiple)을 자랑하던 회사들의 밸류에이션이 재조정됐다. 자본 비용이 성장의 질을 보는 렌즈를 바꿨다.

---

## 🔨 반례

**단계·시점에 따라 Burn Multiple이 왜곡되는 경우**

Burn Multiple은 측정 시점과 단계에 민감하다. 큰 선행 투자(새 제품·시장 진입)를 한 분기에는 번이 일시적으로 커져 Burn Multiple이 나빠 보이지만, 그 투자가 다음 분기들의 성장을 만들면 장기 Burn Multiple은 좋다. 한 분기의 Burn Multiple로 판단하면 투자 시점을 비효율로 오인한다. 또 매출 인식 방식(선결제 vs 월납)이 ARR 분모를 흔든다. Burn Multiple은 충분히 긴 기간(연 단위)으로, 일회성 투자를 보정해 봐야 한다.

**순신규 ARR이 음수이거나 작을 때 무의미**

이탈이 신규를 넘어 순신규 ARR이 음수면 Burn Multiple이 음수가 되어 해석 불능이고, 순신규 ARR이 0에 가까우면 Burn Multiple이 무한대로 발산한다. 성장이 정체되거나 역성장하는 사업에서는 Burn Multiple이 의미를 잃는다 — 이때는 절대 번과 이탈을 따로 봐야 한다. Burn Multiple은 성장하는 사업의 효율 지표이지, 정체·역성장 사업의 진단 도구가 아니다.

**효율 극대화가 성장 기회를 죽이는 경우**

Burn Multiple을 무조건 낮추려 하면(번 최소화), 거대한 시장 기회에 과소 투자하게 된다. 승자독식 시장에서는 다소 높은 Burn Multiple을 감수하고 빠르게 시장을 잡는 것이 — 단위경제가 양수라면 — 장기적으로 더 큰 가치를 만든다. Burn Multiple은 효율을 보지만 기회의 크기는 보지 못한다. 효율(Burn Multiple)과 성장(시장 점유)의 균형은 시장 구조가 정한다(mental-models-distilled의 "전략의 분기"). 효율 지표를 목표로 삼으면 성장을 죽일 수 있다 — 측정의 역습(Goodhart).

---

## 🧬 횡단 연결

이 문서는 Chapter 6를 완성하고 단위경제 전체를 거시 효율로 요약한다. [01. 그로스 번 vs 넷 번](01-gross-vs-net-burn.md)의 넷 번이 분자, [Chapter 4. 확장 수익](../lifetime-value/06-expansion-revenue.md)의 순신규 ARR(확장−이탈)이 분모다. [03. Default Alive/Dead](03-default-alive-dead.md)의 흑자 도달 효율을 Burn Multiple이 측정한다.

Burn Multiple이 나빠지면 그 원인을 단위경제로 분해한다 — [Chapter 3. 한계 CAC](../customer-acquisition-cost/03-marginal-cac.md)(번↑), [Chapter 4. LTV·이탈](../lifetime-value/02-retention-curve.md)(순신규 ARR↓), [Chapter 2. 마진](../contribution-margin/02-contribution-margin.md), [Chapter 5. 세그먼트](../cohort-analysis/04-segment-unit-economics.md). Burn Multiple은 거시 신호, 단위경제는 미시 진단이다.

[Chapter 7. 종합](../unit-economics-in-practice/05-synthesis.md)에서 가상 스타트업의 풀 모델이 Burn Multiple로 요약된다.

mental-models-distilled의 "leverage-everywhere(지렛대)"가 Burn Multiple의 본질 — 자본이라는 지렛대로 매출을 얼마나 효율적으로 들어올리나. "측정의 역습(Goodhart)" — Burn Multiple을 목표로 삼으면 성장 투자를 줄여 기회를 놓치는 왜곡. "전략의 분기" — 효율(낮은 Burn Multiple) vs 성장(시장 점유)의 균형은 시장 구조가 정한다.

---

## ⚖️ 트레이드오프

**효율(낮은 Burn Multiple) vs 성장 규모.** Burn Multiple을 낮추면 자본 효율적이지만 성장 기회에 과소 투자할 수 있다. 시장이 승자독식이면 다소 높은 Burn Multiple을 감수하고 성장을, 분산형이거나 자본이 비싸면 효율을 우선한다.

**단일 지표의 종합성 vs 진단의 모호함.** Burn Multiple은 CAC·이탈·마진·운영 효율을 한 숫자로 종합해 비교가 쉽지만, 악화 원인이 무엇인지는 말하지 않는다. 거시 신호로 쓰되, 악화되면 단위경제로 분해해 미시 원인을 찾는다.

**측정 기간 — 단기 왜곡 vs 장기 진실.** 단기 Burn Multiple은 일회성 투자에 왜곡되고, 정체·역성장 시 무의미하다. 충분히 긴 기간(연)으로, 성장하는 사업에 한해 보는 것이 안전하다.

---

## 🧭 판단 규칙

**Principle:** 성장의 질은 성장률(얼마나 빨리)과 Burn Multiple(얼마나 효율적으로 = 순번/순신규ARR)을 함께 봐야 평가된다. Burn Multiple은 CAC·이탈·마진·운영 효율을 한 숫자로 종합하며, 분모가 순신규 ARR(이탈 차감)이라 새는 양동이 성장을 잡아낸다.

**Boundary:** 단, (a) Burn Multiple은 측정 기간에 민감하다 — 일회성 선행 투자를 보정해 충분히 긴 기간(연)으로 본다. (b) 순신규 ARR이 음수·0에 가까우면(정체·역성장) 무의미하므로 절대 번과 이탈을 따로 본다. (c) Burn Multiple 최소화가 성장 기회를 죽일 수 있으므로 시장 구조(승자독식 vs 분산)와 자본 비용에 맞춰 적정 수준을 정한다 — 무조건 최소화가 아니다.

**Rule:** 성장을 평가·보고할 때 성장률과 Burn Multiple을 함께 본다. Burn Multiple이 시간에 따라 개선되는지(성장이 효율화) 악화되는지(성장이 비싸짐)를 추세로 추적하고, 악화되면 단위경제(CAC·이탈·마진·세그먼트)로 원인을 분해한다. 자본 비용이 높거나 시장이 분산형이면 낮은 Burn Multiple(효율)을, 자본이 풍부하고 승자독식이면 성장 규모를 우선하되 단위경제 양수를 전제한다. Burn Multiple을 목표로 박제하지 않는다 — 측정의 역습으로 성장을 죽일 수 있다.

---

## 🤔 다음 질문

1. Chapter 6를 마쳤다. 이제 모든 것을 실전으로 — 모델(SaaS·커머스·마켓플레이스)마다 단위경제가 어떻게 다른가? → [Chapter 7. 모델별 단위경제](../unit-economics-in-practice/01-models-unit-economics.md)
2. Burn Multiple이 악화되면 무엇을 먼저 고쳐야 하는가 — 개선 우선순위는 민감도로 어떻게 정하는가? → [Chapter 7. 개선의 우선순위](../unit-economics-in-practice/02-improvement-priority.md)
3. 가상 스타트업 하나의 풀 모델에서 Burn Multiple은 어떻게 종합되는가? → [Chapter 7. 종합](../unit-economics-in-practice/05-synthesis.md)
4. 내 사업의 Burn Multiple은 얼마인가? 시간에 따라 개선되고 있는가, 악화되고 있는가? 악화라면 CAC·이탈·마진 중 어느 것이 원인인가?

---

<div align="center">

[![이전](https://img.shields.io/badge/◀_이전-Default_Alive_Dead-lightgrey?style=flat-square)](03-default-alive-dead.md) · [![홈](https://img.shields.io/badge/🧭_홈-목차로-D4AF37?style=flat-square)](../README.md) · [![다음](https://img.shields.io/badge/다음_▶-모델별_단위경제-D4AF37?style=flat-square)](../unit-economics-in-practice/01-models-unit-economics.md)

</div>
