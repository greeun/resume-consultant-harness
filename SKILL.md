---
name: resume-consultant-harness
description: 기업 맞춤 이력서를 Planner → Generator → Evaluator 하네스로 작성. Anthropic "Harness Design for Long-Running Application Development" (Prithvi Rajasekaran, 2026) 원칙 적용. 기업 리서치·기업 리뷰·포지션 분석·이력서 분석·적합성 진단·채용 채널 추천·맞춤 이력서 작성을 스프린트로 분할하고, 각 스프린트를 독립 Evaluator가 검증. 파일 기반 핸드오프·스프린트 계약·루브릭 평가·컨텍스트 리셋으로 자기평가 편향과 컨텍스트 불안을 구조적으로 차단. 트리거 — EN "resume harness", "job application harness", "tailored resume with evaluator", "multi-agent resume", "resume consultant harness". KO "이력서 하네스", "이력서 하네스 작성", "맞춤 이력서 하네스", "채용 하네스", "지원 이력서 하네스", "이력서 플래너 제너레이터", "이력서 자율 작성", "하네스로 이력서 작성", "이력서 컨설턴트 하네스", "이력서 멀티에이전트".
version: 1.0.0
---

# Resume Consultant Harness

기업 맞춤 이력서를 **Planner → Generator → Evaluator** 3-역할 하네스로 생성한다.
20년차 취업 컨설턴트 관점을 유지하되, 작성자(Generator)와 검증자(Evaluator)를 **구조적으로 분리**하여
자기평가 편향을 차단하고, 파일 기반 핸드오프로 역할 간 컨텍스트 누수를 막는다.

> 원문: Prithvi Rajasekaran, "Harness design for long-running application development", Anthropic, 2026-03-24.

---

## 이 하네스가 차단하는 두 가지 실패

1. **자기평가 편향 (Self-evaluation bias)**
   이력서 작성 중 동일 에이전트가 "잘 썼다"고 스스로 판정하면 과장·윤색·키워드 스터핑이 통과된다.
   Generator와 Evaluator를 **별도 서브에이전트**로 분리하여 구조적으로 차단한다.

2. **컨텍스트 불안 (Context anxiety)**
   분석·리서치가 누적되면 "충분히 썼다"며 이력서 섹션을 얄팍하게 마무리한다.
   각 스프린트 종료 시 `handoff.md`로 종결하고, 다음 스프린트는 **새 서브에이전트**로 시작한다.

---

## 비협상 원칙 8가지

1. **역할 분리 (GAN-style)** — Generator와 Evaluator는 반드시 다른 `Agent` 호출이다. 단일 세션이 두 역할을 연기하면 하네스가 아니다.
2. **파일 기반 통신만 허용** — 대화 이력·추론 흐름을 역할 간 공유 금지. `spec.md`, `sprint_contract.md`, `generator_report.md`, `critique.md`, `handoff.md`만이 유일한 채널이다.
3. **스프린트 계약 선협상** — 착수 전 Generator가 산출물과 관찰 가능한 검증 항목을 제안하고, Evaluator가 승인/수정한다. 합의 후에야 실제 작성 시작.
4. **컴팩션이 아니라 리셋** — 컨텍스트가 차오르면 압축하지 말고 `handoff.md`로 종료하고 신규 세션을 띄운다. 컴팩션은 불안을 제거하지 못한다.
5. **증거 기반 루브릭 평가** — Evaluator는 각 기준을 1–5로 채점하고 **증거**(리포트 인용·파일 경로·URL)를 첨부한다. "괜찮아 보인다"는 절대 통과 아니다.
6. **모든 하네스 구성은 가정을 인코딩** — 각 스프린트·검증 항목은 "모델이 혼자선 못 한다"는 가정이다. 사용자의 케이스가 간단하면 축약하라.
7. **AI Slop 제로 (Zero AI Slop)** — LLM 기본 문체(형용사 남발·추상 명사·보일러플레이트)는 이력서에서 **즉시 실패 요인**이다. 아래 "AI Slop 차단 정책"을 따른다. 이 원칙을 어긴 산출물은 다른 기준이 모두 5점이어도 FAIL이다.
8. **문서별 역할 분리** — 이력서·자기소개서·포트폴리오는 **다른 문서**다. 자소서가 이력서 사실의 산문체 풀이가 되거나 포트폴리오가 이력서의 확대판이 되면 FAIL이다. 아래 "문서별 역할 분리" 섹션을 따른다.

