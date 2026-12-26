# DesktopSplitter

**한국어** · [English](README.md)

![Version](https://img.shields.io/badge/version-0.5.6-blue)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2021H2%20%7C%2011%20x64-0078D4)
![.NET](https://img.shields.io/badge/.NET-10%20(WPF)-512BD4)
![Driver](https://img.shields.io/badge/driver-IddCx%20UMDF-lightgrey)

> 개발 브랜치 안내: 편집기, 드라이버 프로토콜, 컴포지터가 최대 9개 영역(3×3 프리셋과 사용자 지정 사각형 분할 포함)을 지원합니다. Windows 10 21H2 VM에서 9개 모니터의 드라이버 생성·해제는 통과했지만, 전체 활성 데스크톱/컴포지터 검증과 최종 설치 업그레이드 시험은 남아 있으며 아직 검증된 릴리스가 아닙니다. [자유 레이아웃 구현·검증 상태](docs/FREE-LAYOUT.md)를 참고하십시오. 아래 설명은 기존 릴리스 기준입니다.

> 물리 모니터 한 대를 Windows에서 **2·3·4개의 실제 가상 모니터**로 나눠 주는 도구입니다. FancyZones 같은 창 관리자와 달리 각 구역이 Windows와 모든 앱에 진짜 모니터로 보이며, 구역마다 해상도·작업 표시줄·전체 화면·DPI가 따로 적용되고 물리 모니터의 최대 주사율로 동작합니다(240 Hz 종단 검증).

AMD, NVIDIA, Intel 어느 GPU에서든 동작합니다. 벤더 전용 API 없이 Microsoft의 간접 디스플레이 드라이버 프레임워크 **IddCx** 위에 만들어졌습니다.

## 설치

**`DesktopSplitterSetup.exe`**(.NET이 필요 없는 단일 파일 설치 프로그램)를 실행합니다.

- 설치 위치, 바탕화면/시작 메뉴 바로 가기, 선택형 실험적 디스플레이 숨기기를 고르는 일반 마법사.
- 가상 디스플레이 드라이버와 장치를 만들고 제어판 프로그램 추가/제거에 등록합니다. 기존 설치 위에 다시 실행하면 제자리 업그레이드하며 구 드라이버 패키지를 제거합니다.
- 제거 시 활성 분할을 안전하게 되돌리고 숨긴 모니터를 복원한 뒤 장치와 드라이버를 지웁니다.
- 명령줄: `/verify`(관리자 권한·변경 없이 상태 점검), `/quiet`, `/uninstall [/quiet]`.

드라이버는 **사용자 모드(UMDF)** 이므로 테스트 서명 모드나 Secure Boot 변경이 필요 없습니다. 서명 인증서를 아직 신뢰하지 않는 PC에서는 게시자와 지문을 보여 주고 명시적 동의를 받습니다([docs/BUILDING.md](docs/BUILDING.md)).

## 사용 방법

1. 분할할 모니터를 고릅니다(이름·장치·현재 모드·최대 주사율 표시).
2. 레이아웃을 고르고 **시각 편집기**에서 다듬습니다. 경계를 끌면 이웃이 자동으로 채워져 모니터를 정확히 덮고, 구역별 해상도를 직접 입력할 수도 있으며, 깔끔한 비율(16:9, 21:9, 32:9, 16:10, 4:3)이면 배지가 표시됩니다.
3. **적용**하면 가상 모니터가 나타나 Windows 디스플레이 배치에 연속으로 정렬됩니다. **구역 1이 Windows 기본 디스플레이**가 되며 **되돌리기**는 원래 기본 모니터까지 복원합니다.

| 분할 | 레이아웃 |
|-------|---------|
| 2분할 | 좌우, 상하 |
| 3분할 | 3열, 큰 1개 + 작은 2개, **16:9 중앙** |
| 4분할 | 2×2, 4열 |

**16:9 중앙**은 울트라와이드 게임용으로, 모니터 높이에 맞춘 진짜 16:9 중앙 구역(예: 5120×1440에서 2560×1440)과 양옆 구역으로 나뉩니다.

편의 기능: EDID 일련번호 기반의 정확한 구역 식별, 분할 가장자리에 맞춘 커서 이동, 가려진 영역에 숨은 창 구조(`--no-rescue` / `--no-confine`으로 끔), 다른 실제 모니터와의 공존, 트레이 아이콘(마지막 적용/되돌리기), 재부팅 후에도 유지되는 설정.

## 구조

```mermaid
flowchart LR
  app[제어 앱<br/>app/ WPF] -- "IOCTL: 모드 + 레이아웃" --> drv[가상 디스플레이 드라이버<br/>driver/ IddCx UMDF]
  drv --> vm[가상 모니터 2~9개]
  vm -- "DXGI Desktop Duplication" --> comp[컴포지터<br/>compositor/ dscomp.exe]
  comp -- "최대 주사율 flip-model 스왑체인" --> phys[(물리 모니터)]
  inst[설치 프로그램<br/>installer/] -. 설치 .-> drv
```

자세한 설계는 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), 소스 빌드는 [docs/BUILDING.md](docs/BUILDING.md)(드라이버는 WDK 필요, 나머지는 VS2022+와 .NET SDK)를 참고하십시오. 호환성 기준과 검증 현황은 [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md)입니다.

## 물리 모니터 숨기기(실험적)

기본적으로 물리 모니터는 가려진 Windows 디스플레이로 남아 Win+Tab이 걸쳐지고 Ctrl+Alt+Del 화면이 보이지 않는 등의 셸 문제가 있습니다. 앱의 **디스플레이 숨기기** 패널은 Windows *specialized display* 기능으로 이를 데스크톱에서 제거합니다(Pro for Workstations, Enterprise, IoT Enterprise 필요). UAC 한 번 후 적용되며 다른 모니터에 뜨는 확인 창에서 유지/되돌리기를 고르고, 아무 응답이 없으면 10초 뒤 자동 복구됩니다. **Test run** 버튼으로 변경 없이 리허설할 수 있습니다. 절차와 복구는 [docs/HIDING.md](docs/HIDING.md). 트랜잭션 장치는 충분히 시험했으나 최종 획득/스캔아웃 단계는 새로 구현되어 실제 하드웨어에서 검증 중입니다.

## 요구 환경

- Windows 10 **21H2** 또는 Windows 11, x64
- 모든 GPU(AMD, NVIDIA, Intel)
- 디스플레이 숨기기는 Pro for Workstations / Enterprise 필요
- 테스트 서명 모드·Secure Boot 변경 불필요

## 알려진 제한

- 숨기기 없이는 Win+Tab 작업 보기가 가려진 모니터에 걸치고 Ctrl+Alt+Del 화면이 그 패널에서는 보이지 않습니다(Esc로 동작).
- 잠금 화면/UAC 보안 데스크톱에서는 분할이 잠시 꺼졌다가 자동 복구됩니다.
- XOR 방식 커서는 근사 처리됩니다.
- 창 모드에서는 합성 단계 한 번으로 약 한 프레임의 지연이 추가됩니다.

## 상태

AMD, 5120×1440 @ 240 Hz + 보조 모니터 환경의 실제 하드웨어에서 드라이버·컴포지터·제어 앱·설치·업그레이드·제거를 모두 시험했습니다. 디스플레이 숨기기만 실험 영역입니다. 다른 GPU·해상도·멀티 모니터 구성에 대한 피드백을 환영합니다.

## 라이선스

저장소에 라이선스 파일이 없어 기본적으로 모든 권리가 소유자에게 있습니다. 내장 NanumSquareRound 글꼴과 WPF UI는 각자의 라이선스를 따릅니다.
