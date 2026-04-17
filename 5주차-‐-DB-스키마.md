## users

사용자 계정 및 스마트폰 정보를 담는 테이블.

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| `id` | SERIAL | NULL | 사용자 식별자. 자동 1씩 증가 |
| `username` | VARCHAR(100) | NOT NULL | 로그인 아이디 |
| `password_hash` | VARCHAR(255) | NOT NULL | 비밀번호. DB에 해시값으로 저장 |
| `phone_model` | VARCHAR(100) | NULL | 사용자 스마트폰 기종. 회원가입 시 프론트에서 전달 |
| `phone_uid` | VARCHAR(100) | NULL | 스마트폰 식별 고유값. 프론트가 생성해서 백엔드에 전달 |
| `created_at` | TIMESTAMP | NULL | 계정 생성 시각 |

---

## devices

사용자가 등록한 보조배터리 정보를 담는 테이블. 스마트폰 정보는 `users`에 있으므로 여기서는 보조배터리 정보만 관리.

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| `id` | SERIAL | NULL | 보조배터리 식별자. 자동 1씩 증가 |
| `user_id` | INTEGER | NOT NULL | 어떤 사용자의 보조배터리인지. `users.id` FK |
| `manufacturer` | VARCHAR(100) | NULL | 보조배터리 제조사 |
| `model_name` | VARCHAR(100) | NOT NULL | 보조배터리 모델명 |
| `powerbank_capacity_mah` | INTEGER | NULL | 출시 당시 정격 용량 (mAh). 사용자가 직접 입력. SOH 계산의 분모로 사용되므로 오입력 시 SOH 전체에 영향 |
| `manufacture_date` | VARCHAR(20) | NULL | 보조배터리 제조년월 |
| `created_at` | TIMESTAMP | NULL | 기기 등록 시각 |

---

## battery_sessions

10분짜리 충전 세션의 메타데이터를 저장하는 테이블.
프론트가 2초 간격으로 측정한 1분치 시계열 데이터를 백엔드가 10개 묶어서 세션 1개로 구성.

> **설계 이슈**: `id`와 `session_id`가 동일한 역할을 하는 것으로 보임. 백엔드가 `id` 대신 `session_id`를 식별자로 사용하는 구조로 설계한 것으로 추정.

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| `id` | SERIAL | NULL | 레코드 식별자 (자동 증가 PK) |
| `session_id` | VARCHAR(100) | NOT NULL | 세션 고유 식별자. `battery_telemetry.session_id`에서 참조됨 |
| `device_id` | INTEGER | NOT NULL | 보조배터리 식별자. `devices.id` FK |
| `user_id` | INTEGER | NOT NULL | 사용자 식별자. `users.id` FK |
| `android_api_level` | INTEGER | NOT NULL | 세션 측정 시 사용된 Android API 레벨 (예: 35) |
| `powerbank_id` | VARCHAR(100) | NULL | **백엔드팀 확인 필요** — `device_id`로 이미 보조배터리를 식별하는데 이 필드가 별도로 존재하는 이유 불명확. 보조배터리 별칭(nickname)인지 등 확인 요망 |
| `session_start_ts` | TIMESTAMP | NOT NULL | 세션 시작 시각 (10분 세션 기준) |
| `session_end_ts` | TIMESTAMP | NULL | 세션 종료 시각 (10분 세션 기준) |
| `capacity_ah` | FLOAT | NULL | 해당 세션 동안 스마트폰이 파워뱅크로부터 받은 에너지량 (Ah) |
| `powerbank_capacity_start_mah` | FLOAT | NULL | 세션 시작 시점의 스마트폰 배터리 SOC (%). **필드명 변경 권장: `soc_start_pct`** — 현재 이름이 파워뱅크 용량으로 오해될 수 있고, 단위도 mAh가 아닌 % |
| `powerbank_capacity_end_mah` | FLOAT | NULL | 세션 종료 시점의 스마트폰 배터리 SOC (%). **필드명 변경 권장: `soc_end_pct`** — 동일한 이유 |
| `status` | VARCHAR(30) | NOT NULL | **프론트/백엔드팀 확인 필요** — 충전 상태(charging/discharging 등)로 추정. 시계열 내 값 진동이 심할 경우 별도 상태로 표현될 가능성 있음 |
| `label_capacity_ah` | FLOAT | NULL | 전력계로 직접 측정한 파워뱅크의 실제 용량 (Ah). 학습 데이터 수집 시 AI팀이 수동 입력; 백엔드는 이 필드를 저장하지 않음. 일반 서비스 데이터는 null |
| `created_at` | TIMESTAMP | NULL | 레코드 생성 시각 |
| `updated_at` | TIMESTAMP | NULL | 레코드 수정 시각 |