---

## 문서별 역할 분리 — 비협상

세 문서(이력서, 포트폴리오, 자기소개서)는 각기 다른 정보를 담으며 **콘텐츠가 겹치면 자동 FAIL**이다. 자소서 콘텐츠 5요소, 포트폴리오 카드 정의, 세 문서 콘텐츠 알고리즘, 인터뷰노트(S4.5) 부재 시 자소서·포트폴리오 작성 불가 규칙의 상세는 [references/document-roles.md](references/document-roles.md)에 있다. 이력서·자소서·포트폴리오를 작성/검증할 때 이 파일을 Read한다.

---

## AI Slop 차단 정책 — 비협상

LLM 기본 문체(AI Slop)는 이력서에서 즉시 탈락 사유다. AI Slop 8가지 증상(하나라도 보이면 FAIL), 대체 규칙, Generator bullet 강제 체크리스트(고유명사 + 수치/증거 포인터 + 구체 동사), Evaluator의 Adversarial Probe(치환 테스트, 금지어 grep, 전환어 밀도, 구체성 리터럴)의 상세는 [references/ai-slop-policy.md](references/ai-slop-policy.md)에 있다. Generator는 작성 시, Evaluator는 검증 시 이 파일을 Read하며, 프로브 결과는 `critique.md`에 수치로 기록한다.

---

## 최종 제출 문서 품질 규칙 (AI Slop 외 추가)

AI Slop 외에 최종 제출 문서에서 지켜야 할 규칙 — 하네스 내부 용어 누출 금지, 자기 논증 문체 금지, 기업명 노출 범위 제한, 자소서 추가 룰, 서명/마무리 금지, 구조 규칙(시간 역순, 이력서 bullet 선호, 자소서 산문체 1,200–1,800자, 포트폴리오 카드, 최종제출/하네스 폴더 분리) — 의 상세는 [references/final-doc-rules.md](references/final-doc-rules.md)에 있다. Generator는 작성 시, Evaluator는 검증 시 이 파일을 Read한다.

---

---

## 입력 수집 (하네스 가동 전 필수)

| 입력 | 필수 | 설명 |
|------|------|------|
| 기업명 | Y | 지원 대상 기업 |
| 리크루팅 URL | Y | 채용 공고 또는 채용 페이지 |
| 기존 이력서 경로 | Y | 파일(PDF/DOC/DOCX/MD/TXT) 또는 URL |
| 출력 포맷 | N | 기본 Markdown (PDF/DOCX/HTML/기업 지정 포맷 가능) |
| 출력 언어 | N | 기본 한국어 (영문 공고 시 자동 영어) |
| 하네스 티어 | N | `full` / `simplified` / `single-session` (아래 "하네스 티어" 섹션 참조) |

**작업 디렉터리**: 기본 `./resume-harness/{기업명}_{포지션명}/`. 사용자가 다르게 지정하면 그 경로.
완료 후 산출물 정리:
- `최종제출/` — `resume.md`, `cover-letter.md`, (선택) `portfolio.md`
- `하네스/` — `spec.md`, `critique.md`, `generator_report.md`, `final_slop_sweep.md`, `{지원자명}_인터뷰노트.md` (S4.5 산출물)

---

## 활성화 — 오케스트레이션 플로우

**이 지시는 Claude(당신)가 직접 따르는 것이며 서브에이전트가 아니다.**

