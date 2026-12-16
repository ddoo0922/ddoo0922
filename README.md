# 김두용 | Dooyoung Kim

### AI · Simulation · Robotics

사람과 로봇의 상호작용을 연구하고, 시뮬레이션과 실제 로봇을 연결하는 시스템을 만듭니다.  
AI 전공과 HCI·VR 연구를 바탕으로 로봇 제어, 학습, 검증, 관제 인터페이스를 함께 다룹니다.

## 대표 프로젝트

### 01. [PolyTwin](https://github.com/ddoo0922/PolyTwin)
**숙련자의 연마 기술을 학습하기 위한 로봇 디지털 트윈**

🏆 **K-Digital Training 해커톤 최우수상 · 고용노동부 장관상**

- **프로젝트:** 연마 작업의 접촉력·이동 속도를 학습하고, 시뮬레이션·표면 품질 평가·관제 화면을 연결했습니다.
- **담당:** 팀장 · 시스템 아키텍처 설계 · 디지털 트윈 환경 구축 · 학습 모델 설계·구현 · 데이터 시각화.
- **문제 해결:** ROS 2와 Isaac Sim의 시각화 결과를 비교해 점구름 인덱스 전달 순서 오류를 찾아 수정했습니다.

`Isaac Sim` `Python` `Behavior Cloning` `PPO` `Digital Twin`

[저장소](https://github.com/ddoo0922/PolyTwin) · [시연 영상](https://github.com/onlyho12-sketch/PolyTwin/releases/download/demo/polytwin.mp4)

---

### 02. [Focuspot](https://github.com/ddoo0922/Focuspot)
**로봇용접 불량 위험도 예측 및 검사 우선순위 추천**

🏆 **KAMP AI 경진대회 최우수상 · POSTECH 총장상**

- **프로젝트:** 날짜별 불량 개수로 타점별 위험 순위를 학습하고, 검사예산에 맞춰 우선검사 대상을 추천합니다.
- **담당:** 2인 공동개발 · 약지도학습 모델 설계·구현 · 데이터 분석 · 모델 성능 검증.
- **결과:** 외부 데이터의 날짜 단위 교차검증에서 검사예산 30%로 불량 79건 중 50건(63.3%)을 포착했습니다.

`Python` `Weakly Supervised Learning` `Quality Prediction` `Inspection Planning`

[저장소](https://github.com/ddoo0922/Focuspot)

---

### 03. [AMR Wargame · SOCAMACA](https://github.com/ddoo0922/SOCAMACA)
**자율주행·비전 인식·사용자 관제를 통합한 AMR 워게임 시스템**

- **프로젝트:** TurtleBot4의 자율순찰·비전 인식과 팀·심판 관제 화면을 연결한 교육용 워게임 시스템입니다.
- **담당:** 팀장 · 로봇 행동 상태머신 관리 · SLAM·Nav2 관리.
- **시스템 구성:** 자율주행과 탐지·추적을 상태머신으로 연결하고, 사용자가 화면에서 동작을 승인하는 흐름을 제공합니다.

`ROS 2` `TurtleBot4` `SLAM` `Nav2` `YOLO` `React` `FastAPI`

[저장소](https://github.com/ddoo0922/SOCAMACA) · [시연 영상](https://github.com/onlyho12-sketch/SOCAMACA/releases/download/demo/socamaca.mp4)

## 기술

| 분야 | 사용 기술 |
| --- | --- |
| Robotics & Simulation | ROS 2 · Isaac Sim · TurtleBot4 · Nav2 · Unity/C# |
| AI & Data | Python · PyTorch · scikit-learn · OpenCV · YOLO |
| Applications | FastAPI · React · Kotlin |

<details>
<summary><b>다른 프로젝트</b></summary>

| 프로젝트 | 내용 |
| --- | --- |
| [WaveSpot](https://github.com/onlyho12-sketch/WaveSpot) | 무선통신 탐지 기반 시험 감독 AI 어시스턴트 |
| [WE’R EV](https://github.com/onlyho12-sketch/WE_R_EV) | EREV 운전자를 위한 충전·주유 전략 지원 앱 |
| [VLA Robot Arm](https://github.com/ddoo0922/VLM_architectureDesign) | 자연어 대화 기반 자율 피킹 로봇팔 |
| [드립커피 로봇팔](https://github.com/ddoo0922/Rokey_Cobot1.Hand_Grip_Coffee) | 협동로봇을 활용한 드립커피 공정 자동화 |

</details>

공동 프로젝트의 전체 기능과 개인 담당 범위를 구분해 적었습니다. PolyTwin과 AMR Wargame은 팀 원본의 이력을 유지한 개인 포크입니다.
