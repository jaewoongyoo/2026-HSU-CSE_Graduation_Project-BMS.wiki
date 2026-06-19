# Battery Insight Android 파트 발표 정리 문서

이 문서는 Battery Insight 프로젝트에서 안드로이드 파트가 담당한 역할, API 연동 방식, 게시판 기능, 화면 설계와 작동 흐름을 발표자에게 전달하기 위한 상세 설명 자료입니다. 슬라이드 단위가 아니라 발표 대본과 포트폴리오 설명에 그대로 활용할 수 있도록 텍스트 중심으로 정리했습니다.

## 1. 안드로이드 파트의 전체 역할

Battery Insight에서 안드로이드 앱은 단순히 서버 데이터를 보여주는 화면이 아니라, 보조배터리와 서버 사이에서 데이터를 수집하고 전달하는 클라이언트 게이트웨이 역할을 한다.

보조배터리는 일반적으로 자체적으로 SOH(State of Health)를 계산하거나 화면에 표시할 수 있는 기능이 없다. 따라서 프로젝트에서는 스마트폰이 보조배터리로부터 충전되는 상황을 이용해, 스마트폰의 배터리 상태 변화를 관찰하고 이를 보조배터리 진단 데이터로 활용했다.

안드로이드 앱은 다음 역할을 수행한다.

- 사용자가 보조배터리를 등록하고 관리할 수 있는 UI 제공
- 충전 중 스마트폰의 배터리 전압, 전류, 온도, SOC, 충전 상태 수집
- 수집 데이터를 세션 단위로 관리
- 수집 데이터를 AWS IoT MQTT 또는 HTTP API를 통해 서버로 전송
- 서버가 계산한 SOH 분석 결과를 사용자에게 시각화
- 사용자가 자신의 보조배터리 진단 결과를 커뮤니티에 공유할 수 있는 기능 제공
- 커뮤니티 게시판에서 다른 사용자의 보조배터리 상태를 비교할 수 있는 화면 제공

즉, Android 앱은 보조배터리, 스마트폰 센서, 백엔드 서버, AI 서버, 사용자 UI를 연결하는 핵심 클라이언트 레이어이다.

## 2. Android 앱 아키텍처

앱은 Kotlin과 Jetpack Compose 기반으로 구현되었다. 구조는 MVVM 패턴에 가깝게 구성했다.

UI 계층은 Compose 화면으로 구성되어 있으며, 사용자의 입력과 화면 상태를 ViewModel로 전달한다. ViewModel은 화면 상태를 `StateFlow`로 관리하고, Repository를 통해 API 또는 로컬 저장소와 통신한다. Repository는 서버 통신, 데이터 변환, 예외 처리를 담당한다.

전체 흐름은 다음과 같다.

```text
Compose Screen
    ↓ 사용자 이벤트
ViewModel
    ↓ 상태 관리 / 비즈니스 흐름
Repository
    ↓ API 호출 / 데이터 변환
ApiService(Ktor Client)
    ↓ HTTP 요청
Backend Server
```

주요 기술 요소는 다음과 같다.

- Kotlin
- Jetpack Compose
- ViewModel
- Coroutines
- StateFlow
- Ktor Client
- Room DB
- Foreground Service
- WorkManager
- BroadcastReceiver
- AWS IoT MQTT
- Android BatteryManager
- Swagger/OpenAPI 기반 DTO 모델링

의존성 주입은 Hilt를 사용한 구조가 아니라, `BatteryApplication`에서 주요 객체를 lazy 초기화하고 ViewModelFactory를 통해 ViewModel에 전달하는 방식이다. 발표 시에는 Hilt를 사용했다고 말하면 안 되고, “Application-level dependency provider 구조로 Repository와 Service 객체를 관리했다”라고 설명하는 것이 정확하다.

## 3. API 작동 방식

### 3.1 API 계층 구조