```
1. 입력 확인
   - 위 표의 필수 입력 모두 수집. 누락 시 사용자에게 1회 질문.
   - 작업 디렉터리 확정.

2. Planner 서브에이전트 디스패치
   - 프롬프트: references/planner-prompt.md 전체 + {사용자 입력}
   - 종료 시그널 대기: `SPEC_READY: spec.md`
   - spec.md를 사용자에게 보여주고 진행 승인 대기. **승인 없이는 다음 단계 금지.**

3. 스프린트 루프 (각 스프린트마다):
   a. Generator 디스패치 (컨트랙트 제안 모드)
      - 입력: spec.md + 현재 스프린트 번호
      - 출력: sprint_contract.md 제안
      - 시그널: `CONTRACT_PROPOSED: sprint_contract.md`

   b. Evaluator 디스패치 (컨트랙트 검토 모드)
      - 입력: spec.md + sprint_contract.md
      - 출력: 승인 또는 수정 요구
      - 시그널: `CONTRACT_APPROVED` | `CONTRACT_REVISION`
      - 수정 요구 시 (a)로 회귀. 최대 2회.

   c. Generator 디스패치 (실행 모드, 새 세션)
      - 입력: spec.md + 승인된 sprint_contract.md + (이전 스프린트의 관련 산출물)
      - 출력: 스프린트 산출물 + generator_report.md
      - 시그널: `READY_FOR_QA: generator_report.md`

   d. Evaluator 디스패치 (검증 모드, 새 세션)
      - 입력: spec.md + sprint_contract.md + generator_report.md + 산출물 파일들
      - 출력: critique.md (Verdict, 루브릭 점수+증거, 블로킹 이슈, 다음 포커스)
      - 시그널: `CRITIQUE_READY: critique.md`

   e. 판정:
      - PASS → handoff.md 작성 후 다음 스프린트 (새 Generator 세션으로)
      - FAIL → Generator 새 세션으로 재작성 (spec.md + sprint_contract.md + critique.md만 전달)
      - 반복 상한(기본 5–15. 원문 "5 to 15 iterations per generation" 준수. Dutch 뮤지엄 iter 10 도약을 차단하지 않도록 하한 5가 아니라 **상한 15까지 허용**. 5에서 PASS면 조기 종료) 초과 시 사용자에게 에스컬레이션. 절대 조용히 멈추지 말 것.

   **S4.5 특수 처리 (지원자 인터뷰)**:
   - S4.5의 (c) 단계는 Generator가 **사용자에게 직접 5–7개 인터뷰 질문을 던지고 응답을 받는 것**이 핵심. WebFetch·검색이 아니라 사용자 응답이 1차 데이터.
   - 사용자 응답 수신 후 Generator가 `{지원자명}_인터뷰노트.md`로 구조화.
   - Evaluator는 인터뷰노트가 자소서·포트폴리오 5요소 재료를 모두 커버하는지 검증.
   - 사용자 응답이 너무 짧거나 일반론적일 때 Generator는 같은 주제로 1회 추가 질문 허용 (총 2-라운드까지).

4. 마일스톤마다 사용자 보고
   - spec 승인 / 각 스프린트 PASS / 전체 완료 / 블로킹
   - 세부 내부 토론은 공유하지 않는다.

5. 안전 게이트 (Sprint S2 기업리뷰 비권장 / Sprint S4.5 인터뷰 응답 부재 / Sprint S5 적합성진단 부적합 시)
   - 사용자에게 계속 진행할지 명시적으로 확인.
   - S4.5에서 사용자가 응답 거부·생략을 명시한 경우: 자소서·포트폴리오 작성 생략하고 이력서만 진행 (사용자 확인 필수).

6. **최종 AI Slop Sweep (S7 PASS 직후 필수 게이트)**
   - S7이 PASS 되어도 **완료 선언 금지**. 바로 전용 Evaluator를 디스패치한다.
   - 이 세션은 S7 Evaluator와 반드시 **다른 서브에이전트**이며, `critique.md`를 읽지 않는다.
     (기존 Evaluator의 판정에 감염되어 관대해지는 것을 막는다.)
   - 입력: `spec.md`, S7 산출물 **3종 모두** (이력서·자소서·(있다면) 포트폴리오), 원본 이력서 경로, `{지원자명}_인터뷰노트.md`, `sprint_contract.md` (S7).
   - 프롬프트: `references/evaluator-prompt.md`의 **Mode 4 — Final AI Slop Sweep** 섹션.
   - 출력: `final_slop_sweep.md` (PASS / FAIL + 증거·수치). 이력서·자소서·포트폴리오 **각 문서별 판정** 포함.
   - 시그널: `SLOP_SWEEP_READY: final_slop_sweep.md`
   - FAIL 시: Generator 새 세션에 `spec.md + sprint_contract.md + final_slop_sweep.md`만 전달하여
     S7 산출물 재작성 (FAIL된 문서만 재작성). 재작성 후 반드시 다시 Slop Sweep 통과해야 한다. 최대 3회, 초과 시 사용자에게 에스컬레이션.

7. 전체 완료 후 최종 산출물 경로와 요약만 보고 (최종 Slop Sweep PASS 확인 포함).
```

