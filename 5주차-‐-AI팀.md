# 열화 예측 모델 — 이론

## 1. 문제 정의

SOH 추정 모델(기능 1)은 충전 세션 하나를 보고 **현재** 파워뱅크의 상태를 추정한다. 열화 예측 모델(기능 2)은 다른 질문을 다룬다.

> "이 파워뱅크를 지금처럼 계속 사용하면 6개월 후 SOH가 어떻게 될 것인가?"

이를 답하려면 두 가지 정보가 필요하다.

1. **열화 곡선 형태**: 배터리가 몇 번 충방전될수록 SOH가 어떤 모양으로 떨어지는가
2. **개인 사용 패턴**: 이 사용자가 이 파워뱅크를 얼마나 자주 쓰는가

## 2. 핵심 개념 — EFC (등가 완전 사이클)

배터리 열화는 충방전 횟수에 비례한다. 그런데 실제 사용자는 완전 방전 후 완충을 반복하지 않는다. 40%에서 80%까지 충전하는 부분 충전이 대부분이다.

**EFC(Equivalent Full Cycle)** 는 부분 충전을 완전 사이클 기준으로 환산한 값이다.

```
세션 1회 EFC = (폰 SOC 변화량 × 폰 배터리 용량) / (파워뱅크 용량 × 컨버터 효율)

예시:
  폰 SOC: 40% → 80% (변화량 0.4)
  폰 배터리: 4,000 mAh
  파워뱅크: 10,000 mAh
  컨버터 효율: 85%

  EFC = (0.4 × 4,000) / (10,000 × 0.85) ≈ 0.188
```

세션이 쌓이면 EFC를 누적한다. 누적 EFC가 열화 곡선의 x축이 된다.

## 3. 열화 곡선 학습 — NASA / CALCE 궤적 활용

### 3-1. 왜 NASA / CALCE인가

실제 사용자의 파워뱅크는 SOH 레이블을 확인할 수 없다. 반면 NASA / CALCE 데이터는 배터리 셀을 수백 회 반복 실험해 사이클별 실측 용량이 기록되어 있다. 이 데이터로 `EFC → SOH` 관계의 형태를 학습한다.

기능 1(SOH 추정)에서 이미 이 데이터를 사용하고 있으며, 기능 2에서는 같은 데이터를 다른 방식으로 활용한다.

### 3-2. 궤적 추출

각 셀의 사이클별 SOH 시퀀스를 그대로 학습 샘플로 사용한다.

```
셀 B0005: [1.00, 0.99, 0.98, 0.97, ... , 0.75]  (사이클 1~n)
셀 B0006: [1.00, 0.99, 0.98, ...          0.77]
...
```

x축을 EFC(0부터 시작)로 정규화하면 서로 다른 셀의 궤적을 하나의 공간에서 비교할 수 있다.

### 3-3. 곡선 형태 모델

배터리 열화는 대체로 **선형에 가까운 단조감소** 패턴을 따른다. 아래 형태로 피팅한다.

```
SOH(efc) = 1 - k × efc^α
```

- `k`: 열화 속도 (셀마다 다름)
- `α`: 곡선 형태 지수 (1이면 선형, >1이면 초반 완만 후 가속)

NASA / CALCE 전체 셀로부터 `α`의 대표값과 `k`의 분포를 학습한다. `k`의 분포는 예측 불확실성 범위 계산에 사용한다.

## 4. 개인화 보정

### 4-1. 현재 EFC 위치 역산

사용자의 SOH 측정값 몇 개와 학습된 곡선 형태를 이용해 "이 파워뱅크는 지금 몇 번째 EFC에 있는가"를 추정한다.

```
관측: (EFC_1, SOH_1), (EFC_2, SOH_2), ...
학습된 곡선: SOH = 1 - k × efc^α
→ 최소제곱법으로 k 추정
→ 현재 EFC 위치 결정
```

### 4-2. 단조감소 보정

