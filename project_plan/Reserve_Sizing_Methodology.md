# EL5011 Project 2 — 예비력 산정 방법론 (실행 설계서)

## 0. 이 문서의 목적과 위치

### 0.1 무엇을 위한 문서인가

본 문서는 팀원이 작성한 `PSE_PJ2_Methodology.pdf`의 후속 설계서이다. 그 문서가 다룬 큰 그림(STL 분해, copula 결합, U-curve 비교)을 유지하되, 다음 세 가지 핵심 결정을 반영하여 한 학기 안에 완성 가능한 형태로 좁혔다.

1. **예비력 카테고리를 KEMOR 4종(FR/1차/2차/3차)에서 응동시간 기반 3티어로 단순화**
2. **산정 패러다임을 변수별 가용 데이터에 맞춰 통일** (수요는 forecast error, 재생은 STL remainder)
3. **검증을 분포 적합도 검정에서 운영적 walk-forward 백테스트로 이동**

이 세 결정의 근거는 본 문서 본문에서 각 결정 지점마다 명시한다.

### 0.2 본 문서의 범위

| 포함 | 제외 |
|------|------|
| 예비력 사이즈 산정 방법 | UC 모델 구현 (KEMOR 운영규칙 별도 구현) |
| 검증 방법론 | Project 1번/2번 항목 (Independent ED vs UC-based, Snapshot UC vs 24h UC) |
| 필요 데이터 정의 | 슬라이드 디자인 |
| 구현 작업 순서 | 발표 리허설 |

### 0.3 독자 가정

전력시스템·통계·최적화의 학부 수준 지식. 팀원 문서의 1~2장(전력시스템 기초, KEMOR 한계)에 해당하는 배경 설명은 본 문서에서 반복하지 않는다.

---

## 1. 방법론 핵심 결정사항

### 1.1 예비력 카테고리: 응동시간 기반 3티어

KEMOR 4종을 응동시간 기반 3티어로 재정의한다.

| 티어 | 응동시간 | 정의 | KEMOR 대응 |
|------|---------|------|-----------|
| **Fast** | ≤10분 | 10분 내 응동 가능한 ramp-up 능력 | FR + 1차 + 2차 |
| **Slow** | 10분~1시간 | 10~60분 내 응동 가능 | 3차의 빠른 부분 |
| **Standby** | >1시간 | 인력 투입 가능한 대기 | 3차의 나머지 + 비명시적 부분 |

**결정 근거.**

첫째, 가용 데이터의 시간 해상도(시간 단위)에서 직접 산정 가능한 범위는 Slow와 Fast(다운스케일)뿐이다. 1차·FR을 별도 카테고리로 두면 결국 외국 문헌값 차용에 의존하게 되어 정량적 contribution이 약화된다.

둘째, 국제 시장도 응동시간 기반 3~4단 구조다 (ENTSO-E: FCR/aFRR/mFRR/RR, MISO/PJM: Regulation/Spinning/Supplemental/Non-spinning). 본 프로젝트의 차별점은 "체계의 발명"이 아니라 "한국이 사실상 응동시간 기반으로 운영하면서도 규정상 카테고리가 모호한 상태인데, 이를 명시적·정량적으로 재정의하고 사이즈를 한국 데이터로 산정"하는 것이다.

**본 프로젝트의 정량화 범위.** Standby는 KEMOR 값 그대로 유지하고, **Fast와 Slow만 데이터 기반으로 산정**한다.

**Q&A 방어 (왜 Standby는 정량화하지 않았는가).** 발표에서 받을 수 있는 질문이므로 미리 답을 고정해 둔다.

> 본 프로젝트의 데이터 해상도는 시간 단위(KPX 공공데이터 기준)이다. 이 해상도에서 60분 이상 응동 범위의 변동성은 시간 t와 t+1 사이의 차이가 이미 Slow 카테고리에 흡수되며, 더 긴 시간 스케일에서는 변동성이 STL의 trend·seasonal 성분으로 평탄화되어 remainder에 의미 있는 신호가 남지 않는다. 즉 시간 단위 데이터로는 Standby 사이즈의 데이터 기반 산정이 통계적으로 정당화되지 않는다. 본 프로젝트의 contribution은 **데이터 해상도가 의미 있는 차이를 만드는 Fast/Slow에 집중**하고, Standby는 인력 투입·n−1 contingency 등 본 연구가 다루지 않는 운영 요인에 의해 결정되므로 KEMOR 값을 유지한다. 향후 분 단위·초 단위 데이터 확보 시 Fast의 세분화(1차/FR)가 우선 과제이며, Standby의 데이터 기반 산정은 n−1 contingency 모델링과 결합하여 별도 연구로 다루는 것이 적절하다.

