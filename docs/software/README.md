# software

- 최종 갱신: 2026-12-13
- 담당: software

소프트웨어 프로젝트("Data Exo simple(소프트웨어)")가 채울 폴더. 작성 규칙은 루트 CONVENTIONS.md.

## 하드웨어 문서에서 이미 언급된 소프트웨어 항목 (소프트웨어 측 확인 필요)

- Visualize_Unified `exoskel.js`: 기준 좌표계 {0} 정의 (어깨 바 중심, X 전방, Y 좌측, Z 위)
- `config.json` `exo_geom`: 링크 치수 (hardware/01 4절과 값 충돌)
- `exo_kinematic_fig.py`: 논문용 기구학 그림
- 펌웨어 `ethernetif.c:781` 근처 HardFault 추정
- UDP 192.168.1.10 -> 192.168.1.100, 포트 5005
- 측정 속도: 데모 33 Hz, 논문 100 Hz, 11/16 수신 26~53 Hz [충돌]

## 권장 문서 목록 (예시, 실제 구성은 소프트웨어 프로젝트가 결정)

- 01_system-overview.md - 데이터 흐름 (엔코더 -> 보드 -> UDP -> PC -> 저장/시각화)
- 02_firmware.md - STM32 펌웨어 구조, 패킷 형식
- 03_pc-receiver.md - 수신, 동기화, 저장 형식
- 04_visualization.md - Visualize_Unified
- 05_retargeting-learning.md - 로봇 적용, 학습 (RA-L 대상)
- 06_open-issues.md
