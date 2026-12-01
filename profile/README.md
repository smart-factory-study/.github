# 설비 예지정비 + Vision 품질검사 스마트 팩토리

> 고장을 미리 알고, 불량을 찾고, 위험하면 스스로 멈추는 공장
> **Smart Factory AI 프로젝트** (팀장 이수현 · 유현하 · 임현 · 박성민 · 심정화)

<p align="center">
  <img src="images/vision-demo-poster.jpg" width="900" alt="왼쪽 가상 공장, 오른쪽 관제 화면에서 이물질 불량이 검출된 모습">
  <br><sub>왼쪽: 가상 DRAM 패키징 라인 · 오른쪽: 통합 관제 화면 (<a href="images/vision-demo.mp4">시연 영상 22초</a>)</sub>
</p>

---

## 1. 프로젝트 소개

### 문제

베어링이 마모되면 **진동 증가 → 정밀도 저하 → 제품 불량**으로 이어집니다. 그런데 현장에서는 설비 데이터와 품질 데이터를 **따로** 보기 때문에, 불량이 한참 쌓인 **뒤에야** 원인을 찾고 라인을 멈춥니다.

### 목표

세 사람의 질문에 한 시스템으로 답합니다.

| 사용자 | 질문 | 이 프로젝트의 답 |
|---|---|---|
| 설비 엔지니어 | "언제 정비할까?" | 진동 기반 **설비 건강 점수(Health Index)** |
| 품질 담당자 | "어디가 불량일까?" | **AI 불량 검출 + 판단 근거(Grad-CAM)** |
| 라인 운영자 | "언제 멈출까?" | 위험 단계에서 **자동 정지(Interlock)** |

### 시스템 구성

네 개의 모듈이 **MQTT 메시지 계약**으로만 연결되어 하나의 흐름으로 동작합니다. 모듈 하나를 바꿔도 나머지는 그대로입니다.

<p align="center">
  <img src="images/architecture.png" width="900" alt="시스템 구성도: Factory Simulator가 MQTT Broker와 Image Storage로 데이터를 보내고, Predictive Maintenance와 Vision Inspection이 판정해 Factory Operations가 관제·정지 명령을 내림">
</p>

| 흐름 | 내용 |
|---|---|
| Simulator → MQTT | 진동 3축(10 kHz)과 라인 상태 발행, 정지 명령 수신 |
| Simulator → Image Storage → Vision | 검사 카메라 제품 이미지 저장 → Vision이 읽어 판정 |
| PdM · Vision ⇄ MQTT | 입력 구독, 건강 점수 · 스펙트럼 / 불량 판정 · bbox · Grad-CAM 발행 |
| Operations ⇄ MQTT | 모든 결과 구독 · 화면 표시, 위험 시 STOP 발행, 이력은 TimescaleDB 저장 |

## 2. 주요 기능

### ① 가상 공장 (Factory Simulator)
- Three.js 3D DRAM 패키징 라인. 컨베이어, 진동 센서(motor01), 검사 카메라 포함
- **결함 수준(Fault Level 0~10)** 슬라이더를 올리면 진동 심각도와 불량 확률(2% → 60%)이 함께 증가
- 진동 3축을 **초당 1만 번** 측정해 발행, 검사 카메라가 제품 이미지를 저장·발행
- 메시지 규약만 맞추면 실제 센서로 교체할 수 있도록 설계

### ② 예지정비 AI (Predictive Maintenance)
- 1초 구간을 0.5초마다 잘라 **특징 30가지** 추출 (베어링 결함 주파수 107.5 Hz · 162.5 Hz 성분 포함)
- 통계 관리도 + **오토인코더**로 이상 정도를 계산해 **0~100 건강 점수**로 변환
- 점수 80 / 60 / 40 기준 **정상 · 주의 · 경고 · 위험** 4단계 판정
- 실제 공장에는 고장 데이터가 드물기 때문에 **정상 데이터만으로 학습**
- FFT 스펙트럼 · 포락선(Envelope) 스펙트럼 제공