이 정당화는 §7의 향후 개선 항목과 일관된다.

### 1.2 Uncertainty의 정의와 분해

예비력이 덮어야 할 net load 변동성을 다음 세 성분으로 분해한다.

$$\text{NetLoadUnc}(t, \Delta t) = e_D(t, \Delta t) - e_{PV}(t, \Delta t) - e_W(t, \Delta t)$$

여기서 $\Delta t$는 응동시간 (Fast의 경우 10분, Slow의 경우 60분).

| 성분 | 정의 | 데이터 소스 | 산정 방법 |
|------|------|-----------|----------|
| $e_D$ | 수요 예측오차 | KPX 5분 예측 + 실측 | 직접 계산 |
| $e_{PV}$ | 태양광 변동성 | KPX 시도별 실측 합산 | STL remainder |
| $e_W$ | 풍력 변동성 | KPX 육지 실측 | STL remainder |

**왜 변수별로 다른 방법인가.** 한국 시장에서 수요 예측은 5분 단위 2년+ 가용하므로 실제 forecast error를 직접 쓰는 것이 가장 강력하다. 반면 태양광 예측은 2일치, 풍력 예측은 비공개이므로 변동성 분해(STL remainder)로 우회한다. STL remainder는 forecast model이 잡지 못하는 본질적 변동성의 합리적 proxy로 IEA Wind Task 25, Ela et al. (NREL 2013) 등에서 표준으로 인정되는 접근이다.

**보고서/발표에서의 정직한 명시 필요.** 이 hybrid 방식은 "방법론의 일관성"보다는 "데이터의 가용성"을 우선한 것이며, 향후 풍력 예측이 공개되면 forecast error로 통일하는 것이 바람직하다. 이 한계를 §7에 명시한다.

### 1.3 결합 방법: Copula

세 변수 $(e_D, e_{PV}, e_W)$의 결합분포를 Student-t copula로 모델링한다. 단순 합산(독립 가정)은 다음 효과를 놓친다.

- 폭염일: $e_D$ 양 편차(에어컨)와 $e_{PV}$ 양 편차(맑음) 동시 발생 → net load 변동 작아짐 (상쇄)
- 흐린 날: $e_D$ 평균이지만 $e_{PV}$ 음 편차 → net load 단방향 변동

이 의존성을 무시하면 reserve가 과대평가된다. **격리 실험(§5.2)에서 이 차이를 정량적으로 보여주는 것이 본 프로젝트의 contribution 중 하나**이다.

### 1.4 산정 원리: 분위수 기반

신뢰수준 $\alpha$가 주어졌을 때, 시간 $t$와 응동시간 $\Delta t$의 reserve 사이즈는 NetLoadUnc 조건부 분포의 분위수로 정의된다.

$$R_{\text{up}}(t, \Delta t, \alpha) = F^{-1}_{\text{NetLoadUnc}|t,\Delta t}\big((1+\alpha)/2\big)$$

$$R_{\text{dn}}(t, \Delta t, \alpha) = -F^{-1}_{\text{NetLoadUnc}|t,\Delta t}\big((1-\alpha)/2\big)$$

상방·하방 분리. UC에서 상방 reserve는 양 편차 대비(발전 부족 위험), 하방 reserve는 음 편차 대비(발전 과잉, curtailment 위험)로 사용된다.

### 1.5 검증 원리: Out-of-Sample이 핵심

분포 적합 → reserve 결정 → 같은 분포에서 샘플 추출 → 검증은 **순환 논증**이며 학술적으로 무효이다. 본 프로젝트는 다음 원칙을 채택한다.

> **적합 데이터와 검증 데이터는 시간적으로 분리한다. 검증은 항상 historical out-of-sample 실측 데이터에서 수행한다.**

구체적으로 walk-forward backtesting을 사용한다. 이는 금융 리스크 관리에서 VaR backtesting으로 표준화된 방법이며, Kupiec (1995)와 Christoffersen (1998) 검정이 대응하는 통계적 도구이다. 자세한 절차는 §4 참조.

