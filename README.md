# 생산라인 모니터링 채팅 시스템 (타이어 불량 검사)

Raspberry Pi와 YOLO·OpenCV 기반 **타이어 불량 검사 및 실시간 설비 제어·생산 관리 시스템**입니다.
컨베이어 위 타이어를 카메라로 검사해 정상/불량을 판정하고, 불량품은 서보모터로 자동 배출하며,
검사 결과와 설비 상태를 TCP/IP 중앙 서버를 통해 MFC 관리자 프로그램과 WinForms 작업자 HMI에 실시간으로 공유합니다.

- **기간**: 2026.10.16 ~ 2026.10.28
- **인원**: 5명 (1팀: 김초아(팀장), 조시현(부팀장), 노종헌, 노원종, 유동호)
- **개발 환경**: Python · YOLO11n(Ultralytics) · OpenCV · Flask / C# WinForms(.NET 8) / C++ MFC / TCP/IP · SQLite / Raspberry Pi · Arduino

## 시연영상

[![시연영상 보기](https://img.youtube.com/vi/RCaEea3_SAk/hqdefault.jpg)](https://youtu.be/RCaEea3_SAk)

▶ [YouTube에서 시연영상 보기](https://youtu.be/RCaEea3_SAk)

## 프로젝트 목표

- **불량 검사 자동화**: 머신비전 기반 타이어 불량 판별 및 컨베이어·서보모터 연동
- **실시간 정보 공유**: MFC·WinForms 기반 생산 모니터링 및 TCP/IP 양방향 채팅
- **생산 데이터 관리**: SQLite 기반 검사 이력, 불량률 통계, 인수인계 및 일일 보고서 관리

## 시스템 구성

```
 [상단 카메라] ─ YOLO11n 불량 검출 ┐
 [측면 카메라] ─ OpenCV 무늬/파손 검사 ┤→ RaspberryPi (판정 통합) ─ 서보 배출 / RGB LED / 부저
                                     │        │ 시리얼
                                     │   Arduino UNO ─ 컨베이어 스텝모터 · 비상정지 스위치 · 릴레이
                                     ▼
                     TCP/IP (검사 결과 · NG 이미지 · 하트비트 · 설비 이벤트)
                                     ▼
                  TireProductionServer (C#, SQLite, 포트 5000)
                     ▲                                   ▲
       MFC 관리자 프로그램 (C++)              WinForms 작업자 HMI (C#)
   대시보드·통계·일일보고서·검사이력·        자동/수동 모드, 컨베이어·서보 제어,
   NG 이미지·설비 모니터링·채팅/인수인계     검사 모니터링, 채팅
```

| 폴더 | 내용 |
| --- | --- |
| `RaspberryPi/` | 라즈베리파이 검사·제어 코드 (Python) |
| `Arduino/conveyor_arduino/` | 컨베이어 스텝모터·비상정지·릴레이 제어 (Arduino UNO) |
| `TireProductionServer/` | 중앙 TCP 서버 (C# .NET 8, SQLite) |
| `MFC/` | 관리자용 생산 모니터링 프로그램 (C++ MFC) |
| `WinForms/` | 작업자용 설비 HMI (C# WinForms .NET 8) |
| `TireProductionBase.sln` | 서버·MFC·WinForms를 묶은 Visual Studio 솔루션 |
| `deploy_app.ps1`, `실행앱_다시빌드.cmd` | 빌드 후 실행 앱 폴더로 배포하는 스크립트 |
| `heartbeat_test_pi.py` | 라즈베리파이 하트비트를 흉내 내는 테스트 송신기 |

### 라즈베리파이 코드

| 파일 | 역할 |
| --- | --- |
| `dual_camera_server.py` | 상단·측면 카메라 스트리밍(Flask, 5001), 원격 제어 API, 중앙 서버 연결 (진입점) |
| `tire_line_controller.py` | 측면 OpenCV → 상단 YOLO → 최종 판정 통합, NG 이미지 저장, 서보 배출, 검사 결과 전송 |
| `tire_line_hardware.py` | Arduino 시리얼 통신, 서보모터·RGB LED·부저 제어 |
| `inspect_side_integrated.py` | 측면 카메라 OpenCV 검사 (A/B형 타이어 무늬 구분, 파손 검사) |
| `inspection_outbox.py` | 검사 결과를 SQLite outbox에 저장 후 중앙 서버 ACK까지 재전송 (중복 저장 방지) |

## 불량 판정 기준 (YOLO 4개 클래스)

| 클래스 | 의미 | 판정 |
| --- | --- | --- |
| `NORMAL` | 정상 타이어 | OK |
| `WHEEL_DAMAGE` | 휠 파손 | NG |
| `TIRE_DAMAGE` | 고무 파손 | NG |
| `BOTH_DAMAGE` | 휠·고무 동시 파손 | NG |

## 실행 방법

### 1. 중앙 서버 / 클라이언트 (Windows)

1. Visual Studio 2022에서 `TireProductionBase.sln`을 엽니다. (.NET 8 SDK, MFC 구성 요소 필요)
2. `TireProductionServer/server_config.json`에서 포트와 SQLite DB 경로를 설정합니다.
3. 서버 실행 전에 환경 변수 `INSPECTION_INGEST_TOKEN`(16자 이상)을 설정합니다. 라즈베리파이와 같은 값을 써야 합니다.
4. `TireProductionServer` → `MFC` / `WinForms` 순서로 실행합니다.
   - `MFC/client_config.ini`, `WinForms/client_config.json`: 서버 IP·포트
   - `WinForms/camera_config.json`: 라즈베리파이 카메라 주소, `PiControlToken` (라즈베리파이의 `PI_CONTROL_TOKEN`과 동일한 값으로 직접 입력)

### 2. Arduino

`Arduino/conveyor_arduino/conveyor_arduino.ino`를 Arduino UNO에 업로드합니다. (PUL=D2, DIR=D3, 비상정지 NC 스위치=D7, 릴레이=D8)

### 3. Raspberry Pi

```bash
cd RaspberryPi
sudo apt install python3-opencv
pip install -r requirements.txt

# 학습한 YOLO 가중치와 측면 검사 기준 이미지를 준비합니다 (저장소에는 포함하지 않음)
#   RaspberryPi/models/best_v3.pt
#   RaspberryPi/camera_captures/empty_belt_*.png

export PI_CONTROL_TOKEN=<원격 제어 토큰>
export INSPECTION_INGEST_TOKEN=<서버와 같은 16자 이상 토큰>
export CENTRAL_HOST=<중앙 서버 IP>
export ARDUINO_PORT=/dev/ttyUSB0
# 선택: AUTO_EJECT_ENABLED=1 (NG 자동 배출), YOLO_CONF=0.70
python3 dual_camera_server.py
```

> 학습된 가중치(`best_v3.pt`)와 측면 검사 기준 이미지는 원본 자료에 포함되어 있지 않아 저장소에 올리지 않았습니다.

## 내 담당 (노종헌)

### 1. YOLO 타이어 불량 검사

- **카메라 설치 및 영상 취득 환경 구성**: Raspberry Pi + ELP USB 카메라를 상단 수직 촬영으로 설치하고, 타이어와 휠의 손상 부분이 함께 보이도록 배치. 1280×720 해상도, 자동 초점을 끄고 수동 초점(304)으로 고정해 초점 변화에 따른 화질 저하를 줄임
- **판정 기준 정의**: 고무 타이어와 휠의 손상 상태를 기준으로 `NORMAL / WHEEL_DAMAGE / TIRE_DAMAGE / BOTH_DAMAGE` 4개 클래스 정의
- **데이터 수집·라벨링**: 현장 컨베이어에서 이미지 800장 촬영 → 데이터 검수 → LabelImg 바운딩 박스 라벨링 → YOLO 학습 데이터 구성 (Train 640 / Validation 120 / Test 40)
- **YOLO11n 학습**: 200 Epoch, Image Size 640, Batch 16 (RTX 4070 Ti SUPER), 최종 가중치 `best_v3.pt`
- **성능 평가**: 학습 그래프·Confusion Matrix로 클래스별 오인식 분석(NORMAL이 TIRE_DAMAGE로 오분류되는 경향 확인), 별도 테스트 데이터 40장에서 **mAP50 99.5%, mAP50-95 88.5%**
- **Raspberry Pi 실시간 검출**: 경량 YOLO11n 모델로 Raspberry Pi CPU에서 실시간 검출, 실제 컨베이어에서 정상/불량 타이어 구분

### 2. 판정 통합 · 서보 배출 · NG 이미지 TCP 전송 (`RaspberryPi/tire_line_controller.py`)

- 측면 OpenCV 검사 결과와 상단 YOLO 검출 결과를 하나의 타이어 단위로 매칭해 최종 OK/NG 판정
- 타이어가 검사 위치에 정지하면 YOLO로 재판정해 오검출을 줄임
- NG 판정 시 상단·측면 원본 이미지를 날짜/제품별 폴더에 저장
- 서보모터 기반 불량품 자동 배출 (`AUTO_EJECT_ENABLED`)
- 검사 결과·NG 이미지 정보를 TCP/IP로 중앙 서버에 전송해 MFC 검사 이력·NG 이미지 화면에서 확인

## 팀원 역할

| 이름 | 담당 |
| --- | --- |
| 김초아 (팀장) | MFC 생산 대시보드·통계·일일 보고서, SQLite DB 설계·연동 및 시스템 코드 통합, 컨베이어·릴레이 비상정지 회로, TCP/IP 및 MFC 검사 이력·NG 이미지, WinForms 장비 제어 |
| 조시현 (부팀장) | 컨베이어 구동·정지 및 Raspberry Pi 자동 검사 흐름, OpenCV 기반 A·B형 타이어 무늬 구분 및 파손 검사, WinForms 자동·수동 모드 및 장비 상태 연동, MFC 설비 모니터링·이벤트 로그 |
| 노종헌 | 카메라 설치·촬영 및 YOLO 불량 검사, 서보모터 기반 불량품 자동 배출, TCP/IP 및 MFC 검사 이력·NG 이미지 |
| 노원종 | RGB LED·부저 및 서보모터 제어, WinForms TCP/IP 통신, MFC 인수인계, 실행 프로그램·소스 분리 |
| 유동호 | RGB LED·부저 및 서보모터 제어, MFC TCP/IP 통신 및 실시간 채팅, Heartbeat 기반 장비 연결 상태 감지 |