### ③ Vision AI (Vision Inspection)
- **YOLOv8n**으로 스크래치 · 찍힘 · 이물질 3종 검출 (확신도 0.25 이상이면 불량)
- **OpenVINO INT8** 경량 변환으로 CPU 초당 11장 → **34장** (정확도 유지)
- **HiResCAM(Grad-CAM 계열)** 으로 AI가 판단에 사용한 영역을 함께 표시
- 3단계 학습: Gazebo 다양한 가상 사진 → 밝은 칩 사진 → 실제 시연 화면(Three.js) 사진. 단계마다 이전 데이터를 섞어 망각 방지
- 서비스 시작 시 웜업으로 첫 판정 **4초 → 0.4초**

### ④ 통합 관제 (Factory Operations)
- 라인 상태, 설비 건강 점수 추이, 실시간 진동, FFT 스펙트럼, 품질(불량률), 실시간 AI 검사를 **한 화면**에 표시 (5초 이내 갱신)
- 건강 점수가 **위험(CRITICAL)** 이 되면 사람 개입 없이 **자동 정지**. 재가동은 운영자만 가능
- **설비-품질 상관관계**: 투입→촬영 시간차(lag)를 보정해 이상 점수와 불량률의 관계를 분석
- 알람 이력 · 제어 이력(누가, 왜 멈췄는지 — `INTERLOCK_CRITICAL` / `OPERATOR_STOP` 구분)

### ⑤ 통합 검증 (Integration)
- 네 모듈 + 인프라를 `compose.yaml` 하나로 띄워 **계약 준수 · E2E 시나리오 · 성능 기준**을 자동 판정
- 검증을 통과한 모듈 버전 조합을 `COMPOSITION.json`에 고정하고, 문제가 생기면 이전 조합으로 복구

## 3. 사용 기술

| 영역 | 기술 |
|---|---|
| 가상 공장 | TypeScript, **Three.js**, Vite, Vitest / Python 서버 / Gazebo · Blender (학습 이미지 생성) |
| 예지정비 AI | Python, NumPy, **AutoEncoder**, 통계적 공정 관리(SPC), FFT · Envelope 분석 |
| Vision AI | **YOLOv8n (Ultralytics)**, PyTorch, **OpenVINO INT8**, HiResCAM |
| 관제 | **FastAPI**, Uvicorn, Pydantic, SciPy, psycopg |
| 메시징 · 저장 | **MQTT (Eclipse Mosquitto)**, paho-mqtt, **TimescaleDB** (PostgreSQL 17) |
| 인프라 · 검증 | **Docker Compose**, GNU Make, pytest, GitHub Actions |
| 개발 방식 | Claude Code(관리·작업 AI) + GPT(읽기 전용 교차 검토) 멀티 에이전트 운영 |

## 4. 저장소 구성

