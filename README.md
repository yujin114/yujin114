<div align="center">
  <img src="assets/header.svg" width="100%" alt="전유진 (Yujin Jeon) Portfolio">
</div>

<p align="center">
  <b>“낯선 기술을 빠르게 흡수하여 현장의 솔루션으로 바꾸는 엔지니어 전유진입니다.”</b>
</p>

> 엔지니어에게 가장 필요한 역량은 '완벽한 지식'보다, 낯선 환경에서도 빠르게 기술을 흡수하고 문제를 해결해내는 '습득력'과 '대응력'이라고 생각합니다.
> 로봇 공정 자동화를 중심으로 매니퓰레이터 모션 계획과 시뮬레이션, 강화학습을 다루고 있습니다.
> 멈추지 않는 호기심과 빠른 실행력으로, 어떤 현장에서도 실무에 즉시 기여할 수 있는 엔지니어가 되어 최적의 솔루션을 찾아내겠습니다.


## 💼 Experience

| 기간 | 소속 | 주요 업무 |
| --- | --- | --- |
| 2026.06 – 2026.12<br><sub>진행 중</sub> | **로보티즈 AI** | 제조 공정 자동화 시스템 개발 (PL), 5지 핸드·가변다리 4륜 로봇 강화학습 |
| 2025.09 – 2026.03 | **두산로보틱스**<br><sub>Global CSE 인턴</sub> | 협동로봇 공정 PoC 검토, 팔레타이징 자동 티칭 UI 개발 |
| 2025.07 – 2025.09 | **알체라**<br><sub>Supervisor</sub> | VLA 학습용 원격조작 데이터 구축 |


## 🚀 Projects

### 🦾 매니퓰레이터 제어 · 공정 자동화

공정 실행 구조와 모션 계획, 충돌 검사, 자동 티칭 도구를 개발하고, 시뮬레이션에서 검증한 경로를 실제 로봇 공정에 적용.

<table>
  <thead>
    <tr><th width="34%">프로젝트</th><th width="15%">기간</th><th width="51%">핵심 성과</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><b>제조 공정 자동화 시스템 개발 (PL)</b><br><sub>로보티즈 AI</sub></td>
      <td>2026.08–12<br>진행 중</td>
      <td>PL로서 개발 방향과 우선순위, 진행을 관리하고 하드웨어와 소프트웨어 실행 환경을 직접 구성<br>경로 계획 시간 <b>11배 단축</b> (263건 합계 1,476.6초 → 134.5초), 제품 4개 계열 경로를 실물 셀에서 검증<br>어댑터만 바꾸면 같은 공정 로직이 실물과 시뮬레이션에서 실행되는 구조 설계<br>Isaac Sim 사전 검증에서 척 삽입 위치 정밀도 <b>1.44 mm</b> (허용 2.49 mm)<br><sub>ROS 2 · C++ · Python · Behavior Tree · MoveIt · RoboDK · Isaac Sim</sub></td>
    </tr>
    <tr>
      <td><b>협동로봇 공정 PoC와 자동 티칭 UI</b><br><sub>두산로보틱스 Global CSE 인턴</sub></td>
      <td>2025.09–2026.03</td>
      <td>PoC 공정 <b>20건 이상</b> 검토, 팔레타이징 공정 생성 <b>약 10초</b><br><sub>Python · RoboDK · TCP/IP</sub></td>
    </tr>
  </tbody>
</table>

### 🤖 로봇 강화학습 · 시뮬레이션

Isaac Lab에서 병렬 학습 환경과 보상, 종료 조건을 설계해 PPO 정책을 학습. 학습이 막힌 원인을 계측으로 찾고, 조건을 통제한 평가로 개선을 검증.

