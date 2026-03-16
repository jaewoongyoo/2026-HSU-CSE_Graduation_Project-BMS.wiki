# 2주차 – 관제 대시보드 UI 레이아웃 설계

## 1. 작업 목표

본 주차에서는 AI 기반 배터리 화재 예측 시스템의 관제 대시보드 UI 레이아웃을 설계하였다.

관제 대시보드는 배터리 상태를 실시간으로 모니터링하고 이상 징후를 시각적으로 표시하는 역할을 수행한다.

본 단계에서는 실제 데이터 연동 이전에 UI 구조 설계 및 화면 레이아웃 구현을 우선적으로 진행하였다.



## 2. 개발 환경

관제 시스템 개발 환경은 다음과 같다.

- Language : C#
- Framework : WPF
- Chart Library : LiveCharts
- IDE : Visual Studio
- Communication : MQTT (추후 연동 예정)

WPF 기반 UI를 사용하여 실시간 데이터 시각화 및 관제 화면 구현을 목표로 한다.



## 3. 관제 대시보드 설계 목표

관제 대시보드는 다음과 같은 목표를 기반으로 설계하였다.

- 배터리 상태를 직관적으로 확인 가능
- 이상 발생 시 즉시 인지 가능
- 실시간 데이터 변화 그래프로 시각화
- 시스템 상태 및 로그 모니터링 가능



## 4. UI 레이아웃 구조

관제 대시보드는 다음과 같은 영역으로 구성하였다.

<img src="https://github.com/user-attachments/assets/83c263bd-c793-4d6b-b5f4-3e7ed652e0b2" width="800">

Battery Status Panel

Temperature / Voltage / Current / SOC 표시

Real-Time Monitoring Graph

Temperature Chart
Voltage Chart
Current Chart

Feature Indicator

dT/dt
dV/dt

Event Log Panel

시스템 이벤트 로그 표시


각 영역은 배터리 상태 모니터링과 이상 감지를 직관적으로 확인할 수 있도록 구성하였다.



## 5. UI 구성 요소

### 1. Battery Status Panel

배터리의 핵심 상태 정보를 표시한다.

표시 데이터

- Temperature
- Voltage
- Current
- SOC
- Charging Status

이 영역은 실시간 배터리 상태를 직관적으로 확인하는 역할을 수행한다.



### 2. Real-Time Monitoring Graph

배터리 상태 변화를 시각적으로 분석하기 위한 그래프 영역이다.

그래프 종류

- Temperature Graph
- Voltage Graph
- Current Graph

LiveCharts 라이브러리를 활용하여 실시간 데이터 시각화를 구현한다.



### 3. Feature Indicator

AI 모델에서 사용하는 핵심 지표를 표시한다.

표시 데이터

- dT/dt (온도 변화율)
- dV/dt (전압 변화율)

이 값들은 배터리 이상 징후 탐지의 핵심 Feature로 활용된다.



### 4. Event Log

시스템에서 발생하는 이벤트를 기록하는 영역이다.

예시

- Sensor Update
- Temperature Warning
- Voltage Abnormal
- System Shutdown

이를 통해 시스템 동작 기록을 확인할 수 있다.



## 6. UI 디자인 방향

관제 시스템 특성을 고려하여 다음과 같은 디자인 방향을 적용하였다.

Dark Theme UI 적용

관제 시스템은 장시간 모니터링 환경이기 때문에 눈의 피로도를 줄이기 위해 다크 테마 기반 UI를 적용하였다.

Card 기반 레이아웃

각 기능을 Card 형태로 구성하여 정보 가독성을 향상시켰다.

데이터 중심 UI

그래프와 상태 정보를 중심으로 구성하여 실시간 데이터 확인이 용이하도록 설계하였다.



## 7. 향후 구현 계획

다음 단계에서는 UI와 실제 시스템 데이터를 연동할 예정이다.

예정 작업

- MQTT 데이터 Subscribe 구현
- Edge Device 센서 데이터 수신
- 실시간 그래프 업데이트
- AI 위험도 표시 UI 추가
- Emergency Shutdown 기능 구현



## 8. 2주차 작업 결과

2주차 작업을 통해 다음 결과를 도출하였다.

- 관제 대시보드 UI 레이아웃 설계
- 주요 UI 구성 요소 정의
- WPF 기반 기본 UI 구조 구현
- 실시간 그래프 영역 설계
- 이벤트 로그 영역 설계