**이 원칙이 본 프로젝트 전체 설계의 출발점이다.** 어떤 분포 가정(정규/t/empirical/DRO)을 쓰든 검증 프레임은 동일하므로, 검증 프레임을 단단하게 잡아두면 그 위에서 여러 산정 방법을 비교할 수 있고, **이 비교 자체가 본 프로젝트의 가장 강한 contribution**이 된다.

---

## 2. 데이터

### 2.1 사용 데이터

| 데이터 | 출처 | 기간 | 해상도 | 용도 |
|--------|------|------|--------|------|
| 수요 실측 | KPX 공공데이터 | 2022–2024 | 시간 / 5분 | 적합 + 검증 |
| 수요 예측 | KPX | 2022–2024 | 5분 | $e_D$ 직접 계산 |
| 태양광 실측 (시도별) | KPX | 2022–2024 | 시간 | 합산 후 STL |
| 풍력 실측 (육지) | KPX | 2022–2024 | 시간 | STL |
| 태양광 예측 (2일치) | KPX | 가용 기간 | 시간 | STL 검증 anchor |
| 발전기 데이터 | KPG 193 (Song & Kim 2025) | – | – | UC 시뮬레이션 |

### 2.2 데이터 처리 규칙

- **태양광 ESS 영향 제거**: 일출 전·일몰 후 시간대 PV 값을 0으로 클리핑. (KPX PV 실측에 ESS 충방전이 일부 혼입되어 있음.)
- **풍력 지역 분리**: 육지만 사용. 제주는 제외 (계통 분리, 본 프로젝트 scope 외).
- **시도별 PV 합산**: 전국 단일 시계열로 집계. 시도별 의존구조 모델링은 향후 개선.
- **수요 forecast error**:
  $$e_D(t) = D_{\text{actual}}(t) - D_{\text{forecast}}(t)$$
  5분 단위로 계산 후 10분 평균(Fast 입력)·60분 평균(Slow 입력)으로 집계.
- **변동성과 시스템 모델의 데이터 시점 분리**: 변동성 통계는 KPX 최근 데이터에서 추출(통계적 신뢰도 우선), UC 시뮬레이션은 KPG 193의 2022년 프로필 사용(시스템 일관성 우선). 이 분리를 보고서에 명시.

### 2.3 데이터 한계와 명시 사항

1. **태양광에 ESS 충방전 일부 혼입**: 일출/일몰 클리핑은 단순 우회책. 한계로 명시.
2. **BTM(behind-the-meter) PV 미포함**: 시장 운영자 관점의 reserve 산정으로 위치 잡음. 시스템 전체 PV 정책 논의 시 한계.
3. **풍력·태양광 예측 부재**: STL remainder를 forecast error의 proxy로 사용. §3.1.4에서 PV 2일치 예측으로 검증.
4. **시간 해상도 한계**: 분 단위·초 단위 데이터 부재. Fast 카테고리 사이즈는 10분 다운스케일에 의존.
5. **데이터 시점 비일관성**: KPG 193은 2022년 프로필, KPX는 최근 데이터. 변동성 통계와 UC 시뮬레이션을 분리하여 처리.

---

## 3. 단계별 방법론

### 3.1 Step 1 — 변동성 시계열 추출

#### 3.1.1 수요 (직접 산정)

5분 단위 KPX 예측·실측 데이터에서
$$e_D^{5\text{min}}(t) = D_{\text{actual}}(t) - D_{\text{forecast}}(t)$$

이를 10분/60분 평균으로 집계하여 Fast/Slow 각각의 입력으로 사용.

#### 3.1.2 태양광 (STL 분해)

1. KPX 시도별 시간별 PV 실측 → 시도 합산하여 전국 단일 시계열
2. ESS 영향 제거 (일출 전·일몰 후 0 클리핑)
3. STL 분해: $y(t) = T(t) + S_{\text{day}}(t) + S_{\text{year}}(t) + R(t)$
   - 일주기: period = 24
   - 연주기: period = 8760 (선택, 2단계 분해)
   - Robust = True (outlier 영향 감소)
4. $e_{PV}(t) := R(t)$

#### 3.1.3 풍력 (STL 분해)

1. KPX 육지 시간별 풍력 실측
2. STL 분해 (PV와 동일한 주기 구조)
3. $e_W(t) := R(t)$

#### 3.1.4 검증 1: Climatology baseline 비교

