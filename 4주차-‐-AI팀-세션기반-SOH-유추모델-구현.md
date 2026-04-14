## 전체 흐름

```
NASA / CALCE canonical artifact (parquet)
  └─> 2차 전처리 (observation-domain proxy, V3 variant)
        └─> 3차 전처리 (window / bundle 구성)
              └─> HierarchicalLSTM 학습
                    └─> 체크포인트 저장 (best.pt + 메타데이터)

Android 앱 텔레메트리
  └─> 3차 전처리 (resampling + windowing)
        └─> 정규화
              └─> HierarchicalLSTM 추론
                    └─> SOH → 앱 표시값 변환
```

학습과 추론은 동일한 전처리 파이프라인을 공유한다. 앱 데이터는 이미 observation domain이므로 3차 전처리부터 진입한다.

---

## 궁극 목표와 현재 제약

### 이 기능이 최종적으로 달성하려는 것

사용자가 스마트폰을 보조배터리에 연결해 충전하면, 그 충전 세션 하나만으로 해당 보조배터리의 SOH를 추정한다. 추가 장비나 별도 측정 없이, 일상적인 충전 행위 자체가 진단 데이터가 된다.

이상적인 구조는 다음과 같다:

```
사용자의 실제 충전 세션 (10~60분)
    ↓
SOH 추정 (단일 세션, 즉시)
```

이 구조가 가능하려면 **실제 파워뱅크 충전 데이터가 SOH 레이블과 함께 대규모로 확보**되어야 한다. 동일 파워뱅크의 충전 이벤트가 수백~수천 건 쌓이고 각 시점의 SOH가 알려져 있다면, "이 충전 형태 → 이 SOH" 관계를 직접 학습할 수 있다.

### 현재 제약

현재는 두 가지 이유로 이상적인 구조를 그대로 구현할 수 없다.

**제약 1 — 실제 데이터 미확보**

현 시점에서 실제 파워뱅크의 충전 세션 데이터가 없다. SOH 레이블이 붙은 실제 서비스 데이터가 없으므로, 공개 lab 데이터셋(NASA, CALCE)으로 학습할 수밖에 없다.

**제약 2 — Lab 데이터와 실제 데이터의 도메인 갭**

NASA/CALCE는 배터리 셀을 정밀 계측 장비로 1~3시간 연속 충방전 반복한 데이터다. 반면 앱 세션은 스마트폰 BatteryManager를 통한 간접 측정이며, 10분 단위 짧은 관측이다. 두 가지 갭이 존재한다:

| 항목 | Lab 데이터 | 앱 세션 |
|------|-----------|--------|
| 세션 길이 | 1~3시간 (window 6~18개) | 10분 (window 1개) |
| 측정 방식 | 직접 계측 | BatteryManager 간접 측정 |
| SOH 레이블 | 실측 capacity로 계산 | 없음 |

Lab 데이터로 학습한 모델은 **긴 사이클의 전체 충전 패턴**으로 SOH를 추정하도록 학습된다. 그 모델에 10분짜리 fragment 하나를 넣으면 맥락이 부족해 추정이 불안정하다.

### 차선책으로 채택한 구현 방향

위 제약을 우회하기 위해 두 가지 전략을 채택했다.

**전략 1 — 2차 전처리로 도메인 갭 완화**

Lab 데이터를 스마트폰 관측 환경에 가깝게 변환하는 파생 채널(V3 variant)을 추가해, 학습 데이터와 실제 입력의 도메인 차이를 줄였다.

**전략 2 — Multi-session 누적으로 부족한 맥락 보완**

단일 10분 세션이 lab 사이클 대비 너무 짧은 문제를, 동일 파워뱅크의 최근 N개 세션을 이어붙여 하나의 bundle로 처리함으로써 완화했다. 세션이 쌓일수록 bundle_encoder가 처리하는 맥락이 길어져 예측이 안정화된다.

이 두 전략은 **실제 데이터가 확보되기 전까지의 임시 해법**이다. 향후 실제 파워뱅크 데이터가 대규모로 쌓이고 SOH 레이블 체계가 갖춰지면, 단일 세션으로 직접 학습·추론하는 구조로 리팩터링할 수 있다.

