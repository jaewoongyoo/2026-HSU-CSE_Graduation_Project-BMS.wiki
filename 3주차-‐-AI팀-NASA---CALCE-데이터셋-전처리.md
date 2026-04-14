## 전체 흐름

```
NASA / CALCE 원본
  └─> 1차 전처리  — lab-domain canonical artifact (parquet)
        └─> 2차 전처리  — observation-domain proxy (on-the-fly)
              └─> 3차 전처리  — LSTM-ready window/bundle
                    └─> 학습

Android 앱 데이터
  └─> 3차 전처리  — resampling + windowing
        └─> inference
```

공개 데이터셋은 1→2→3차를 거친다. 앱 데이터는 이미 observation domain이므로 3차부터 진입한다.

## 왜 3단계로 나누는가

배터리 lab 데이터와 스마트폰 앱 데이터 사이에는 두 가지 도메인 갭이 있다.

**갭 1: 스키마 갭 (데이터셋 간)**
NASA와 CALCE는 파일 형식, 컬럼명, 단위, 측정 주기가 모두 다르다.
→ 1차 전처리에서 공통 스키마로 통일

**갭 2: 관측 환경 갭 (lab vs 스마트폰)**
Lab에서는 배터리 셀을 직접 계측하지만, 앱에서는 스마트폰 BatteryManager를 통해 간접적으로 측정한다. 측정 대상, 노이즈 수준, 파생 가능한 채널이 다르다.
→ 2차 전처리에서 스마트폰 관측 도메인에 가까운 입력 표현으로 변환

**갭 3: 구조 갭 (시계열 → LSTM 입력)**
LSTM은 고정 길이 시퀀스 배치를 요구한다.
→ 3차 전처리에서 window / bundle 구성

---

<br>

# 1차 전처리 — Lab-Domain Canonical Artifact

## 목적

NASA / CALCE 원본 데이터를 공통 스키마로 정렬하고, SOH label과 train/val/test split을 부여한 parquet artifact를 만든다.

## 핵심 결정과 이유

### charge sequence만 사용하는 이유

배터리 SOH 변화는 충전 곡선에서 더 안정적으로 드러난다. 방전 곡선은 부하 조건(전류 크기)에 따라 형태가 크게 달라지지만, 충전 곡선은 CC-CV 프로토콜 하에서 일정한 패턴을 보인다. 또, 스마트폰이 보조배터리로부터 충전을 받는 시나리오에서도 충전 측 데이터만 수집 가능하므로, lab 학습 데이터를 charge sequence로 제한하는 것이 도메인 일치 측면에서도 맞다.

### SOH label의 정의

`SOH = current_capacity_ah / baseline_capacity_ah`

- BatteryManager의 `BATTERY_LEVEL`(%) 값은 스마트폰 배터리의 SOC(State of Charge)이며, 보조배터리 SOH와 직접 관계가 없다
- Lab 데이터에서 실측 가능한 capacity는 discharge 시 측정된 값이다
- 충전 가능 용량이 줄어드는 것이 배터리 노화의 핵심이므로 이 정의가 물리적으로 타당하다

### (dataset_id, cell_id) 기준 grouped split을 사용하는 이유

같은 셀에서 나온 여러 사이클이 train/val에 동시에 들어가면 data leakage가 발생한다. SOH가 비슷한 사이클끼리 분포가 겹쳐 모델이 셀 고유의 특성을 외우게 된다. grouped split은 학습에서 본 적 없는 셀로 검증하므로 일반화 성능을 제대로 측정한다.

### 데이터셋의 구성 이유

NASA와 CALCE는 서로 다른 충전 프로토콜, 온도 조건, 셀 화학 특성을 가진다. 두 데이터셋을 혼합해 학습하면 특정 실험 조건에 과적합되는 것을 방지하고, 도메인 간 일반화 능력을 검증할 수 있다. Oxford는 데이터 품질과 접근성 문제로 v1 범위에서 제외했다.

### relative time(사이클 시작 기준 경과 초)의 사용 이유

절대 timestamp는 데이터셋마다 기준이 다르고 모델 입력으로 무의미하다. 사이클 내에서 충전이 얼마나 진행됐는지가 SOH 추정에 필요한 정보이므로, 사이클 시작을 0으로 한 상대 시간이 적합하다. 앱 데이터도 `elapsed_ms`(세션 시작 후 경과 시간)를 사용하므로 일관된다.

### 온도를 mask 처리하는 이유

CALCE 일부 사이클은 온도 데이터가 없다. 온도를 필수로 요구하면 사용 가능한 데이터가 줄어든다. mask 채널(0/1)을 추가해 결측 여부를 모델이 알 수 있게 하고, 결측 시 0으로 채워 학습한다. 이 방식은 앱에서 온도 측정이 불가능한 기기에서도 inference를 허용한다.

---

## 공통 스키마