서버 통신은 `ApiService`가 담당한다. 내부적으로 Ktor Client를 사용하며, JSON 직렬화는 kotlinx serialization을 사용한다. 서버의 Swagger 문서를 기준으로 요청/응답 DTO를 정의하고, 각 API별 메서드를 구현했다.

기본적인 API 호출 구조는 다음과 같다.

```text
ViewModel
    ↓
Repository
    ↓
ApiService
    ↓
Ktor Client
    ↓
Backend API
```

예를 들어 커뮤니티 피드를 불러오는 경우에는 다음 순서로 작동한다.

```text
BoardScreen 진입
    ↓
BoardViewModel init 실행
    ↓
CommunityRepository.getCommunity()
    ↓
ApiService.getCommunity(limit = 50, offset = 0)
    ↓
GET /api/v1/community
    ↓
CommunityCardResponse 리스트 수신
    ↓
BatteryPerformancePost로 변환
    ↓
BoardUiState.posts 업데이트
    ↓
Compose UI 자동 리렌더링
```

### 3.2 Ktor Client 설정

`ApiService`는 Ktor Client를 기반으로 다음 기능을 설정했다.

- `ContentNegotiation`: JSON 요청/응답 변환
- `HttpCookies`: 세션 기반 인증에서 쿠키 자동 관리
- `Logging`: 요청/응답 로그 확인
- `HttpTimeout`: 서버 응답 지연에 대비한 timeout 설정

이 구조 덕분에 API 호출 코드는 각 endpoint별 함수로 분리되고, ViewModel에서는 네트워크 세부 구현을 직접 알 필요가 없다.

### 3.3 인증 및 사용자 API

로그인과 회원가입은 `/api/v1/auth/login`, `/api/v1/auth/signup` API를 사용한다.

회원가입 시 앱은 Android 기기의 `Build.MODEL`과 `Settings.Secure.ANDROID_ID`를 활용해 스마트폰 모델과 기기 식별자를 함께 전달한다. 서버 응답으로 사용자 ID와 사용자명이 내려오면 `UserManager`를 통해 현재 사용자 정보를 로컬에 저장한다.

사용자 정보가 저장되면 앱의 이후 흐름에서 다음 기능에 활용된다.

- 현재 로그인 상태 확인
- 현재 사용자 ID 기준 보조배터리 필터링
- 커뮤니티 게시판에서 내가 올린 공유 글 식별
- 공유 삭제 버튼 표시 여부 판단

### 3.4 디바이스 API

보조배터리 등록, 수정, 삭제, 조회는 `/api/v1/devices` 계열 API를 통해 처리한다.

사용자가 배터리 등록 화면에서 제조사, 모델명, 용량, 제조일자 등을 입력하면 Android 앱은 `BatteryRegistrationRequest`를 생성해 서버로 보낸다. 서버에서 생성된 `deviceId`를 응답받으면, 앱은 해당 디바이스를 로컬에도 저장하여 이후 진단 세션 시작 시 사용할 수 있도록 한다.

보조배터리 삭제 시에는 서버 DELETE 요청을 먼저 수행하고, 성공하면 로컬 저장소에서도 삭제한다. 이전에는 서버 JSON 응답이 Toast에 그대로 노출되는 문제가 있었기 때문에, 사용자에게는 “배터리가 삭제되었습니다”처럼 사람이 이해하기 쉬운 메시지만 보여주도록 수정했다.

### 3.5 세션 API

진단은 세션 단위로 작동한다. 세션은 보조배터리 하나에 대해 충전이 시작되고 종료될 때까지의 진단 단위이다.

세션 시작 흐름은 다음과 같다.

```text
사용자가 진단 시작
    ↓
현재 선택된 보조배터리 deviceId 확인
    ↓
POST /api/v1/sessions/start
    ↓
sessionId 응답 수신
    ↓
BatteryMonitoringService에서 sessionId 기준으로 데이터 수집 시작
```

세션 종료 흐름은 다음과 같다.