모델 오차(±2.3%p)로 인해 SOH 측정값이 일시적으로 올라 보이는 경우가 있다. 실제 SOH는 시간이 갈수록 감소만 한다는 물리적 사실에 기반해, isotonic regression으로 측정값을 단조감소 시퀀스로 보정한 뒤 곡선 피팅에 사용한다.

## 5. 미래 투영

### 5-1. 사용 패턴 기반 EFC 예측

세션 이력에서 **주당 평균 EFC**를 계산한다. 최근 사용 패턴이 미래를 더 잘 반영한다는 전제 아래 가중 평균을 사용한다.

```
주당 평균 EFC = (최근 4주 EFC / 4) × 0.6 + (그 이전 EFC / 이전 주 수) × 0.4
```

전체 기간이 4주 이내인 경우 단순 평균으로 fallback한다.

6개월(약 26주) 후 예상 추가 EFC:

```
미래 EFC = 현재 누적 EFC + (주당 평균 EFC × 26)
```

### 5-2. 예측 곡선 생성

현재 EFC부터 미래 EFC까지 일 단위로 보간해 날짜별 예측 SOH를 생성한다.

```
날짜 t에서의 예측 SOH = 1 - k × efc(t)^α
하한: max(SOH_predicted, 0.0)
```

### 5-3. 불확실성 범위

NASA / CALCE 셀들 간 `k` 값의 분포를 이용해 예측 구간을 계산한다. 개인 보정 후에도 배터리 특성의 개체 간 차이가 존재하기 때문에 이 범위는 "실제 SOH가 이 구간 안에 있을 가능성이 높다"는 의미로 해석한다.

분포에서 10th / 90th 퍼센타일을 구간 경계로 사용한다. `k`가 클수록 SOH가 낮게 예측되므로 k_p90이 하한, k_p10이 상한에 대응한다.

```
상한: SOH = 1 - k_p10 × efc^α   (느리게 열화되는 경우)
하한: SOH = 1 - k_p90 × efc^α   (빠르게 열화되는 경우)
```

개인화 k가 퍼센타일 범위 밖으로 추정된 경우, 예측값이 구간 안에 포함되도록 범위를 조정한다.

### 5-4. EOL(수명 종료) 예상일

예측 구간에서 SOH가 70% 미만으로 떨어지는 첫 날짜를 EOL 예상일로 반환한다. 6개월(182일) 예측 범위 안에서 해당 시점이 없으면 null을 반환한다.

70% 기준은 "교체 권장" 구간 시작 임계값(기능 1 후처리 기준)과 동일하다.

## 6. 활성화 조건

예측 품질을 보장하기 위해 아래 조건이 모두 충족될 때만 예측을 제공한다.

- **세션 수**: 10회 이상
- **기간**: 첫 세션과 마지막 세션 간격 7일 이상

조건 미달 시 "측정 횟수가 부족해 예측을 제공할 수 없습니다"를 반환한다.

## 7. 가정 및 한계

| 항목 | 가정 | 한계 |
|------|------|------|
| 화학 조성 | NASA/CALCE 열화 패턴이 시중 파워뱅크에도 유사하게 적용된다 | 셀 타입에 따라 열화 속도와 곡선 형태가 다를 수 있음 |
| 사용 패턴 | 미래에도 현재 패턴이 유지된다 | 사용 습관이 바뀌면 예측이 빗나감 |
| EFC 계산 | 폰 SOC 변화량이 파워뱅크 방전량을 대표한다 | BatteryManager SOC 오차가 EFC 계산에 전파됨 |
| 온도 | 열화 속도가 온도에 무관하다고 가정 | 고온 환경에서 실제 열화가 빠를 수 있음 |


---

# 열화 예측 모델 — 구현 계획

- Date: 2026-04-13
- Related: `docs/degradation/00_theory.md`

## 1. 모듈 구조

기존 SOH 추정 코드와 분리해 `degradation/` 서브패키지로 구현한다.