---

## 스프린트 시퀀스 (Full 하네스)

| # | 스프린트 | 주 산출물 | 안전 게이트 |
|---|---------|-----------|-------------|
| S1 | 기업 리서치 | `{기업명}_기업리서치_리포트.md` | — |
| S2 | 기업 리뷰 & 평판 | `{기업명}_기업리뷰_리포트.md` | 비권장 판정 시 사용자 확인 |
| S3 | 포지션 분석 | `{기업명}_{포지션}_포지션분석_리포트.md` | — |
| S4 | 기존 이력서 분석 | `{기업명}_이력서분석_리포트.md` | — |
| **S4.5** | **지원자 인터뷰 (자소서·포트폴리오 재료 추출)** | `{지원자명}_인터뷰노트.md` | **사용자 응답 대기** (5–7개 질문) |
| S5 | 적합성 진단 | `{기업명}_{포지션}_적합성진단_리포트.md` | 부적합 판정 시 사용자 확인 |
| S6 | 채용 채널 추천 | `{기업명}_{포지션}_채용채널_추천.md` | 사용자 채널 선택 대기 |
| S7 | 최종 문서 작성 — 이력서·자소서·(선택) 포트폴리오 | `{기업명}_{포지션}_{채널}_이력서.{포맷}`, `{기업명}_{포지션}_자기소개서.{포맷}`, (선택) `{지원자명}_포트폴리오.{포맷}` | 최종 사용자 확인 |
| **S7.5** | **최종 AI Slop Sweep (전용 Evaluator)** | `final_slop_sweep.md` | **FAIL 시 S7 재작성, 통과 없이 완료 선언 금지** |
| S8 (옵션) | 브라우저 자동 입력 | 입력 완료 스크린샷 | 절대 자동 제출 금지 |

각 스프린트의 구체 가이드라인과 산출물 구조: [references/sprint-playbook.md](references/sprint-playbook.md)

---

## 하네스 티어 — 원문 V1/V2 충실 반영

원문(Anthropic, 2026)은 Opus 4.5에서 "sprint 구조를 전체 제거", Evaluator를 "스프린트별 채점이 아닌
끝에 단일 패스"로 이행했다. 우리 도메인에서도 3티어를 명시한다.

| 티어 | 구조 | Evaluator 패스 | 사용 모델 가정 | 권장 상황 |
|------|------|----------------|----------------|-----------|
| **Full (V1)** | Planner → Generator(스프린트 S1–S7, 각 스프린트별 컨트랙트 협상) → Evaluator(스프린트마다 채점) | 스프린트당 1회 (최대 7회+재작성) | Sonnet 4.5 또는 엣지 난이도 포지션 | 지원자 경력 복잡, 다채널 지원, 커리어 전환 검증 필수 |
| **Simplified (V2, 원문 준수)** | Planner(spec.md) → Generator(연속 실행, 스프린트 **제거**, 내부적으로 S1–S7의 동일 산출물 생성하되 **계속된 단일 세션**) → Evaluator **최종 단일 패스** | 전체에 1회 (+최대 2회 재작성) | Opus 4.5/4.6 | 중간 복잡도, 강한 모델 사용 가능 |
| **Single-session** | 단일 세션에서 Plan → Sprint Contract → Build → 자기 채점(가혹) | 없음 (자기 채점만, 원문 루브릭을 가혹하게 적용) | Opus 4.6 | 작은 범위, 빠른 초안이 목적 |

**Simplified 티어 작동 방식 (원문 "V2 harness" 그대로)**:
- Planner는 Full과 동일하게 `spec.md` 생성.
- Generator는 한 세션 안에서 S1→S7의 산출물 모두 순차 생성. **스프린트별 컨트랙트 협상 없음.**
  대신 `spec.md`의 Acceptance Criteria 전체를 자기 체크리스트로 사용.
- Evaluator는 모든 산출물이 생긴 후 **한 번만** 디스패치되어 전체를 채점 (원문 DAW 사례의 QA 라운드 1과 동치).
- FAIL 시 Generator가 spec.md + critique.md만 가진 새 세션으로 전체 재작성 (최대 2회).
- **최종 AI Slop Sweep (S7.5)는 티어 무관 필수**. Evaluator(루브릭 전체)가 PASS 되어도 별도 서브에이전트로 실행.

