# 시각화 프로그램 Visualize_Unified

- 최종 갱신: 2026-12-14
- 출처:
  - S1: 프로젝트 스레드 '양팔용 Nucleo 펌웨어 정리' 2026-12-03
  - S2: 프로젝트 스레드 '양팔 펌웨어 ETH 버전 관리' 2026-12-07~08
  - S4: 프로젝트 스레드 '시각화에 로봇 충돌 처리 추가' 2026-12-03~08
  - 외부 저장소와 라이브러리 이름, 라이선스: 대화에서 인용 (references.md 4절)
- 담당: software

## 1. 위치와 구조

- 위치: `DataExo_SIMPLE\Visualize_Unified` [확정] (S1)
- 입력 설정: `config.json`의 `exo.mode` (`serial` 또는 `udp`). 시리얼 대안 포트 예시 COM6 [확정] (S1, S4)
- 주요 파일 [확정] (S4):
  - `vu/exo.py`: 엑소 수신과 줄 처리 (03_protocol-pc-receiver.md)
  - `vu/manus.py`: MANUS 장갑 Ergonomics 수신
  - `vu/common.py`: 관절 표시 범위 `JLIMITS`
  - `web/js/app.js`, `hands.js`, `models.js`, `collision.js`, `geort_core.js`: 웹 3D 화면, 손 모델, 충돌 검사, GeoRT 추론
- hardware 문서가 언급한 `exoskel.js`의 기준 좌표계와 `config.json` `exo_geom` 링크 치수는 이 프로젝트 기록에서 다루지 않았다 [미확인]

## 2. 채널 진단 창

- 채널별: 통신 OK/ERR, NORESP, 자석 상태, AGC, MAG, raw, 누적 실패(`err_seen`), [reset] 버튼 [확정] (S1)
- `!` 표시는 OCF=0 [확정] (S1)
- 고장 횟수와 리셋 원인 표시 (ETH `#S`, `#F`) [확정] (S1)

## 3. 관절 표시 범위 (`vu/common.py` `JLIMITS`) [확정] (S4)

| 관절 | 코드상 이름 | 범위 (deg) |
|---|---|---|
| J1 | | -170 ~ 170 |
| J2 | | -115 ~ 115 |
| J3 | | -90 ~ 90 |
| J4 | | -70 ~ 150 |
| J5 | | -90 ~ 90 |
| J6 | wrist pitch | -60 ~ 60 |
| J7 | wrist roll | -40 ~ 40 |

- 범위를 벗어나면 빨강, 통신 실패는 "ERR", G1 관절 한계 초과는 주황 밑줄 [확정] (S4)
- 이 범위는 화면 표시용이다. hardware/01 가동범위(J6 -30~30, J7 신전 30 / 굴곡 60)와 목적이 다르다.
- [충돌] J6/J7 이름:

| 출처 | J6 | J7 |
|---|---|---|
| 코드 `vu/common.py`, S1 요약 | Y축, wrist pitch | X축, wrist roll |
| hardware/01 (KROS 초안에서 바로잡은 값) | Y축, 요측/척측 편위 | X축, 굴곡/신전 |

- 축(Y, X)은 같고 이름만 다르다. 논문에는 hardware/01 이름을 쓰고 코드 이름은 정정 대상으로 본다 [추정].

## 4. 로봇과 손 모델 (2026-12-03) [확정] (S4)

| 로봇 | 손 |
|---|---|
| Unitree G1 | Tesollo DG-5F-M, DG-5F-M (short), DG-5F-S, Inspire RH56DFQ, Unitree Dex3-1 |
| KIDA | Tesollo 손 3종 |

- 손 없는 G1은 목록에서 제거. 로봇별로 선택이 저장된다.
- KIDA는 기본 손을 DG-5F-M short로 바꿨다. 영점 자세 손끝 차이 0.5 mm 이하 [확정] (S4)
- DG-5F-M과 short는 장착부에서 손바닥까지 오프셋만 다르다(z 69.8 mm 와 22 mm). 손가락은 같다 [확정] (S4, URDF 비교). 기록에 4 mm 와 4.5 mm 쌍도 있으나 어느 축인지 불분명 [미확인]
- 가정 [추정] (S4):
  - G1에 Tesollo를 다는 위치는 공식 자료가 없어 가정했다.
  - DG-5F-S는 DG-5F-M 공식을 그대로 쓴다.
  - Dex3-1 매핑은 자체 정의다.