```text
사용자가 진단 종료 또는 충전 종료 감지
    ↓
수집된 로그 기반 capacity_ah 계산
    ↓
POST /api/v1/sessions/{session_id}/finish
    ↓
서버에서 세션 finished 처리
```

서버 요구사항 변경에 따라 세션 종료 payload도 조정했다. `powerbank_capacity_start_mah`와 `powerbank_capacity_end_mah`는 이름상 mAh처럼 보이지만, 백엔드에서는 legacy column에 저장되는 SOC 값으로 사용하고 있었다. 따라서 보조배터리 정격 용량인 5000, 10000 같은 값을 보내면 안 되고, 0~100 범위의 SOC 값 또는 null만 보내도록 수정했다.

또한 `capacity_ah` 계산에서 전류 단위 처리가 잘못되면 값이 1000배 작아질 수 있었기 때문에, Android current 값의 단위를 고려해 Ah 계산 로직을 보정했다.

### 3.6 Raw Telemetry API

수집된 원시 배터리 데이터는 `/api/v1/sessions/{session_id}/raw` API로 업로드할 수 있도록 연결했다.

Raw 데이터는 다음과 같은 정보를 포함한다.

- timestamp
- voltage_mv
- current_ma
- temperature_c
- elapsed_ms
- battery_level
- battery_status

이 데이터는 AI 서버가 SOH 예측을 수행하기 전, 실제 충전 패턴을 분석하는 기반 데이터가 된다.

### 3.7 SOH 예측 및 결과 API

서버에는 다음 결과 관련 API가 있다.

- `POST /api/v1/sessions/{session_id}/predict-soh`
- `GET /api/v1/sessions/{session_id}/result`
- `GET /api/v1/devices/{device_id}/latest-result`

Android는 이 API를 통해 세션이 끝난 뒤 SOH 예측 결과 또는 최신 디바이스 분석 결과를 받아올 수 있다.

응답에는 다음 값들이 포함된다.

- soh_percentage
- condition
- estimated_full_charges
- powerbank_usable_mah
- smartphone_received_mah
- mean_temperature_c
- analyzed_at

SOH 값이 아직 계산되지 않은 경우 null로 내려올 수 있기 때문에, Android UI에서는 null을 안전하게 처리한다. 예를 들어 SOH가 null이면 `미분석` 상태로 표시하고, 그래프 대신 “아직 SOH 분석 결과가 없습니다”라는 안내를 보여준다.

## 4. 백그라운드 진단 작동 방식

진단은 `BatteryMonitoringService`를 중심으로 작동한다. 사용자가 진단을 시작하면 Foreground Service가 실행되고, 앱은 고정 알림을 표시한다. 이는 Android OS가 백그라운드 서비스를 쉽게 종료하지 않도록 하기 위한 방식이다.

서비스 내부에서는 다음 작업을 수행한다.

- 현재 활성 디바이스 확인
- 서버 세션 시작 요청
- BatteryManager 기반 배터리 상태 수집
- Room DB 또는 메모리 버퍼에 로그 관리
- AWS IoT MQTT 전송
- MQTT 실패 시 HTTP fallback 전송 시도
- 충전 종료 또는 사용자 종료 시 세션 finish 요청

장시간 진단 안정성을 위해 다음 보완도 적용했다.

- `WakeLock`: 화면이 꺼져도 CPU가 완전히 멈추지 않도록 방어
- `onTaskRemoved`: 사용자가 앱을 최근 앱 목록에서 제거해도 진단 상태에 따라 복구 시도
- `BootReceiver`: 기기 재부팅 후 이전 진단 상태가 있으면 복구 시도
- `WorkManager`: 주기적으로 진단 상태를 점검하고 서비스 복구
- `BatteryOptimizationHelper`: 제조사/OS의 배터리 최적화 정책에 대응하기 위해 최적화 제외 요청

단, Android 정책상 어떤 상황에서도 백그라운드 실행을 100% 보장할 수는 없다. 따라서 발표에서는 “항상 실행 보장”이 아니라 “Foreground Service, WorkManager, BootReceiver, 상태 저장을 조합해 진단 유지 가능성을 높였다”라고 설명하는 것이 정확하다.

