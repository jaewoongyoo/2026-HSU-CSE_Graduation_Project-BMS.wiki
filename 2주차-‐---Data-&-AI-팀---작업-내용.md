# 배터리 화재 예측 AI 모델링: 데이터 파이프라인 상세 가이드
NASA 배터리 시계열 데이터를 AI 학습이 가능한 상태로 가공하는 전체 과정을 기록
## 1. 활용 데이터
https://www.kaggle.com/datasets/patrickfleith/nasa-battery-dataset

* **파일 구조**
<img width="332" height="138" alt="스크린샷 2026-03-16 오후 4 07 07" src="https://github.com/user-attachments/assets/a0cc5aaf-0c4a-43eb-86fc-07322b043d08" />     
     
* **metadata 데이터 구조**
<img width="500" height="300" alt="스크린샷 2026-03-16 오후 4 07 22" src="https://github.com/user-attachments/assets/a0356e73-a455-4d44-9c9c-97977b25f10e" />

## 2. 데이터 병합 및 인터페이스 통일    
### 2-1) 실행 목적
여러 개로 흩어진 CSV 파일을 하나로 합치고, 컬럼명을 우리 프로젝트 규격으로 변경
### 2-2) 코드
```python
import pandas as pd
import os

# 1. 기본 경로 설정
base_path = '/content/drive/MyDrive/BMS_Project/BMS_Project'
meta_path = os.path.join(base_path, 'metadata.csv')
data_folder_path = os.path.join(base_path, 'data')

# 2. 메타데이터 로드 및 필터링
meta_df = pd.read_csv(meta_path)
b0005_charge_meta = meta_df[(meta_df['battery_id'] == 'B0005') & (meta_df['type'] == 'charge')]
print(f"✅ 메타데이터 상 B0005 충전 사이클 개수: {len(b0005_charge_meta)}개")

charge_files = b0005_charge_meta['filename'].tolist()

# 3. 누락된 파일을 건너뛰는 안전한 병합 로직
df_list = []
missing_files = [] 

for file_name in charge_files:
    file_path = os.path.join(data_folder_path, file_name)
    
    # 파일이 실제로 존재하는지 확인
    if os.path.exists(file_path):
        temp_df = pd.read_csv(file_path)
        temp_df['source_file'] = file_name 
        df_list.append(temp_df)
    else:
        missing_files.append(file_name)

# 4. 결과 출력 및 병합
if missing_files:
    print(f"⚠️ 경고: {len(missing_files)}개의 파일이 드라이브에 없어 건너뛰었습니다.")
    print(f"   (예시: {missing_files[:3]} 등)") 

if len(df_list) > 0:
    charge_df = pd.concat(df_list, ignore_index=True)

    # 5. MQTT 통신 규약에 맞춘 컬럼명 리네이밍
    rename_map = {
        'Voltage_measured': 'v_meas',
        'Current_measured': 'i_meas',
        'Temperature_measured': 't_surf',
        'Time': 'timestamp'
    }
    charge_df.rename(columns=rename_map, inplace=True)

    # 핵심 컬럼만 추출
    core_features = ['source_file', 'timestamp', 'v_meas', 'i_meas', 't_surf']
    charge_df = charge_df[core_features]

    print(f"\n✅ 실제 병합 완료: 총 {len(df_list)}개 파일, {len(charge_df)} 행")
    print(charge_df.head())
else:
    print("\n❌ 에러: 합칠 수 있는 CSV 파일이 하나도 없습니다. data 폴더 위치를 확인해주세요.")
```
 
