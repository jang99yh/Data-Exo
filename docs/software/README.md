# software

- 최종 갱신: 2026-12-14
- 출처: 소프트웨어 프로젝트 "Data Exo simple(소프트웨어)" 스레드 5개와 원 프로젝트 대화 4개 (2026-10-11~12-08). 각 문서 머리말 참조
- 담당: software

소프트웨어 프로젝트("Data Exo simple(소프트웨어)")가 관리하는 폴더. 작성 규칙은 루트 CONVENTIONS.md.

## 문서 목록

| 문서 | 내용 |
|---|---|
| [01_system-overview.md](01_system-overview.md) | 전체 데이터 흐름, 버전 구성 |
| [02_firmware.md](02_firmware.md) | STM32 펌웨어 버전, 핀, SPI, 오류 판정, 진단 줄, LED, 수정 이력, HardFault |
| [03_protocol-pc-receiver.md](03_protocol-pc-receiver.md) | 데이터 줄 형식, ERR 의미, 수신 프로그램, 기록 파일 |
| [04_visualization.md](04_visualization.md) | Visualize_Unified, 로봇/손 모델, 관절 표시 범위, 충돌 검사 |
| [05_hand-retargeting.md](05_hand-retargeting.md) | MANUS 입력 손 리타겟팅 4방식, 보정, GeoRT 재구현 |
| [06_test-log.md](06_test-log.md) | 날짜순 시험과 디버깅 기록 |
| [07_open-issues.md](07_open-issues.md) | 미해결 문제, [미확인] 값, [충돌] 값 |
| [08_spi-distribution-pcb.md](08_spi-distribution-pcb.md) | SPI 분배 PCB (하드웨어 성격, hardware 확인 필요) |

## 하드웨어 문서가 언급한 소프트웨어 항목의 처리

| 항목 | 처리 |
|---|---|
| Visualize_Unified `exoskel.js` 기준 좌표계 | 이 프로젝트 기록에 없음 [미확인] (04) |
| `config.json` `exo_geom` 링크 치수 | 이 프로젝트 기록에 없음 [미확인] (04) |
| `exo_kinematic_fig.py` | 이 프로젝트 기록에 없음 [미확인] |
| 펌웨어 `ethernetif.c:781` HardFault | 767과 PC 0x0800A948 기록 있음 [충돌] (02) |
| UDP 192.168.1.10 -> 192.168.1.100:5005 | 보드 IP 2026-12-07 .50으로 변경 [충돌] (02) |
| 측정 속도 33 / 100 / 26~53 Hz | 펌웨어 100 Hz, 수정 후 15분 100.4 Hz, 수정 전 30분 경과 시 27 Hz (06) |
