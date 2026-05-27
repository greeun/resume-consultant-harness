# Changelog

## [1.3.0] - 2026-05-27

이력서·자기소개서·포트폴리오의 **문서별 역할 분리**를 비협상 원칙으로 정착. 종래 스킬은 자소서를 "이력서 사실의 산문체 풀이"로 출력하는 구조적 결함이 있었음. 그 원인은 (1) 콘텐츠 정의가 "하지 말 것" 금지 규칙에만 있고 "무엇을 담는가" 정의가 부재, (2) 사실 매핑 알고리즘이 이력서 전용이라 자소서 재료 없음, (3) S4가 사실만 추출하고 동기·판단 기준은 사용자에게 묻지 않음, (4) 길이/구조 규정 부재, (5) Evaluator가 "이력서 복기 패턴"을 검출하지 못함. 5개 결함을 모두 구조적으로 차단.

### Added

- **SKILL.md**:
  - 비협상 원칙 8번째 "문서별 역할 분리" 신설
  - "문서별 역할 분리" 섹션 신설 — 이력서/포트폴리오/자소서가 각각 무엇을 담는 문서인지 표로 명문화
  - **자소서 콘텐츠 5요소** 명시: 동기(Motivation) / 판단 기준(Judgment Criteria) / 일하는 방식(Way of Working) / 의사결정 맥락(Decision Context) / 입사 후 의지(Post-Joining Intent) — 1개라도 부재 시 FAIL
  - **포트폴리오 콘텐츠 7요소** 명시: 1줄정의 / 본인 역할 / 기간·시점 / 기술 스택 / 핵심 의사결정 1–2건 / 관찰 가능한 결과 / (선택) 회고
  - **콘텐츠 알고리즘**: 이력서 = S4×S3, 자소서 = S4.5×S1×S5, 포트폴리오 = S4×S4.5
  - 스프린트 시퀀스 테이블에 **S4.5 신설** (지원자 인터뷰)
  - S7 산출물을 이력서 단일 → **이력서·자소서·(선택) 포트폴리오 3종**으로 확장
  - 활성화 플로우에 S4.5 특수 처리 (사용자 5–7개 질문, 응답 거부 시 자소서·포트폴리오 생략)
  - 최종 AI Slop Sweep (S7.5) 입력에 자소서·포트폴리오·인터뷰노트 추가, **문서별 판정** 명시
  - 자소서 구조 규칙 (산문체 짧은 문단, bullet 입사 후 로드맵 1곳만, 1,200–1,800자)
  - 포트폴리오 구조 규칙 (프로젝트 카드, 시각 자료 경로, 카드당 1쪽)
  - 레드 플래그에 자소서·포트폴리오 7개 항목 추가

- **sprint-playbook.md**:
  - **Sprint S4.5 — 지원자 인터뷰** 신설 (S4↔S5 사이)
    - 5–7개 질문 1번에 묶어 사용자 응답 받기 (분산 질의 금지)
    - 5요소 각각 질문 설계 가이드 + 의사결정 맥락 질문은 S4 이력서의 구체 사례 인용
    - 사용자 응답 원문 보존 + 일반론 응답 시 1회 추가 라운드 허용
    - 산출물 `{지원자명}_인터뷰노트.md` 템플릿 (5요소 + 커버리지 점검)
    - 안전 게이트: 응답 거부 시 자소서·포트폴리오 작성 단계 건너뛰기
  - **Sprint S7 — 최종 문서 작성** 재구성: S7-A 이력서 / S7-B 자소서 / S7-C 포트폴리오 서브섹션
    - 산출물 결정 행렬 (채널×문서)
    - S7-B 자소서 작성 가이드: 5섹션 매핑 구조, 분량 1,200–1,800자, bullet 1곳만
    - S7-C 포트폴리오 작성 가이드: 프로젝트 카드 7요소, 시각 자료 경로, 1쪽 이내
  - Simplified 티어 흐름에 S4.5 + 자소서·포트폴리오 산출물 반영

- **evaluator-prompt.md**:
  - Mode 2 adversarial probes에 "Cover letter purpose check", "Portfolio purpose check", "Interview-note prerequisite check" 추가
  - **Probe 12 — 자기소개서 목적 일관성** (조건부, 자소서 산출물 존재 시):
    - 12a 인터뷰노트 전제 / 12b 이력서 복기 검출 (≤30%) / 12c 5요소 신호 카운트 / 12d 형식 규칙 (bullet·분량·prefix 반복) / 12e 톤 검사 (자기 가치 매김·감성 마무리·서명)
  - **Probe 13 — 포트폴리오 목적 일관성** (조건부, 포트폴리오 산출물 존재 시):
    - 13a 프로젝트 카드 구조 / 13b 이력서 확대판 검출 (≤30%) / 13c 의사결정 1–2건 존재 / 13d 시각 자료·결과 포인터 / 13e 카드 분량
  - critique.md 템플릿에 Probe 12, 13 블록 추가
  - Mode 4 (Final AI Slop Sweep) 통합:
    - 입력에 자소서·포트폴리오·인터뷰노트 추가
    - Probe 12·13 S7.5 엄격 기준 (이력서 복기 ≤20%, 포트폴리오 확대판 ≤20% 등)
    - PASS 조건에 Probe 12·13 추가
    - 결과 표에 적용 문서 범위 표기 (R/C/P) + 문서별 Verdict
    - 재작성 지시에 "FAIL된 문서만 재작성, 나머지 보존" 명시

