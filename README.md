# 김두용 | Dooyoung Kim

### 사람 곁에서 함께 일할 로봇을 연구하고 만듭니다.

`My_HRI = ["AI", "VR", "Robotics"]`

AI를 전공하고 HCI·VR 환경에서 인간–로봇 상호작용을 연구했습니다.  
시뮬레이션과 실제 로봇을 연결하며, 사람이 로봇을 이해하고 활용하는 방법에 관심이 있습니다.

## Education

| 기간 | 학교·전공 | 학위 |
| --- | --- | --- |
| 2024.02–2026.02 | 한양대학교 대학원 컴퓨터소프트웨어학과 | 석사 |
| 2017.03–2024.02 | 상명대학교 휴먼지능정보공학과 | 학사 |

## Research & Training

| 기간 | 소속·과정 | 주요 경험 |
| --- | --- | --- |
| 2023.11–2026.02 | 한양대학교 HCI Lab | HRI 연구 · VR 기반 보조로봇팔 실험 설계·구현·분석 · NAO 실물 협업 실험 환경 구축·진행 |
| 2026.02–2026.08 | 두산로보틱스 ROKEY 부트캠프 | ROS 2 기반 자율주행·매니퓰레이터 프로젝트 · Doosan M0609 연동·경로계획 |

## Awards

| 수상 시기 | 대회 | 수상 |
| --- | --- | --- |
| 2026.11 | K-인공지능 제조데이터 분석 경진대회 · Focuspot | 최우수상 · POSTECH 총장상 |
| 2026.09 | K-Digital Training 해커톤 · PolyTwin | 최우수상 · 고용노동부 장관상 |
| 2022.10 | SMU COSSTHON | 바이오헬스 분야 우수상 |

## Publications

- **Impact of Motion Capabilities in Supernumerary Robot Arms**  
  한국컴퓨터그래픽스학회 논문지(KCGS), 2025 · 제1저자
- **Affective and Cognitive Feedback from a Robot for Human-attributed Failure Handling**  
  ACM CHI, 2026 · 공동저자
- **A Pilot Study on the Effect of Text-to-3D Object Generation on User Experience in VR Interior Design**  
  한국컴퓨터그래픽스학회 논문지(KCGS), 2026 · 제1저자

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

## Technical Skills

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

## Contact

- Email: [rlaendyd0147@gmail.com](mailto:rlaendyd0147@gmail.com)