---

## 왜 LSTM 기반 추론인가

### SOH는 단일 측정값이 아닌 패턴에서 드러난다

충전 커브의 형태 — 전압 상승 속도, 전류 감소 패턴, 에너지 누적 기울기 — 가 SOH에 따라 달라진다. 건강한 배터리일수록 충전이 느리게 포화되고, 열화된 배터리는 전압이 빠르게 오르며 용량이 줄어든다. 이 패턴은 시계열 전체에 분산되어 있으므로 시계열 모델이 필요하다.

### 단일 스냅샷 기반 feature engineering 대신 end-to-end LSTM

전통적 접근은 충전 커브에서 feature를 수동으로 추출(전압 상승률, capacity throughput 등)하고 회귀 모델에 입력한다. 이 방식은 어떤 feature가 중요한지 사전에 알아야 한다. LSTM은 raw 시계열에서 직접 학습하므로 도메인 지식 없이도 SOH와 관련된 패턴을 데이터로부터 추출한다. 스마트폰 BatteryManager 데이터처럼 노이즈가 많고 side-effect가 포함된 입력에서도 더 강건하다.

---

## 모델 아키텍처 — Hierarchical LSTM

### 왜 계층적 구조인가

"window 내 패턴"과 "window 간 흐름"을 분리해 각각 학습한다. 단일 10분 window에서는 충전 커브의 순간적인 형태를 포착하고, 여러 window의 시퀀스에서는 SOH 변화 흐름을 포착한다. 현재 차선책(multi-session 누적)이 이 구조 위에서 작동한다.

### 구조

```
입력: [batch, N_windows, 30 steps, 9 features]  ← V3 기준

          │
          ▼
┌──────────────────────────────────┐
│  step_encoder (LSTM #1)          │
│  입력: 30 step × 9 features       │
│  출력: 64차원 벡터 1개              │
│  역할: window 내부 충전 패턴 요약   │
└──────────────────────────────────┘
          │  (window 개수만큼 반복)
          ▼
[N_windows × 64차원 벡터]
          │
          ▼
┌──────────────────────────────────┐
│  bundle_encoder (LSTM #2)        │
│  입력: N개 window 벡터 시퀀스      │
│  출력: 64차원 벡터 1개              │
│  역할: 세션들에 걸친 시간적 흐름 요약 │
└──────────────────────────────────┘
          │
          ▼
┌──────────────────────────────────┐
│  regression_head                 │
│  LayerNorm → Linear(64 → 1)      │
│  출력: 스칼라 (0.0 ~ 1.0)          │
└──────────────────────────────────┘
          │
          ▼
SOH 비율 → × 100 → 75.3% 형태로 반환
```

### 각 구성 요소의 역할

**step_encoder**: "이 10분 동안 전압/전류가 어떤 곡선을 그렸는가"
- 충전 초반엔 전류가 크고 전압이 빠르게 오름
- SOH가 낮은 배터리는 전압 상승 속도가 다름
- 이 패턴 차이를 64차원 벡터로 압축

**bundle_encoder**: "window들이 쌓이면서 어떤 흐름이 있었는가"
- lab 데이터에서는 단일 사이클 내 window 순서, 앱에서는 여러 세션의 window를 이어붙인 순서를 처리
- 현재는 세션 누적이 맥락을 보완하는 주된 수단이지만, 향후 단일 세션 재학습 시에도 이 구조는 유지된다

**regression_head**: LayerNorm으로 표현을 정규화한 뒤 단일 스칼라로 압축. 출력은 `torch.clamp(0.0, 1.0)`으로 물리적 범위를 보장한다.

---

## 학습 전략

### 데이터셋 구성 — NASA + CALCE 혼합

NASA만 사용하면 특정 실험 조건(충전 프로토콜, 온도, 셀 화학 특성)에 과적합된다. CALCE는 다른 충전 프로토콜과 열화 패턴을 가지므로, 두 데이터셋을 혼합하면 도메인 간 일반화 능력을 키울 수 있다.

