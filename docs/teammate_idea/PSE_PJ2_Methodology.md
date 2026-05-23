# EL5011 Project 2 — 한국 전력시장 예비력 산정 방법론 설계 문서

> 본 문서는 프로젝트 구현을 시작하기 전, 전체 논리 흐름과 방법론을 정리한 참고 문서입니다. 전력시스템·통계 지식이 부족한 독자도 따라올 수 있도록 기초부터 설명하고, 각 결정의 학술적 근거를 함께 제시합니다.

---

## 0. 이 문서의 목적과 사용법

### 0.1 무엇을 위한 문서인가
이 문서는 EL5011 Power System Economics 강의의 Project 2를 수행하기 위해, 우리가 어떤 문제를 풀고 어떤 방법론을 쓸지 한 곳에 정리한 설계 문서입니다. 코드를 짜기 전에 모든 결정과 그 근거를 명시해 두어, 구현 중에 방향을 잃지 않도록 하는 것이 목적입니다.

### 0.2 누구를 독자로 가정하는가
전력시스템·최적화·통계의 기초가 부족한 독자도 따라올 수 있게 작성했습니다. 그래서 "발전 = 부하" 같은 기본부터 시작하고, 모든 전문 용어는 처음 나올 때 풀어 설명합니다. 이미 익숙한 부분은 건너뛰셔도 됩니다.

### 0.3 문서 구조
- 1~2장: 문제 이해 (전력시스템 기초, 왜 새 방법이 필요한가)
- 3장: 우리 접근의 전체 흐름 한눈에 보기
- 4장: 사용할 데이터
- 5~10장: 단계별 방법론 상세
- 11장: 프로젝트 점수 항목과 산출물의 매핑
- 12장: 한계
- 13~14장: 용어집, 참고문헌

---

## 1. 전력시스템과 예비력의 기초

### 1.1 전력은 실시간으로 균형이 맞아야 한다

전기는 다른 상품과 달리 대규모 저장이 어렵습니다. 그래서 매 순간 **발전량 = 소비량(부하)** 이 정확히 일치해야 합니다. 만약 발전이 부하보다 모자라면 주파수가 떨어지고 시스템이 무너집니다(블랙아웃). 반대로 너무 많으면 주파수가 올라가서 설비가 손상됩니다.

### 1.2 부하는 시시각각 변하고, 발전기는 즉각 켤 수 없다

부하는 시간대·날씨·요일에 따라 크게 변합니다. 한국의 경우 여름 오후 1~3시에 최대(약 95 GW)를 찍고 새벽 4시에 최저로 떨어집니다.

발전기 입장에서는 부하를 따라가야 하는데, 큰 화력발전기는 한번 멈추면 다시 가동하는 데 6~12시간이 걸립니다. 따라서 미리 **"내일 어느 발전기를 켤지"** 를 결정해 두어야 합니다. 이를 **Unit Commitment(UC)** 라고 부릅니다.

### 1.3 UC와 ED의 차이

UC와 ED(Economic Dispatch)는 비슷해 보이지만 다음과 같이 구분됩니다.

| | Unit Commitment (UC) | Economic Dispatch (ED) |
|---|---|---|
| 결정 변수 | 각 발전기를 켤지(1)/끌지(0) | 켜진 발전기의 출력량 |
| 변수 종류 | 0/1 정수 (binary) | 연속값 (MW) |
| 시간 범위 | 24시간 전체 | 매 시간 (또는 매 5분) |
| 풀이 | 정수계획법 (MIP) | 선형계획법 (LP) |

UC가 발전기 commitment를 정해주면, ED가 그 안에서 시간별 출력을 최적화합니다.

### 1.4 예비력(Reserve)이란 무엇인가

예측은 항상 틀립니다. 부하가 예상보다 많거나, 풍력 발전이 갑자기 떨어지거나, 발전기가 고장 날 수 있습니다. 이런 **예상 밖의 사건에 대비한 여유 발전 능력**을 예비력(reserve)이라고 합니다.

예비력은 "쓰지 않는 것이 정상"입니다. 평시에는 그저 켜놓고 대기하다가, 비상시에 출력을 올려 부족분을 메웁니다. 그래서 reserve는 일종의 **시스템 보험**입니다.

### 1.5 예비력의 종류 — 왜 4가지인가

같은 "예비력"이라도 **반응 속도**가 다릅니다. 1초짜리 변동과 30분짜리 변동은 다른 자원으로 대응해야 합니다. 한국 KEMOR(전력시장 운영규칙)는 다음 4종을 정의합니다.

| 종류 | 응동 시간 | 유지 시간 | 한국 KEMOR 사이즈 | 주된 역할 |
|---|---|---|---|---|
| 주파수 조정 (FR) | 5분 이내 | 30분+ | 700 MW | 분 단위 주파수 안정 |
| 1차 | 10초 이내 | 5분+ | 1,000 MW | 즉각적 주파수 응동 |
| 2차 (AGC) | 10분 이내 | 30분+ | 1,400 MW | 자동 발전 제어 |
| 3차 (Standby) | 30분 이내 | — | 1,400 MW | 인력 투입 가능한 대기 |

비유하자면 1차는 자동차의 **에어백**(즉각), 2차는 **브레이크**(빠르게 멈추기), 3차는 **수리공 호출**(시간 좀 걸려도 됨)입니다.

### 1.6 한국 예비력 운영의 특징과 한계

위 표의 KEMOR 사이즈는 **시간 무관 상수**입니다. 새벽 3시(부하 낮음, 태양광 0)에도 700/1000/1400/1400 MW를 확보하고, 여름 오후 2시(부하 높음, 태양광 풀가동, 변동성 큼)에도 같은 양을 확보합니다.

직관적으로 이는 부적절합니다. 변동성이 클 때는 reserve가 부족할 수 있고, 작을 때는 과잉입니다. **이 문제를 데이터 기반으로 해결하자는 것이 본 프로젝트의 출발점**입니다.

---

## 2. 문제 정의 — 왜 새 방법이 필요한가

### 2.1 VRE(변동성 재생에너지)의 도전

태양광·풍력은 두 가지 본질적 특성이 있습니다.

