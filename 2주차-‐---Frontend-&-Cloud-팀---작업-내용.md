# 📅 2주차 – Frontend & Cloud 팀 작업 내용

## 1. WPF 기반 BMS 관제 테스트 애플리케이션 개발

C# WPF 기반의 관제 테스트 애플리케이션을 개발하여 AWS IoT Core와의 MQTT 통신을 검증하였다.  
해당 애플리케이션은 AWS IoT Core와 TLS 인증 기반 MQTT 연결을 수행하고, 배터리 텔레메트리 데이터 수신 및 제어 명령 발행 기능을 테스트하기 위한 목적이다.

### 주요 기능

- AWS IoT Core MQTT 연결
- Telemetry Topic Subscribe
- Command Topic Publish
- 수신 메시지 로그 출력
- JSON 기반 BMS 데이터 모델 파싱

---

# 2. BMS 데이터 모델 설계

MQTT 메시지 송수신을 위해 BMS 데이터 구조를 C# 모델 클래스로 정의하였다.

---

## Telemetry 데이터 모델

배터리 상태 및 센서 데이터를 수신하기 위한 모델이다.

```json
{
  "device_id": "bms001",
  "timestamp": 1710000000,
  "data": {
    "v_meas": 3.72,
    "i_meas": 2.1,
    "t_surf": 36.5,
    "t_amb": 29.0
  },
  "features": {
    "dv_dt": 0.02,
    "dt_dt": 0.4
  },
  "status": {
    "heater_pwm": 40,
    "is_charging": true,
    "is_fault": false
  }
}
```

### 데이터 항목

| 필드 | 설명 |
|-----|-----|
| device_id | 장치 식별 ID |
| timestamp | 데이터 생성 시간 |
| v_meas | 배터리 전압 |
| i_meas | 배터리 전류 |
| t_surf | 배터리 표면 온도 |
| t_amb | 주변 온도 |
| dv_dt | 전압 변화율 |
| dt_dt | 온도 변화율 |
| heater_pwm | 발열 패드 제어 값 |
| is_charging | 충전 상태 |
| is_fault | Fault 상태 |

---

## Command 데이터 모델

Dashboard에서 Edge Device로 제어 명령을 보내기 위한 모델이다.

```json
{
  "command_id": "uuid",
  "timestamp": 1710000000,
  "action": "EMERGENCY_SHUTDOWN",
  "parameters": {
    "reason": "AI_FIRE_PREDICTION",
    "probability": 0.92
  }
}
```

### 데이터 항목

| 필드 | 설명 |
|-----|-----|
| command_id | 명령 고유 ID |
| timestamp | 명령 생성 시간 |
| action | 수행할 명령 |
| reason | 명령 발생 이유 |
| probability | AI 예측 확률 |

---

# 3. AWS IoT Core MQTT 통신 구현

AWS IoT Core와 TLS 인증 기반 MQTT 통신을 구현하였다.

## MQTT Topic 구조

```
bms/device/telemetry
bms/device/command
```

| Topic | 역할 |
|------|------|
| bms/device/telemetry | Edge Device → Dashboard 데이터 전송 |
| bms/device/command | Dashboard → Edge Device 제어 명령 |

---

# 4. 통신 흐름 구조

## Telemetry 데이터 흐름

```
Edge Device
      │
      │ MQTT Publish
      ▼
AWS IoT Core
      │
      │ MQTT Subscribe
      ▼
WPF Dashboard
```

---

## Command 제어 흐름

```
WPF Dashboard
      │
      │ MQTT Publish
      ▼
AWS IoT Core
      │
      │ MQTT Subscribe
      ▼
Edge Device
```

---

# 5. AWS IoT Core 연결 테스트

WPF 테스트 애플리케이션을 통해 AWS IoT Core와의 MQTT 연결 및 메시지 발행 테스트를 수행하였다.

## 테스트 로그

```
AWS IoT 연결 시작
MQTT 연결 성공
구독 완료: bms/device/telemetry
텔레메트리 토픽 구독 완료
발행 완료: bms/device/command
명령 전송 완료
```

## 테스트 명령 메시지 예시

```json
{
 "command_id":"47453031-b1d6-4cda-91e8-c185f78e685",
 "timestamp":1773654058,
 "action":"EMERGENCY_SHUTDOWN",
 "parameters":{
   "reason":"test from dashboard",
   "probability":0.5
 }
}
```

이를 통해 Dashboard에서 AWS IoT Core로 MQTT Publish가 정상적으로 수행됨을 확인하였다.

---

# 6. 현재 구현 완료 기능

현재까지 다음 기능이 구현 및 검증되었다.

- AWS IoT Core TLS 인증 연결
- MQTT Client 구현
- Telemetry Topic Subscribe
- Command Topic Publish
- JSON 기반 데이터 모델 파싱

---

# 7. 향후 개발 계획

다음 단계에서는 관제 Dashboard 기능을 확장할 예정이다.

- 실시간 배터리 데이터 시각화 (전압, 전류, 온도 그래프)
- 배터리 상태 SOC 표시
- Fault 상태 알림 UI
- AI 화재 예측 결과 표시
- 긴급 차단(Emergency Shutdown) UI 구현

---