### 2-3) 실행 결과
<img width="542" height="163" alt="스크린샷 2026-03-16 오후 4 12 21" src="https://github.com/user-attachments/assets/920818d8-da63-4395-aed1-ef34ff440bb7" />



    
## 3.물리적 변화율(Derivative) 피처 생성
### 3-1) 실행 목적
**초당 전압 변화율(dv_dt)과 온도 변화율(dt_dt)** 파생 변수를 만들기 위함
### 3-2) 코드
```python
import numpy as np

# 1. 파일(사이클) 단위로 그룹화하여 변화량(diff) 계산
# 주의: 전체 데이터를 그냥 diff() 해버리면, 1번 파일 끝에서 2번 파일 처음으로 넘어갈 때 
# 시간이 거꾸로 흐르는 등 엄청난 에러값이 생김. 반드시 파일별로 묶어서(groupby) 계산해야 함
charge_df['dt_sec'] = charge_df.groupby('source_file')['timestamp'].diff()
charge_df['dv_meas'] = charge_df.groupby('source_file')['v_meas'].diff()
charge_df['dt_surf'] = charge_df.groupby('source_file')['t_surf'].diff()

# 2. 초당 변화율(Rate of Change) 계산: dV/dt, dT/dt
# 간혹 시간이 중복 기록되어 분모(dt_sec)가 0이 되는 경우 에러(Inf)가 나는 것을 방지함
charge_df['dt_sec'] = charge_df['dt_sec'].replace(0, np.nan) 

charge_df['dv_dt'] = charge_df['dv_meas'] / charge_df['dt_sec']
charge_df['dt_dt'] = charge_df['dt_surf'] / charge_df['dt_sec']

# 3. 빈칸(NaN) 및 불필요한 임시 컬럼 정리
# 맨 첫 줄은 '이전 데이터'가 없기 때문에 NaN(결측치)이 뜸. 이를 0으로 채워줌
charge_df.fillna(0, inplace=True)

# 계산이 끝난 후 임시 계산용 컬럼들은 표에서 삭제
charge_df.drop(columns=['dt_sec', 'dv_meas', 'dt_surf'], inplace=True)

print("✅ 초당 변화율 파생 피처(dv_dt, dt_dt) 추가 완료!")
# 새로 추가된 컬럼들만 확인
print(charge_df[['source_file', 'timestamp', 'v_meas', 'dv_dt', 't_surf', 'dt_dt']].head())
```
 
### 3-3) 실행 결과
<img width="472" height="104" alt="스크린샷 2026-03-16 오후 4 17 05" src="https://github.com/user-attachments/assets/6927702f-67a2-4334-bd50-fdf58e877285" />


## 4. 지수 함수 기반 가짜 화재 데이터 합성
### 4-1) 실행 목적
정상 데이터만이 아닌 위험 데이터를 같이 학습하기 위함
### 4-2) 작동 원리
* **지수 함수 적용** : 배터리 열폭주는 1도,2도 일정하게 오르는 것이 아닌 기하급수적으로 치솟기 때문에 적용     
* **골든타임 설정** : 충전이 시작되자마자 불이 나는 것이 아닌 전체 데이터의 후반부 70%가 지난 시점부터 이상 데이터 주입    
* **지수 함수 폭증** `np.exp(x_values)`를 사용해 온도 조작
  * 정상 온도 : 25~30도에서 유지
  * 합성 온도 : `exp`함수가 더해지면서 30도 -> 40도 -> 60도 -> 80도로 급증 

### 4-3) 코드