STL 결과의 robustness를 확인하기 위해, 단순 baseline으로도 변동성을 계산해서 비교.
$$\text{clim}(t) = \mathbb{E}\big\{y(t') : (\text{month}, \text{weekday-type}, \text{hour})(t') = (\text{month}, \text{weekday-type}, \text{hour})(t)\big\}$$
$$R_{\text{clim}}(t) = y(t) - \text{clim}(t)$$

STL remainder와 climatology residual의 분포(평균, std, kurtosis, Q-Q)가 비슷하면 결과 robust. 슬라이드 한 장으로 검증.

#### 3.1.5 검증 2: STL remainder vs 실제 forecast error (PV)

KPX 2일치 PV 예측이 있는 기간에서:
1. 실제 forecast error 계산: $e_{PV}^{\text{true}}(t) = PV_{\text{actual}}(t) - PV_{\text{forecast}}(t)$
2. 같은 기간 STL remainder와 비교
3. 두 std가 비슷 → "STL remainder는 forecast error의 합리적 proxy"
4. 다름 → 비율 보정 $e_{PV}(t) \leftarrow (\sigma_{\text{true}} / \sigma_{\text{STL}}) \cdot R(t)$ + 보고서 한계 명시

### 3.2 Step 2 — Marginal 분포 적합

각 변수 $\{e_D, e_{PV}, e_W\}$에 대해, 각 6시간 시간블록(00-06, 06-12, 12-18, 18-24)별로:

1. **진단**
   - Q-Q plot (vs 정규)
   - 정규성 검정 (Shapiro-Wilk 또는 Anderson-Darling)
   - Excess kurtosis 계산

2. **분포 후보 적합**
   - 정규 (비교군)
   - Student-t (주력, 자유도 $\nu$ 추정 — 통상 5~15)
   - Empirical CDF (분포 가정 회피, sensitivity용)

3. **선택**: AIC/BIC. 전력 시계열은 통상 heavy tail이므로 Student-t 선택될 가능성이 높음.

**왜 시간블록인가.** 시간대마다 변동성 특성이 다르다 (예: 정오 12시 PV remainder의 std가 야간보다 훨씬 큼). 24개 시간 단위로 별도 적합하면 데이터 부족, 단일 적합은 시간 의존성 무시. 6시간 블록 4개가 초기 절충점.

**블록 크기는 hyperparameter로 튜닝.** "6시간"은 본 문서의 초기 권장값이며 최종값이 아니다. Validation 셋에서 다음 후보를 비교하여 최종 블록 크기를 결정한다.

| 후보 | 블록 수 | 장단점 |
|------|--------|-------|
| 12시간 (낮/밤) | 2 | 표본 풍부, 시간 해상도 거침 |
| 6시간 | 4 | 균형 |
| 3시간 | 8 | 표본 부족 위험, 시간 해상도 미세 |

비교 지표: validation 셋에서의 Kupiec p-value (목표 coverage 도달 여부)와 log-likelihood. **이 튜닝은 validation 셋에서만 수행하고, test 셋은 최종 백테스트까지 보지 않는다 (§4.1 참조).** 시간 또는 hour-of-day를 conditioning variable로 부드럽게 처리하는 확장은 향후 개선 항목.

### 3.3 Step 3 — Copula 적합

각 6시간 시간블록별로 Student-t copula 적합.

1. 각 변수를 블록 내에서 자기 marginal CDF로 변환 → $(u_1, u_2, u_3) \in [0,1]^3$
2. Student-t copula 적합: 상관행렬 $\mathbf{R}$과 자유도 $\nu_{\text{cop}}$ 추정
3. 적합도 평가:
   - Kendall's $\tau$ (관측 vs 모델)
   - Log-likelihood
   - 비교군: Gaussian copula
4. 결과 저장: 블록당 $(\mathbf{R}, \nu_{\text{cop}})$ 파라미터

**Julia 구현**: `Copulas.jl`, `Distributions.jl`, `StatsBase.jl`.

### 3.4 Step 4 — NetLoadUnc 분포 도출 (Monte Carlo)

각 6시간 시간블록별로:
1. 적합된 copula에서 $N = 10{,}000$개 샘플 $(u_1, u_2, u_3)$ 생성
2. Inverse marginal CDF로 변환 → $(e_D, e_{PV}, e_W)$ 샘플
3. $\text{NetLoadUnc} = e_D - e_{PV} - e_W$ 계산
4. 결과 $N$개로 분포 추정 (empirical CDF 또는 kernel density)

이 분포가 Step 5의 직접 입력이다.

### 3.5 Step 5 — 시간별 Reserve 사이즈 계산