| 저장소 | 역할 |
|---|---|
| [smart-factory-integration](https://github.com/smart-factory-study/smart-factory-integration) | **실행 진입점.** 전체 스택 실행, 버전 조합 고정, E2E 자동 검증 |
| [smart-factory-simulator](https://github.com/smart-factory-study/smart-factory-simulator) | 가상 공장 (3D 라인, 진동 · 이미지 생성) |
| [smart-factory-pdm](https://github.com/smart-factory-study/smart-factory-pdm) | 예지정비 엔진 |
| [smart-factory-vision-inspection](https://github.com/smart-factory-study/smart-factory-vision-inspection) | Vision 품질검사 |
| [smart-factory-operations](https://github.com/smart-factory-study/smart-factory-operations) | 통합 관제 대시보드 · Interlock |
| [smart-factory-shared-repository](https://github.com/smart-factory-study/smart-factory-shared-repository) | 모듈 간 공통 계약(MQTT 인터페이스 · 명명 규칙) · 공통 에이전트 절차 |

## 5. 실행 방법

> 모든 명령은 **smart-factory-integration** 저장소 루트에서 실행합니다.

### 준비물
- **Docker Desktop** (Compose v2), 메모리 약 4 GiB 이상 할당
- **Python 3.12**, GNU Make
- **GitHub CLI** (`gh auth login`) — 모듈 저장소 clone과 모델 가중치 다운로드에 사용

### 1) 저장소 받기
```bash
gh repo clone smart-factory-study/smart-factory-integration
cd smart-factory-integration
```

### 2) Vision 모델 가중치 받기
가중치는 저장소에 포함하지 않고 [GitHub Release](https://github.com/smart-factory-study/smart-factory-vision-inspection/releases/tag/model-threejs-adaptation-v1)로 배포합니다.
```bash
gh release download model-threejs-adaptation-v1 \
  -R smart-factory-study/smart-factory-vision-inspection -p "*.zip" -D .work
unzip -o .work/vision-model-threejs-adaptation-v1.zip -d .work/models
```
<details><summary>Windows (PowerShell)</summary>

```powershell
gh release download model-threejs-adaptation-v1 -R smart-factory-study/smart-factory-vision-inspection -p "*.zip" -D .work
Expand-Archive .work/vision-model-threejs-adaptation-v1.zip -DestinationPath .work/models -Force
```
</details>

### 3) 빌드 및 시연 실행
```bash
make venv        # 검증 도구 설치 (최초 1회)
make fetch       # COMPOSITION.json에 고정된 버전으로 네 모듈 checkout
make build       # Docker 이미지 빌드 (최초 10분 이상)
make demo-up     # 전체 스택 기동 (약 20초)
```

브라우저 창 두 개를 나란히 엽니다. **가상 공장 화면이 열려 있는 동안에만 제품이 투입됩니다.**

| 화면 | 주소 |
|---|---|
| 가상 공장 (Factory Simulator) | http://localhost:8000 |
| 통합 관제 (Operations Dashboard) | http://localhost:8080 |

### 4) 시연 시나리오
- **수동**: 가상 공장의 결함 수준을 0 → 3 → 6 → 9로 올리면 경고 → 위험 → 자동 정지. 0으로 내리고 관제 화면 `START`로 재가동
- **자동**: 두 화면을 연 상태에서 `make demo-scenario` (약 3분, 구간마다 안내 출력)
- 터미널 모니터링: `make demo-watch`
- 종료: `make demo-down`

### 5) 자동 검증 (선택)
```bash
make test            # 단위 테스트
make static          # compose · 계약 · 기록 정적 검사
make e2e-functional  # E2E 시나리오 + 계약 검증 (약 2분)
make e2e             # 성능 측정 300초 포함 전체 검증 (약 7분)
```

## 6. 결과 화면

### 이상 감지 → 자동 정지

| ① 정상 · 건강 점수 99 | ② 결함 10 · **경고** · 점수 42 | ③ **위험** · 점수 0 · **자동 정지** |
|---|---|---|
| <img src="images/dash-normal.jpg" alt="관제 화면 정상"> | <img src="images/dash-warning.jpg" alt="관제 화면 경고"> | <img src="images/dash-critical.jpg" alt="관제 화면 위험, 자동 정지"> |

AI는 **진동 데이터만** 보고 판단하며(정답 데이터는 학습·평가에만 사용), 정지 명령에서 컨베이어 실제 정지까지 **0.06초**가 걸렸습니다.

| 가상 공장 · 가동 중 | 가상 공장 · Interlock 정지 |
|---|---|
| <img src="images/sim-running.jpg" alt="가상 공장 가동 중"> | <img src="images/sim-stopped.jpg" alt="가상 공장 정지"> |

### 실시간 AI 검사 — 불량 칩이 지나가면 바로 검출

<img src="images/vision-live-scratch.png" width="900" alt="왼쪽 가상 공장(결함 수준 6), 오른쪽 관제 화면에서 스크래치 불량이 bbox와 Grad-CAM으로 표시된 모습">

1. **왼쪽 가상 공장**에서 결함 수준을 **6**으로 올립니다. 진동 심각도가 0.51, 불량 확률이 17.4%로 올라가고, 불량 칩이 섞여 나오기 시작합니다.
2. 칩이 **검사 카메라**를 지나가면 이미지가 저장·발행되고, Vision AI(YOLOv8 · OpenVINO INT8)가 바로 판정합니다.
3. **오른쪽 관제 화면 '실시간 AI 검사'** 패널에 결과가 자동으로 표시됩니다.
   - **원본 · AI 검출 위치**: 불량 위치에 빨간 박스와 라벨(`scratch 0.58`)
   - **Grad-CAM**: AI가 판단할 때 본 영역. 스크래치 선 위가 빨갛게 표시됨
   - **판정 정보**: 불량 종류(scratch), 제품 ID(P-91000437), 확신도(0.5834), 검출 시각, 판정 모델(YOLOV8), 화면을 연 뒤 검출한 불량 종류별 개수
4. 같은 화면 아래의 **실시간 진동 · FFT 스펙트럼**에서는 결함 수준이 올라가며 포락선 스펙트럼에 베어링 결함 주파수 피크가 나타납니다. **품질** 패널은 불량률(6.7%)을 갱신하고, 불량 제품을 빨간 테두리로 표시합니다.

> 설비 쪽 원인(진동)과 품질 쪽 결과(불량)를 **한 화면에서 동시에** 확인할 수 있습니다. 시연 영상을 찍는 동안 확인한 제품 40개(정상 35, 불량 5)는 모두 정답과 같게 판정했습니다.

### 불량 종류별 판단 근거 (Grad-CAM)

<img src="images/vision-defects.png" width="900" alt="스크래치·찍힘·이물질·정상 칩의 카메라 원본과 Grad-CAM 비교">

위는 검사 카메라 원본, 아래는 **Grad-CAM**(HiResCAM)입니다. 빨간 곳일수록 AI가 판단할 때 크게 참고한 영역입니다.

| 종류 | AI가 본 곳 | 확신도 | 해석 |
|---|---|---|---|
| 스크래치 | 긴 선의 끝부분 | 0.53 | 선이 가늘어 세 종류 중 가장 어려움 → 확신도가 가장 낮음 |
| 찍힘 | 오른쪽 아래 옅은 곡선 자국 | 0.71 | 자국이 희미해도 위치를 정확히 짚음 |
| 이물질 | 가운데 흰 얼룩 | 0.70 | 얼룩 덩어리 중심에 집중 |
| 정상 | 글자 부근의 작은 점 | 검출 없음 | 불량이 아니라 "그나마 가장 의심한 곳". 확신도가 기준(0.25)에 못 미쳐 정상 판정 |

- 확신도 **0.25 이상**이면 불량으로 판정합니다.
- 처음 쓴 방식은 표시 위치가 자주 빗나가서 HiResCAM으로 바꿨고, 이후 **불량 264개 모두**에서 AI가 본 위치가 실제 불량 박스 안에 들어왔습니다. AI가 "맞는 이유로" 맞혔다는 근거입니다.

### 설비-품질 상관관계 · 알람 · 제어 이력

<img src="images/dash-correlation.jpg" width="900" alt="설비-품질 상관관계 그래프, 알람 이력, 제어 이력">

- **설비-품질 상관관계**: 설비 이상 점수(Anomaly Score)와 불량률이 함께 움직이는지 봅니다. 제품이 투입되고 카메라에 찍히기까지 시간차가 있어서, 그만큼 밀어(lag) 비교합니다. 이 기록에서는 **29초 차이에서 관계가 가장 컸습니다**(Pearson 0.57).
- **Alarm History**: 경고(WARNING)와 위험(CRITICAL)이 언제, 어떤 상태 전이로 떴는지 건강 점수·이상 점수와 함께 기록합니다.
- **Control History**: 라인을 **누가, 왜** 멈췄는지 기록합니다. AI 자동 정지(`INTERLOCK_CRITICAL`)와 운영자 조작(`OPERATOR_STOP` / `OPERATOR_START`)이 구분되고, 재가동은 사람만 할 수 있습니다.

### 성능 결과 (과제 기준 5개 모두 통과)

| 항목 | 기준 | 결과 |
|---|---|---|
| 예지정비 정확도 (F1) | ≥ 0.80 | **1.0** |
| 예지정비 판정 지연 (최대) | ≤ 0.1초 | **0.025초** |
| Vision 정확도 (mAP@0.5) | ≥ 0.80 | **0.9998** (학습 미사용 1,200장) |
| Vision 처리 속도 (CPU) | ≥ 20 FPS | **34 FPS** (OpenVINO INT8) |
| 관제 화면 반영 | ≤ 5초 | **3.5초** |

| Vision 모델 | mAP | 초당 처리 |
|---|---|---|
| YOLOv8n (PyTorch) | 0.9999 | 11장 ✗ |
| **YOLOv8n OpenVINO INT8 (사용 중)** | 0.9998 | **34장 ✓** |

| 시연 화면 검증 | 스크래치 | 찍힘 | 이물질 | 정상 |
|---|---|---|---|---|
| 맞춘 수 | 54/55 | 34/38 | 25/25 | 83/83 |

**통합 검증** (2026-12-01, 최종 조합): 모듈 간 계약 **13/13**, E2E 시나리오 **3/3** 통과 — [`VALIDATION.md`](https://github.com/smart-factory-study/smart-factory-integration/blob/main/VALIDATION.md)

## 7. 팀원 및 역할

| 이름 | 역할 | 담당 업무 |
|---|---|---|
| **이수현** (팀장) | 통합 · 계약 | 일정 · 판단 기준 승인<br>Vision 계약 변경<br>통합 조합 · E2E 재검증 |
| **유현하** | 시뮬레이터 · 데이터 | PdM 별도 시나리오 데이터<br>Vision Domain Randomization<br>자동 라벨링 |
| **임현** | 예지정비 | 관리도 / AE 성능 비교<br>5회 반복 측정<br>Health Index 가중치 문서 |
| **박성민** | Vision | EfficientDet / YOLOv8 학습<br>mAP · FPS 평가<br>Grad-CAM 해석 |
| **심정화** | 통합 관제 | 불량 이력 DB 저장<br>Dashboard Grad-CAM 표시<br>상관분석 문서 · 시연 체크리스트 |

## 8. 개발 방식 — AI 에이전트 팀 운영

AI 에이전트를 역할과 권한이 나뉜 하나의 팀처럼 운영했습니다.

- **사람**: 목표 · 판단 기준 · 규칙 결정
- **관리 AI (Claude Code)**: 모듈별 작업 배정, 자동 테스트 통과 확인 후 최종 승인
- **작업 AI**: 저장소 하나, 작업 하나만 담당
- **검토 AI (GPT)**: 읽기 전용으로 모든 설계를 교차 검토

**규칙** — ① 자기 일은 자기가 승인하지 않는다 ② 기억 대신 문서로 넘긴다 ③ 다른 AI가 교차 검토한다

- 착수 단계에서만 **PR 95개**, 모두 자동 테스트 통과 후 반영
- 검토 AI 지적 **156건** 중 반영 107 · 일부 반영 34 · **거절 15** — 실제 파일과 수치로 재확인해 3건 중 1건은 그대로 따르지 않음
  (예: "건강 점수 계산식이 틀렸다"는 지적 → 직접 비교 결과 기존 식이 F1 1.000 vs 0.966으로 더 정확해 유지)

## 9. 한계와 향후 과제

- **찍힘 검출 보강**: 다른 불량 대비 정확도가 낮음(34/38) → 찍힘 데이터 추가 수집. v2 모델은 찍힘은 개선됐지만 스크래치가 나빠져 배포 보류
- **실제 설비 데이터 검증**: 진동과 이미지가 모두 가상 데이터. 메시지 규약만 맞추면 실제 센서로 교체 가능
- **정확도 상시 점검**: 자동 검증은 흐름 위주이므로 시연 사진으로 정확도를 계속 점검할 계획