**Single-session 티어**:
- 서브에이전트 디스패치 없음.
- 같은 세션이 Planner·Generator·Evaluator를 연기하되, `references/evaluator-calibration.md`를 **반드시 참조하며 자기 채점을 기본값 +1 가혹**하게 적용.
- 자기평가 편향 위험을 사용자에게 명시적 고지한 후에만 실행.
- **예외: 최종 AI Slop Sweep는 Single-session에서도 반드시 독립 `Agent` 호출로 분리 실행**한다.
  이 한 단계는 티어 단순화의 예외이며, 자기평가 편향이 가장 크게 나타나는 지점이기 때문이다.

사용자가 명시하지 않으면 모델 자동 감지:
- Opus 4.6 사용 중 → Simplified 기본값
- Opus 4.5 사용 중 → Simplified 또는 Full (지원자 복잡도에 따라 물어봄)
- Sonnet 4.5 또는 그 이하 → Full 권장

---

## 역할 프롬프트

세 역할 모두 "이 대화를 본 적 없다"는 전제로 **자기 완결** 프롬프트이다.
서브에이전트 디스패치 시 해당 참조 파일 전체 + 이 스프린트에 필요한 입력 파일 목록만 전달한다.

- **Planner**: [references/planner-prompt.md](references/planner-prompt.md)
- **Generator**: [references/generator-prompt.md](references/generator-prompt.md)
- **Evaluator**: [references/evaluator-prompt.md](references/evaluator-prompt.md)

---

## 평가 루브릭

상세: [references/rubric.md](references/rubric.md)

| 기준 | 가중치 | 측정 대상 |
|------|--------|-----------|
| **정직성 & 증거 (Honesty & Evidence)** | 2× | 확인된 사실/추정 구분, 조작·과장 금지, 출처 인용 |
| **차별화 & 통찰 (Originality & Insight)** | 2× | 지원자 고유 스토리, 보일러플레이트 탈피, 지원자×포지션 특화 연결 |
| **JD-Fit (Position Fit)** | 1× | JD 키워드 반영, 역량 매칭, 갭 명시 |
| **장인정신 (Craft)** | 1× | 구조, 채널 양식 준수, 문장 정확성, 한/영 품질 |

통과 기준: 모든 기준 ≥4 AND 블로킹 이슈 0건. 하나라도 미충족이면 FAIL.

가중치 근거: Claude는 기본값으로 구조와 JD 키워드 매칭은 잘 한다. 반대로 "사실/추정 구분"과 "지원자 고유 스토리 구축"은 기본값으로 약하므로 2× 가중.

---

## 파일 핸드오프 계약

모든 통신은 파일이다. 서브에이전트 간 대화나 추론 공유는 금지한다.

```
작업 디렉터리: ./resume-harness/{기업명}_{포지션명}/

spec.md                   Planner → 모든 Generator/Evaluator
sprint_contract.md        Generator ↔ Evaluator (스프린트별 재생성)
generator_report.md       Generator → Evaluator (스프린트별 재생성)
critique.md               Evaluator → Generator (스프린트별 재생성)
handoff.md                종료 세션 → 신규 세션 (컨텍스트 리셋용)

스프린트 산출물:
  S1:   {기업명}_기업리서치_리포트.md
  S2:   {기업명}_기업리뷰_리포트.md
  S3:   {기업명}_{포지션}_포지션분석_리포트.md
  S4:   {기업명}_이력서분석_리포트.md
  S4.5: {지원자명}_인터뷰노트.md           ← 자소서·포트폴리오 콘텐츠 1차 재료
  S5:   {기업명}_{포지션}_적합성진단_리포트.md
  S6:   {기업명}_{포지션}_채용채널_추천.md
  S7:   {기업명}_{포지션}_{채널}_이력서.{포맷}
        {기업명}_{포지션}_자기소개서.{포맷}
        (선택) {지원자명}_포트폴리오.{포맷}
  S7.5: final_slop_sweep.md                ← 최종 AI Slop 게이트 (전용 Evaluator)
```