<table>
  <thead>
    <tr><th width="34%">프로젝트</th><th width="15%">기간</th><th width="51%">핵심 성과</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><b>5지 핸드 가공물 조작 강화학습</b><br><sub>로보티즈 AI</sub></td>
      <td>2026.10–12<br>진행 중</td>
      <td>집기·운반·삽입 연속 성공률 <b>14.3% → 60.2%</b>, 손 안 방향 맞춤 성공률 <b>3.3% → 84.1%</b> (시뮬레이션 기준)<br><sub>Isaac Lab · PPO · 정책 증류 · Meta Quest</sub></td>
    </tr>
    <tr>
      <td><b>가변다리 4륜 로봇 25 cm 단턱 등반 강화학습</b><br><sub>로보티즈 AI</sub></td>
      <td>2026.06–07</td>
      <td>5→25 cm 지형 커리큘럼으로 학습, 정면 접근 조건에서 25 cm 단턱 성공률 <b>0% → 88% → 100%</b> (시뮬레이션)<br><sub>Isaac Lab · RSL-RL · PPO</sub></td>
    </tr>
    <tr>
      <td><b>M1013 큐브 파지 강화학습</b><br><sub>개인 프로젝트</sub></td>
      <td>2025.10–2026.01</td>
      <td><b>1,024개</b> 병렬 환경, 접근·정렬·파지·들어올리기 4단계 보상 설계<br><sub>Isaac Lab · PPO</sub></td>
    </tr>
  </tbody>
</table>

### 🧠 로봇 AI 데이터 · VLA

원격조작 시나리오 설계, 시연 수집과 라벨링, 품질 검증, 로봇 궤적 변환을 수행하고, 수집한 데이터로 VLA 모델을 학습.

<table>
  <thead>
    <tr><th width="34%">프로젝트</th><th width="15%">기간</th><th width="51%">핵심 성과</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Intrinsic AI for Industry Challenge</b><br><sub>Pseudo Lab</sub><br><a href="https://github.com/Phy-Lab-aic/aic-community-collector"><img src="https://img.shields.io/badge/Team%20Repo-181717?style=flat-square&logo=github&logoColor=white" alt="Team Repo"></a></td>
      <td>2026.03–07</td>
      <td>산업용 로봇의 인지·파지 파이프라인 적용과 정책 실험, 누적 <b>30,000회 이상</b> 시행, 평균 <b>83.15점</b><br><sub>Gazebo · MoveIt · Docker</sub></td>
    </tr>
    <tr>
      <td><b>SmolVLA 비정형 물체 조작</b><br><sub>해커톤</sub></td>
      <td>2026.02</td>
      <td>양팔 시연 <b>100건 이상</b> 수집·학습, 파우치 열기부터 투입 직전까지 재현<br><sub>LeRobot SO-101 · SmolVLA</sub></td>
    </tr>
    <tr>
      <td><b>VLA 학습용 원격조작 데이터 구축</b><br><sub>알체라 Supervisor</sub></td>
      <td>2025.07–09</td>
      <td>원격조작 시나리오 설계, 수집 기준·품질 검증 절차 운영</td>
    </tr>
  </tbody>
</table>

### 🚙 이동로봇 · 시스템 통합

ROS 2 기반 다중 로봇 주행과 인지, 통신 모듈을 하나의 시스템으로 통합.

<table>
  <thead>
    <tr><th width="34%">프로젝트</th><th width="15%">기간</th><th width="51%">핵심 성과</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><b>TurtleBot4 다중 로봇 순찰 시스템</b><br><sub>K-Digital Training 해커톤</sub><br><a href="https://github.com/yujin114/ROKEY3_SLAM_robot_system"><img src="https://img.shields.io/badge/Repo-181717?style=flat-square&logo=github&logoColor=white" alt="Repo"></a> <a href="https://youtu.be/ikRZk5629sc"><img src="https://img.shields.io/badge/Demo-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="Demo"></a></td>
      <td>2025.05–06</td>
      <td>🏆 <b>고용노동부 장관상 우수상</b>, 로봇 2대 불법 주차 순찰 시스템 (BFS 경로 그래프, Nav2 주행)<br><sub>ROS 2 · Nav2 · SLAM · YOLO · OCR</sub></td>
    </tr>
  </tbody>
</table>

### 📂 그 외 저장소

