# 참고문헌

- 최종 갱신: 2026-12-13
- 출처: Claude 대화 'T-MECH 논문 조사', '로봇학회 논문 초안', '휴머노이드 매니퓰레이션 불가능 자세', 'KIST ISD 과제 자료' 2026-12-08 정리
- 담당: 공동

상태 표기는 CONVENTIONS.md 3절. [미확인] 항목은 원문 확인 전 인용 금지.
이 목록의 서지는 대화 정리본에서 옮긴 것이다. 투고 전 DOI로 한 번 더 대조한다.

## 1. T-MECH 관련 14편 (Crossref/OpenAlex로 확인)

로컬 폴더: `데이터엑소로 논문쓰기\참고용논문\T-MECH논문` (01~14번)

| No | 문헌 | 상태 | 비고 |
|---|---|---|---|
| 01 | Zoss 2006, BLEEX | [확정] | |
| 02 | Perry 2007, CADEN-7 | [확정] | |
| 03 | Gupta 2006 | [확정] | |
| 04 | Cui 2017, CAREX-7 | [확정] | |
| 05 | Trigili 2019, NESM | [확정] | |
| 06 | Cheng 2025, Homo-Hetero Teleoperation | [확정] | 연관성 1순위, 직접 비교 대상 |
| 07 | Jung & Bae 2015 | [확정] | 연관성 2순위 |
| 08 | Dunkelberger 2022, MAHI Open | [확정] | |
| 09 | Wang 2022 | [확정] | PDF 미확보 |
| 10 | Kim 2019, DFM-Net | [확정] | 엑소가 아닌 센싱 슈트 |
| 11 | Liu 2025 | [확정] | |
| 12 | Lee 2025 (아주대) | [확정] | |
| 13 | Huang 2025, DIH-Tele | [확정] | |
| 14 | Qiao 2026 | [확정] | Early Access, PDF 미확보 |

## 2. 기타 서지 확인 문헌

- Yoshikawa, Int J Robot Res 4(2):3-9, 1985 [확정] (KROS 논문 인용)
- Meng et al., Technology and Health Care 30(5):1167-1182, 2022 [확정] (KROS 논문 미인용)
- arXiv: NuExo 2503.10554, AirExo 2309.14975, AirExo-2 2503.03081, GELLO 2309.13037 [확정]
- ANYexo 2.0, IEEE T-RO 2023: https://research-collection.ethz.ch/handle/20.500.11850/584411 [확정]
- Carmichael & Liu, FSR 2013: https://opus.lib.uts.edu.au/bitstream/10453/33571/1/FSR2013.pdf [확정]

## 3. 이름만 언급된 문헌 [미확인]

- Christensen & Bai, Harmony, NESM-gamma, Atkins/Chang/Lee (2024), Dezman et al., HOMIE, H2O, Perry/Powell/Rosen (2009)
- HumanoidExo (저자 전체 미확인)
- Naf 리뷰 (연도 2018/2019, DOI 미확인)
- Unitree G1, GR-3 사양 (제조사 페이지 미확인)

## 4. 소프트웨어 문서가 인용한 자료 (software 추가, 2026-12-14)

출처: docs/software/ 01~08 문서. 원문 링크와 버전은 소프트웨어 프로젝트 대화에서 옮긴 것이다.

| 자료 | 용도 | 상태 | 비고 |
|---|---|---|---|
| ST UM2407, STM32H7 Nucleo-144 boards (MB1364) User Manual | 핀맵, 솔더브리지, 전원 | [확정] | 대화에서 Rev 6 인용, hardware/03과 같은 문서 |
| ams AS5048A 데이터시트 (`AS5048_DS000298_4-00-1100510.pdf`, 프로젝트 폴더) | SPI 사양, 전원 구성, 전류 15 mA | [확정] | 로컬 파일 |
| AMS1117 데이터시트 | LDO 입출력 전압차 | [미확인] | 판번호 미기록 |
| Tesollo `tesollo_model`, `dg5f_ros2` (`manus_retarget.py`), `dg5f_moveit_config` | 손 모델, 리타겟팅 공식, SRDF | [미확인] | BSD-3. 저장소 URL과 커밋 미기록 |
| Tesollo `tesollo_teleoperation` (`hand_retargeting.py`, 보정 행렬) | 회귀 보정 | [미확인] | 라이선스 없음, 재배포 금지 |
| GeoRT 저장소 | 기하 기반 손 리타겟팅 | [미확인] | CC BY-NC 4.0. 논문 서지 미확인 |
| Unitree `unitree_ros` | G1, Dex3-1 모델 | [미확인] | BSD-3 |
| three-mesh-bvh 0.10.0 | 브라우저 메시 충돌 검사 | [미확인] | MIT |
| MoveIt (FCL, ACM), MuJoCo 문서 | 충돌 처리 조사 | [미확인] | 원문 대조 안 함 |