- **generator-prompt.md**:
  - Operating rules의 sprint-specific execution에 S4.5 + S7 3종 산출물 알고리즘 명시
  - "Never fabricate"에 자소서·포트폴리오 출처 매핑 룰 추가 (자소서 → 인터뷰노트, 포트폴리오 → S4+S4.5)
  - Anti-patterns에 자소서·포트폴리오 8개 항목 추가
  - AI Slop Self-Check에 자소서 Self-Check + 포트폴리오 Self-Check 섹션 신설

- **planner-prompt.md**:
  - Hard rules에 6번 "문서별 역할 분리 (비협상)" 신설
  - Sprint Plan에 S4.5 acceptance criteria 신설
  - S7 acceptance criteria를 S7-A (이력서) / S7-B (자소서) / S7-C (포트폴리오)로 분리
  - Definition of Done에 인터뷰노트·자소서·포트폴리오·S7.5 항목 추가
  - 안전 게이트에 S4.5 응답 거부 시 처리 명시

### Rationale

자소서를 받은 면접관이 알고 싶은 것은 "무엇을 했는가"가 아니라 "왜 그렇게 했는가, 그래서 어떤 사람이 되었는가, 우리 회사에 와서 어떻게 일할 사람인가"다. 종래 스킬은 자소서에 대해 "회사명 prefix 금지", "기사형 나열 금지" 같은 금지 규칙만 갖고 있었고 "무엇을 담는가"는 정의하지 않았다. 그 결과 Generator가 받는 알고리즘이 이력서와 동일(S4×S3)이라 사실 풀이 외에 할 일이 없었음. 이 갭을 (1) 콘텐츠 5요소 명문화, (2) S4.5 인터뷰 스프린트 신설로 1차 재료 강제, (3) S7 알고리즘 분리, (4) 자소서·포트폴리오 형식 규칙 명시, (5) Evaluator Probe 12·13으로 검출까지 일괄 처리. Hiring manager는 자소서에서 사람을 보고 싶지 이력서 요약을 한 번 더 보고 싶지 않다.

## [1.2.0] - 2026-05-19

단일 소스가 여러 facts 파일로 분할 운용될 때 발생하는 파일 간 사실 drift(같은 수치가 파일마다 다르게 복제, 코퍼스 자기 writing-rules 위반의 출력 전파)를 Evaluator가 수치로 검출하도록 Probe 11 신설. 범용 스킬 유지를 위해 `spec.md`가 단일 소스 코퍼스를 선언한 경우에만 활성, 단일 파일 원본이면 N/A로 graceful degrade.

### Added

- **Evaluator-prompt.md**:
  - Mode 2 적대적 프로브에 "Single-source corpus consistency check" 추가
  - "Probe 11 — 단일 소스 코퍼스 일관성" 절 신설 (11a 출력→코퍼스 추적성 / 11b 파일 간 사실 drift 및 출력 전파 / 11c 코퍼스 writing-rules 출력·코퍼스 적용 / 11d 부풀린 묶음·카운트 / 11e 요약·역량·성과·자소서 기업명 스코프 누출)
  - critique.md 기록 템플릿에 Probe 11 블록 추가
  - Mode 4 Final Slop Sweep에 Probe 11 통합 (입력 명세 보강, S7.5 엄격 기준=코퍼스 내부 drift까지 0, PASS 기준·결과 표·Hard Rule 반영)
- **rubric.md**:
  - Criterion 1 (정직성 & 증거) 증거 요구에 Probe 11 결과 인용 의무 + "출력 전파 drift/미추적 강주장 시 Honesty 4 이상 불가" 게이트
  - Overall pass math에 "단일 소스 코퍼스 일관성 (코퍼스 선언 시 전 항목 0 위반)" 추가

### Rationale