- [robo-calligraphy](https://github.com/yujin114/robo-calligraphy) — 두산 협동로봇 M0609로 한글·영문·기호를 획 단위 경로로 필기하는 ROS 2 프로젝트
- [co-writer](https://github.com/yujin114/co-writer) — LLM 키워드 추출과 YOLO 펜 색 추적, 자모 조합 경로 생성으로 글자를 따라 쓰는 필기 로봇팔 (ROS 2)


## 📷 Gallery

<table>
  <tr>
    <td width="50%" align="center"><img src="assets/m1013-isaac-lab.jpg" width="100%" alt="Isaac Lab 병렬 환경의 M1013 큐브 파지 학습"><br><b>M1013 큐브 파지 강화학습</b><br><sub>Isaac Lab · 1,024개 병렬 환경에서 큐브 파지 학습</sub></td>
    <td width="50%" align="center"><img src="assets/aic-gazebo-rviz.jpg" width="100%" alt="Gazebo·MoveIt 기반 실험 환경"><br><b>Intrinsic AI for Industry Challenge</b><br><sub>Gazebo·MoveIt 기반 실험 환경</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="assets/smolvla-so101.jpg" width="100%" alt="SO-101 양팔 원격조작으로 천 파우치를 다루는 시연"><br><b>SmolVLA 비정형 물체 조작</b><br><sub>SO-101 양팔 원격조작 · 천 파우치 시연</sub></td>
    <td width="50%" align="center"><a href="https://github.com/yujin114/ROKEY3_SLAM_robot_system"><img src="assets/turtlebot4-bfs-path.jpg" width="100%" alt="BFS 경로 유무에 따른 주행 비교"></a><br><b>TurtleBot4 다중 로봇 순찰 시스템</b><br><sub>지점마다 경로를 다시 찾는 주행(왼쪽)과 BFS로 미리 계산한 경로를 따라가는 주행(오른쪽)</sub></td>
  </tr>
</table>


## 💪 Skills

| 구분 | 도구 |
| --- | --- |
| **Languages** | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/> |
| **Robot Control · Planning** | <img src="https://img.shields.io/badge/ROS%202-22314E?style=for-the-badge&logo=ros&logoColor=white"/> <img src="https://img.shields.io/badge/MoveIt-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/RoboDK-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/Behavior%20Tree-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/Nav2-22314E?style=for-the-badge"/> <img src="https://img.shields.io/badge/SLAM-22314E?style=for-the-badge"/> |
| **Simulation** | <img src="https://img.shields.io/badge/Isaac%20Sim-2E7D32?style=for-the-badge&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/Isaac%20Lab-2E7D32?style=for-the-badge&logo=nvidia&logoColor=white"/> <img src="https://img.shields.io/badge/Gazebo-2E7D32?style=for-the-badge"/> <img src="https://img.shields.io/badge/MuJoCo-2E7D32?style=for-the-badge"/> <img src="https://img.shields.io/badge/USD-2E7D32?style=for-the-badge"/> |
| **Learning · Perception** | <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/RSL--RL-EE4C2C?style=for-the-badge"/> <img src="https://img.shields.io/badge/PPO-EE4C2C?style=for-the-badge"/> <img src="https://img.shields.io/badge/LeRobot-EE4C2C?style=for-the-badge&logo=huggingface&logoColor=white"/> <img src="https://img.shields.io/badge/SmolVLA-EE4C2C?style=for-the-badge&logo=huggingface&logoColor=white"/> <img src="https://img.shields.io/badge/YOLO-EE4C2C?style=for-the-badge"/> <img src="https://img.shields.io/badge/OCR-EE4C2C?style=for-the-badge"/> |
| **Tools** | <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Meta%20Quest-0467DF?style=for-the-badge&logo=meta&logoColor=white"/> <img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white"/> <a href="https://app.notion.com/p/4100d6e4505e80478cc1d1d00f5f7270"><img src="https://img.shields.io/badge/notion-000000?style=for-the-badge&logo=notion&logoColor=white&link=https://app.notion.com/p/4100d6e4505e80478cc1d1d00f5f7270"></a> |


## 📌 Contact

- ✉️ yujin01140913@gmail.com