```python
import numpy as np
import matplotlib.pyplot as plt

# 1. 원본 데이터 보호를 위해 복사본 생성 및 정답지(Label) 초기화
syn_df = charge_df.copy()
syn_df['is_danger'] = 0  # 0: 정상, 1: 열폭주 위험

# 2. 전체 사이클(파일) 중 절반(50%)만 무작위로 골라 '화재 사이클'로 조작
unique_files = syn_df['source_file'].unique()
np.random.seed(42) # 매번 똑같은 파일이 선택되도록 시드 고정
anomaly_files = np.random.choice(unique_files, size=int(len(unique_files) * 0.5), replace=False)

# 3. 선택된 사이클에 지수 함수(e^x) 기반 가짜 열폭주 주입
for file in anomaly_files:
    # 해당 파일의 데이터 인덱스(행 번호) 추출
    idx = syn_df[syn_df['source_file'] == file].index
    
    # 충전 후반부 (전체 시간의 70%가 지난 시점)부터 불이 난다고 가정
    start_anomaly_idx = int(len(idx) * 0.7)
    anomaly_range = idx[start_anomaly_idx:]
    
    # 지수 함수(e^x)를 그리기 위해 0부터 4까지 서서히 증가하는 x값 배열 생성
    # x가 4일 때 e^4는 약 54도가 되므로, 기존 온도(약 30도) + 54도 = 80도 이상 폭증하게 됨
    x_values = np.linspace(0, 4, len(anomaly_range)) 
    temperature_spike = np.exp(x_values) - 1 
    
    # 기존 온도(t_surf)에 폭증하는 온도(temperature_spike) 덮어쓰기
    syn_df.loc[anomaly_range, 't_surf'] += temperature_spike
    
    # AI가 정답을 알 수 있도록 위험 구간 라벨링 (1: 위험)
    syn_df.loc[anomaly_range, 'is_danger'] = 1 

# 4. 온도가 조작되었으므로, 온도 변화율(dt_dt) 다시 계산
syn_df['dt_sec'] = syn_df.groupby('source_file')['timestamp'].diff().replace(0, np.nan)
syn_df['dt_dt'] = syn_df.groupby('source_file')['t_surf'].diff() / syn_df['dt_sec']
syn_df.fillna(0, inplace=True)
syn_df.drop(columns=['dt_sec'], inplace=True)

print("✅ 가짜 열폭주(Synthetic Anomaly) 데이터 합성 및 라벨링 완료!")

# -------------------------------------------------------------------
# 5. 정상 사이클과 조작된 사이클 비교 시각화 (EDA)
# -------------------------------------------------------------------
normal_file = [f for f in unique_files if f not in anomaly_files][0]
anomaly_file = anomaly_files[0]

norm_data = syn_df[syn_df['source_file'] == normal_file]
anom_data = syn_df[syn_df['source_file'] == anomaly_file]

plt.figure(figsize=(10, 5))
# 정상 배터리 온도 (파란색)
plt.plot(norm_data['timestamp'], norm_data['t_surf'], label='Normal (Baseline)', color='blue', linewidth=2)
# 열폭주 합성 배터리 온도 (빨간색)
plt.plot(anom_data['timestamp'], anom_data['t_surf'], label='Thermal Runaway (Synthetic)', color='red', linewidth=2)

# 언제부터 조작이 시작되었는지 회색 점선으로 표시
trigger_time = anom_data.iloc[int(len(anom_data)*0.7)]['timestamp']
plt.axvline(x=trigger_time, color='gray', linestyle='--', label='Anomaly Trigger Point')

plt.title('Battery Temperature: Normal vs Thermal Runaway (Synthetic)')
plt.xlabel('Time (seconds)')
plt.ylabel('Temperature (°C)')
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```

4-4) 실행 결과
<img width="812" height="392" alt="스크린샷 2026-03-16 오후 4 31 08" src="https://github.com/user-attachments/assets/b0986044-7406-4c98-a1c0-e1cb54fc54e7" />


## 5. 데이터 정규화 및 윈도잉
### 5-1) 실헹 목적
초당 전압과 초당 표면 온도 중 둘 중 하난 정상 범위 다른 하나가 이상 범위일 때 정상 범위를 보고 넘어가는 경우를 방지하기 위함
### 5-2) 작동 원리
모든 데이터의 범위를 0~1 사이로 압축하거나, 평균 0으로 맞춤         
`MinMaxScaler`로 선형 변환을 수행하고, 슬라이딩 윈도우 기법으로 10개의 행을 하나의 학습 단위($X$)로 묶음

###  5-3) 코드

```python

from sklearn.preprocessing import MinMaxScaler
import numpy as np

# --- 정규화 및 윈도잉 작업 ---

# 1. 정규화 대상 컬럼 (피처)
features = ['v_meas', 'i_meas', 't_surf', 'dv_dt', 'dt_dt']
scaler = MinMaxScaler()

# 2. 정규화 수행
norm_df = syn_df.copy()
norm_df[features] = scaler.fit_transform(syn_df[features])

# 3. 시계열 윈도잉 함수 정의
def create_sequences(data, seq_length):
    xs = []
    ys = []
    for file in data['source_file'].unique():
        file_data = data[data['source_file'] == file]
        x_data = file_data[features].values
        y_data = file_data['is_danger'].values
        
        for i in range(len(x_data) - seq_length):
            # 10개 행(10초)을 묶어서 x로, 그 다음 1개 행의 정답을 y로
            xs.append(x_data[i:(i + seq_length)])
            ys.append(y_data[i + seq_length])
    return np.array(xs), np.array(ys)

# 4. 드디어 X와 y를 생성 (이 부분이 실행되어야 에러가 안 납니다!)
SEQ_LENGTH = 10 
X, y = create_sequences(norm_df, SEQ_LENGTH)

print(f"✅ X와 y가 생성되었습니다! 형태: {X.shape}, {y.shape}")
```
### 4-4) 실행 결과
<img width="367" height="24" alt="스크린샷 2026-03-16 오후 4 42 30" src="https://github.com/user-attachments/assets/9c83d7f2-5e89-46d5-ba41-8dd33ffacf29" />


