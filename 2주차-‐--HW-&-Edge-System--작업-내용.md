# ⚙ 2주차 ‐  HW & Edge System  작업 내용

## 1. 회로 구성

> 1차 구성

- INA219 전압/전류 센서 모듈 (1개)
- 10kΩ NTC 서미스터
- Logic Level N-Channel MOSFET 모듈 (예: IRLZ44N 모듈, 1개)
- 5V 폴리이미드 면상 발열체 (Polyimide Heating Film, 1개)
- ESP32 NodeMCU 개발보드 (1개)
- TP4056 리튬 배터리 충전 모듈 (1개)
- 18650 리튬이온 배터리 (1알) 및 1구 배터리 홀더
- 독립된 5V 외부 전원 (어댑터 또는 고출력 보조배터리)
- 만능기판(Perfboard) 및 납땜 도구
- 기타: 택트 스위치(수동 리셋/테스트용), 상태 표시용 3색 LED.

위의 센서들을 수정하고 단점을 보안하여 새롭게 구성

>2차 구성 (이미지 클릭하여 제품 확인)
- ESP32 DeviktC V4

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/a331b8d1-f765-4814-a3cc-7a9500dc6e5d" />](https://www.coupang.com/vp/products/8757170787?vendorItemId=92529413015&sourceType=CART)


- INA219 

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/201bc420-ec99-4043-81de-b6429966a251" />](https://www.coupang.com/vp/products/8331022279?vendorItemId=93837846869&sourceType=CART)

- 10K NTC 

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/5d67c88f-32e7-48dd-9136-5ce43cb38cdd" />](https://www.coupang.com/vp/products/8529579526?vendorItemId=87234288487&sourceType=CART)


- 10K 1% 저항 

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/aeb22e47-92cf-4816-bd08-2d416a9577ae" />](https://www.coupang.com/vp/products/8551373435?vendorItemId=91619953603&sourceType=CART)


- TP4056 보호형 모듈

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/ee64391a-1bd3-421c-bded-ab7fd8098f7e" />](https://www.coupang.com/vp/products/8331023530?vendorItemId=91646246966&sourceType=CART)

- 18650 배터리 + 홀더

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/c12ed172-4e72-46c8-b264-c8784e1ef462" />](https://www.coupang.com/vp/products/5455514265?vendorItemId=94575642606&sourceType=CART)

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/2de2fa68-e194-4979-ba4f-ba3249e12b35" />](https://www.coupang.com/vp/products/8417014231?vendorItemId=91357028386&sourceType=CART)


- DFR0457 MOSFET 모듈

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/1eaeadd3-40c4-4d5a-86d5-e5b1ee29b318" />](https://www.coupang.com/vp/products/4871983006?vendorItemId=75795378370&sourceType=CART)


- 발열 패드, 외부 5V 전원

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/ac04d947-3bf8-499f-b15b-7c67c4faf881" />](https://www.coupang.com/vp/products/2278923797?vendorItemId=73891627254&sourceType=CART)


- 퓨즈 및 퓨즈 홀더

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/d26f3462-9ee8-4b87-9022-8695b46f13d2" />](https://www.coupang.com/vp/products/9268075150?vendorItemId=94351056241&sourceType=CART)

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/7221a74c-90f8-48a6-b148-4c5e4210de58" />](https://www.coupang.com/vp/products/8558111157?vendorItemId=81237108523&sourceType=CART)


- 3색 LED

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/b903c0d7-75e1-48a3-9f7e-ca4ac03e2651" />](https://www.coupang.com/vp/products/180291512?vendorItemId=92158933656&sourceType=CART)


- 택트 스위치

[<img width="120" height="120" alt="image" src="https://github.com/user-attachments/assets/35039dfd-8dd1-4903-9a0f-16fa5c7ca668" />](https://www.coupang.com/vp/products/9313965070?vendorItemId=94564138513&sourceType=CART)



---

## 2. 배치

### 측정부
- INA219 : 배터리 전류/전압 측정
- 10K NTC : 배터리 셀 표면 중앙 온도 측정

### 제어부
- ESP32 
- 3색 LED
- 택트 스위치
- 퓨즈 (최후 하드웨어 보호 및 제어)

### 전력부
- TP4056 : 배터리 충전
- DFR0457 : TP4056 입력 5V 차단 (배터리 충전 차단)
- 히터 



