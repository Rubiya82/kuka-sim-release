# KUKA 시뮬레이터와 통신 시험 도구

KR C4 로봇 프로그램을 실제 로봇 없이 시험하는 Windows 프로그램 네 개입니다. 설치하지 않고 exe 하나로 실행합니다.

**[제품 소개와 다운로드](https://rubiya82.github.io/kuka-sim-release/)**

| 프로그램 | 하는 일 |
|---|---|
| **KukaSim** | WorkVisual 프로젝트(`.wvs`)나 제어기 아카이브를 열어 KRL을 실행합니다. 조그와 티칭, 3D와 충돌 확인, EthernetKRL, Y200 I/O를 지원합니다 |
| **PlcEmulator** | 미쯔비시 Q 시리즈의 3E 프로토콜(ASCII, 바이너리)로 답하는 PLC를 흉내 냅니다 |
| **Y200Client** | Y200으로 접속해 I/O를 조작하고 로봇의 현재 위치를 봅니다 |
| **EipEmulator** | EtherNet/IP IO 모듈을 흉내 내고, 설정 프로그램에 넣을 EDS 파일을 만듭니다 |

## 받기

[최신 버전](https://github.com/Rubiya82/kuka-sim-release/releases/latest)에서 필요한 ZIP을 받아 압축을 풀고 실행합니다. 64비트 Windows 10·11에서 쓰며 .NET을 설치할 필요가 없습니다.

Authenticode 서명이 없어 처음 실행할 때 Windows가 경고할 수 있습니다. 릴리스에 적힌 SHA-256과 받은 파일이 같은지 확인할 수 있습니다.

```powershell
Get-FileHash .\KukaSim-0.8.18-win-x64.zip
```

## 업데이트

프로그램이 시작할 때와 4시간마다 이 저장소의 `version.json`을 확인하고, 새 버전이 있으면 오른쪽 아래에 알립니다. 스스로 받거나 바꾸지 않습니다. 받은 파일은 서명과 해시를 확인한 뒤에만 쓰고, 새 버전이 시작되지 않으면 이전 버전으로 되돌립니다. 설정은 그대로 남습니다.

## 주의

- 로직, 통신, 도착 위치를 시험하는 도구입니다. 사이클 타임, 근사 통과 곡선, 정지 거리는 실제와 다르므로 실제 설비의 간섭이나 안전을 판단하는 데 쓰지 마세요.
- KUKA와 미쯔비시전기가 만들거나 보증한 제품이 아닙니다. KUKA, KR C, smartPAD, WorkVisual, EthernetKRL, OfficeLite는 KUKA의, MELSEC은 미쯔비시전기의 상표입니다.
- 3D 로봇 모델은 kroshu의 [kuka_robot_descriptions](https://github.com/kroshu/kuka_robot_descriptions)(Apache-2.0), kuka-ros의 [kuka_robot_descriptions](https://github.com/kuka-ros/kuka_robot_descriptions)(Apache-2.0, KR 10 R1440-2), [kuka_experimental](https://github.com/ros-industrial/kuka_experimental)(저장소 Apache-2.0, 패키지 표기 BSD, KR 10 R1420)의 색과 좌표를 바꾼 것입니다. STEP 파일은 [Open CASCADE Technology](https://github.com/Open-Cascade-SAS/OCCT)(LGPL-2.1, 예외 1.0)와 [NetOcc](https://www.nuget.org/packages/NetOcc)(MIT)를 고치지 않고 써서 읽습니다. [licenses](licenses)에는 함께 들어 있는 다른 곳의 구성 요소(.NET, 3D 모델, CAD 엔진)에 대한 고지만 있습니다. 이 프로그램들에는 따로 라이선스를 적용하지 않으며, 인증이나 등록 없이 실행됩니다.