## 5. MQTT와 HTTP Fallback 작동 방식

수집된 텔레메트리 데이터는 기본적으로 AWS IoT MQTT를 통해 전송한다. MQTT는 IoT 환경에서 자주 사용되는 경량 메시징 프로토콜이기 때문에, 짧은 주기의 센서 데이터 전송에 적합하다.

전송 흐름은 다음과 같다.

```text
BatteryMonitoringService
    ↓
BatteryRepository.sendTelemetryWithFallback()
    ↓
AWSIoTManager.publish()
    ↓ 성공
MQTT 전송 완료
```

만약 MQTT 연결이 실패하거나 publish가 실패하면 HTTP API fallback을 시도한다.

```text
MQTT 전송 실패
    ↓
HTTP Raw Upload API 시도
    ↓
POST /api/v1/sessions/{session_id}/raw
```

또한 네트워크 상태가 복구될 때 MQTT 재연결을 시도하기 위해 `ConnectivityManager.NetworkCallback`을 등록한다. 이 방식은 모바일 환경에서 Wi-Fi/LTE 전환, 일시적인 연결 끊김, 서버 연결 실패 상황을 추적하고 대응하기 위한 구조이다.

## 6. 게시판 기능의 전체 목적

게시판은 개인 진단 결과를 넘어서, 사용자들이 서로의 보조배터리 상태를 비교할 수 있도록 만든 커뮤니티 기능이다.

사용자는 자신의 보조배터리 진단 결과를 서버에 공유할 수 있고, 다른 사용자는 커뮤니티 피드에서 다음 정보를 확인할 수 있다.

- 사용자명
- 스마트폰 기종
- 보조배터리 제조사
- 보조배터리 모델명
- 보조배터리 용량
- SOH 상태
- 누적 사용 시간
- 완료된 세션 수
- 효율
- 평균 온도
- SOH 변화 추세

이 기능은 단순 게시글 게시판이라기보다, 실제 진단 데이터를 기반으로 한 보조배터리 상태 공유 화면이다.

## 7. Community API 작동 방식

커뮤니티 기능은 Swagger에 추가된 `/api/v1/community` 계열 API를 기준으로 구현했다.

Android에서 연결한 주요 API는 다음과 같다.

- `GET /api/v1/community`
- `POST /api/v1/community/filter`
- `GET /api/v1/community/filter-options`
- `GET /api/v1/community/{shared_report_id}/soh-history`
- `POST /api/v1/community/{device_id}/share`
- `PATCH /api/v1/community/{shared_report_id}`
- `DELETE /api/v1/community/{shared_report_id}`

### 7.1 커뮤니티 피드 조회

게시판에 처음 진입하면 `BoardViewModel`이 초기화된다. 초기화 시 먼저 현재 로그인 사용자명을 `UserManager`에서 가져와 `currentUserName`에 저장한다. 이 값은 게시판에서 내가 올린 글인지 판단하는 데 사용된다.

그 다음 서버에서 필터 옵션을 가져오고, 전체 커뮤니티 피드를 조회한다.

```text
BoardScreen 진입
    ↓
BoardViewModel init
    ↓
UserManager.getCurrentUser()
    ↓
CommunityRepository.getFilterOptions()
    ↓
CommunityRepository.getCommunity()
    ↓
BoardUiState 업데이트
    ↓
BoardScreen 리렌더링
```

서버 응답인 `CommunityCardResponse`는 UI에서 바로 쓰지 않고 `BatteryPerformancePost`로 변환한다. 이 변환은 `CommunityRepository`에서 수행한다.

변환하는 이유는 서버 응답 구조와 UI 표시 구조가 다르기 때문이다. 서버는 user, device, session_stats, efficiency_stats처럼 도메인별로 나누어 응답하지만, UI는 카드 하나에 표시할 수 있는 평면적인 모델이 필요하다.