사용한 셀:
- NASA: 4셀 (B0005, B0006, B0007, B0018)
- CALCE: 6셀 (CS2_35, CS2_36, CS2_37, CS2_38, CX2_16, CX2_34)

split 기준: `(dataset_id, cell_id)` grouped split → train/val. 학습에서 본 적 없는 셀로 검증.

### Variant 비교 실험 — V1 / V2 / V3 × 5 seed × 30 epoch

파생 채널 조합(variant)이 성능에 미치는 영향을 확인하기 위해 체계적으로 비교했다.

| Variant | 채널 구성 | 채널 수 |
|---------|---------|--------|
| V1 | 코어 5개 + `power_w` | 6 |
| V2 | V1 + `cumulative_energy_wh` | 7 |
| V3 | V2 + `effective_output_power_w`, `estimated_output_current_5v_a` | 9 |

**실험 결과** (NASA+CALCE, best val MAE):

| seed | V1 | V2 | V3 |
|------|-----|-----|-----|
| 0 | 0.0583 | 0.0344 | 0.0490 |
| 1 | 0.0598 | 0.0550 | 0.0390 |
| 2 | 0.0582 | 0.0426 | 0.0400 |
| 3 | 0.0558 | 0.0449 | 0.0521 |
| 42 | 0.0567 | 0.0508 | 0.0437 |
| **평균** | **0.0578** | **0.0455** | **0.0448** |

**V3 채택 근거**: 0.05 미만 seed 수 V3(4개) > V2(3개), 평균 MAE V3(0.0448) < V2(0.0455). 스마트폰 출력 측 채널(`effective_output_power_w`, `estimated_output_current_5v_a`)을 추가한 설계 의도와도 부합한다.

### 채택 모델

| 항목 | 값 |
|------|-----|
| 체크포인트 | `artifacts/checkpoints/lstm/nasa_calce/v3/nc_v3_s1_cosine_ep30/` |
| Variant | V3 |
| Seed | 1 |
| Epoch | 30 |
| LR Scheduler | CosineAnnealingLR |
| Val MAE | 0.0226 (SOH 비율 기준, ±2.3%p) |

### 학습 아티팩트 구조

각 run당 아래 파일이 저장된다:

```
<run_id>/
├── best.pt                   — 학습 중 val MAE 최소 시점의 가중치
├── last.pt                   — 마지막 epoch 가중치
├── config.json               — 모델 하이퍼파라미터
├── metrics.json              — epoch별 train/val loss & MAE 기록
├── transform_metadata.json   — 윈도우 정책 및 변환 설정
└── normalization_stats.json  — 피처 정규화 통계 (mean, std per feature)
```

---

## 추론 파이프라인

### 단일 세션 추론

```
TelemetryPoint 리스트 (voltage_mv, current_ma, temperature_c, elapsed_ms)
    ↓ 단위 변환 (mV→V, mA→A, ms→s)
    ↓ _build_canonical_sample()
CanonicalSequenceSample
    ↓ build_windowed_sequence_bundle()
        — 20초 리샘플링
        — 600초 단위 non-overlapping window
        — partial tail window 드롭
WindowedSequenceBundle (N windows × 30 steps × 9 features)
    ↓ _normalize() (normalization_stats.json 기준)
torch.Tensor [1, N, 30, 9]
    ↓ HierarchicalLstmRegressor.forward()
    ↓ torch.clamp(prediction, 0.0, 1.0)
SOH 비율
    ↓ 후처리
최종 응답
```

10분 미만 세션은 window 0개 → 추론 불가. API에서 422로 거부된다.

### 다중 세션 추론 (Multi-session)

**구현 배경**: lab 데이터로 학습한 모델은 1~3시간 사이클 전체 패턴을 맥락으로 사용한다. 앱 세션 1회는 10분(window 1개)으로 그 맥락의 fragment에 불과하다. 세션을 누적해 bundle을 길게 만드는 것이 이 갭을 줄이는 현실적인 차선책이다.

