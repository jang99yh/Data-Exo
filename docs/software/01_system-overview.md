# 소프트웨어 전체 구성과 데이터 흐름

- 최종 갱신: 2026-12-14
- 출처:
  - S1: 프로젝트 스레드 '양팔용 Nucleo 펌웨어 정리' 2026-12-03 (2026-11-01~11-25 대화 요약)
  - S2: 프로젝트 스레드 '양팔 펌웨어 ETH 버전 관리' 2026-12-07~08
  - S3: 프로젝트 스레드 '양팔 펌웨어 USB 버전 관리' 2026-12-07
  - S4: 프로젝트 스레드 '시각화에 로봇 충돌 처리 추가' 2026-12-03~08
  - C1: 원 프로젝트 대화 '엑소스켈레톤 배선 및 코드 정리' 2026-11-09
  - C4: 원 프로젝트 대화 '마이크로5핀 보드 전력 공급' 2026-10-11
  - ST UM2407 (STM32H7 Nucleo-144 사용자 매뉴얼), AS5048A 데이터시트 (대화에서 인용, 이 문서 작성 시 원문 재대조 안 함)
- 담당: software

## 1. 데이터 흐름

```
엔코더 14개 (오른팔 R1~R7, 왼팔 L1~L7)
  -> SPI1 공용 버스 + 채널별 CS
  -> NUCLEO-H753ZI 펌웨어 (10 ms 주기, 14채널 순차 읽기)
  -> (ETH 버전) UDP 5005 -> PC 192.168.1.100
     (USB 버전) CN13 USB CDC 가상 COM 포트
  -> PC 수신 (Visualize_Unified `vu/exo.py`, 또는 확인용 `read_encoder_14ch*.py`)
  -> 3D 시각화, 로봇/손 리타겟팅, CSV 기록
```

## 2. 구성 요소별 상태

| 구성 | 내용 | 상태 | 출처 |
|---|---|---|---|
| 엔코더 | AS5048A, 14개 | [확정] 사용자 대화와 펌웨어 코드 기준. hardware/03은 모델명 미확인으로 기록 [충돌] | S1, C4 |
| 보드 | NUCLEO-H753ZI (STM32H7, Cortex-M7) | [확정] 플래시 로그 "Board: NUCLEO-H753ZI" | C1 |
| 버스 | SPI1 공용, CS 14개 | [확정] | S1 |
| 주기 | `EXO_PERIOD_MS` 10, 즉 100 Hz | [확정] 코드 값. 실측은 02_firmware.md 7절 | S1 |
| 전송 (ETH) | UDP, PC 포트 5005 | [확정] | S1, S2 |
| 전송 (USB) | CN13 USER USB, CDC 가상 COM 포트 | [확정] | S1, S3 |
| 보드 IP | 192.168.1.10 에서 192.168.1.50 으로 변경 (2026-12-07) | [충돌] hardware/03은 .10 | S2 |
| PC IP | 192.168.1.100 / 255.255.255.0 | [확정] | C1 |
| 보드 전원 | CN1 (ST-LINK USB) 5 V | [확정] | C1, C4 |
| PC 수신/시각화 | Visualize_Unified (Python 백엔드 + 웹 3D 화면) | [확정] | S4 |

## 3. 버전 구성

| 버전 | 데이터 경로 | 펌웨어 폴더 | 비고 |
|---|---|---|---|
| V1 (USB) | CN13 USB | `DataExo_7DOF_2arm\DataExo_7DOF_2arm_STM` | 원본 USB 버전 |
| V2 (ETH) | RJ45 (CN14) UDP | `DataExo_7DOF_2arm_ETH_STM` (프로젝트명 `DataExo_7DOF_2arm_ETH`) | 주 사용 버전 |
| USB v1.1 | CN13 USB | `DataExo_7DOF_2arm_USB_v1.1` | 2026-12-07 V1을 복사해 ETH의 엔코더 코드 적용 |

- 엔코더 배선(점퍼선)은 V1과 V2가 같고 케이블만 다르다 [확정] (C1)
- 이더넷 핀(PA1, PA2, PA7, PC1, PC4, PC5, PG11, PG13, PB13)은 보드 내부에서 RJ45로 연결되며 CS 핀과 겹치지 않는다 [확정] (S1, C1)
- 세부는 02_firmware.md.

## 4. 문서 목록

| 문서 | 내용 |
|---|---|
| 02_firmware.md | 펌웨어 버전, 핀, SPI, 오류 판정, 진단 줄, LED, 수정 이력 |
| 03_protocol-pc-receiver.md | 데이터 줄 형식, ERR 의미, 수신 프로그램, 기록 파일 |
| 04_visualization.md | Visualize_Unified 구조, 로봇/손 모델, 관절 표시, 충돌 검사 |
| 05_hand-retargeting.md | MANUS 장갑 입력의 로봇 손 리타겟팅 4가지 방식과 보정 |
| 06_test-log.md | 날짜순 시험과 디버깅 기록 |
| 07_open-issues.md | 미해결 문제와 미확인 값 |
| 08_spi-distribution-pcb.md | SPI 분배 PCB (하드웨어 성격, 이 프로젝트에서 작업) |