### 7.2 커뮤니티 필터 조회

게시판은 다음 기준으로 필터링할 수 있다.

- 전체
- 폰 기종
- 제조사
- 용량

사용자가 필터 카테고리를 선택하면 `BoardViewModel.selectCategory()`가 실행된다. 이 함수는 선택된 카테고리에 맞는 기본 옵션을 선택하고 `refresh()`를 호출한다.

선택된 카테고리가 전체가 아니면 `CommunityFilterRequest`를 생성해 `/api/v1/community/filter`로 요청한다.

예를 들어 폰 기종 필터를 선택하면 다음 요청이 만들어진다.

```json
{
  "phone_models": ["SM-A530N"],
  "limit": 50,
  "offset": 0
}
```

제조사 필터는 다음과 같다.

```json
{
  "manufacturers": ["Anker"],
  "limit": 50,
  "offset": 0
}
```

용량 필터는 UI에서 `10000mAh`처럼 보여주지만, API 요청 시에는 숫자만 추출해 `capacities`에 담아 보낸다.

```json
{
  "capacities": [10000],
  "limit": 50,
  "offset": 0
}
```

### 7.3 검색 기능

게시판에는 서버 필터와 별도로 클라이언트 검색 기능이 있다.

검색어는 `BoardUiState.searchQuery`에 저장된다. 검색어가 입력되면 서버를 다시 호출하지 않고, 현재 받아온 `posts` 리스트에서 로컬 필터링을 수행한다.

검색 대상은 다음과 같다.

- 사용자명
- 코멘트
- 스마트폰 기종
- 보조배터리 모델명
- 보조배터리 제조사

검색은 사용자가 입력하는 즉시 `StateFlow` 상태가 바뀌고, Compose가 자동으로 화면을 다시 그리는 방식으로 작동한다.

### 7.4 SOH 이력 조회

게시글 카드를 클릭하면 상세 다이얼로그가 열린다. 이때 `onPostSelected(post)` 이벤트가 발생하고, `BoardViewModel.loadSohHistory(post)`가 호출된다.

SOH 이력 조회 흐름은 다음과 같다.

```text
사용자가 게시글 카드 클릭
    ↓
selectedPostId 설정
    ↓
상세 AlertDialog 표시
    ↓
BoardViewModel.loadSohHistory(post)
    ↓
GET /api/v1/community/{shared_report_id}/soh-history
    ↓
SOH percentage 리스트 수신
    ↓
sohHistoryCache 저장
    ↓
해당 post의 sohHistory 업데이트
    ↓
SOH 미니 그래프 표시
```

한 번 불러온 SOH 이력은 `sohHistoryCache`에 저장된다. 같은 게시글을 다시 열 때는 서버를 반복 호출하지 않고 캐시된 데이터를 사용한다. 이 방식은 불필요한 네트워크 요청을 줄이고 상세 보기 반응성을 높이는 역할을 한다.

### 7.5 디바이스 공유

대시보드 화면에는 현재 활성 보조배터리를 커뮤니티에 공유하는 기능이 연결되어 있다.

공유 흐름은 다음과 같다.

```text
사용자가 대시보드에서 공유 버튼 클릭
    ↓
DashboardViewModel.shareActiveDeviceToCommunity()
    ↓
현재 activeDevice 확인
    ↓
CommunityRepository.shareDevice(device.id)
    ↓
POST /api/v1/community/{device_id}/share
    ↓
공유 성공/실패 상태 UI 반영
```

공유 요청에는 `device_id`와 `is_public` 값이 포함된다. 기본값은 공개 상태이다.

### 7.6 공유 삭제

게시판에서 내가 올린 게시글은 현재 로그인 사용자명과 게시글의 `userName`을 비교해서 판단한다.

```text
currentUserName == post.userName
```

내 글이면 카드 우측에 삭제 아이콘을 보여준다. 사용자가 삭제를 누르면 확인 다이얼로그를 띄우고, 확인 시 다음 API를 호출한다.