```
ai/soh_service/
├── degradation/
│   ├── __init__.py
│   ├── curve.py        ← NASA/CALCE 궤적 학습, 곡선 파라미터 저장
│   └── predictor.py    ← 사용자 데이터 → 6개월 예측 생성
├── api/
│   └── router.py       ← POST /soh/degradation/forecast 추가
```

학습된 곡선 파라미터는 artifact로 저장한다.

```
ai/artifacts/degradation/
└── curve_params.json   ← α, k 분포(mean/std/p10/p90), 학습에 사용된 셀 수, 평균 R²
```

## 2. 구현 단계

### 2-1. NASA/CALCE 궤적 추출 (curve.py)

canonical artifact parquet에서 셀별 사이클 번호 → SOH 시퀀스를 추출한다.

```python
# 입력: canonical artifact 디렉토리
# 출력: List[List[(efc, soh)]] - 셀별 궤적 목록

def extract_degradation_trajectories(artifact_dir: Path) -> list[list[tuple[float, float]]]:
    # 1. parquet 로드
    # 2. cell_id 기준 그룹화
    # 3. 사이클 번호 → EFC 변환 (사이클 1회 = EFC 1.0)
    # 4. SOH = current_capacity / initial_capacity
    # 5. 셀별 (efc, soh) 시퀀스 반환
```

### 2-2. 곡선 파라미터 학습 (curve.py)

각 셀 궤적에 `SOH = 1 - k × efc^α` 를 피팅해 `k`와 `α` 추정한다.

```python
# scipy.optimize.curve_fit 사용
def fit_degradation_curve(trajectory: list[tuple[float, float]]) -> dict:
    # efc 배열, soh 배열로 분리
    # curve_fit으로 k, α 추정
    # 반환: {"k": float, "alpha": float, "r_squared": float}

def learn_curve_params(trajectories: list) -> dict:
    # 모든 셀에 fit_degradation_curve 적용
    # alpha: 중앙값 사용 (곡선 형태 대표값)
    # k: 평균, 표준편차, 10th/90th 퍼센타일 저장 (불확실성 범위용)
    # 반환: {"alpha": float, "k_mean": float, "k_std": float,
    #         "k_p10": float, "k_p90": float, "n_cells": int, "mean_r_squared": float}
```

이 파라미터를 `artifacts/degradation/curve_params.json`에 저장한다. 학습은 스크립트로 1회 실행하며, 서버 구동 시 로드한다.

**학습 결과** (NASA+CALCE canonical artifact v1, 4개 셀 기준):

| 파라미터 | 값 |
|----------|-----|
| alpha | 0.5724 |
| k_mean | 0.010465 |
| k_std | 0.005210 |
| k_p10 | 0.004655 |
| k_p90 | 0.014382 |
| 평균 R² | 0.878 |

### 2-3. 사용자 예측 (predictor.py)

```python
class DegradationPredictor:

    def is_sufficient(self, soh_history, session_history) -> bool:
        # 세션 수 >= 10
        # 첫 세션 ~ 마지막 세션 >= 7일
        # 둘 다 충족 시 True

    def compute_efc(self, session_history, powerbank_capacity_mah, phone_capacity_mah) -> list[float]:
        # 세션별 EFC = (soc_delta × phone_capacity) / (powerbank_capacity × 0.85)
        # 누적 EFC 시퀀스 반환

    def apply_isotonic(self, soh_values: list[float]) -> list[float]:
        # sklearn.isotonic.IsotonicRegression(increasing=False) 적용
        # 단조감소 보정된 SOH 시퀀스 반환

    def estimate_k(self, efc_values, soh_values) -> float:
        # 학습된 alpha 고정
        # 사용자 데이터로 k만 최소제곱 추정
        # 반환: 개인화된 k

    def _compute_weighted_weekly_efc(self, session_history, ...) -> float:
        # 최근 4주 EFC / 4주 × 0.6 + 이전 EFC / 이전 주 수 × 0.4
        # 전체 기간이 4주 이내면 단순 평균으로 fallback

    def forecast(self, ...) -> dict:
        # 1. is_sufficient 검사
        # 2. EFC 계산
        # 3. isotonic 보정
        # 4. k 개인화 추정
        # 5. 가중 주당 평균 EFC 계산 (최근 4주 0.6 / 이전 0.4)
        # 6. 6개월(26주) 날짜별 EFC 시퀀스 생성
        # 7. SOH = 1 - k × efc^alpha, 하한 0.0 클램프
        # 8. 불확실성: k_p10(상한) / k_p90(하한) 퍼센타일 방식
        # 9. EOL 날짜: SOH < 70% 첫 날 탐색
        # 10. 반환
```