| 필드 | 단위 | 설명 |
|------|------|------|
| `time_s` | 초 | 사이클 시작 기준 상대 시간 |
| `voltage_v` | V | 전압 |
| `current_a` | A | 전류. 충전 기준 양수 |
| `temperature_c` | °C | 온도. 없으면 None |
| `temperature_mask` | 0/1 | 1=관측, 0=결측 |
| `soh_ratio` | 0~1 | SOH label |
| `dataset_id`, `cell_id`, `cycle_index` | — | 식별자 |
| `baseline_capacity_ah`, `current_capacity_ah` | Ah | label 계산 원본 값 |

---

## 오픈 이슈

- CALCE txt/csv temperature enrichment: 일부 파일에 온도 데이터가 있으나 현재 파서에서 미처리. 보강 시 mask=1 비율이 높아져 모델 입력 품질 향상 가능
- NASA cleaned subset 불완전: metadata 7,565행 vs CSV 664개 불일치. 원본 데이터 정합성 문제로 현재 CSV 기준으로만 처리 중

<br>

---

# 2차 전처리 — Observation-Domain Proxy

## 목적

1차 전처리로 만든 lab-domain canonical artifact를 스마트폰 관측 환경에 가까운 입력 표현으로 변환하는 과정. SOH label과 split은 유지하고, 입력 채널만 바꾼다.

## 왜 이 단계가 필요한가

Lab에서는 배터리 셀을 정밀 계측 장비로 직접 측정한다. 반면 스마트폰 앱은 Android BatteryManager API를 통해 간접적으로 측정한다. 두 환경의 차이:

| 항목 | Lab 계측 | 스마트폰 BatteryManager |
|------|---------|----------------------|
| 측정 대상 | 배터리 셀 직접 | 스마트폰 배터리 간접 |
| 전압 | 셀 전압 | 팩 전압 |
| 전류 | 정밀 계측 | 추정값, 기기별 오차 |
| 파생 채널 | 자유롭게 계산 가능 | 제한적 |
| 노이즈 | 낮음 | 높음 |

모델을 lab 데이터로만 학습하면 스마트폰 입력의 특성을 반영하지 못한다. 2차 전처리는 lab 데이터를 스마트폰이 "볼 수 있는" 채널로 변환해 이 갭을 줄인다.

## 파생 채널과 각각의 이유

### `power_w` = `voltage_v × current_a`

스마트폰이 실제로 측정하는 건 전압과 전류다. 전력은 이 둘의 곱으로 직접 계산 가능하며, 충전 상태를 에너지 관점에서 표현한다. 전압과 전류가 각각 SOH에 따라 다르게 변하지만, 전력은 그 결합 효과를 하나의 채널로 포착한다.

### `cumulative_energy_wh` = `∫ power_w dt`

충전이 얼마나 진행됐는지를 누적 에너지로 표현한다. 전압 커브만 보면 현재 충전 상태(SOC)를 알기 어렵지만, 누적 에너지는 세션 시작부터 얼마나 충전됐는지를 단조증가하는 신호로 표현한다. 같은 SOH라도 세션 시작 시점의 SOC에 따라 커브 모양이 달라지는 교란 변수를 완화한다.

### `effective_output_power_w` = `power_w × 0.85`

보조배터리는 내부 DC-DC 컨버터를 통해 5V로 전압을 변환해 출력한다. 이 과정에서 에너지 손실이 발생한다. 스마트폰이 실제로 받는 전력은 보조배터리가 공급하는 전력보다 작다. 변환 효율 0.85(85%)를 적용해 스마트폰이 실제로 받는 전력에 가까운 채널을 만든다.

### `estimated_output_current_5v_a` = `effective_output_power_w / 5.0`

보조배터리 출력 전압은 USB 규격상 5V로 조정된다. 스마트폰이 받는 전류 = 출력 전력 / 5V. 이 채널은 스마트폰 입장에서의 충전 전류를 추정한 것으로, 고속 충전 여부와 같은 충전 조건 정보를 담는다.

## Variant Ladder

파생 채널을 단계적으로 추가하며 성능을 비교했다.

| Variant | 채널 구성 | 채널 수 |
|---------|---------|--------|
| V1 | 코어 5개 + `power_w` | 6 |
| V2 | V1 + `cumulative_energy_wh` | 7 |
| V3 | V2 + `effective_output_power_w`, `estimated_output_current_5v_a` | 9 |

코어 5개: `time_s`, `voltage_v`, `current_a`, `temperature_c`, `temperature_mask`

**V3 채택 근거** (NASA+CALCE, 5 seed × 30 epoch 비교):

| | 평균 val MAE | 0.05 미만 seed 수 |
|--|------------|----------------|
| V1 | 0.0578 | 0개 |
| V2 | 0.0455 | 3개 |
| V3 | 0.0448 | 4개 |

평균 MAE는 V2와 V3가 근소하지만, 0.05 미만 seed 수(안정성 기준)에서 V3가 우세. 설계 의도(스마트폰 출력 측 채널 추가)와도 부합.

## 왜 on-the-fly transform인가 (별도 artifact 저장 안 함)

- Variant 실험 시 파라미터(효율값, 출력 전압)를 바꿀 때마다 artifact를 다시 만들 필요가 없음
- 1차 canonical artifact만 유지하면 2차 변환은 재현 가능
- 저장 용량 절약