```text
DELETE /api/v1/community/{shared_report_id}
```

삭제 성공 후에는 게시판을 다시 refresh하여 최신 목록을 불러온다.

## 8. 게시판 화면 설계 방식

게시판 화면은 `BoardScreen`이 담당한다. 화면은 다음 영역으로 구성된다.

```text
BoardScreen
 ├─ Header
 │   ├─ 제목
 │   ├─ 설명 문구
 │   └─ 공유 기록 / 현재 보기 요약 Pill
 ├─ SearchBar
 ├─ CategoryFilterBar
 ├─ OptionFilterBar
 ├─ Content Area
 │   ├─ Loading State
 │   ├─ Error State + Retry Button
 │   ├─ Empty State
 │   └─ LazyColumn Feed
 └─ Detail Dialog
```

### 8.1 Header

Header는 게시판의 목적을 설명한다. “SOH 경험 공유”라는 제목과 함께, 같은 폰과 보조배터리를 쓰는 사용자의 진단 기록과 SOH 변화를 비교할 수 있다는 설명을 제공한다.

또한 `공유 기록`, `현재 보기` 숫자를 표시한다.

- 공유 기록: 서버에서 받아온 전체 post 수
- 현재 보기: 검색/필터 적용 후 화면에 보이는 post 수

### 8.2 SearchBar

검색창은 Toss 스타일의 둥근 입력창 형태로 구현했다. 사용자가 검색어를 입력하면 `onSearchQueryChanged` 콜백을 통해 ViewModel의 `searchQuery`가 업데이트된다.

검색어가 있을 때는 우측에 clear 아이콘을 보여주고, 사용자가 누르면 검색어를 즉시 초기화한다.

### 8.3 CategoryFilterBar

카테고리 필터는 상위 필터이다.

현재 카테고리는 다음과 같다.

- 전체
- 폰 기종
- 제조사
- 용량

각 항목은 커스텀 `TossFilterChip`으로 구현되어 선택 상태에 따라 배경색, 텍스트 색상, 폰트 굵기가 달라진다.

### 8.4 OptionFilterBar

카테고리를 선택하면 해당 카테고리에 맞는 상세 옵션이 표시된다.

예를 들어 `폰 기종`을 선택하면 서버에서 받은 phone_models 리스트가 옵션으로 표시된다.

```text
폰 기종 선택
    ↓
SM-A530N, Galaxy S24 Ultra, iPhone 15 Pro ...
```

제조사 선택 시에는 manufacturers 리스트가 표시되고, 용량 선택 시에는 capacities 리스트가 `10000mAh` 형태로 표시된다.

전체 카테고리에서는 상세 옵션이 없기 때문에 OptionFilterBar가 표시되지 않는다.

### 8.5 Content Area

게시판 본문은 상태에 따라 다르게 렌더링된다.

초기 로딩 중이면 중앙에 `CircularProgressIndicator`를 표시한다.

이미 데이터가 있는 상태에서 필터 변경 등으로 추가 로딩이 발생하면 상단에 `LinearProgressIndicator`를 표시한다. 이를 통해 사용자는 기존 리스트를 보면서도 서버 요청이 진행 중임을 알 수 있다.

에러가 발생하면 경고 아이콘과 에러 메시지, 다시 시도 버튼을 포함한 카드형 에러 UI를 표시한다.

데이터가 비어 있으면 “선택한 조건에 맞는 공유 기록이 없습니다”라는 Empty State를 보여준다.

정상 데이터가 있으면 `LazyColumn`으로 카드 리스트를 렌더링한다.

## 9. 게시글 카드 설계

게시글 카드는 `PerformancePostCard`가 담당한다.

카드에는 다음 정보가 표시된다.

- 사용자명
- 내가 올린 글 여부
- 검증 아이콘
- 생성일자
- SOH 상태 배지
- 스마트폰 기종 태그
- 보조배터리 제조사/모델/용량 태그
- 코멘트 요약
- 공유 삭제 버튼

