# Changelog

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
