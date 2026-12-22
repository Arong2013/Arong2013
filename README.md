<p align="center">
  <img src="./assets/header.svg" alt="전성준 Unity Client Programmer" width="100%" />
</p>

<p align="center">
  <a href="https://agreeable-teller-4d9.notion.site/PORTFOLIO-240507d981e78034a92bee46bfabad40?source=copy_link">
    <img src="https://img.shields.io/badge/Notion-포트폴리오-182230?style=for-the-badge&logo=notion&logoColor=white" alt="Notion Portfolio" />
  </a>
  <a href="https://github.com/Arong2013/Unity-Core-Systems">
    <img src="https://img.shields.io/badge/Code-DI_·_Firebase-4167B2?style=for-the-badge&logo=github&logoColor=white" alt="Unity Core Systems" />
  </a>
  <a href="mailto:alongzipsa@gmail.com">
    <img src="https://img.shields.io/badge/Email-alongzipsa@gmail.com-009D63?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<br/>

## Main Projects

> 팀 유료 에셋 라이선스 보호를 위해 게임 원본 저장소는 비공개로 운영 중이며, 직접 구현한 **DI · Firebase 핵심 코드**는 [`Unity-Core-Systems`](https://github.com/Arong2013/Unity-Core-Systems)에서 바로 확인하실 수 있습니다.

### 1. Drive.exe — `3D 차량 플랫포머` · `BUILD 051 / G-STAR 2026 전시`

<a href="https://drive.google.com/file/d/1NIRnq_q4UlwUnmzSCrFiaCyPfZiSp2o4/view?usp=drivesdk">
  <img src="./assets/drive_exe.jpg" alt="Drive.exe 플레이 화면" width="100%" />
</a>

- **기간 · 인원**: `2025.09 – 2026.06` · 총 15인 (기획 2 · **프로그래머 3 · 리드** · 아트 10)
- **환경**: `Unity 6000.0.38f1` · `PC 3D`
- **주요 구현**:
  - **퍼펙트 시프트 연출**: 카메라 줌인 · 외곽 줌 블러 · 계기판 확대 · 효과음 동시 피드백 및 인스펙터 실시간 조절 환경 구성
  - **주행 · 화물 물리 보정**: 바퀴 높이 차로 인한 전복 방지 수평 보정 및 화물 짐칸 자력 고정 구현
  - **팀 공통 경량 DI 보완 · 적용**: MadHouse에서 제작한 DI를 팀 협업에 맞게 개선해 3인 프로그래머의 객체 생성 · 연결 · 해제 규칙 통일
- **코드 · 영상**: [경량 DI 코드](https://github.com/Arong2013/Unity-Core-Systems/tree/main/LightweightDI) · [트레일러](https://drive.google.com/file/d/1NIRnq_q4UlwUnmzSCrFiaCyPfZiSp2o4/view?usp=drivesdk) · [퍼펙트 시프트](https://drive.google.com/file/d/1hggU0GnZ2cBqtfvySz-W3i_K-ZaabZzD/view?usp=drivesdk) · [물리 보정](https://drive.google.com/file/d/1DSFT1dJ3nDd0unej_1RUvcrDX3E3iHyW/view?usp=drivesdk)

---

### 2. MadHouse — `모바일 로그라이크 보드 RPG` · `iOS App Store 출시`

<a href="https://youtube.com/shorts/FJFyyjYtVck?si=nPks6WvBUs2612Vm">
  <img src="./assets/madhouse.jpg" alt="MadHouse 플레이 화면" width="100%" />
</a>

- **기간 · 인원**: `2025.08 – 2025.09` (1개월) · 총 8인 (기획 2 · **프로그래머 1 · 단독** · 아트 5)
- **환경**: `Unity 6000.0.38f1` · `Mobile iOS`
- **주요 구현**:
  - **주사위 연출 개선**: 키보드 샷건 모티브 적용, Animation Event · `DOTween.Shake` 연동으로 손맛 강화
  - **전투 타격감 개선**: Unity `Animation Curve` 타격 구간 단축(`0.30초 → 0.10초`) · 복귀 구간 연장으로 속도 대비 극대화
  - **Firebase 병렬 저장**: `Task.WhenAll` 기반 3종 데이터(`UStage` · `UPlayer` · `UUser`) 동시 저장 및 `AutoFixer<T>` 누락 값 자동 복구
  - **경량 DI 첫 도입**: AdMob SDK · 저장 기능을 인터페이스 주입으로 분리
- **코드 · 영상**: [Firebase 병렬 저장 코드](https://github.com/Arong2013/Unity-Core-Systems/tree/main/FirebaseParallelSave) · [플레이 영상](https://youtube.com/shorts/FJFyyjYtVck?si=nPks6WvBUs2612Vm) · [주사위 연출](https://drive.google.com/file/d/17KoglykQF8RggDBpfoONh7aJLTF_sUBE/view?usp=drivesdk) · [전투 타격감](https://drive.google.com/file/d/1ipsD4giETT-pAfAr9QORC5c7pJbjjjJx/view?usp=drivesdk)

<br/>

## Other Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/cubex.jpg" alt="CUBEX" width="100%" /><br/>
      <strong>CUBEX</strong> · <code>클라이언트 단독</code><br/>
      <sub>2025.03 – 06 · 10인 (프로그래머 1명)</sub><br/>
      3D 큐브 회전 퍼즐 액션
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Arong2013/Orange_Gem">
        <img src="./assets/dandalodian.jpg" alt="덴달로디안" width="100%" />
      </a><br/>
      <strong><a href="https://github.com/Arong2013/Orange_Gem">덴달로디안</a></strong> · <code>게임잼 우수상</code><br/>
      <sub>2024.07 · 4인 (프로그래머 1명)</sub><br/>
      바람으로 씨앗을 날리는 힐링 게임
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/gosiwon.jpg" alt="그 고시원" width="100%" /><br/>
      <strong>그 고시원</strong><br/>
      <sub>2024.07 – 09 · 6인 (프로그래머 2명)</sub><br/>
      낮 대화 · 밤 생존 공포 게임
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Arong2013/A-Lost-Ghost">
        <img src="./assets/lost_ghost.jpg" alt="길 잃은 귀신" width="100%" />
      </a><br/>
      <strong><a href="https://github.com/Arong2013/A-Lost-Ghost">길 잃은 귀신</a></strong> · <code>Unity 2D</code><br/>
      <sub>2022.09 – 12 · 4인 (프로그래머 1명)</sub><br/>
      길을 그려 탈출하는 퍼즐 게임
    </td>
  </tr>
</table>

<br/>

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/Unity_6-182230?style=flat-square&logo=unity&logoColor=white" alt="Unity 6" />
  <img src="https://img.shields.io/badge/C%23-4167B2?style=flat-square&logo=dotnet&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/Firebase-D97706?style=flat-square&logo=firebase&logoColor=white" alt="Firebase" />
  <img src="https://img.shields.io/badge/Google_AdMob-009D63?style=flat-square&logo=googleadmob&logoColor=white" alt="AdMob" />
  <img src="https://img.shields.io/badge/DOTween-334155?style=flat-square&logo=unity&logoColor=white" alt="DOTween" />
  <img src="https://img.shields.io/badge/Git_%26_GitHub-182230?style=flat-square&logo=github&logoColor=white" alt="Git & GitHub" />
</p>

<br/>

## Experience & Awards

- **2026** · Drive.exe `BUILD 051 / G-STAR 2026` 전시
- **2025** · MadHouse `iOS App Store` 출시 · 동서대 `G-STAR` 공동관 참가
- **2024** · 스마일게이트 오렌지플래닛 게임잼 **우수상** (`덴달로디안`)
- **2023 – 2026** · 동서대학교 게임학과 프로그래밍 연구실 · DEEP DIVE 게임잼 3회 · 글로벌 게임잼 2회