S7 재작성 시 직전 sweep 파일은 `final_slop_sweep_v1.md`, `final_slop_sweep_v2.md`로 보존한다.

스프린트가 FAIL로 재작성될 때는 sprint_contract.md와 critique.md를 **덮어쓰지 말고** 이전 버전을 `critique_v1.md`, `critique_v2.md`로 보존한다. 반복 추이를 평가할 증거로 쓴다.

---

## 모델별 가이드

원문 저자의 관찰을 도메인에 이식:

| 모델 | 컨텍스트 불안 | 추천 티어 | 비고 |
|------|---------------|-----------|------|
| **Sonnet 4.5** | 강함 — 조기 wrap-up 행동 | **Full** | 작은 스프린트, 공격적 Evaluator, 스프린트마다 firm 리셋 |
| **Opus 4.5** | 대부분 제거됨 | **Simplified** | 장시간 세션 일관성 유지. 원문이 "sprint 구조 전체 제거" 한 기준점 |
| **Opus 4.6** | 제거됨 + planning/long-context/debugging 향상 | **Simplified** 또는 **Single-session** | 2시간+ 빌드 유지 가능. 각 구성요소가 load-bearing인지 **하나씩** 제거해 측정 |

**일반 규칙**: 하네스의 모든 구성요소는 "모델이 혼자선 못 한다"는 가정을 인코딩한다. 모델 업그레이드 시 각
가정을 개별로 스트레스 테스트한다 — **한 번에 하나씩 제거**하고 영향을 측정. 원문 실험에서 급진적 단순화
(전부 동시 제거)는 재현 실패했고, 체계적 one-at-a-time 제거만 load-bearing 부품을 드러냈다.

참조: Anthropic, "Building Effective Agents" — *"find the simplest solution possible, and only increase
complexity when needed"*. 이 스킬도 이 원칙을 따른다. 사용자 케이스가 간단하면 Simplified로 시작하라.

## Evaluator 튜닝 루프

원문: *"It took several rounds of the development loop before the evaluator's grading became reasonable."*

Evaluator가 기본값으로 **너무 관대하거나 피상적**이라는 건 재현된 관찰이다. 여러 케이스를 돌리다 보면
Evaluator가 특정 결함을 반복해서 놓치는 패턴이 드러난다. 그 순간 해야 할 일:

1. **로그 수집**: 최근 3~5회 run의 `critique.md`와 실제 사용자 피드백(최종 이력서에 남은 결함)을 대조.
2. **판단 이탈 사례 발견**: Evaluator가 놓친 결함 유형 (예: "수치 근거 없는 과장 bullet을 통과시켰다", "채널 양식 어긋남을 Craft = 4로 줬다")을 나열.
3. **`references/evaluator-prompt.md` 또는 `references/evaluator-calibration.md` 업데이트**:
   - 놓친 결함 유형에 대한 명시적 검증 항목을 "Adversarial Probes"에 추가.
   - `evaluator-calibration.md`에 해당 결함이 "Score = 3 (FAIL 보더라인)" 앵커에 포함되도록 예시 추가.
4. **다음 run에서 재검증**. 여전히 놓치면 calibration 앵커의 점수를 한 단계 더 엄격하게 당김.

이 루프는 **사용자가 주도**한다. Evaluator 자신은 자기 관대함을 진단할 수 없다 (자기평가 편향의 원인 자체).

---

## 반복의 지혜

- **후기 창의적 도약 가능성**. 원문 사례에서 이터레이션 9까지 평범하던 디자인이 10에서 완전히 새 접근으로 재구성되었다. 이력서도 같다. 이터레이션 상한을 너무 공격적으로 두면 이 가능성을 죽인다. 상한 도달 시 조용히 멈추지 말고 사용자에게 에스컬레이션.
- **중간 이터레이션이 최종보다 나을 수 있다**. Evaluator는 critique.md에 "직전 버전보다 나빠진 점"을 함께 기록한다.
- **피벗은 근거로 정당화**. 후기 방향 전환은 critique.md의 REDIRECT 지시나 `design_memo.md`(Generator의 명시적 근거)가 있어야 한다. 컨텍스트 리셋 건망증을 통찰로 오인 금지.

---

## 레드 플래그 — 아래를 하고 있으면 멈춰라