- **변동성(variability)**: 출력이 빠르게·크게 변함 (구름 한 장에 태양광 50% 감소)
- **불확실성(uncertainty)**: 예측이 어려움 (내일 11시 발전량을 정확히 알 수 없음)

한국은 2030년까지 VRE 비중을 대폭 확대할 계획이며(Enhanced NDC, 10차 전력수급기본계획), 그 결과 시스템 전체의 불확실성이 커집니다. 더 많은 reserve가 필요하지만, 동시에 reserve를 공급하는 화석연료 발전기의 비중은 줄어듭니다.

### 2.2 KEMOR 상수 방식의 한계

Do et al. (2023, Energies)이 2030년 시나리오에서 보여준 바:
- 현행 KEMOR 상수 reserve는 VRE 비중 30%+ 환경에서 부족
- VRE 발전량에 단순 비례해서 reserve를 추가하면 부작용 발생(LNG 발전 증가, 원전 출력 제한, 재생 curtailment)
- "그냥 더 확보"는 답이 아님

### 2.3 우리가 풀려는 문제

**"예비력 카테고리 구조는 유지하되, 각 종류의 양을 시간별·계절별로 데이터 기반으로 산정하는 방법을 제안한다."**

구체적으로:
- KEMOR의 4종 카테고리(FR/1차/2차/3차)는 그대로
- 각 카테고리의 사이즈를 한국 시장 데이터의 통계 분석으로 도출
- 시간 단위로 동적으로 변하는 reserve
- 신뢰성-비용 트레이드오프를 정량화

### 2.4 기존 연구와의 위치

두 패러다임이 있습니다.

**Liu & Conejo (2024) 식**: SC-SUC(Security-Constrained Stochastic UC). Reserve를 명시적으로 정하지 않고, 시나리오 기반 최적화로 commitment를 결정하면 reserve가 암묵적으로 따라옴.
- 장점: 가장 효율적인 commitment
- 단점: 계산 시간 매우 김, KEMOR 구조와 호환 안 됨

**Do et al. (2023) 식**: KEMOR 4종 구조 유지, VRE 발전량에 선형 비례하는 추가 reserve.
- 장점: 단순, KEMOR 호환
- 단점: 비례 계수가 외국 문헌 차용, 한국 특성 미반영

**본 프로젝트의 위치**: 두 방식의 하이브리드. KEMOR 4종 구조는 유지(Do et al.식), 사이즈는 한국 데이터의 통계 분포로 산정(Liu & Conejo식 사고). 동시에 단순 비례가 아닌 변동성 분해 + copula로 더 정교한 모델링.

---

## 3. 우리 접근의 전체 흐름

