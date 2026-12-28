# Portfolio


### 📌 Intro

“낯선 기술을 빠르게 흡수하여 현장의 솔루션으로 바꾸는 엔지니어 전유진입니다.”

엔지니어에게 가장 필요한 역량은 '완벽한 지식'보다, 낯선 환경에서도 빠르게 기술을 흡수하고 문제를 해결해내는 '습득력'과 '대응력'이라고 생각합니다.
로봇 강화학습과 시뮬레이션, 매니퓰레이터 모션 계획과 공정 자동화를 다루고 있습니다.
멈추지 않는 호기심과 빠른 실행력으로, 어떤 현장에서도 실무에 즉시 기여할 수 있는 엔지니어가 되어 최적의 솔루션을 찾아내겠습니다.


### 🎯 Focus

- **로봇 강화학습 · 시뮬레이션** — Isaac Lab에서 병렬 학습 환경과 보상, 종료 조건을 설계해 PPO 정책을 학습. 학습이 막힌 원인을 계측으로 찾고, 조건을 통제한 평가로 개선을 검증.
- **매니퓰레이터 제어 · 공정 자동화** — 공정 실행 구조와 모션 계획, 충돌 검사, 자동 티칭 도구를 개발하고, 시뮬레이션에서 검증한 경로를 실제 로봇 공정에 적용.
- **로봇 AI 데이터 · VLA** — 원격조작 시나리오 설계, 시연 수집과 라벨링, 품질 검증, 로봇 궤적 변환을 수행하고, 수집한 데이터로 VLA 모델을 학습.
- **이동로봇 · 시스템 통합** — ROS 2 기반 다중 로봇 주행과 인지, 통신 모듈을 하나의 시스템으로 통합.
- **프로젝트 리딩 · 실행 환경** — 제조 공정 자동화 프로젝트의 PL로서 개발 방향과 우선순위, 진행을 관리하고 하드웨어와 소프트웨어 실행 환경을 직접 구성.


### 🚀 Projects

| 프로젝트 | 기간 | 핵심 성과 |
| --- | --- | --- |
| **5지 핸드 가공물 조작 강화학습**<br><sub>로보티즈 AI</sub> | 2026.10–12<br>진행 중 | 집기·운반·삽입 연속 성공률 14.3% → 60.2%, 손 안 방향 맞춤 성공률 3.3% → 84.1% (시뮬레이션 기준)<br><sub>Isaac Lab · PPO · 정책 증류 · Meta Quest</sub> |
| **제조 공정 자동화 시스템 개발 (PL)**<br><sub>로보티즈 AI</sub> | 2026.08–12<br>진행 중 | 경로 계획 시간 11배 단축 (263건 합계 1,476.6초 → 134.5초), 제품 4개 계열 경로를 실물 셀에서 검증<br>어댑터만 바꾸면 같은 공정 로직이 실물과 시뮬레이션에서 실행되는 구조 설계<br>Isaac Sim 사전 검증에서 척 삽입 위치 정밀도 1.44 mm (허용 2.49 mm)<br><sub>ROS 2 · C++ · Python · Behavior Tree · MoveIt · RoboDK · Isaac Sim</sub> |
| **가변다리 4륜 로봇 25 cm 단턱 등반 강화학습**<br><sub>로보티즈 AI</sub> | 2026.06–07 | 5→25 cm 지형 커리큘럼으로 학습, 정면 접근 조건에서 25 cm 단턱 성공률 0% → 88% → 100% (시뮬레이션)<br><sub>Isaac Lab · RSL-RL · PPO</sub> |
| **Intrinsic AI for Industry Challenge**<br><sub>Pseudo Lab</sub> | 2026.03–07 | 산업용 로봇의 인지·파지 파이프라인 적용과 정책 실험, 누적 30,000회 이상 시행, 평균 83.15점<br><sub>Gazebo · MoveIt · Docker</sub> |
| **SmolVLA 비정형 물체 조작**<br><sub>해커톤</sub> | 2026.02 | 양팔 시연 100건 이상 수집·학습, 파우치 열기부터 투입 직전까지 재현<br><sub>LeRobot SO-101 · SmolVLA</sub> |
| **M1013 큐브 파지 강화학습**<br><sub>개인 프로젝트</sub> | 2025.10–2026.01 | 1,024개 병렬 환경, 접근·정렬·파지·들어올리기 4단계 보상 설계<br><sub>Isaac Lab · PPO</sub> |
| **협동로봇 공정 PoC와 자동 티칭 UI**<br><sub>두산로보틱스 Global CSE 인턴</sub> | 2025.09–2026.03 | PoC 공정 20건 이상 검토, 팔레타이징 공정 생성 약 10초<br><sub>Python · RoboDK · DRL · TCP/IP</sub> |
| **VLA 학습용 원격조작 데이터 구축**<br><sub>알체라 Supervisor</sub> | 2025.07–09 | 원격조작 시나리오 설계, 수집 기준·품질 검증 절차 운영 |
| **[TurtleBot4 다중 로봇 순찰 시스템](https://github.com/yujin114/ROKEY3_SLAM_robot_system)**<br><sub>K-Digital Training 해커톤</sub> | 2025.05–06 | 🏆 고용노동부 장관상 우수상, 로봇 2대 불법 주차 순찰 시스템 (BFS 경로 그래프, Nav2 주행)<br><sub>ROS 2 · Nav2 · SLAM · YOLO · OCR</sub> |


### 💪 Skills

| 구분 | 도구 |
| --- | --- |
| **Languages** | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/> |
| **Robot Control · Planning** | <img src="https://img.shields.io/badge/ROS%202-22314E?style=for-the-badge&logo=ros&logoColor=white"/> <img src="https://img.shields.io/badge/MoveIt-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/RoboDK-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/DRL-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/Behavior%20Tree-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/Nav2-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/SLAM-22314E?style=for-the-badge"/> |
| **Simulation** | <img src="https://img.shields.io/badge/Isaac%20Sim-2E7D32?style=for-the-badge&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/Isaac%20Lab-2E7D32?style=for-the-badge&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/Gazebo-2E7D32?style=for-the-badge"/> <img src="https://img.shields.io/badge/MuJoCo-2E7D32?style=for-the-badge"/> <img src="https://img.shields.io/badge/USD-2E7D32?style=for-the-badge"/> |
| **Learning · Perception** | <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/RSL--RL-EE4C2C?style=for-the-badge"/> <img src="https://img.shields.io/badge/PPO-EE4C2C?style=for-the-badge"/> <img src="https://img.shields.io/badge/LeRobot-EE4C2C?style=for-the-badge&logo=huggingface&logoColor=white"/> <img src="https://img.shields.io/badge/SmolVLA-EE4C2C?style=for-the-badge&logo=huggingface&logoColor=white"/> <img src="https://img.shields.io/badge/YOLO-EE4C2C?style=for-the-badge"/> <img src="https://img.shields.io/badge/OCR-EE4C2C?style=for-the-badge"/> |
| **Tools** | <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Meta%20Quest-0467DF?style=for-the-badge&logo=meta&logoColor=white"/> <img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white"/> <a href="https://www.notion.so/Portfolio-20c9242e3ab080069bfee714921f3554?source=copy_link"><img src="https://img.shields.io/badge/notion-000000?style=for-the-badge&logo=notion&logoColor=white&link=https://www.notion.so/Portfolio-20c9242e3ab080069bfee714921f3554?source=copy_link"></a> |


### 📌 Contact

- ✉️ yujin01140913@gmail.com