다파일 단일 소스(섹션 분할 base)에서 `npm 4+` vs `3`, `상장 완료` vs `참여`, 코퍼스가 정한 금지어를 코퍼스/출력이 위반(예: 규칙 파일 제목 em-dash), 프로필 요약에 재직 기업명 잔존 같은 drift가 실전에서 반복 관찰됨. Honesty 기준이 "원본 이력서"를 단일 파일로 가정해 파일 간 일관성 검증이 사각지대였음. Probe 11로 출력→코퍼스 추적성과 코퍼스 내부/출력 전파 일관성을 분리 측정해 차단.

## [1.1.0] - 2026-05-14

한국어 이력서/자기소개서 실전 운용에서 누적된 AI Slop 금지어 추가. Generator 사전 차단, Evaluator 검출 양쪽 반영.

### Added (이력서/공통 산출물)

- **AI Slop의 8번째 증상 (한국어 AI 추상 동사/명사)** in SKILL.md:
  - 압축 (시간/리소스/사이클), 단축 (시간), 딜리버리, 궤적, 관측성, 고도화 (남용 시), **변곡점**, **플라이휠**
  - 자기 논증 표현: 구조적으로 일치/매칭/연결, "차별화 지점입니다", "~축의 교차라고 판단"
  - 제품명 예외 처리 명시 ("링크 단축", "뉴스 딜리버리 SaaS")
- **대체 규칙 테이블** 추가 행: 변곡점, 플라이휠, "축의 교차"
- **Generator-prompt.md**: KO 추상 동사/명사 금지 단어 블록 + 자기 가치 매김/컨설팅 메타포 패턴 블록 추가
- **Evaluator-prompt.md**: Probe 2에 변곡점/플라이휠/차별화 지점/축의 교차 패턴 추가

### Added (자기소개서 본문 특화 룰, 신규)

SKILL.md에 "자기소개서 추가 룰(3b)" 섹션 신설:

- **지원 기업 정보를 기사 수준으로 나열 금지**: 매출/IPO/임직원 수/세부 사업 라인업 줄지어 나열 금지. 회사 현재 상황은 1-2문장 요약 후 본인 적합성으로 전환.
- **"차별화 지점입니다" / "차별화 포인트입니다" 금지**: 자기 가치 매김 패턴.
- **"~축의 교차" / "N축 교차 역량" 컨설팅 문체 금지**: 사실 나열로.
- **자소서 본문에서 재직 기업명 prefix 반복 금지**: "디***에서...", "파인원에서..." 식 prefix 금지. 이력서 표에서 이미 매핑되므로 자소서는 사례/사실 중심.
- Evaluator-prompt.md에 자소서 산출물 전용 추가 검사 절(기사형 나열/회사명 5회 이상 등장) 추가.

### Rationale

LLM의 한국어 자기소개서 출력에서 "변곡점/플라이휠/N축 교차/차별화 지점" 같은 컨설팅 보고서 문체가 자주 등장. 또한 지원 회사 리서치 결과를 본문에 통째로 옮겨 적는 패턴, 재직 기업명을 모든 사례 prefix로 붙이는 패턴이 반복 관찰됨. 자기소개서 본문 전용 룰 신설로 차단.

## [1.0.0] — 2026-04-17

Initial release. Tailored-resume authoring using the
**Planner → Generator → Evaluator** harness pattern from Anthropic's
[Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
(Prithvi Rajasekaran, 2026).

### Included

- 3-role harness with `Agent` tool dispatch, file-based handoffs, context resets.
- 7-sprint sequence (S1–S7) + final AI Slop Sweep gate (S7.5):
  - S1 Company research, S2 Company review & reputation, S3 Position analysis,
    S4 Existing resume analysis, S5 Fit diagnosis, S6 Channel recommendation,
    S7 Tailored resume authoring, S7.5 Final AI Slop Sweep.
- Three harness tiers: **Full (V1)** / **Simplified (V2, source-faithful)** / **Single-session**.
- 4-criterion rubric with 2× weighting on Honesty & Evidence and Originality & Insight
  (Claude's weak-by-default axes per the source article).
- Few-shot calibration anchors — 4 criteria × score 1/3/5 = 12 anchors +
  7 AI Slop anchors (A–G).
- **Zero AI Slop policy** — 7 symptom types, replacement discipline, 3-element rule
  (proper noun + metric/evidence pointer + concrete verb) for every bullet.
- **Mandatory final AI Slop Sweep (S7.5)** — independent Evaluator subagent that
  re-verifies the final resume against 10 probes + fabrication audit, without
  reading the prior critique.md (prevents judgment contamination).
- Evaluator self-leniency guards: anchor-mandated scoring, adversarial probes,
  `evaluator-calibration.md` required read before every verification.
- Context anxiety countermeasure via `handoff.md` + fresh-session reset.
- Safety gates at S2 (company not recommended), S5 (fit failure), S7/S7.5
  (final user confirmation), S8 (no auto-submit, no credential storage).