> **역추적 계산 예시**: 세션 동안 스마트폰 SOC가 20% → 40%로 변했고 `capacity_ah` = 2Ah이면, 스마트폰 현재 용량 추정 = 2Ah / 0.2 = 10Ah

---

## battery_telemetry

스마트폰이 파워뱅크로 충전되는 동안 프론트가 2초 간격으로 측정한 시계열 데이터를 저장하는 테이블.
프론트는 1분마다 MQTT로 백엔드에 전송하고, 백엔드는 1분치 배치를 측정 포인트 단위로 풀어서 행마다 insert하는 구조로 추정.
**백엔드팀 확인 필요: 실제 저장 단위가 포인트 1개 = 행 1개인지, 아니면 다른 방식인지.**

> **설계 이슈**: `session_id` 필드가 `battery_sessions.id`(PK)가 아닌 `battery_sessions.session_id`를 참조하고 있음.

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| `id` | SERIAL | NULL | 레코드 식별자 |
| `device_id` | INTEGER | NOT NULL | 보조배터리 식별자. `devices.id` FK |
| `session_id` | VARCHAR(100) | NOT NULL | 세션 식별자. `battery_sessions.session_id` FK |
| `timestamp` | TIMESTAMP | NOT NULL | **프론트/백엔드팀 확인 필요** |
| `soc` | FLOAT | NULL | 스마트폰 배터리 잔량 (%) |
| `voltage` | FLOAT | NULL | 스마트폰 배터리 전압 (V) |
| `current_ma` | FLOAT | NULL | 스마트폰 배터리 전류 (mA) |
| `temperature_c` | FLOAT | NULL | 스마트폰 배터리 온도 (°C) |
| `power_w` | FLOAT | NULL | **프론트/백엔드팀 확인 필요** |
| `elapsed_ms` | FLOAT | NULL | **프론트/백엔드팀 확인 필요** |
| `screen_state` | BOOLEAN | NULL | **프론트/백엔드팀 확인 필요** |
| `created_at` | TIMESTAMP | NULL | 레코드 생성 시각 |

---

## battery_ai_results

AI API 호출 결과를 저장하는 테이블.

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| `id` | SERIAL | NULL | 레코드 식별자 |
| `session_id` | VARCHAR(100) | NOT NULL | 세션 식별자. `battery_sessions.session_id` FK |
| `soh_percentage` | FLOAT | NULL | |
| `condition` | VARCHAR(50) | NULL | |
| `estimated_full_charges` | FLOAT | NULL | |
| `powerbank_usable_mah` | FLOAT | NULL | |
| `smartphone_received_mah` | FLOAT | NULL | |
| `mean_temperature_c` | FLOAT | NULL | |
| `raw_response_json` | TEXT | NULL | |
| `created_at` | TIMESTAMP | NULL | 레코드 생성 시각 |
| `updated_at` | TIMESTAMP | NULL | 레코드 수정 시각 |

---

## soh_analysis

SOH 분석 결과 및 예측값을 저장하는 테이블.

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| `id` | SERIAL | NULL | 레코드 식별자 |
| `device_id` | INTEGER | NOT NULL | 보조배터리 식별자. `devices.id` FK |
| `session_id` | VARCHAR(100) | NOT NULL | 세션 식별자. `battery_sessions.session_id` FK |
| `analyzed_at` | TIMESTAMP | NULL | |
| `current_soh` | FLOAT | NULL | |
| `grade` | VARCHAR(5) | NULL | |
| `predicted_soh_1m` | FLOAT | NULL | |
| `predicted_soh_3m` | FLOAT | NULL | |
| `predicted_soh_6m` | FLOAT | NULL | |
| `cable_loss_pct` | FLOAT | NULL | |
| `recommendation` | TEXT | NULL | |

---

## shared_reports

분석 결과 공유 링크 정보를 저장하는 테이블.

| 컬럼 | 타입 | NULL | 설명 |
|------|------|------|------|
| `id` | SERIAL | NULL | 레코드 식별자 |
| `device_id` | INTEGER | NOT NULL | 보조배터리 식별자. `devices.id` FK |
| `share_token` | VARCHAR(100) | NOT NULL | |
| `phone_model` | VARCHAR(100) | NULL | |
| `is_public` | BOOLEAN | NULL | |
| `expires_at` | TIMESTAMP | NULL | |
| `created_at` | TIMESTAMP | NULL | 레코드 생성 시각 |