- KIDA 관련 자료는 공개 승인 전 자료일 수 있어 모델 세부는 적지 않는다 (CONVENTIONS 5절).
- 리타겟팅 방식은 05_hand-retargeting.md.

## 5. 충돌 검사 (2026-12-04~08)

### 5.1 조사 [확정] (S4)

- RViz는 충돌을 처리하지 않는다. MoveIt은 FCL 충돌 검사, 허용 충돌 행렬(ACM), 자기 충돌 검사를 쓴다.
- Tesollo DG-5F URDF의 충돌 형상은 시각 STL과 같다 (28/28).
- `dg5f_moveit_config` SRDF는 35쌍을 제외한다 (인접 29, 충돌 불가 6).
- GeoRT의 충돌 손실 가중치는 0이고 "integration pending"이다.
- MuJoCo의 볼록 껍질 처리와 부모-자식 제외 규칙은 기억에 의한 설명이며 원문을 확인하지 않았다 [미확인].

### 5.2 구현 [확정] (S4)

- 모드 3개:
  - off: 검사 안 함
  - show: 겹친 부위 강조
  - block: 관절별로 멈춤, 입력 자세는 주황 반투명으로 표시
- 기록 데이터는 원래 명령값을 그대로 남긴다. 충돌 처리는 화면에만 적용된다.
- "손 안쪽 포함" 체크박스가 있다. 시작할 때 초기화에 1~2 s 걸린다.
- 라이브러리: three-mesh-bvh 0.10.0 (MIT), `intersectsGeometry` 사용, 저장소에 포함(vendored).
- 제외 쌍 기준:
  - 같은 강체
  - 인접 관절 (1관절)
  - 몸통 고정 쌍
  - 모든 관절 0 자세에서 이미 겹치는 쌍
  - Tesollo SRDF도 인접 쌍 제외 기준을 쓴다.
- 감축 메시를 충돌용으로 쓰고, 결과를 재사용한다.
- 표면 교차만 검사한다. 한 메시가 다른 메시 안에 완전히 들어간 경우는 놓친다.
- KIDA 몸통은 메시 하나로 처리한다.

### 5.3 시험 결과 (테스트 환경, 사용자 PC 미측정) [확정] (S4)

| 항목 | 결과 |
|---|---|
| block 잔여 겹침 | 900 프레임 x 3 조합(KIDA+DG-5F-M short, G1+DG-5F-M, G1+Inspire)에서 0 프레임 |
| 감축 메시와 원본 메시 비교 (무작위 150 자세) | 잘못 추가 0, 놓침 120/2520 쌍 (약 5%) |
| 처리 시간 | show 4~5 ms, block 평균 4.5~6.4 ms (상위 5% 11~13 ms). 평균 9 ms 넘으면 한 프레임 걸러 검사 |
| 손 내부 겹침 비율 (GeoRT 샘플 1166 프레임을 각도로 변환, 실제 MANUS 아님) | Tesollo 공식 51%, 회귀 보정 66%, GeoRT 68%, 직접 매핑 93% |
| G1+DG-5F 차렷 자세 | 손이 골반/허벅지와 56쌍 겹침 (장착 위치 가정에 의존) |
| KIDA 0 자세 | 겹침 없음 |

- 사용자 PC에서의 처리 시간과 실제 장갑 입력 시험은 기록이 없다 [미확인].

## 6. 기타 기능

- 보정 프로파일 이름 바꾸기 (파일명, 내부 이름, 저장된 설정 함께 변경). 기본 프로파일은 바꿀 수 없다 [확정] (S4)
- 작업 전 백업 폴더: `backup_before`, `backup_before_collision` [확정] (S4)