### 2-4. API 엔드포인트 (router.py)

`POST /soh/degradation/forecast` 추가.

**요청 스키마**:
```python
class SOHMeasurement(BaseModel):
    measured_at: str          # ISO date (YYYY-MM-DD)
    soh_percentage: float     # 0.0 ~ 100.0

class SessionRecord(BaseModel):
    date: str                 # ISO date
    phone_soc_start: float    # 0 ~ 100
    phone_soc_end: float      # 0 ~ 100

class DegradationForecastRequest(BaseModel):
    soh_history: list[SOHMeasurement]
    session_history: list[SessionRecord]
    powerbank_capacity_mah: int = 10000
    phone_capacity_mah: int = 4000
```

**응답 스키마**:
```python
class ForecastPoint(BaseModel):
    date: str
    soh_predicted: float
    soh_lower: float
    soh_upper: float

class DegradationForecastResponse(BaseModel):
    is_sufficient: bool
    forecast: list[ForecastPoint]   # 비어있으면 조건 미달
    weekly_efc: float | None
    current_efc: float | None
    sessions_used: int
    eol_date: str | None            # SOH 70% 미만 예상일, 6개월 내 없으면 null
```

## 3. 학습 스크립트

`scripts/train_degradation_curve.py` 로 1회 실행한다.

```
실행: ./.venv/bin/python scripts/train_degradation_curve.py
출력: ai/artifacts/degradation/curve_params.json
```

서버는 시작 시 이 파일을 로드해 `DegradationPredictor`에 주입한다.

## 4. 의존성

추가 패키지 없이 기존 의존성으로 구현 가능하다.

| 기능 | 사용 라이브러리 |
|------|--------------|
| 곡선 피팅 | `scipy.optimize.curve_fit` (이미 설치됨) |
| isotonic regression | `sklearn.isotonic.IsotonicRegression` (이미 설치됨) |
| 날짜 처리 | `datetime` (표준 라이브러리) |

## 5. 구현 순서

1. `scripts/train_degradation_curve.py` + `curve.py` — 궤적 추출 및 파라미터 학습
2. `artifacts/degradation/curve_params.json` 생성 확인
3. `degradation/predictor.py` — 예측 로직 구현
4. `api/router.py` — 엔드포인트 추가
5. 테스트: NASA 셀 일부를 held-out으로 예측 품질 확인
6. `tests/test_degradation.py` 작성

## 6. 테스트 계획

- **curve.py**: NASA/CALCE 전체 셀 피팅 후 R² 확인 (0.75 이상 기준, 현재 평균 0.878)
- **isotonic**: 노이즈 주입 후 단조감소 보정 동작 확인
- **predictor**: 활성화 조건 경계값 테스트 (9세션, 6일 → False / 10세션, 9일 → True)
- **EFC 계산**: 단일 세션 EFC 수식 검증 (soc_delta × phone_capacity / (powerbank × 0.85))
- **불확실성 범위**: soh_lower ≤ soh_predicted ≤ soh_upper 항상 성립 확인
- **EOL 날짜**: 반환 시 forecast 기간 내 날짜인지 확인
- **forecast**: NASA 셀 held-out으로 실제 궤적과 예측 비교 (실데이터 확보 후)