## 5.Pythorch 데이터 로더 
### 5-1) 실행 목적
학습용/테스트용 데이터를 나누고 `train_test_split`으로 8:2 비율로 분할한 뒤, `Numpy` 배열을 `PyTorch Tensor`로 변환하여 DataLoader에 담아 자동으로 배치를 생성
### 5-2) 코드
```python
import torch
from torch.utils.data import DataLoader, TensorDataset
from sklearn.model_selection import train_test_split

# 1. 데이터를 학습용(80%)과 테스트용(20%)으로 분리
# stratify=y 옵션은 학습용과 테스트용에 위험(1) 데이터 비율을 똑같이 맞춰줍니다.
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)

# 2. Numpy 배열을 PyTorch 전용 자료형인 'Tensor'로 변환
X_train_t = torch.tensor(X_train, dtype=torch.float32)
y_train_t = torch.tensor(y_train, dtype=torch.float32).view(-1, 1) # [배치, 1] 형태로 모양 변경

X_test_t = torch.tensor(X_test, dtype=torch.float32)
y_test_t = torch.tensor(y_test, dtype=torch.float32).view(-1, 1)

# 3. DataLoader 세팅 (데이터를 64개씩 묶어서 AI에게 전달)
BATCH_SIZE = 64

train_loader = DataLoader(TensorDataset(X_train_t, y_train_t), batch_size=BATCH_SIZE, shuffle=True)
test_loader = DataLoader(TensorDataset(X_test_t, y_test_t), batch_size=BATCH_SIZE, shuffle=False)

print("✅ Step 2 & 3 완료!")
print(f"훈련용 배치 개수: {len(train_loader)}")
print(f"테스트용 배치 개수: {len(test_loader)}")
print(f"입력 데이터 한 뭉치의 크기: {X_train_t[0].shape} (10초, 5개 센서값)")
```

### 5-3) 실행 결과  
<img width="401" height="45" alt="스크린샷 2026-03-16 오후 4 45 59" src="https://github.com/user-attachments/assets/42f6cbe2-8c9b-40d3-9989-ae24c6f1facc" />




## 6.LSTM 모델 설계
### 6-1) 실행 목적
시계열 데이터를 처리하기 위한 RNN 계열 모델 LSTM 의 구조를 설계하고 나중에 학습할 수 있도록 모델 객체를 만듦
### 6-2) 코드
```python
import torch.nn as nn

# 1. LSTM 모델 정의
# 배터리 센서값은 단일 시점의 절대값보다 일정 구간 동안의 흐름이 위험 징후를 더 잘 보여주기에 LSTM 사용
class BatteryAnomalyClassifier(nn.Module):
    def __init__(self, input_dim, hidden_dim, num_layers):
        super(BatteryAnomalyClassifier, self).__init__()
        self.hidden_dim = hidden_dim
        self.num_layers = num_layers
        
        # num_layer 를 통해 단순한 값 변화가 아닌 복합적인 시간 패턴까지 학습할 수 있도록 구성
        self.lstm = nn.LSTM(input_dim, hidden_dim, num_layers, batch_first=True)
        
        # Fully Connected 레이어
        # 마지막 타임스텝의 hidden_dim 을 받아 최종 예측값 1개로 변환
        self.fc = nn.Linear(hidden_dim, 1)

        # Linear(선형층)
        # sigmoid 를 적용해서 최종 출력은 0 ~ 1 사이 값으로 해석하도록 함. (1에 가까울수록 이상현상)
        self.sigmoid = nn.Sigmoid()

    def forward(self, x):
        # 각 시퀀스를 독립적으로 학습하기 위해 hidden state와 cell state 를 0으로 초기화
        h0 = torch.zeros(self.num_layers, x.size(0), self.hidden_dim).to(x.device)
        c0 = torch.zeros(self.num_layers, x.size(0), self.hidden_dim).to(x.device)
        
        # 입력 데이터를 LSTM 에 통과시켜 타임스텝의 출력 벡터를 얻는다.
        out, _ = self.lstm(x, (h0, c0))
        
        # 마지막 타임스텝의 결과만 최종 분류에 사용
        out = self.fc(out[:, -1, :])

        # 위험한 상태일 가능성을 다시한번 확률로 변환
        return self.sigmoid(out)

# 하이퍼파라미터 설정
INPUT_DIM = 5    # v_meas, i_meas, t_surf, dv_dt, dt_dt
HIDDEN_DIM = 64 
NUM_LAYERS = 2 
DEVICE = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

model = BatteryAnomalyClassifier(INPUT_DIM, HIDDEN_DIM, NUM_LAYERS).to(DEVICE)
print(model)
```
### 6-3) 실행 결과
<img width="867" height="91" alt="image" src="https://github.com/user-attachments/assets/3a2c115d-27fb-4691-beac-694bd35d00f5" />