#### 3.5.1 Slow reserve (60분 응동)

60분 단위 NetLoadUnc 분포 사용.
$$R_{\text{slow,up}}(t, \alpha) = F^{-1}_{60}\big((1+\alpha)/2 \,;\, \text{block}(t)\big)$$
$$R_{\text{slow,dn}}(t, \alpha) = -F^{-1}_{60}\big((1-\alpha)/2 \,;\, \text{block}(t)\big)$$

#### 3.5.2 Fast reserve (10분 응동)

두 가지 옵션 중 옵션 B 권장.

**옵션 A — 다운스케일 (전체 변수).**
Brown noise 가정: $\text{Var}_{10\text{min}} \approx \text{Var}_{60\text{min}} \times (10/60)$.

**옵션 B — 직접 산정 (Demand만, VRE는 다운스케일).**
- Demand: 5분 forecast error를 10분으로 집계하여 직접 분포 적합
- VRE: 60분 STL remainder의 다운스케일
- 두 부분의 결합은 60분 copula 구조 재사용 또는 별도 10분 copula 적합

옵션 B가 demand 쪽 데이터를 충분히 활용하므로 권장.

#### 3.5.3 시간별 출력

UC가 입력으로 받을 시간별 reserve 스케줄:
$$\{R_{\text{fast,up}}(t, \alpha), R_{\text{fast,dn}}(t, \alpha), R_{\text{slow,up}}(t, \alpha), R_{\text{slow,dn}}(t, \alpha)\}, \quad t=1,\ldots,24$$

CSV로 export하여 UC 코드에 전달.

### 3.6 Step 6 — UC 입력으로 변환

UC 측 reserve constraint (개념적 형태):
$$\sum_{g \in \mathcal{G}(\Delta t)} \big[P_{\max,g} v_{g,t} - p_{g,t}\big] \ge R_{\text{up}}(t, \Delta t, \alpha)$$

여기서 $\mathcal{G}(\Delta t)$는 시간 $\Delta t$ 내에 ramp-up 가능한 발전기 집합이며, 발전기별 ramp rate × $\Delta t$로 결정. 발전기별 응동 가능량 계산은 UC 코드에서 처리.

---

## 4. 검증 프레임워크 (본 프로젝트의 핵심)

### 4.1 데이터 분할 전략

가용 데이터를 시간 순으로 분할.

| 분할 | 기간 (예시) | 용도 |
|------|-----------|------|
| Training | 2022.01 – 2023.06 | STL, marginal, copula 적합 |
| Validation | 2023.07 – 2023.12 | hyperparameter (시간블록 크기, 분포 후보 선택) 튜닝 |
| Test | 2024.01 – 2024.12 | 최종 백테스트 (한 번만 실행) |

**위 기간은 예시값이며 최종 결정이 아니다.** KPX 공공데이터의 실제 가용 기간 확인 후 조정한다. 일반 원칙은 다음과 같다.

- **3-fold (권장)**: 가용 데이터를 50% / 20% / 30%로 시간 순 분할. 비율은 위 예시 기준.
- **2-fold (fallback)**: 데이터가 부족하면 train + validation을 합쳐서 60–70% / 30–40%로 분할. 이 경우 hyperparameter 튜닝(블록 크기 등)은 cross-validation 또는 정보 기준(AIC)로 처리.
- **연도 경계 보존**: 분할은 연도 경계에 맞추는 편이 계절성 처리에 깔끔하나, 데이터 부족 시 월 단위로 조정.
- **Test 셋 격리**: Test 셋은 최종 백테스트 시점까지 절대 보지 않는다. 모든 모델 선택, hyperparameter 튜닝, sanity check는 train + validation에서만.

### 4.2 Walk-Forward 백테스트 절차

```
초기화: training 기간으로 분포 적합, reserve 정책 (α) 결정
for 매 시간 t in test 기간:
    R(t) ← 정책으로 계산된 reserve 사이즈
    Observe actual NetLoadUnc(t) (실측 — 합성 데이터 아님)
    Record breach: 1 if |NetLoadUnc(t)| > R(t), else 0
    Record shortfall: max(0, |NetLoadUnc(t)| - R(t))
(선택) 매 분기 또는 매월: rolling window로 분포 재적합
```

### 4.3 검증 지표

#### 4.3.1 Coverage rate + Kupiec 무조건 검정

목표 coverage $= \alpha$ (예: $\alpha = 0.99$이면 1% 이내 reserve 초과 허용).

