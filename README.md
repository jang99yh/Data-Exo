# data-exo

휴머노이드 팔 동작 데이터 수집용 7자유도 엑소스켈레톤(Data Exo)의 지식 저장소.
하드웨어 프로젝트와 소프트웨어 프로젝트가 같은 레포를 공유하고, 논문/보고서 작성 시 근거 자료로 쓴다.

- 소유: 장윤혁 (YunHyuk Jang)
- 작성 규칙: [CONVENTIONS.md](CONVENTIONS.md) (모든 문서는 이 규칙을 따른다)
- 다른 Claude 프로젝트와 공유하는 방법: [SHARING_PROMPT.md](SHARING_PROMPT.md)

## 구조

```
README.md                 # 이 파일. 전체 인덱스
CONVENTIONS.md            # 문서 형식, 확인 상태 표기, 출처 규칙
SHARING_PROMPT.md         # 다른 프로젝트 채팅에 붙여넣을 안내 프롬프트
docs/
  hardware/               # 기구, 전장, 센서, 펌웨어 하드웨어 측 (하드웨어 프로젝트 담당)
  software/               # 데이터 수집 SW, 시각화, 학습/제어 (소프트웨어 프로젝트 담당)
  papers/                 # 논문 로드맵, 투고 원고 요약, 참고문헌 (공동)
  reports/                # 과제 보고서, 학교 보고서 (공동)
  background/             # 선행연구, 문제 정의 조사 (공동)
```

## 문서 인덱스

### hardware
- [01_kinematics.md](docs/hardware/01_kinematics.md) - 7자유도 관절 구성, 좌표계, 링크 치수, 가동범위
- [02_mechanical-parts.md](docs/hardware/02_mechanical-parts.md) - POM 롤러 가이드, MANUS 슬라이더
- [03_electronics-power.md](docs/hardware/03_electronics-power.md) - NUCLEO-H753ZI 전원, 배터리, LED, 네트워크
- [04_open-issues.md](docs/hardware/04_open-issues.md) - 미해결 고장, 미확정 값, 할 일

### software
- [README.md](docs/software/README.md) - 소프트웨어 프로젝트가 채울 자리

### papers
- [roadmap.md](docs/papers/roadmap.md) - 투고 순서, 논문별 기여 분리
- [kros-2027.md](docs/papers/kros-2027.md) - KROS 2027 논문, RED Awards 포스터
- [references.md](docs/papers/references.md) - 서지 확인 상태별 참고문헌 목록

### reports
- [kist-isd.md](docs/reports/kist-isd.md) - KIST ISD 과제 자료
- [ust-field-report.md](docs/reports/ust-field-report.md) - UST 현장연구 보고서

### background
- [humanoid-infeasible-postures.md](docs/background/humanoid-infeasible-postures.md) - 휴머노이드/엑소 구조상 불가능 자세 조사

## 값이 서로 다른 항목 (논문 작성 전 반드시 확인)

| 항목 | 값과 출처 | 문서 |
|---|---|---|
| 상완/전완 길이 | config.json 0.29/0.26 m, 사진 보정 0.243/0.26 m, KROS 논문 234.25/244.25 mm | hardware/01 |
| 측정(샘플링) 속도 | 데모 화면 33 Hz, KROS 논문 100 Hz, 11/16 수신 기록 26~53 Hz | hardware/04 |