## 7.LSTM 모델 학습
### 7-1) 실행 목적
전처리 및 시퀀스화 과정을 거쳐 DataLoader 형태로 구성된 배터리 시계열 데이터를 LSTM 모델에 반복적으로 입력하고, 예측값과 실제 라벨의 오차를 기준으로 가중치를 갱신함으로써 위험 패턴을 학습시키기 위함
### 7-2) 코드
```python
import torch.optim as optim

# 손실 함수
# 예측과 정답이 같을수록 loss 가 작아짐
criterion = nn.BCELoss()

# 최적화 도구 설정
# loss 가 줄어들수록 모델의 가중치를 어떻게 바꿀지 결정
# lr(학습률)은 한번 수정할 때 얼마나 크게 바꿀지를 정하는 값
optimizer = optim.Adam(model.parameters(), lr=0.001)

# 학습 루프
NUM_EPOCHS = 5

print(f"Using device: {DEVICE}")

# 2. LSTM 모델 학습
for epoch in range(NUM_EPOCHS):
    model.train()
    total_loss = 0
    
    # 앞서 DataLoader 에서 설정한대로 한번에 batch size 개수 만큼 train_loader 에서 꺼내줌 
    for batch_X, batch_y in train_loader:
        batch_X, batch_y = batch_X.to(DEVICE), batch_y.to(DEVICE)
        
        # 예측 및 오차 계산
        # 위에서 정의했던 forward() 실행
        outputs = model(batch_X)
        loss = criterion(outputs, batch_y)
        
        # 가중치 업데이트
        # PyTorch 는 gradient 가 자동으로 누적되기 때문에 새 batch 학습 전 0으로 리셋
        optimizer.zero_grad()

        #어느 가중치를 어느 방향으로 수정해야 loss 가 줄어드는지 계산
        loss.backward()

        # 계산한대로 실제 가중치 수정
        optimizer.step()
        
        total_loss += loss.item()
    
    print(f"Epoch [{epoch+1}/{NUM_EPOCHS}], Avg Loss: {total_loss/len(train_loader):.4f}")

print("\n✅ PyTorch LSTM 모델 학습 완료!")
```
### 7-3) 실행 결과
<img width="896" height="144" alt="image" src="https://github.com/user-attachments/assets/097c9e55-890c-4917-8890-a0f063b167a6" />




## 8.모델 성능 평가
### 8-1) 실행 목적
train_loader 의 배치들을 통해 학습된 LSTM 모델이 제대로 학습했는지 train_loader 의 배치들을 주입해보며 정확도를 평가하기 위함
### 8-2) 코드
```python
# 3. 모델 성능 평가
model.eval()
correct = 0
total = 0

with torch.no_grad():
    # 마찬가지로 한번에 test_loader 에서 batch size 개수 만큼 꺼내줌
    # 다만 이번엔 test_loader 안에 있는 모든 배치를 끝까지 순회함 
    for batch_X, batch_y in test_loader:
        batch_X, batch_y = batch_X.to(DEVICE), batch_y.to(DEVICE)
        outputs = model(batch_X)
        
        # 0.5보다 크면 위험(1)으로 분류
        predicted = (outputs > 0.5).float()

        # 사용된 배치 총 개수 더함
        total += batch_y.size(0)

        # 한번의 배치 중에 맞춘 개수 만큼 더함
        correct += (predicted == batch_y).sum().item()

# 맞춘 개수 / 전체 개수 로 정확도 구함
print(f"✅ 테스트 데이터 정확도(Accuracy): {100 * correct / total:.2f}%")
```
### 8-3) 실행 결과
<img width="581" height="22" alt="image" src="https://github.com/user-attachments/assets/37568a60-6af1-4f75-be91-6765721e0877" />