코드를 짜기 전, 큰 그림을 한눈에 봅니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    [Step 1] 변동성 추출                          │
│  PV 실측 → STL 분해 → PV remainder                              │
│  Wind 실측 → STL 분해 → Wind remainder                          │
│  Demand 실측 + forecast → Demand forecast error                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              [Step 2] Marginal 분포 적합                         │
│  각 변수에 적합한 확률분포 (Student-t 또는 empirical CDF)        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              [Step 3] Copula로 결합분포                          │
│  3변수 결합분포 적합 (Gaussian 또는 Student-t copula)            │
│  Net Load Remainder 분포 도출                                    │
│  Net Load = Demand − PV − Wind                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              [Step 4] Reserve 사이즈 산정                        │
│  3차: net load remainder 분포의 분위수 (예: 3σ ≒ 99.7%)         │
│  2차: Demand는 직접, VRE는 √(10/60) 다운스케일                  │
│  1차, FR: 외국 문헌값 × 한국 VRE 설비 비례                      │
│  → 시간별 reserve 스케줄                                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              [Step 5] UC 모델 구성                               │
│  KPG 193 발전기 데이터 (single-bus로 집계)                       │
│  Julia + JuMP + Gurobi                                          │
│  Reserve constraint 두 버전:                                     │
│    (A) KEMOR 상수 (Baseline)                                    │
│    (B) Step 4의 시간별 동적 reserve (Proposed)                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              [Step 6] 비교 실험                                  │
│  4계절 대표일 + 1~2 stress day                                  │
│  지표: Total cost, Load shed, Reserve 활용률                    │
│  신뢰수준 sweep: 1σ ~ 3σ → U자 곡선                             │
└─────────────────────────────────────────────────────────────────┘
```

이 7개 단계가 본 프로젝트의 전체 골격입니다. 다음 장부터 각 단계를 자세히 설명합니다.

---

## 4. 데이터

### 4.1 두 가지 데이터 소스

본 프로젝트는 두 개의 서로 다른 데이터셋을 결합해서 씁니다.

**A. KPG 193 (Song & Kim, 2024) — 시뮬레이션 환경**
Prof. Jip Kim 본인이 만든 합성 한국 전력시스템. 본 강의의 사실상 표준 데이터셋.

| 구성 요소 | 내용 |
|---|---|
| Buses | 193개 (우리는 single-bus로 집계) |
| Generators | 122개 (이미 클러스터링됨) |
| 발전 capacity | 136.57 GW (Coal 38, Gas 41, Nuclear 25, Solar 24, Hydro 7, Wind 1.65 GW) |
| Generator 파라미터 | Min gen, Ramp rate, UT, DT, Startup cost, 2차 cost coefficient — 전부 제공 |
| Demand 프로필 | 2022년 시간별, 노드별 |
| Renewable 프로필 | 2022년 시간별, 노드별 |
| 형식 | MATPOWER 표준 + CSV |
| 출처 | https://github.com/agm-center/kpg-testgrid |

**B. KPX 공공데이터 — 변동성 통계 분석**
한국전력거래소가 공개하는 시장 데이터. KPG 193이 갖지 못한 forecast 데이터 등.

| 데이터 | 형태 | 기간 | 비고 |
|---|---|---|---|
| PV 실측 | 시도별·시간별 | 2년+ | ESS 충방전량 혼입 주의 |
| Wind 실측 | 육지/제주별·시간별 | 2년+ | 지역 세분화 불가 (영업정보 보호) |
| Demand 실측 | 시간별 | 2년+ | — |
| Demand 예측 | 5분 단위 | 2년+ | 변동성 분석에 활용 |
| PV 예측 | 시간별 | 2일치만 | **검증 anchor로만 사용** |
| Wind 예측 | — | 없음 | SARIMA로 합성 또는 변동성 분해 |

### 4.2 데이터의 한계와 처리 방침

#### 한계 1: PV 데이터에 ESS 혼입
KPX PV 실측은 ESS 충방전량을 포함한 수치입니다. 즉 야간(태양광 발전 0)에도 소량의 양수 값이 나옵니다.
- **처리**: 일출 전·일몰 후 PV 값을 0으로 클리핑 (단순 방법)
- **보고서 명시**: 한계로 명시

#### 한계 2: BTM(behind-the-meter) 미포함
KPX 데이터는 시장 참여 발전기만 포함하므로, 한전 직접거래·자가용 PV는 빠져 있습니다.
- **처리**: 시장 운영자 관점의 reserve 산정으로 위치 잡기 (운영자도 같은 subset만 보고 forecast함)
- **보고서 명시**: 시스템 전체 PV가 아닌 시장 PV 기준임을 명시

#### 한계 3: PV 예측 데이터 부족
시간별 PV 예측은 2일치만 존재합니다. 학습용으로 부족.
- **처리**: **변동성 분해 패러다임으로 전환**. 예측 오차 대신 STL remainder를 변동성으로 정의.
- 2일치 예측은 STL remainder의 std와 비교하는 **검증 anchor**로 사용.

#### 한계 4: 풍력 예측 없음
KPX는 풍력 예측을 공개하지 않습니다.
- **처리**: 변동성 분해로 통일 적용. PV와 동일하게 STL remainder 사용.

#### 한계 5: 시간 해상도가 시간 단위
1초·1분 단위 변동성을 직접 측정 불가.
- **처리**: 3차 reserve(30분~1시간)는 한국 데이터 직접. 2차(10분)는 다운스케일. 1차·FR은 외국 문헌값 + 한국 설비 비례 스케일링.
- 단, **5분 demand 예측 데이터가 있으므로 demand 쪽은 2차 reserve도 직접 사이징 가능**.

#### 한계 6: KPG 193은 2022년, KPX 데이터는 더 최근
시점이 다릅니다.
- **처리**: 변동성 통계는 KPX 최근 데이터에서 추출(통계적 신뢰도 우선). UC 시뮬레이션은 KPG 193의 2022년 프로필 사용(시스템 일관성 우선). 변동성 통계로 산정된 reserve를 KPG 193 UC에 입력.

### 4.3 사용하지 않는 데이터

- **KMA 날씨 데이터(LDAPS)**: KPG 193에 포함되어 있지만 사용하지 않습니다.
- **이유**: 본 프로젝트의 연구질문은 "reserve 산정 방법"이지 "VRE 예측 개선"이 아님. 날씨를 features로 쓰면 두 contribution이 섞임. STL의 seasonal component가 평균적 날씨 패턴을 이미 흡수하므로, 본질적으로 빠지는 것은 없음.
- **5번 항목(향후 개선)에 명시**: NWP-conditional sizing을 후속 과제로 언급.

---

## 5. Step 1 — 변동성 추출

### 5.1 두 패러다임: 예측 오차 vs 변동성

Reserve를 산정하려면 "얼마만큼의 불확실성을 덮어야 하는가"를 정량화해야 합니다. 두 가지 시각이 있습니다.

**예측 오차 패러다임**
- 정의: uncertainty = (실측값) − (예측값)
- 필요: 예측 시계열과 실측 시계열 모두
- 해석: "이 forecast 모델이 틀리는 만큼을 reserve로 덮는다"

**변동성 분해 패러다임 (본 프로젝트가 채택)**
- 정의: uncertainty = (실측값) − (예측 가능한 결정론적 패턴)
- 필요: 실측 시계열만
- 해석: "어떤 forecast 모델을 쓰든 잡지 못하는 본질적 변동성을 reserve로 덮는다"

본 프로젝트는 PV·Wind 예측 데이터가 부족하므로 후자를 택합니다. 이는 임시방편이 아니라 **Holttinen et al., IEEE TPS의 다수 논문에서 표준으로 인정되는 정통 접근**입니다. Do et al. (2023)이 차용한 외국 변동성 계수들도 사실 이 방식으로 얻어진 값입니다.

### 5.2 STL 분해란 무엇인가

**STL** = Seasonal-Trend-Loess. 시계열을 세 부분으로 분리하는 표준 통계 방법입니다.

```
y(t) = trend(t) + seasonal(t) + remainder(t)
```

각 부분의 의미:

- **trend(t)**: 장기 추세. 예) PV 설비가 매년 늘어서 평균 발전량이 증가하는 효과.
- **seasonal(t)**: 주기적 패턴. 일주기(하루 안의 시간별)·연주기(계절별). 평균적 날씨도 여기 흡수됨.
- **remainder(t)**: 위 둘로 설명 못 하는 잔차. **이게 우리가 reserve로 덮어야 할 변동성**.

#### 직관적 예시
어느 7월 14시 PV 발전량이 18,000 MW라고 하자.
- 7월 14시의 평균(seasonal)은 16,000 MW
- 그 해 PV 설비 증가분 trend는 +500 MW
- 따라서 모델 예측 = 16,500 MW
- 실측은 18,000 MW이므로 remainder = +1,500 MW

이 +1,500 MW가 "예측 가능한 패턴 외의 양의 편차"입니다. 만약 reserve가 1,000 MW만 확보돼 있었다면 500 MW를 어디서든 메꿔야 했을 것입니다.

이런 remainder 값을 1년치 모으면 분포가 나옵니다. 그 분포의 표준편차가 "이 변수의 본질적 변동성"의 척도가 됩니다.

### 5.3 PV·Wind에 STL 적용

각 변수에 대해 다음과 같이 적용합니다.

**PV (전국 집계)**
1. 시도별 PV 시계열을 합산하여 전국 단일 시계열 생성
2. ESS 영향 제거 (일출 전·일몰 후 0으로 클리핑)
3. STL 분해: 일주기(period=24) + 연주기(period=8760)
4. remainder 시계열 저장 → 분포 분석 입력

**Wind (육지/제주 합산)**
1. 육지 + 제주 시계열 합산
2. STL 분해 (동일 주기)
3. remainder 시계열 저장

#### 왜 시도별 PV를 먼저 합산하나
이론적으로는 시도별 의존구조를 vine copula로 잡으면 더 정밀합니다. 그러나 ① 학부 프로젝트 범위를 넘고, ② 한국 PV는 지리적으로 분산되어 있어 aggregate 변동성이 거의 평탄해진다는 사실이 알려져 있어, 단순 합산 방식이 충분히 정당화됩니다. 시도별 모델링은 5번 항목(향후 개선)에 언급.

### 5.4 Demand는 STL 대신 실제 forecast error 사용

Demand는 5분 단위 예측 데이터가 2년+ 존재합니다. 따라서 STL 대신 **실제 forecast error**를 직접 사용합니다.

```
demand_forecast_error(t) = demand_actual(t) − demand_forecast(t)
```

- 5분 단위로 계산 → 1시간 평균, 10분 평균 등 필요한 해상도로 집계
- 학술적으로 더 강력한 정보 (실제 운영자 forecast가 들어 있음)

이는 **변수마다 가용한 최선의 방법을 사용하는 hybrid 설계**입니다. PV·Wind는 forecast 부재로 변동성 분해, Demand는 forecast 가용성으로 직접 측정. 보고서에서 이를 명시적으로 정당화합니다.

### 5.5 Climatology baseline — sanity check

STL의 결과가 신뢰할 만한지 비교하기 위해, 더 단순한 방법으로도 한 번 더 계산합니다.

**Climatology 방법**: 각 (월, 요일타입, 시간) 조합의 과거 평균을 deterministic part로 사용.
```
climatology(t) = mean over past years of {y(t') : t'와 t의 (월, 요일, 시간) 일치}
residual(t) = y(t) − climatology(t)
```

만약 STL remainder와 climatology residual의 분포가 비슷하면 결과가 **robust**하다는 증거가 됩니다. 슬라이드 한 장으로 들어가서 평가자에게 "방법이 안정적"이라는 인상을 줍니다.

### 5.6 2일치 PV 예측을 활용한 검증

STL이 추출한 remainder가 실제 KPX forecast error와 같은 스케일인지 확인합니다.

1. KPX 2일치 PV 예측 데이터로 실제 forecast error 계산
2. 같은 기간의 PV remainder(STL)와 비교
3. 두 std가 비슷하면 → "STL remainder가 실제 forecast error의 reasonable proxy"
4. 다르면 → 비율 보정 + 보고서 한계 명시

이 한 슬라이드가 "왜 STL을 신뢰할 수 있는가"의 직접적 답이 됩니다.

---

## 6. Step 2 — Marginal 분포 적합

### 6.1 왜 분포를 적합하는가

Step 1에서 각 변수의 변동성 시계열(remainder 또는 forecast error)을 얻었습니다. 이제 이 시계열로부터 **확률분포**를 추정해야 합니다. 이유는 reserve 사이즈가 "분포의 분위수"로 정의되기 때문입니다.

예: "3σ reserve"란 표준편차의 3배. 가우시안 분포라면 99.7% 확률을 덮음.

### 6.2 분포 적합 방법

세 가지 선택지가 있습니다.

**(a) 정규분포(Gaussian)**: σ만 추정하면 끝. 단순하지만 꼬리(extreme values)에서 과소평가 가능.

**(b) Student-t 분포**: 자유도 ν 파라미터로 꼬리 두께 조절. 실제 forecast error는 정규보다 꼬리가 두꺼운 경우가 많아 더 적합.

**(c) Empirical CDF**: 데이터에서 직접 분위수 계산. 분포 가정 없음. 데이터 수가 많아야 안정적.

**권장**: **(b) Student-t를 메인**, **(c) empirical CDF를 stress test용**으로 병행. (a)는 비교군.

### 6.3 정규성 검정과 꼬리 확인

분포를 적합하기 전에 다음을 확인합니다.

- **Q-Q plot**: 데이터가 정규분포에 얼마나 가까운지 시각화
- **Shapiro-Wilk 또는 Anderson-Darling**: 정규성 검정
- **Excess kurtosis(첨도)**: 꼬리의 두께. 0보다 크면 정규보다 두꺼움

대부분의 reserve 관련 문헌에서 전력 시계열의 forecast error는 두꺼운 꼬리(heavy tail)를 가진다고 보고됩니다. Student-t의 자유도 ν는 보통 5~15 사이에서 적합됩니다.

---

## 7. Step 3 — Copula로 결합분포 모델링

### 7.1 단변량과 다변량의 차이

Step 2까지는 PV remainder, Wind remainder, Demand forecast error 각각의 분포(=marginal 분포)를 얻었습니다. 그러나 reserve가 진짜 덮어야 할 것은 **세 변수의 합인 net load의 변동성**입니다.

```
net_load(t) = demand(t) − PV(t) − Wind(t)
net_load_uncertainty(t) = demand_err(t) − PV_rem(t) − Wind_rem(t)
```

세 변수가 **독립**이라면 분산은 그냥 더해집니다.
```
Var(net_load_unc) = Var(demand_err) + Var(PV_rem) + Var(Wind_rem)
```

그러나 실제로는 의존성이 있습니다. 예시:
- **여름 폭염일**: demand↑(에어컨), PV↑(맑음). 둘 다 양의 편차 → 상쇄 효과로 net load 변동 작음
- **여름 흐린 일**: demand 평균, PV↓. PV만 음의 편차 → net load 변동 큼

이 의존구조를 무시하면 reserve가 과대 or 과소가 됩니다. **Copula가 이걸 잡습니다.**

### 7.2 Copula의 핵심 아이디어

Copula는 한 문장으로 **"marginal 분포와 의존구조를 분리해서 다루는 도구"** 입니다.

수학적으로(Sklar의 정리), 어떤 다변량 분포 F(x₁, x₂, x₃)도 다음과 같이 분해됩니다.
```
F(x₁, x₂, x₃) = C(F₁(x₁), F₂(x₂), F₃(x₃))
```

여기서:
- F₁, F₂, F₃은 각 변수의 marginal CDF (Step 2에서 적합)
- C는 copula 함수 (= 의존구조 자체)

직관적으로: 각 변수를 percentile rank로 변환(0~1 균등)하고, 그 변환된 변수들의 결합분포가 copula입니다. **C는 marginal과 무관하게 의존성만 본다**는 게 핵심.

### 7.3 왜 단순 공분산으로는 안 되는가

공분산(피어슨 상관계수)도 의존성을 잡지만 한계가 있습니다.

- **선형 의존성만** 잡음. 비선형 의존(꼬리에서만 강한 상관)은 못 잡음
- **가우시안 가정**에 묶임. heavy-tail에서 부정확

Copula는 비선형·꼬리 의존성을 잡습니다. 특히 **극단 사건의 동시 발생**(예: 폭염일에 demand 양의 편차와 PV 음의 편차가 동시) 확률을 정확히 모델링합니다.

### 7.4 어떤 copula를 쓸 것인가

대표적 후보:

| Copula | 특징 | 추천 여부 |
|---|---|---|
| Gaussian | 단순, 꼬리 의존성 없음 | 비교군 |
| Student-t | 꼬리 의존성 있음, 대칭 | **메인 권장 ★** |
| Clayton | 하방 꼬리 의존성 강조 | 옵션 |
| Gumbel | 상방 꼬리 의존성 강조 | 옵션 |
| Vine | 다변량 유연 모델링 | 학부 범위 초과 |

**Student-t copula 권장**: 자유도 ν 하나만 더 추정하면 꼬리 의존성 처리 가능. Julia에는 `Copulas.jl` 패키지가 있고 R `copula` 패키지도 사용 가능.

### 7.5 적합 절차

1. 각 변수를 자기 marginal CDF로 변환 → uniform(0,1) 변수 u₁, u₂, u₃ (이를 **pseudo-observation**이라 함)
2. (u₁, u₂, u₃) 위에 copula 적합 → 의존 파라미터 (예: Student-t의 ν와 상관행렬 R) 추정
3. 적합도 검정 (Kendall's tau, log-likelihood)

### 7.6 Net Load 변동성 분포 도출

적합된 copula로 몬테카를로 시뮬레이션을 수행합니다.

1. Copula에서 (u₁, u₂, u₃) 샘플을 N=10,000개 생성
2. 각 샘플을 inverse marginal CDF로 변환 → (demand_err, PV_rem, Wind_rem) 샘플
3. net_load_unc = demand_err − PV_rem − Wind_rem 계산
4. 결과 N개의 net_load_unc로 분포 추정

이 분포가 **reserve 사이즈 결정의 직접적 입력**입니다.

---

## 8. Step 4 — Reserve 사이즈 산정

### 8.1 신뢰수준의 의미

Step 3에서 얻은 net_load_unc 분포에서, **"어디까지를 reserve로 덮을 것인가"** 를 정해야 합니다.

이를 **신뢰수준(confidence level)** 이라 부릅니다.

| 신뢰수준 | 가우시안 기준 | 의미 |
|---|---|---|
| 1σ ≈ 68.3% | 평균 ± 1σ 안의 사건 | 평범한 변동만 덮음 |
| 2σ ≈ 95.4% | 평균 ± 2σ 안 | 대부분의 사건 덮음 |
| 3σ ≈ 99.7% | 평균 ± 3σ 안 | 거의 모든 사건 |

#### 트레이드오프

**Reserve 크게** (3σ): commitment 비용 증가 (발전기 더 많이 켜야 함). Load shed는 거의 없음.

**Reserve 작게** (1σ): commitment 비용 절감. 그러나 극단일에 load shed 발생 → VoLL × shed = 막대한 비용.

총비용 = 발전비 + Startup + Commitment 추가비용 + (VoLL × Load shed)

**최적 신뢰수준은 U자 곡선의 바닥**에 있습니다. 이 곡선 자체가 본 프로젝트의 핵심 결과 슬라이드입니다.

### 8.2 종류별 사이즈 계산법

각 reserve 종류는 시간 스케일이 다르므로 다르게 계산합니다.

#### 3차 reserve (30분~1시간)
가장 큰 부분. **한국 데이터 직접 사용**.
```
Reserve_3차(t) = net_load_unc 분포의 (1-α)/2 분위수
```
where α = 신뢰수준 (예: α=0.997 → 3σ).

상방·하방 분리:
- 상방 reserve_3차 = 99.85% 분위수 (양의 편차 대비, "발전 부족" 위험)
- 하방 reserve_3차 = 0.15% 분위수 (음의 편차 대비, "발전 과잉" 위험)

#### 2차 reserve (10분)
- **Demand 부분**: KPX 5분 forecast error를 10분 단위로 집계 → 분포 → 분위수. 직접.
- **VRE 부분**: 시간 단위 STL remainder를 10분 단위로 다운스케일. 가정: 변동성은 시간 스케일의 √(시간)에 비례 (Brown noise 가정).
  ```
  Var(10-min VRE rem) ≈ Var(60-min VRE rem) × (10/60)
  std(10-min VRE rem) ≈ std(60-min VRE rem) × √(10/60)
  ```
- 두 부분을 copula로 결합 (1시간 copula 구조를 재사용)
- **외국 문헌(Ela et al., NREL 2013)과 비교 검증**: 비슷한 std가 나오면 OK

#### 1차 reserve (10초)
시간 단위 데이터로 직접 추정 불가. **외국 문헌값을 한국 VRE 설비비례로 스케일링**.
```
Reserve_1차 = Ref_1차_factor × (한국 VRE 설비 / Ref VRE 설비)
```
- 출처: Do et al. (2023)이 인용한 Korea Hydro & Nuclear Power 2020 보고서, 또는 Ela et al. NREL 2013
- 보고서 명시: "1차 reserve 사이즈는 데이터 한계로 문헌값을 적용. 향후 KPX 분 단위 데이터 확보 시 재추정 필요."

#### FR (5분)
1차와 동일 방식. 문헌값 × 한국 VRE 설비 비례.

### 8.3 시간별 reserve 스케줄

위 식들은 모두 "특정 시간의 변동성"에 대한 값입니다. STL의 seasonal component가 시간별로 다르므로, **시간 t마다 reserve_3차(t), reserve_2차(t)가 다른 값**이 됩니다.

결과적으로 시간별 reserve 스케줄이 도출됩니다.
```
{Reserve_FR(t), Reserve_1차(t), Reserve_2차(t), Reserve_3차(t)}, t=1..24
```

이것이 KEMOR 상수 방식과 비교될 본 프로젝트의 **Proposed reserve**입니다.

---

## 9. Step 5 — UC 모델 구성

### 9.1 UC 기본 수식

UC는 다음 형태의 최적화 문제입니다.

**목적함수**: 24시간 총비용 최소화
```
min Σₜ Σ_g [C_NL_g · v_{g,t} + C_SU_g · y_{g,t} + C_SD_g · z_{g,t}
            + C_var_g · p_{g,t}]
            + VoLL · Σₜ ls_t
```

여기서:
- v_{g,t} = 발전기 g가 시간 t에 켜져 있는지 (0/1)
- y_{g,t} = 시간 t에 켜졌는지 (0/1)
- z_{g,t} = 시간 t에 꺼졌는지 (0/1)
- p_{g,t} = 시간 t 발전기 g의 출력 (MW)
- ls_t = 시간 t의 load shedding (MW)
- C_NL = no-load cost, C_SU = startup, C_SD = shutdown, C_var = 변동비

**제약조건**:

1. 수급 균형
```
Σ_g p_{g,t} + P_renew(t) − ls_t = D(t),  ∀t
```

2. 발전기 출력 한계
```
v_{g,t} · P_min_g ≤ p_{g,t} ≤ v_{g,t} · P_max_g,  ∀g, t
```

3. 램프 제약
```
p_{g,t} − p_{g,t-1} ≤ Ramp_g · v_{g,t-1} + SU_g · y_{g,t}
p_{g,t-1} − p_{g,t} ≤ Ramp_g · v_{g,t} + SD_g · z_{g,t}
```

4. 최소 가동/정지 시간 (UT, DT)

5. **Reserve 제약 (본 프로젝트의 핵심)**
```
Σ_g [P_max_g · v_{g,t} − p_{g,t}] ≥ Reserve_상방(t)
Σ_g [p_{g,t} − P_min_g · v_{g,t}] ≥ Reserve_하방(t)
```
즉 "켜진 발전기들의 여유 capacity가 reserve 요구량 이상"

### 9.2 우리 UC의 구체화

**Single-bus 가정**으로 단순화:
- 193개 노드 무시, 전국 = 1점
- 송전제약 무시
- 122개 발전기 + 시간별 reserve constraint

**발전기 데이터**: KPG 193의 Table IV
- LNG, Coal, Nuclear 연료원별 파라미터 그대로
- Min Gen %, Ramp Rate %/h, UT, DT, Startup Cost, 2차 cost 함수

**Reserve constraint 두 버전 토글**:
- **Baseline**: KEMOR 상수 — `Reserve_FR=700, 1차=1000, 2차=1400, 3차=1400` (모든 시간 동일)
- **Proposed**: Step 4의 시간별 값 — 4종이 시간별로 다르게 설정

### 9.3 Load Shedding 처리

수급 불일치 시 load shed가 발생합니다. VoLL = $3,500/MWh가 페널티로 들어가서, 총비용 함수가 load shed를 강하게 회피하도록 합니다.

```
ls_t ≥ 0
ls_t ≤ D(t)  (전체 부하 이상 셰드 불가)
```

### 9.4 Julia 구현

- **언어**: Julia 1.10+
- **모델링**: JuMP.jl
- **솔버**: Gurobi (학술 라이선스)
- **데이터 처리**: DataFrames.jl, CSV.jl
- **통계**: Distributions.jl, StatsBase.jl, Copulas.jl
- **시계열 분해**: R `stl()` 결과를 CSV로 import, 또는 Python `statsmodels` 사용 후 CSV 교환

---

## 10. Step 6 — 비교 실험 설계

### 10.1 테스트 케이스

연 단위 시뮬레이션은 데이터·계산 모두 부담입니다. 대신 **대표일 방식**을 채택합니다.

**4계절 대표일**:
- 봄: 4월 중순 — VRE 비중 높은 일 (저부하·고PV)
- 여름: 7월 22일 — 최대 부하일 (KPG 193 논문이 사용한 날)
- 가을: 10월 중순 — 평균적 일
- 겨울: 1월 중순 — 차상위 부하일

**Stress day** (1~2개):
- 변동성 극단일: net_load_unc의 std가 99% 분위수에 해당하는 날 선택
- 합성 가능: Bootstrap으로 forecast error 분포에서 극단 realization 생성

### 10.2 비교 프로토콜

각 테스트 케이스에 대해:
1. UC를 두 reserve 방식으로 각각 풀이
2. 결과(commitment, dispatch, load shed) 저장
3. 사후 비교

```
For each test_day in {봄, 여름, 가을, 겨울, stress1, stress2}:
    For each method in {Baseline (KEMOR), Proposed}:
        Solve UC with appropriate reserve constraint
        Record (cost_total, cost_components, load_shed, reserve_utilization)
```

### 10.3 비교 지표

| 지표 | 의미 |
|---|---|
| Total cost | 발전비 + Startup + Load shed × VoLL |
| Scheduling cost | 발전기 켜는 비용 (no-load + startup) |
| Operating cost | 발전 변동비 |
| Load shed (MWh) | 부족분 |
| Reserve sizing (MW) | 시간별 reserve 총량 |
| Reserve utilization | 실제로 활용된 reserve / 사이즈 |

### 10.4 신뢰수준 sweep (핵심 슬라이드)

Proposed 방법에서 신뢰수준 α를 바꿔가며 같은 실험을 반복합니다.

```
For α in {1σ, 1.5σ, 2σ, 2.5σ, 3σ, 3.5σ}:
    Compute Reserve_proposed(α)
    Solve UC with this reserve
    Record costs
```

X축: α (또는 reserve 사이즈), Y축: 비용 구성요소
- Commitment 비용 (α에 따라 증가)
- Load shed 비용 (α에 따라 감소)
- Total (U자 형태)

이 곡선에 **KEMOR 상수 위치를 한 점**으로 표시. 시각적으로 "KEMOR는 최적이 아니다"를 보여줄 수 있습니다.

### 10.5 1번·2번 항목과의 통합

같은 코드베이스에서 다음 비교를 추가로 실행:

**1번 항목**: 24개 hourly ED 독립 풀이 vs UC 기반 ED
- 같은 발전기·부하·reserve 입력
- UC commitment 사용 vs 매 시간 새로 풀이
- 결과: UC가 intertemporal 제약(UT, DT, ramp) 덕에 비용 우위

**2번 항목**: Snapshot UC (intertemporal 제약 무시) vs 24-h UC
- Snapshot은 매시간 binary 결정을 독립적으로
- 24-h는 연결된 binary 결정
- 결과: 24-h가 ramp/UT/DT 충족하면서 더 낮은 비용

이 두 비교는 same codebase, same data, 옵션만 토글해서 처리 가능합니다.

---

## 11. 프로젝트 5개 점수항목 매핑

프로젝트 공지의 5개 항목 각각에 우리 산출물이 어떻게 대응되는지.

| 항목 | 점수 | 내용 | 우리 산출물 |
|---|---|---|---|
| 1 | 20 | Independent hourly ED vs UC-based ED | §10.5에서 같은 코드로 비교 실험 + 슬라이드 |
| 2 | 25 | Snapshot UC vs 24-h UC | §10.5에서 같은 코드로 비교 + 슬라이드 |
| 3 | 30 | UC with reserve, propose & justify | §5~10 전체. 메인 contribution |
| 4 | 15 | Julia scripts, data sources, assumptions | 코드 + 본 문서가 그대로 답 |
| 5 | 10 | Potential enhancements | §12에서 정리 (날씨, 다중지점 copula, multi-area UC, n−1 contingency 등) |
| | **100** | | |

### 11.1 발표 슬라이드 구성 (15분)

추천 슬라이드 흐름:
1. Title + 팀 (1장)
2. 한국 전력시장과 reserve 문제 (2장)
3. KEMOR 한계 + 우리 접근의 위치 (2장)
4. 방법론 overview — Figure 1 스타일 (1장)
5. 데이터 + 한계 정리 (1장)
6. STL 분해 결과 + Climatology 비교 (1장)
7. Copula 적합 결과 + 검증 (1장)
8. Reserve 사이즈 결과 (시간별 곡선) (1장)
9. UC 비교 — Case별 결과 표 (1장)
10. **신뢰수준 sweep U자 곡선** (1장 — 핵심)
11. 1번·2번 항목 결과 요약 (1장)
12. 한계와 향후 개선 (1장)
13. 결론 + Contribution Section (1장)

---

## 12. 한계와 향후 개선 (Section 5: 10pt)

보고서의 5번 항목으로 들어갈 자기 비판 항목들.

### 12.1 모델링 한계

**1) 날씨 데이터 미사용**
- 본 연구는 STL 변동성 분해에 기반. NWP feature를 도입한 conditional sizing은 후속 과제
- KMA LDAPS 1.5km 해상도 데이터를 features로 ML 모델에 투입 시, 예측 가능한 변동성이 추가로 줄어 reserve 절감 가능

**2) Single-bus 가정**
- 송전제약 무시. 실제로는 지역 reserve가 transmission으로 전달 가능한지가 중요
- KPG 193의 193-bus DC-OPF로 확장 가능 (Liu & Conejo 식)

**3) Wind forecast 합성 의존**
- KPX가 wind forecast를 공개하지 않아 변동성 분해로 우회
- 향후 한국에 wind forecast 데이터가 공개되면 직접 forecast error 사용 가능

**4) 시간 해상도 한계**
- 1차·FR reserve는 외국 문헌값에 의존
- 향후 KPX 분 단위·초 단위 데이터 확보 시 재추정

**5) n−1 contingency 미포함**
- 본 모델은 forecast/variability uncertainty만 다룸
- Liu & Conejo 식 corrective security constraint를 추가하면 1차 reserve의 contingency 대응 역할 직접 모델링 가능

**6) BTM(자가용) 미반영**
- 시장 PV만 모델링. 시스템 전체 PV는 더 큼
- 시장 운영자 관점에서는 적절하나, 총 시스템 reserve 정책 논의 시 한계

### 12.2 방법론 확장 후보

**A. Vine copula로 시도별 PV 의존성 모델링**
- 17개 시도 PV remainder의 결합분포
- 한국 PV의 지리적 분산이 reserve를 얼마나 줄여주는지 정량화

**B. Conformal prediction**
- 분포 가정 없이 reserve 사이즈 직접 추정
- 더 보수적이지만 robust

**C. Stochastic UC (Liu & Conejo 식)**
- Reserve를 명시적으로 정하지 않고 시나리오로 표현
- 본 연구의 explicit reserve와 비교

**D. Real-time market 모델링**
- Day-ahead UC + real-time imbalance market의 통합

---

## 13. 용어집

본 문서에서 사용한 용어 정리.

| 용어 | 영문 | 설명 |
|---|---|---|
| UC | Unit Commitment | 발전기를 켤지/끌지 결정하는 일 단위 최적화 |
| ED | Economic Dispatch | 켜진 발전기 안에서 출력 배분 |
| Reserve | Reserve | 예측 못한 변동에 대비한 여유 발전 능력 |
| FR | Frequency Regulation | 주파수 조정 reserve (5분 응동) |
| AGC | Automatic Generation Control | 자동 발전 제어 (= 2차 reserve) |
| VRE | Variable Renewable Energy | 변동성 재생에너지 (PV, Wind) |
| KEMOR | Korean Electricity Market Operation Rules | 한국 전력시장 운영규칙 |
| KPX | Korea Power Exchange | 한국전력거래소 |
| KPG 193 | — | 193-bus 합성 한국 그리드 (Song & Kim 2024) |
| STL | Seasonal-Trend-Loess | 시계열 분해 방법 |
| Copula | — | 의존구조와 marginal 분포를 분리해 다루는 도구 |
| Marginal | — | 다변량 중 한 변수의 단변량 분포 |
| Empirical CDF | — | 데이터에서 직접 계산한 누적분포함수 |
| VoLL | Value of Lost Load | 부하 차단의 경제적 손실 ($/MWh) |
| Net Load | — | 부하에서 VRE를 뺀 값 (= 화석연료가 공급해야 할 양) |
| Load Shedding | — | 부족분만큼 부하를 강제 차단 |
| Curtailment | — | 재생에너지 출력을 강제로 줄임 |
| n−1 contingency | — | 가장 큰 단일 발전기 하나가 고장 났을 때의 시나리오 |
| Ramp Rate | — | 발전기가 시간당 출력을 얼마나 빠르게 바꿀 수 있는지 (MW/h) |
| UT, DT | Up-Time, Down-Time | 발전기가 한번 켜지거나 꺼진 후 유지해야 하는 최소 시간 |
| SARIMA | Seasonal ARIMA | 계절성을 가진 자기회귀이동평균 시계열 모델 |
| Persistence forecast | — | "오늘 14시 = 어제 14시" 같은 단순 예측 |
| BTM | Behind-the-Meter | 미터기 뒤편 (계량되지 않는 자가용 발전) |
| ESS | Energy Storage System | 에너지 저장 장치 |
| MILP | Mixed-Integer Linear Programming | 일부 변수가 정수인 선형계획법 |

---

## 14. 참고문헌

### 14.1 핵심 논문

**[Ref 1] Liu, X., & Conejo, A. J. (2024).** Day-ahead reserve determination in power systems with high renewable penetration. *International Journal of Electrical Power and Energy Systems*, 156, 109703.
- SC-SUC 모델. Reserve를 implicit하게 결정하는 두 단계 stochastic programming
- 비교 대상: AR-UC, SR-UC

**[Ref 2] Do, I., Lee, S., Seo, G.-S., & Kim, S. (2023).** An Analysis of the Effects of Renewable Energy Intermittency on the 2030 Korean Electricity Market. *Energies*, 16(10), 4189.
- 한국 시장에서 KEMOR 상수 reserve의 한계 + VRE 비례 추가 방법 평가
- 본 프로젝트의 시작점

**[Ref 3] Song, G., & Kim, J. (2025).** KPG 193: A Synthetic Korean Power Grid Test System for Decarbonization Studies. *arXiv:2411.14756*.
- 본 프로젝트가 사용하는 그리드 데이터셋
- 발전기 파라미터, 부하, 재생 프로필 모두 제공

### 14.2 추가 참고

- **Holttinen, H. et al. (2009).** Design and operation of power systems with large amounts of wind power. IEA Wind Task 25.
- **Ela, E., Diakov, V., Ibanez, E., & Heaney, M. (2013).** *Impacts of Variability and Uncertainty in Solar Photovoltaic Generation at Multiple Timescales.* NREL Tech Report.
- **Bruninx, K., & Delarue, E. (2017).** Endogenous probabilistic reserve sizing and allocation in unit commitment models. *IEEE Trans. Power Syst.*, 32(4), 2593–2603.
- **Cleveland, R. B., Cleveland, W. S., McRae, J. E., & Terpenning, I. (1990).** STL: A seasonal-trend decomposition. *Journal of Official Statistics*, 6(1), 3–73.
- **Nelsen, R. B. (2006).** *An Introduction to Copulas*, 2nd ed. Springer.

### 14.3 데이터 출처

- KPG 193: https://github.com/agm-center/kpg-testgrid
- KPG 193 dataset page: https://sites.google.com/view/ego-lab/resources/kpg-test-system
- KPX 공공데이터: https://www.data.go.kr (search: 한국전력거래소)
- KPX 정보공개: https://new.kpx.or.kr/menu.es?mid=a10107020000
- KEMOR: https://new.kpx.or.kr/board.es?mid=a10205010000&bid=0030

### 14.4 소프트웨어

- Julia: https://julialang.org
- JuMP: https://jump.dev
- Gurobi: https://www.gurobi.com (academic license)
- Copulas.jl: https://github.com/lrnv/Copulas.jl
- Distributions.jl: https://juliastats.org/Distributions.jl
- DataFrames.jl: https://dataframes.juliadata.org

---

## 부록 A. 구현 작업 순서 (예비)

본격 코딩 시작 시 권장 순서. 본 문서는 메소드 설명이지 일정표가 아니므로, 별도 작업 task list로 관리할 것.

1. **환경 셋업**: Julia, JuMP, Gurobi, 필요 패키지 설치 + 동작 확인
2. **KPG 193 데이터 로드 및 검증**: MATPOWER 파일 → JuMP 모델로 import
3. **Baseline UC 구현**: KEMOR 상수 reserve로 24-h UC 풀이, 결과 sanity check
4. **KPX 데이터 다운로드 + 전처리**: PV(시도별 합산), Wind(육지/제주 합산), Demand
5. **STL 분해 구현**: PV, Wind에 적용 → remainder 시계열 저장
6. **Demand forecast error 계산**: 5분 데이터로 직접 계산
7. **Marginal 분포 적합**: Student-t fitting, Q-Q plot 검증
8. **Copula 적합**: Student-t copula on (PV_rem, Wind_rem, demand_err)
9. **Net load 변동성 분포 도출**: 몬테카를로 10,000 샘플
10. **Reserve 사이즈 계산**: 시간별, 종류별
11. **Proposed UC 실행**: 시간별 reserve constraint
12. **결과 비교**: Total cost, Load shed 등
13. **신뢰수준 sweep**: 1σ~3σ, U자 곡선
14. **1번·2번 항목 비교 실험**
15. **슬라이드 작성**
16. **발표 리허설**

---

## 마치며

본 문서는 프로젝트 시작 시점의 설계서입니다. 구현 중 발견되는 사실에 따라 일부 가정·방법은 수정될 수 있습니다. 그럴 때마다 본 문서를 업데이트하여 항상 "현재 합의된 방법론"을 기록합니다.

특히 다음 시점에 본 문서를 재검토할 것:
- 데이터 로딩 후 (실제 데이터 품질 확인)
- Baseline UC가 풀린 후 (모델 정합성 확인)
- 변동성 통계 추출 후 (분포 가정 적정성 확인)
- 첫 비교 실험 결과 후 (이론과 실제 차이 확인)

**다음 단계**: 본 문서를 동의·확정한 뒤, 구현 작업 task list를 별도 등록하고 코드 작성을 시작합니다.
