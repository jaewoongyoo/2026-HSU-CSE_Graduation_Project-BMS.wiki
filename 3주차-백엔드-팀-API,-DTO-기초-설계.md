# 백엔드 URL 1차 필수 목록 (AI #6 데이터명세서 참고)


---


## 데이터 명세서 참고 예시 Schemas 리스트


### ``schmeas/session.py``

1.  ``class SessionStartRequest(BaseModel):``
 
- ``user_id`` : 사용자 식별자
- ``device_model`` : 스마트폰 기종
- ``android_api_level`` : 안드로이드 API 레벨
- ``powerbank_id`` : 등록된 보조배터리 ID
- ``cable_id`` : 등록된 케이블 ID
- ``session_start_ts`` : 세션 시작 시간

2.  ``class SessionStartResponse(BaseModel):``

- ``session_id`` :  raw 업로드 시 ``seesion_id`` 값을 알아야함
- ``status`` :  현재 상태 값 

3. ``class SessionFinishRequest(BaseModel):``

- ``session_end_ts`` : 세션 종료 시간이 필요함에 따라 하나만 추가

4. ``class SessionFinishResponse(BaseModel):``

- 세션 종료 후 응답 형식

### ``schemas/raw.py``

1. ``class DeviceInfo(BaseModel):``

- 기기 관련 정보를 묶어둔 하위 객체

2.  ``class RawDataPoint(BaseModel):``

- raw 시계열 데이터 한 점을 의미

- ``timestamp`` : 샘플 시각
- ``battery_level`` : 배터리 잔량
- ``battery_status`` : charging / discharging 등
- ``plug_type`` : USB / AC / wireless
- ``voltage`` : 전압
- ``current_now`` : 현재 전류
- ``temperature`` : 온도
- ``screen_state`` : 화면 on/off
- ``charge_counter`` : 누적 충전량
- ``energy_counter`` : 누적 에너지량

3.  ``class RawUploadRequest(BaseModel):``

- raw 업로드 API 전체 요청 body

4. ``class EventItem(BaseModel):``

- 이벤트 로그 1개를 의미

5. ``class EventUploadRequest(BaseModel):``

- 이벤트 업로드 요청 전체 body


###  ``schemas/summary.py``

- 세션 요약 결과를 반환하는 응답 모델
- raw는 너무 길고 복잡함 / 앱이나 AI 가 매번 raw 전체를 조회하는건 비효율적 -> 요약하여 보내줌

###  ``schemas/result.py``

- 최종 판정 결과를 내려주는 응답 모델

---

## API 리스트

### ``api/v1/session.py``

1. 
``
@router.post("/start", response_model=SessionStartResponse)
def start_session(request: SessionStartRequest):
``

- 요청 body를 SessionStartRequest 형식으로 받음
- FastAPI가 자동으로 JSON을 파싱해줌
- 추후 UUID 생성, DB 저장, 상태값 기록 로직 들어가야

2. ``@router.post("/{session_id}/finish", response_model=SessionFinishResponse)``

 - 세선 종료 API

### ``api/v1/upload.py``

- 수집 데이터 업로드 전용 API


###  ``api/v1/result.py``

- 분석 결과 조회 API

1. ``@router.get("/{session_id}/summary", response_model=SessionSummaryResponse)``

- 세션 요약 데이터 조회

2. ``@router.get("/{session_id}/result", response_model=SessionResultResponse)``

- 최종 상태 판정 결과 조회