**향후 방향**: 실제 파워뱅크 데이터가 대규모로 확보되어 실제 충전 이벤트 자체로 재학습하면, 단일 세션으로도 안정적인 추론이 가능한 구조로 전환할 수 있다. 이 경우 multi-session 누적의 필요성은 줄어든다.

동일 파워뱅크의 최근 N개 세션을 이어붙여 하나의 bundle로 처리한다:

```
[세션 1 window들] + [세션 2 window들] + ... + [세션 N window들]
    ↓ 시간 순서대로 concatenate
하나의 WindowedSequenceBundle
    ↓ 동일 추론 파이프라인
SOH
```

세션 간 시간 간격이 있어도 window 내부의 `time_s`는 각 세션 시작 기준 상대 시간이므로 구조적으로 문제없다.

| 설정 | 값 |
|------|-----|
| 최대 세션 누적 수 (`N_MAX_SESSIONS`) | 20 |
| 10분 미만 세션 | 자동 제외, `sessions_used`로 실제 반영 수 반환 |

---

## API 엔드포인트

Base URL: `/soh`

| 엔드포인트 | 메서드 | 설명 |
|---|---|---|
| `/soh/predict` | POST | 단일 세션 SOH 추론 |
| `/soh/predict/multi` | POST | 다중 세션 누적 SOH 추론 |
| `/soh/health` | GET | 모델 로드 상태 확인 |

스키마 상세는 `docs/API_SCHEMA.md` 참조.

---

## 후처리 — SOH → 앱 표시값

모델 출력(0.0~1.0)에서 사용자에게 보여주는 값들을 계산한다.

```python
soh_percentage         = soh × 100
powerbank_usable_mah   = powerbank_capacity_mah × soh × 0.85   # DC-DC 효율 적용
estimated_full_charges = powerbank_usable_mah / phone_capacity_mah
condition              = "우수" / "양호" / "주의" / "교체 권장"
```

| condition | 기준 |
|-----------|------|
| 우수 | SOH ≥ 90% |
| 양호 | 80% ≤ SOH < 90% |
| 주의 | 70% ≤ SOH < 80% |
| 교체 권장 | SOH < 70% |

---

## 예측 안정성과 세션 누적 효과

현재 구현(lab 데이터 학습 + multi-session 차선책) 기준에서 세션이 쌓일수록 예측이 안정화된다.

```
세션 1회  → window 1개   → 예측 가능하나 불안정 (lab 사이클 대비 fragment)
세션 3회  → window 3~6개 → 보정 중
세션 5회+ → window 5+개  → 안정 추정
```

이 단계 구분은 현재 학습 데이터 특성에서 비롯된 것이며, 향후 실제 운영 데이터로 재학습하면 단일 세션으로도 안정적인 추정이 가능해질 수 있다.

앱에서 "초기 추정 → 보정 중 → 안정 추정" 3단계로 사용자에게 신뢰도를 표시하는 것이 권장된다.

---

## 오픈 이슈

| 항목 | 현재 상태 | 향후 방향 |
|------|----------|----------|
| 실제 데이터 확보 | 미확보. lab 데이터(NASA/CALCE)로만 학습 | 전력계(FNB58/UM34C) 기반 실측 후 shadow evaluation → 도메인 갭 정량화 |
| 단일 세션 추론 전환 | 현재 multi-session 차선책 사용 | 실제 데이터 대규모 확보 후 단일 세션 직접 학습 구조로 리팩터링 가능 |
| shadow evaluation | 미진행 | 실제 파워뱅크 충전 데이터로 lab 학습 모델의 실전 오차 정량 측정 필요 |
| confidence score | 미구현 | multi-session 안정화 이후 예측 불확실성 정량화 고려 |
| temperature 결측 영향 | 미검증 | temperature_mask=0 비율 높을 때 MAE 변화 분석 미실시 |
| 온도 데이터 DB 미저장 | 백엔드가 온도를 DB에 저장하지 않아 AI에 항상 null로 전달 | 백엔드 팀 수정 필요 |