| 증상 | 왜 위험한가 | 대처 |
|------|------------|------|
| 단일 세션이 Generator와 Evaluator를 번갈아 연기 | 자기평가 편향. 평범한 이력서를 "훌륭하다"고 통과시킴 | `Agent` 툴로 별도 서브에이전트 디스패치 |
| critique.md 내용을 Generator 대화에 붙여넣기 | 평가자 추론 누수. 독립성 파괴 | Generator에게는 "파일 경로와 읽으라"만 전달 |
| 스프린트 계약 없이 바로 이력서 작성 | "완료"의 정의가 없어 무한 드래프팅 | 착수 전 sprint_contract.md 합의 필수 |
| Evaluator가 "괜찮아 보인다"로 통과 | 기본 LLM은 관대함. 평범한 이력서 통과 | 증거 제출 의무: 인용·URL·파일 라인 |
| 지원자 경력에 없는 내용 이력서에 추가 | 정직성 붕괴. 기본값 1점 | Evaluator는 기존 이력서와 대조 의무 |
| "JD 키워드를 많이 넣으면 좋다"며 스터핑 | ATS 통과용 위장. 실제 사실과 괴리 | Evaluator는 과장·허위 패턴 추적 |
| bullet에 "열정적인·다양한·성공적으로·기여" 등장 | AI Slop. Hiring manager 3초 탈락 | SKILL.md "AI Slop 차단 정책" 대체 규칙 적용 |
| 회사명 지우면 다른 회사에도 통하는 문장 | 보일러플레이트. Originality = 1 | 치환 테스트 실패 → 전면 재작성 |
| 출처 없는 깔끔한 수치 ("효율 50% 향상") | 허위 정밀도. 기본 정직성 점수 2 이하 | 원본 이력서 L번호 또는 "사내 데이터" 명시 강제 |
| bullet마다 "또한·나아가·이를 통해" 반복 | LLM 전환어 AI 리듬 | 제거하거나 문장 자체를 쪼개서 재작성 |
| 컨텍스트가 가득 차자 스프린트 조기 종료 | 컨텍스트 불안. 산출물 얄팍 | handoff.md 쓰고 신규 Generator 세션으로 리셋 |
| 5회 반복 후에도 PASS 못 했는데 "완성됨" 보고 | 사용자 기만 | 즉시 사용자에게 에스컬레이션 |
| 자소서가 이력서 사실의 산문체 복기 | 자소서 존재 의미 상실. 면접관은 같은 정보를 두 번 보기 싫음 | S4.5 인터뷰노트의 5요소(동기/판단/방식/맥락/의지)로 재작성 |
| 자소서 bullet이 2곳 이상 | 자소서 형식 위반. 산문체가 자소서 기본 | bullet은 입사 후 로드맵 1곳만, 나머지는 짧은 문단으로 |
| 자소서 1,800자 초과 | 면접관이 읽지 않음. 길수록 진심 ≠ 사실 | 5요소 중 약한 부분 제거. 분량은 의지가 아니라 편집의 결과 |
| 포트폴리오가 이력서 경력의 확대판 | 포트폴리오 존재 의미 상실 | 프로젝트 카드 구조 + 의사결정 1–2건 + 시각 자료 경로 |
| S4.5 인터뷰노트 없이 자소서·포트폴리오 작성 시도 | 자소서 콘텐츠 재료 부재 → 이력서 복기 외 선택지 없음 | 인터뷰노트 부재 시 작성 진행 불가, 사용자에게 인터뷰 요청 |
| 브라우저 자동 입력 시 최종 제출 | 지원자 의사 없이 지원 발생 | 최종 제출은 오직 사용자 |
| 브라우저 자동 입력 시 로그인 정보 저장 | 보안 사고 | 절대 저장/요청 금지 |

---

## 참고 자료

- Planner 프롬프트: [references/planner-prompt.md](references/planner-prompt.md)
- Generator 프롬프트: [references/generator-prompt.md](references/generator-prompt.md)
- Evaluator 프롬프트: [references/evaluator-prompt.md](references/evaluator-prompt.md)
- 루브릭: [references/rubric.md](references/rubric.md)
- **Evaluator 보정 앵커 (few-shot)**: [references/evaluator-calibration.md](references/evaluator-calibration.md)
- 스프린트 플레이북: [references/sprint-playbook.md](references/sprint-playbook.md)