관측 초과율: $\hat{p} = x/n$ ($x$ = 초과 시간 수, $n$ = 전체 시간 수).

Kupiec likelihood ratio:
$$LR_{uc} = -2 \ln \frac{(1-\alpha)^{n-x} \alpha^x}{(1-\hat{p})^{n-x} \hat{p}^x} \sim \chi^2_1$$

p-value < 0.05이면 reserve 정책이 목표 coverage에서 통계적으로 유의하게 벗어남.

#### 4.3.2 Christoffersen 독립성 검정

초과 사건들이 시간적으로 군집되지 않는지. 군집되면 분포가 시간 의존성을 못 잡고 있다는 신호 (예: stress 기간에 연속 부족).

조건부 coverage:
$$LR_{cc} = LR_{uc} + LR_{\text{ind}} \sim \chi^2_2$$

여기서 $LR_{\text{ind}}$는 초과 사건의 1차 markov 검정.

#### 4.3.3 Expected Shortfall

초과 사건에서 평균 부족량.
$$ES = \frac{1}{\#\{\text{breaches}\}} \sum_{t:\,\text{breach}} \big[|\text{NetLoadUnc}(t)| - R(t)\big]$$

ES가 크면 reserve가 "약간 부족"이 아니라 "심각하게 부족"한 경향. 운영 리스크 관점에서 중요.

#### 4.3.4 UC 시뮬레이션 기반 운영비용 (가장 강력)

분포 가정과 무관한 운영적 지표. 분포 검정과 독립적인 robust한 검증.

Reserve 정책으로 UC 풀이 → test 기간 실측을 사후 dispatch에 대입 → 다음 비용 항목 집계.

| 항목 | 의미 |
|------|------|
| Generation cost | No-load + variable + startup |
| Load shed × VoLL | VoLL = $3,500/MWh |
| Total cost | 위 둘의 합 |

### 4.4 KEMOR Baseline과의 비교

같은 test 기간에 대해 KEMOR 상수 reserve를 적용한 UC를 풀고 동일 지표 측정.

| 비교 항목 | KEMOR | Proposed |
|----------|-------|----------|
| Coverage rate | 측정 | 측정 (= $\alpha$ 목표) |
| Kupiec p-value | – | 측정 |
| Christoffersen p-value | – | 측정 |
| Expected shortfall | 측정 | 측정 |
| Total cost (test 기간) | 측정 | 측정 |
| Reserve 평균 사이즈 | 4,500 MW (상수) | 시간별 평균 |
| Reserve 시간별 변동 | 0% | 측정 |

**가설**: KEMOR는 시간 무관 상수이므로 적은 변동성 시간대에 과잉, 큰 변동성 시간대에 부족. 이 가설을 정량화.

### 4.5 신뢰수준 Sweep (U-curve, 핵심 슬라이드)

Proposed 방법에서 $\alpha \in \{0.68, 0.90, 0.95, 0.99, 0.997, 0.999\}$로 변화시키며 UC 시뮬레이션 반복.

- X축: $\alpha$ (또는 reserve 평균 사이즈)
- Y축 (3개 곡선):
  - Commitment + scheduling cost: 단조 증가
  - Expected load shed cost: 단조 감소
  - Total cost: U자 형태

U자의 바닥이 cost-optimal $\alpha^*$. KEMOR의 (사이즈, total cost) 위치를 한 점으로 표시.

**이 그래프 한 장이 본 프로젝트의 가장 강한 visual claim**:
1. KEMOR 상수는 cost-reliability 평면에서 최적이 아니다.
2. 최적 신뢰수준은 한국 시장 데이터로부터 정량적으로 결정 가능하다.
3. Proposed 방법은 그 최적점을 데이터 기반으로 찾는다.

---

## 5. 실험 설계

### 5.1 테스트 케이스

연 단위 UC 시뮬레이션은 계산 부담이 크다. 대표일 + stress day 방식.

| 케이스 | 선정 기준 | 개수 |
|--------|----------|------|
| 봄 대표일 | 평일 평균, 4월 중순 | 1 |
| 여름 대표일 | 최대부하일 (KPG 193 논문 따라 7월 22일) | 1 |
| 가을 대표일 | 평일 평균, 10월 중순 | 1 |
| 겨울 대표일 | 차상위 부하일, 1월 중순 | 1 |
| Stress day 1 | Test 기간 중 actual NetLoadUnc std 상위 1% 일 | 1 |
| Stress day 2 | Test 기간 중 PV remainder 음 편차 최대 일 | 1 |

총 6일에 대해 KEMOR vs Proposed 비교. 신뢰수준 sweep은 4계절 대표일에 한정 (6×4 = 24 케이스).

### 5.2 격리 실험: 재생 단독 기여분

본 프로젝트의 focus는 재생에너지 변동성. "재생만의 reserve 기여분"을 격리하기 위해 다음 세 케이스를 비교.

| 케이스 | Uncertainty 구성 | 의미 |
|--------|-----------------|------|
| (A) Demand only | $e_D$만 | 수요 단독 reserve 요구량 |
| (B) Renewable only | $e_{PV}, e_W$만 (수요 완벽 예측 가정) | 재생 단독 reserve 요구량 |
| (C) Combined | 셋 모두 + copula | 결합 reserve 요구량 |

핵심 관찰: $R_{(C)} < R_{(A)} + R_{(B)}$ (상관관계 덕분). 이 차이를 정량화하면 "왜 단순 합산이 아니라 copula가 필요한가"의 답이 된다.

### 5.3 비교 프로토콜 (의사코드)

```
for case in {봄, 여름, 가을, 겨울, stress1, stress2}:
  for method in {KEMOR_baseline, Proposed_α=0.95, Proposed_α=0.99, Proposed_α=0.997}:
    for uncertainty_config in {A_demand_only, B_renewable_only, C_combined}:
      Solve UC with reserve from this configuration
      Record (cost_total, cost_components, load_shed, reserve_avg, reserve_max)
```

---

## 6. 산출물 매핑 (프로젝트 채점 항목 → 본 문서 섹션)

| 프로젝트 항목 | 점수 | 본 문서 대응 |
|--------------|------|-------------|
| 1. Independent ED vs UC-based ED | 20 | UC 코드에서 토글 (본 문서 범위 외) |
| 2. Snapshot UC vs 24h UC | 25 | 동일 (본 문서 범위 외) |
| 3. UC with reserve + 산정 정당화 | 30 | **본 문서 §1–§5 전체** |
| 4. Julia scripts + 데이터 + 가정 | 15 | 본 문서 §2 + 구현 코드 |
| 5. 향후 개선 | 10 | 본 문서 §7 |

**본 문서가 직접 답하는 점수: 30 + 15 + 10 = 55점.**

### 6.1 발표 슬라이드 매핑 (15분 발표 중 본 문서 영역)

| 슬라이드 | 본 문서 섹션 |
|---------|------------|
| KEMOR 한계 + 방법론 결정사항 (3종 카테고리, hybrid 산정, OOS 검증) | §1 |
| 데이터 + 한계 정리 | §2 |
| STL 분해 결과 + climatology 비교 | §3.1 |
| Copula 적합 + 검증 | §3.2–§3.3 |
| 시간별 reserve 스케줄 결과 | §3.5 |
| **검증 결과 — Kupiec/CC/ES 표** | §4.3 |
| **신뢰수준 sweep U-curve + KEMOR 점** | §4.5 |
| 격리 실험: 재생 단독 기여분 | §5.2 |
| 한계와 향후 개선 | §7 |

---

## 7. 한계와 향후 개선

### 7.1 모델링 한계

1. **시간 해상도 한계**: Fast 카테고리는 10분 다운스케일에 의존. 1차·FR 수준(초·분)은 별도 데이터 필요. 본 프로젝트는 Standby/Fast/Slow 3티어 중 Fast/Slow만 정량화.
2. **Single-bus 가정**: 송전제약 무시. 지역별 reserve 부족 문제는 다루지 않음.
3. **시도별 PV 의존구조 무시**: 전국 합산으로 단순화. 한국 PV의 지리적 분산은 aggregate 변동성을 평탄화하므로 단순 합산이 정당화되지만, vine copula로 확장 가능.
4. **BTM PV 미포함**: 시장 PV만. 시스템 전체 PV는 더 큼.
5. **n−1 contingency 미포함**: 변동성 reserve만 다룸. 발전기 고장 대응 reserve는 별도.
6. **풍력 예측 부재**: KPX 비공개로 STL remainder를 forecast error proxy로 사용.

### 7.2 향후 개선 후보

- **NWP-conditional sizing**: 기상예보(KMA LDAPS)를 features로 conditional 분포 적합. 예측 가능한 변동성을 추가로 줄여 reserve 절감 가능.
- **DRO 확장**: 분포 가정에 robust한 reserve 산정. Wasserstein ambiguity set 또는 moment-based.
- **Stochastic UC 비교**: Liu & Conejo (2024) 식 SC-SUC로 implicit reserve 결정 후, 본 explicit reserve와 비교.
- **Vine copula로 시도별 PV 의존성 모델링**: 17개 시도 PV remainder의 결합분포. 지리적 분산이 reserve를 얼마나 줄여주는지 정량화.
- **분 단위 데이터 확보**: KPX 분 단위·초 단위 데이터 공개 시 1차·FR 직접 산정.
- **Real-time market 모델링**: Day-ahead UC + real-time imbalance market 통합.

---

## 8. 참고문헌

[1] Liu, X., & Conejo, A. J. (2024). Day-ahead reserve determination in power systems with high renewable penetration. *Int. J. Electr. Power Energy Syst.*, 156, 109703.

[2] Do, I., Lee, S., Seo, G.-S., & Kim, S. (2023). An Analysis of the Effects of Renewable Energy Intermittency on the 2030 Korean Electricity Market. *Energies*, 16(10), 4189.

[3] Song, G., & Kim, J. (2025). KPG 193: A Synthetic Korean Power Grid Test System for Decarbonization Studies. arXiv:2411.14756.

[4] Holttinen, H. et al. (2009). Design and operation of power systems with large amounts of wind power. IEA Wind Task 25.

[5] Ela, E., Diakov, V., Ibanez, E., & Heaney, M. (2013). Impacts of Variability and Uncertainty in Solar Photovoltaic Generation at Multiple Timescales. NREL Tech Report.

[6] Bruninx, K., & Delarue, E. (2017). Endogenous probabilistic reserve sizing and allocation in unit commitment models. *IEEE Trans. Power Syst.*, 32(4), 2593–2603.

[7] Kupiec, P. (1995). Techniques for verifying the accuracy of risk measurement models. *J. Derivatives*, 3(2), 73–84.

[8] Christoffersen, P. (1998). Evaluating interval forecasts. *Int. Econ. Rev.*, 39(4), 841–862.

[9] Cleveland, R. B., Cleveland, W. S., McRae, J. E., & Terpenning, I. (1990). STL: A seasonal-trend decomposition based on Loess. *J. Official Stat.*, 6(1), 3–73.

[10] Nelsen, R. B. (2006). *An Introduction to Copulas*, 2nd ed. Springer.

---

## 부록 A. 구현 작업 순서

본격 코딩 시 권장 순서. 작업 task list로 별도 관리 권고.

1. 환경 셋업 (Julia, JuMP, Gurobi, Python, R)
2. KPX 데이터 다운로드 + 전처리 (시도 합산, ESS 클리핑, 육지/제주 분리)
3. Demand forecast error 계산 (5분 → 10분/60분 집계)
4. STL 분해 (PV, Wind) + climatology baseline 비교
5. PV 2일치 예측으로 STL remainder anchor 검증
6. Marginal 분포 적합 (시간블록별, Student-t 주력)
7. Copula 적합 (시간블록별, Student-t)
8. Monte Carlo로 NetLoadUnc 분포 도출
9. 시간별 Reserve 스케줄 계산 (Fast/Slow, $\alpha$별)
10. Train-Test 분할 후 walk-forward 백테스트 구현
11. UC 시뮬레이션 (KEMOR vs Proposed, 6 케이스)
12. 신뢰수준 sweep (4계절 × 6 $\alpha$)
13. 격리 실험 (A/B/C)
14. 검증 지표 집계 (Kupiec, Christoffersen, ES, total cost)
15. 시각화 (U-curve, coverage 표, 시간별 reserve 비교)
16. 슬라이드 작성 + 리허설

---

## 마치며

본 문서는 프로젝트 시작 시점의 설계서이다. 구현 중 발견되는 사실에 따라 일부 가정·방법은 수정될 수 있다. 그럴 때마다 본 문서를 업데이트하여 항상 "현재 합의된 방법론"을 기록한다.

특히 다음 시점에 본 문서를 재검토할 것:
- 데이터 로딩 후 (실제 데이터 품질 확인)
- STL 결과 도출 후 (분포 가정 적정성 확인)
- Copula 적합 후 (의존구조 강도 확인)
- 첫 백테스트 결과 후 (Kupiec/CC가 통과하는지 확인)
- KEMOR 비교 후 (가설의 정량적 차이 확인)