내가 올린 글인 경우에는 사용자명 옆에 `나` 배지를 표시한다. 또한 삭제 아이콘을 보여주어 사용자가 자신이 공유한 진단 결과를 취소할 수 있도록 했다.

카드는 클릭 가능하며, 클릭하면 상세 다이얼로그가 열린다.

## 10. 게시글 상세 다이얼로그 설계

게시글을 클릭하면 `AlertDialog` 기반 상세 화면이 열린다.

상세 화면에는 카드보다 더 많은 정보가 표시된다.

- 사용자명
- 생성일자
- SOH 상태 배지
- 스마트폰 기종
- 보조배터리 정보
- SOH 변화 그래프
- SOH / 예상 완충 / 누적 사용 지표
- 사용자 후기

상세 화면은 세로 스크롤이 가능하도록 구성되어, 작은 화면에서도 모든 정보를 확인할 수 있다.

## 11. SOH 시각화 작동 방식

SOH는 단순 숫자로만 보여주면 사용자가 체감하기 어렵다. 그래서 앱에서는 상태 배지와 미니 그래프를 함께 제공한다.

SOH 상태는 다음 기준으로 분류한다.

- `미분석`: SOH 값이 null
- `좋음`: SOH 90 이상
- `보통`: SOH 80 이상 90 미만
- `주의`: SOH 80 미만

상태별로 색상을 다르게 적용한다.

- 좋음: 초록색
- 보통: 노란색 계열
- 주의: 빨간색 계열
- 미분석: 회색 계열

SOH 이력 데이터가 2개 이상 있으면 Canvas를 사용해 미니 선 그래프를 그린다. 데이터가 없거나 1개뿐이면 그래프 대신 안내 문구를 표시한다.

이 방식은 서버 분석 전, 분석 후, 누적 이력 존재 여부에 모두 대응할 수 있는 구조이다.

## 12. 화면 간 이동 흐름

앱의 주요 화면 이동은 `BatteryApp`에서 Navigation Compose로 관리한다.

기본 화면 흐름은 다음과 같다.

```text
Splash
    ↓ 로그인 상태 확인
Login / Signup
    ↓ 인증 성공
Home
    ↓ 배터리 선택
Dashboard
    ↓ 게시판 탭
Board
```

Home 화면에서는 등록된 보조배터리 목록을 보여주고, 사용자가 배터리를 선택하면 Dashboard로 이동한다.

Dashboard 화면에서는 현재 배터리 상태와 진단 시작/종료, 커뮤니티 공유 기능을 제공한다.

Board 화면에서는 공유된 진단 결과를 목록과 필터 UI로 보여준다.

뒤로가기 흐름도 개선했다. 단순히 `popBackStack()`만 호출하면 특정 화면에서 뒤로가기 대상이 없을 때 빈 화면처럼 보일 수 있기 때문에, 실패 시 Home으로 이동하는 fallback을 추가했다.

## 13. Dashboard 화면 작동 방식

Dashboard는 사용자가 등록한 보조배터리 하나를 기준으로 진단 상태를 보여주는 화면이다.

주요 기능은 다음과 같다.

- 현재 선택된 보조배터리 정보 표시
- 스마트폰 배터리 상태 표시
- 충전 중 여부 감지
- 진단 시작/종료 버튼 제공
- 백그라운드 모니터링 서비스 시작
- 진단 결과 커뮤니티 공유

DashboardViewModel은 현재 디바이스를 `PreferenceManager`에 activeDevice로 저장한다. 서비스는 이 activeDevice 정보를 기준으로 어떤 보조배터리에 대한 진단인지 판단한다.

또한 Dashboard에서 커뮤니티 공유 버튼을 누르면 현재 activeDevice의 id를 사용해 공유 API를 호출한다.

## 14. 오류 처리와 사용자 피드백

앱은 서버 API 호출 실패, 네트워크 연결 실패, 데이터 없음, SOH 미분석 상태를 각각 분리해서 처리한다.