## 고정 파라미터

| 파라미터 | 값 | 이유 |
|---------|-----|------|
| DC-DC 변환 효율 | 0.85 (85%) | USB 충전 컨버터 일반적 효율 범위 |
| 출력 전압 | 5.0 V | USB 표준 출력 전압 |

<br>

---

# 3차 전처리 — Window / Bundle 구성

## 목적

observation variant 결과를 LSTM 학습 입력 구조로 만드는 과정.

## window로 분할하는 이유

LSTM은 고정 길이 시퀀스를 입력으로 받는다. Lab 사이클은 수천 초에 달하지만 스마트폰 세션은 수백 초에 불과하다. 전체 시계열을 그대로 입력하면 두 가지 문제가 생긴다:

1. **길이 불일치**: 배치 학습 시 패딩이 너무 많아지거나 잘림
2. **앱 세션 미지원**: 10분짜리 앱 세션으로 inference하려면 모델이 짧은 시퀀스도 처리할 수 있어야 함

10분 단위 window로 분할하면, 긴 lab 사이클도 짧은 앱 세션도 같은 구조로 처리할 수 있다.

## 파라미터 결정 이유

### window duration = 10분(600초)

앱 사용 시나리오에서 세션 1회의 최소 의미 있는 길이를 기준으로 잡았다. 10분 미만은 충전 커브의 패턴을 파악하기에 너무 짧고, 10분을 초과하면 사용자가 기다리기 부담스럽다. 10분은 앱에서 수집 가능한 최소 단위이자 하나의 완전한 window를 만들 수 있는 하한선이다.

### resampling interval = 20초

원본 데이터의 측정 주기는 데이터셋마다 다르고(NASA: ~1초, CALCE: ~수초, 앱: 1~5초), 불규칙하다. 20초로 리샘플링하면:
- 10분 window = 정확히 30 step (고정 길이 보장)
- 초단위 노이즈 제거
- 충전 커브의 전체적인 형태는 유지

더 짧은 간격(10초)은 노이즈에 민감하고 step 수가 2배가 되어 학습이 무거워진다. 더 긴 간격(30초)은 커브 디테일 손실이 크다.

### non-overlapping

overlapping window는 인접한 window 간 데이터가 겹쳐 독립성이 훼손된다. 같은 배터리 상태를 담은 window가 학습 데이터에 중복 등장하면 특정 구간에 과적합될 수 있다. bundle 내 window 순서는 시간 흐름을 반영하므로, 겹치지 않는 것이 인과 관계를 더 잘 보존한다.

### partial tail window

30 step에 미달하는 마지막 window는 정보가 불완전하다. zero-padding으로 채울 수도 있지만, 모델이 패딩된 값을 실제 신호로 혼동할 수 있다. 완전한 30 step window만 사용하면 학습 일관성이 보장된다. 앱에서 10분 미만 세션이 들어오면 window 자체가 생성되지 않고 inference에서 제외된다.

## Bundle 구조와 이유

같은 사이클/세션의 window들은 독립 샘플이 아닌 **순서 있는 bundle**로 묶인다.

```
사이클 (3시간 충전)
  ├── window 0  [00:00 ~ 10:00]  ─┐
  ├── window 1  [10:00 ~ 20:00]   ├─ 하나의 bundle → SOH 1개
  ├── window 2  [20:00 ~ 30:00]   │
  └── window N  [...]            ─┘
```

bundle 단위로 묶는 이유:
- SOH는 순간의 전압값이 아닌 충전 패턴 전체에서 드러난다
- 충전 초반/중반/후반 커브의 형태 변화가 SOH를 구별하는 핵심 신호다
- 개별 window는 그 사이클의 어느 시점인지에 따라 형태가 다르므로, 시간 순서를 함께 처리해야 한다
- Hierarchical LSTM의 bundle_encoder가 이 순서 정보를 처리한다

## Multi-session과의 연결

앱 세션은 lab 사이클보다 훨씬 짧다 (lab: 12~18 window, 앱 1회: 1~6 window). 단일 세션으로는 bundle_encoder가 처리할 맥락이 부족하다.

multi-session inference는 같은 파워뱅크의 최근 N개 세션을 이어붙여 하나의 bundle로 만든다. 세션 간 시간 간격이 있어도 window 내부의 상대 시간은 각각 0에서 시작하므로 구조적으로 문제없다.

## Window quality metadata

window의 신뢰도를 나타내는 메타데이터를 저장한다. **학습 채널로는 사용하지 않는다.**

| 필드 | 설명 |
|------|------|
| `proxy_quality_score` | `phase_score × valid_step_ratio × signal_score` |
| `late_charge_flag` | 충전 후반 80% 이상 진입 여부 |
| `valid_step_ratio` | 유효 step 비율 (보간 없이 원본에서 온 step 비율) |
| `mean_abs_current_a` | 평균 절대 전류 |

학습 채널에 넣지 않는 이유: 품질 지표 자체가 SOH와 혼동될 수 있다. 품질이 낮은 window는 학습에서 아예 제외하거나 loss weighting으로 처리하는 것이 더 명확하다.