대표적인 오류 처리 방식은 다음과 같다.

- API 실패: errorMessage를 BoardUiState에 저장
- UI: 에러 카드와 다시 시도 버튼 표시
- ConnectException: 서버 또는 네트워크 연결 실패로 로그 확인 가능
- SOH null: 미분석 상태로 안전하게 표시
- 필터 결과 없음: Empty State 표시
- 공유 삭제 전: 확인 다이얼로그 표시

이 방식은 앱이 실패 상황에서도 강제 종료되지 않고, 사용자에게 현재 상태를 이해 가능한 형태로 보여주도록 하기 위한 설계이다.

## 15. 발표에서 강조하면 좋은 포인트

안드로이드 파트에서 가장 강조할 만한 내용은 다음 세 가지이다.

첫 번째는 스마트폰을 보조배터리 진단 센서로 활용했다는 점이다. 보조배터리에 별도 하드웨어를 추가하지 않고, Android BatteryManager API를 통해 충전 중 발생하는 데이터를 수집했다.

두 번째는 백그라운드 진단 안정성이다. Android OS의 백그라운드 제한을 고려해 Foreground Service, WakeLock, WorkManager, BootReceiver, onTaskRemoved를 조합했다. 이는 단순 UI 앱이 아니라 실제 장시간 수집이 필요한 IoT 클라이언트에 가까운 구조이다.

세 번째는 서버 API와 커뮤니티 기능 연동이다. Swagger 문서를 기준으로 DTO, ApiService, Repository, ViewModel, Compose UI까지 연결했고, 서버의 null 응답이나 네트워크 실패에도 안전하게 동작하도록 처리했다.

## 16. 발표용 핵심 문장

아래 문장은 발표 마무리나 포트폴리오 설명에 그대로 사용할 수 있다.

> 저희 안드로이드 파트는 단순히 서버 데이터를 보여주는 앱이 아니라, 스마트폰을 보조배터리 진단 센서로 활용하는 클라이언트 게이트웨이를 구현했습니다. BatteryManager를 통해 충전 중 전압, 전류, 온도, SOC 데이터를 수집하고, 이를 세션 단위로 서버에 전송해 AI 기반 SOH 분석이 가능하도록 했습니다.

> 또한 Android OS의 백그라운드 제한을 고려해 Foreground Service, WakeLock, WorkManager, BootReceiver를 조합하여 장시간 진단 안정성을 높였습니다. 네트워크 실패 상황에서는 MQTT와 HTTP fallback 구조를 통해 전송 안정성을 확보했습니다.

> 커뮤니티 기능에서는 Swagger 기반 Community API를 분석해 DTO, Repository, ViewModel, Compose UI까지 연결했습니다. 사용자는 자신의 보조배터리 진단 결과를 공유하고, 다른 사용자들의 SOH 상태를 폰 기종, 제조사, 용량 기준으로 비교할 수 있습니다.

> 결과적으로 Android 앱은 보조배터리와 AI 서버 사이에서 데이터를 수집, 전송, 시각화하고 사용자 경험 공유까지 담당하는 핵심 클라이언트 플랫폼 역할을 수행했습니다.

## 17. 발표 시 주의할 표현

다음 표현은 실제 구현보다 과장될 수 있으므로 피하는 것이 좋다.

- “데이터 유실률 0%”
- “24시간 무조건 실행”
- “OS 강제 종료 원천 차단”
- “Hilt 기반 DI”
- “Paging 기반 무한 스크롤”
- “완전 Event-Driven 수집”
- “10분 단위 압축 전송 보장”

대신 다음 표현을 사용하는 것이 안전하다.

- “데이터 유실을 최소화하는 구조”
- “백그라운드 진단 유지 가능성을 높인 구조”
- “Foreground Service 기반 장시간 진단”
- “Application-level dependency provider”
- “LazyColumn 기반 피드 렌더링”
- “BatteryManager와 Service 기반 수집”
- “주기적/배치형 전송 구조”
