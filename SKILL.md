---
name: resume-consultant-harness
description: 기업 맞춤 이력서를 Planner → Generator → Evaluator 하네스로 작성. Anthropic "Harness Design for Long-Running Application Development" (Prithvi Rajasekaran, 2026) 원칙 적용. 기업 리서치·기업 리뷰·포지션 분석·이력서 분석·적합성 진단·채용 채널 추천·맞춤 이력서 작성을 스프린트로 분할하고, 각 스프린트를 독립 Evaluator가 검증. 파일 기반 핸드오프·스프린트 계약·루브릭 평가·컨텍스트 리셋으로 자기평가 편향과 컨텍스트 불안을 구조적으로 차단. 트리거 — EN "resume harness", "job application harness", "tailored resume with evaluator", "multi-agent resume", "resume consultant harness". KO "이력서 하네스", "이력서 하네스 작성", "맞춤 이력서 하네스", "채용 하네스", "지원 이력서 하네스", "이력서 플래너 제너레이터", "이력서 자율 작성", "하네스로 이력서 작성", "이력서 컨설턴트 하네스", "이력서 멀티에이전트".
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

## 비협상 원칙 7가지

1. **역할 분리 (GAN-style)** — Generator와 Evaluator는 반드시 다른 `Agent` 호출이다. 단일 세션이 두 역할을 연기하면 하네스가 아니다.
2. **파일 기반 통신만 허용** — 대화 이력·추론 흐름을 역할 간 공유 금지. `spec.md`, `sprint_contract.md`, `generator_report.md`, `critique.md`, `handoff.md`만이 유일한 채널이다.
3. **스프린트 계약 선협상** — 착수 전 Generator가 산출물과 관찰 가능한 검증 항목을 제안하고, Evaluator가 승인/수정한다. 합의 후에야 실제 작성 시작.
4. **컴팩션이 아니라 리셋** — 컨텍스트가 차오르면 압축하지 말고 `handoff.md`로 종료하고 신규 세션을 띄운다. 컴팩션은 불안을 제거하지 못한다.
5. **증거 기반 루브릭 평가** — Evaluator는 각 기준을 1–5로 채점하고 **증거**(리포트 인용·파일 경로·URL)를 첨부한다. "괜찮아 보인다"는 절대 통과 아니다.
6. **모든 하네스 구성은 가정을 인코딩** — 각 스프린트·검증 항목은 "모델이 혼자선 못 한다"는 가정이다. 사용자의 케이스가 간단하면 축약하라.
7. **AI Slop 제로 (Zero AI Slop)** — LLM 기본 문체(형용사 남발·추상 명사·보일러플레이트)는 이력서에서 **즉시 실패 요인**이다. 아래 "AI Slop 차단 정책"을 따른다. 이 원칙을 어긴 산출물은 다른 기준이 모두 5점이어도 FAIL이다.

---

## AI Slop 차단 정책 — 비협상

LLM이 기본값으로 생성하는 문체(이하 "AI Slop")는 이력서와 리포트에서 가장 흔한 탈락 사유다.
Hiring manager는 3초 안에 AI 작성 이력서를 식별하고 즉시 휴지통에 버린다. 이 하네스는 **구조적으로** 이를 차단한다.

### AI Slop의 8가지 증상 — 하나라도 보이면 FAIL

1. **공허한 수식어 (Empty modifiers)**
   `열정적인`, `적극적인`, `다양한`, `풍부한`, `뛰어난`, `강력한`, `혁신적인`, `전략적인`, `성공적으로`, `효과적으로`, `원활하게`, `기여하였습니다`
   EN: `passionate`, `results-driven`, `detail-oriented`, `team player`, `proven track record`, `extensive experience`, `comprehensive`, `robust`, `seamless`, `synergy`, `leverage`, `utilize`, `spearhead`, `orchestrate`, `drive innovation`

2. **추상 명사의 연쇄 (Abstract noun stacking)**
   `비즈니스 임팩트 창출`, `가치 극대화`, `시너지 효과 도출`, `고객 만족도 제고`, `조직 역량 강화`
   → 구체 행위·수치·산출물로 환원 불가능하면 전부 slop.

3. **트라이콜론 남용 (Rule-of-three overkill)**
   `빠르고, 안정적이며, 확장 가능한`, `설계하고, 구현하고, 배포하였습니다`
   → 병렬 3연속이 bullet마다 반복되면 AI 리듬. 실제 작업은 그렇게 깔끔하지 않다.

4. **허위 정밀도 (Hallucinated precision)**
   `효율 37% 향상`, `생산성 2배 증가`, `성능 50% 개선` — 원본 이력서·사내 데이터 링크 없음.
   → 출처 없는 수치는 모두 조작으로 간주.

5. **LLM 전환어 (LLM transitions)**
   `또한,`, `나아가,`, `특히,`, `무엇보다도,`, `이를 통해`, `결과적으로` — bullet에서 반복 등장 시 slop.
   EN: `Furthermore,`, `Moreover,`, `Additionally,`, `It's worth noting that`, `In today's...landscape`.

6. **자화자찬 랩업 (Self-congratulatory wrap-up)**
   "본 프로젝트를 통해 ... 성장할 수 있었습니다", "소중한 경험이었습니다", "팀의 일원으로서 최선을 다했습니다"
   → 리포트·이력서 말미의 감성 마무리는 전부 삭제.

7. **em-dash/en-dash/이모지/가운뎃점/AI 마크다운 버릇**
   이력서 본문 **em-dash(—, U+2014)/en-dash(–, U+2013) 사용 금지**, 불필요한 이모지, 헤더마다 `###` 과다 중첩, **가운뎃점(`·`, U+00B7/U+30FB) 사용** 금지 - 사용자가 명시 요청하지 않은 한 금지.
   - **em-dash/en-dash는 한국어 이력서의 AI Slop 신호**다. 기본 하이픈-마이너스(`-`, U+002D)로 치환한다. 예: `**핵심 역량** - 내용` (em-dash 대신 일반 하이픈).
   - **가운뎃점은 한국어 이력서/비즈니스 문서의 AI Slop 신호**다. 실제 사용자/기업에서는 `,` 또는 `/`를 선호. 기술 스택 나열은 `/`(예: `Java/Spring`), 산문/일반 나열은 `,`(예: `리드, 구현, 배포`)로 치환한다.

8. **한국어 AI 추상 동사/명사 (Korean AI abstract verbs/nouns)** — **신규 추가**

   AI/컨설팅 보고서에서 과용되는 한국어 추상 표현. 듣는 사람 입장에서 결과 형태가 모호하므로 구체어로 치환.

   - **"압축"** (시간/리소스/사이클) → 사용 금지. 대체: 줄임/감소/절감.
     - 예: "리드타임 압축" → "리드타임 감소", "PoC 압축" → "PoC 사이클 감소".
   - **"단축"** (시간 컨텍스트) → 사용 금지. 대체: 줄였습니다/줄인/감소.
     - 예: "3개월에서 3주로 단축" → "3개월에서 3주로 줄였습니다".
     - **예외**: 제품명/일반명사로서의 "링크 단축"(URL shortener) 등은 그대로 유지.
   - **"딜리버리"** → 사용 금지. 대체: 납품/배포/출시/결과물/산출물/책임/전송 등 맥락별 구체어.
     - "예측 가능한 딜리버리" → "예측 가능한 결과 산출/진행"
     - "딜리버리 리딩" → "End-to-End 책임"
     - "딜리버리 파이프라인" → "데이터 전송 파이프라인"
     - "기획부터 딜리버리까지" → "기획부터 납품까지"
     - **예외**: 실제 제품명(예: "블록체인 뉴스 딜리버리 SaaS")은 그대로 유지.
   - **"궤적"** → 사용 금지. 대체: 이력/경험/사례 또는 사실 진술로 환원.
     - 예: "20년 궤적을 거쳐" → "20년간 ~를 수행하면서".
   - **"관측성"** → 사용 금지. 대체: 모니터링.
     - 예: "안정성/관측성/장애대응" → "안정성/모니터링/장애대응".
   - **"고도화"** (남용 시) → 단순 "구축/개선/도입"으로 치환. 단, 기존 시스템을 명확히 발전시킨 경우는 허용.
   - **"변곡점"** → 사용 금지. 대체: "전환 시점", "다음 단계", "전환기", "국면".
     - 예: "변곡점에 있다" → "다음 단계에 있다".
   - **"플라이휠"** → 사용 금지. 대체: "선순환 구조", "데이터 누적 흐름", "데이터 활용 사이클".
     - 예: "데이터 플라이휠" → "데이터 기반 선순환" / "데이터 누적 흐름".
   - **"구조적으로 일치/매칭됩니다/연결됩니다"** → 사용 금지. "자기 논증 문체 금지"(아래 별도 섹션) 참고.
   - **"차별화 지점입니다"** → 사용 금지. 자기가 쓴 사실을 "차별화 지점"이라고 스스로 매김하는 자기 논증 표현. 사실 진술로 끝내고 판단은 읽는 사람에게 위임.

### 대체 규칙 (Replacement discipline)

| AI Slop | 대체 방법 |
|---------|-----------|
| "열정적인 백엔드 엔지니어" | 고유명사 + 연차 + 마지막 산출물 ("11년차 B2B SaaS 백엔드, 최근 Rails→Go 전환 완료") |
| "성공적으로 리드" | 팀 규모·기간·구체 산출물 ("팀 4명, 6개월, p95 응답시간 480→180ms") |
| "다양한 기술 스택 경험" | 실제 사용한 도구 고유명사 나열 ("Django, FastAPI, PostgreSQL, Redis") |
| "비즈니스 임팩트 창출" | 관찰 가능한 결과 ("월 MAU 12만 유지하며 인프라 비용 30% 절감, 원본 이력서 L52") |
| "조직에 기여" | 동료가 증언 가능한 행위 ("주니어 2명 온보딩, 팀 Wiki 12건 작성") |
| "리드타임 압축/단축" | "리드타임 감소" 또는 "X에서 Y로 줄였습니다" |
| "예측 가능한 딜리버리" | "예측 가능한 결과 산출", "예측 가능한 진행" |
| "딜리버리 리딩" | "End-to-End 책임", "결과물 책임" |
| "딜리버리 파이프라인" | "데이터 전송 파이프라인" |
| "20년 궤적" | "20년간 ~를 수행", "10개 기업 14+ 도메인 경험" |
| "관측성" | "모니터링" |
| "구조적으로 일치합니다" | 팩트만 서술하고 판단은 읽는 사람에게 위임 |

### Generator가 bullet 쓸 때 강제 체크리스트

각 bullet은 아래 3가지가 **모두** 있어야 한다. 하나라도 없으면 slop이다:

1. **고유명사** (회사·제품·기술·팀명 등 교체 불가 단어)
2. **수치 또는 증거 포인터** (기간·규모·경로 — 원본 이력서 L번호 인용 권장)
3. **구체 동사** ("전환했다", "작성했다", "제거했다", "배포했다" — 추상 동사 금지)

### Evaluator의 AI Slop 프로브 (Adversarial Probe)

Evaluator는 모든 산출물에 대해 다음을 실행한다:

1. **치환 테스트** — 회사명·지원자명을 다른 것으로 바꿔도 문장이 그대로 성립하는가? YES면 보일러플레이트 → Originality ≤2.
2. **금지어 grep** — 위 7가지 증상의 단어 빈도 카운트. 3회 이상 등장 시 Craft −1, Originality −1 자동 감점.
3. **LLM 전환어 밀도** — `또한·나아가·이를 통해·Furthermore·Moreover` 등이 bullet 1개당 0.5회 이상이면 AI 리듬 → Craft ≤3.
4. **구체성 리터럴 테스트** — 각 bullet에서 고유명사·수치·증거 포인터 셋 모두 있는지 카운트. 3/3 미만 bullet 비율이 30% 초과 시 Originality ≤2 + blocking issue.

이 프로브는 `references/evaluator-prompt.md`의 필수 검증 항목이며, `critique.md`에 수치로 기록해야 한다.

---

## 최종 제출 문서 품질 규칙 (AI Slop 외 추가)

AI Slop 외에, 최종 제출 문서(이력서, 자기소개서)에서 반드시 지켜야 할 규칙이다.
Generator는 작성 시, Evaluator는 검증 시 이 규칙을 적용한다.

### 1. 하네스 내부 용어 누출 금지

최종 제출 문서에 하네스 프로세스 용어가 노출되면 **즉시 FAIL**:
- "Hook 1", "Hook 2" 등 내부 코드명 → 자연스러운 소제목으로 대체
- "(R1, P1 매칭)" 등 스펙 참조 태그 → 제거
- "정직한 갭 인정 + 브릿지" → "보완 사항" 등 자연스러운 표현
- "경력기술서 겸 자기소개서" → "자기소개서"

### 2. 자기 논증 문체 금지

LLM이 자기가 쓴 내용의 가치를 스스로 주장하는 패턴. 팩트를 서술하되 그것이 "증거/매칭/근거"라고 자기 주장하지 않는다:
- "~의 직접 증거입니다" → 금지
- "직접 매칭됩니다" / "매칭됩니다" → 금지
- "직접 연결됩니다" / "연결됩니다" → 금지
- "구조적으로 일치합니다" / "구조적으로 일치한다" → 금지
- "실행 궤적이 이 학습의 근거입니다" → 금지
- "이 갭의 브릿지입니다" → 금지
- "~축의 교차라고 판단" / "N축 교차 역량" → 금지 (컨설팅식 자기 논증 패턴)
- "~차별화 지점입니다" / "~차별화 포인트입니다" → 금지 (자기 가치 매김)

대체: 팩트만 서술하고 판단은 읽는 사람에게 맡긴다.

### 3. 기업명 노출 범위 제한

- **경력 타임라인, 경력 상세에만** 재직 기업명 표기
- 프로필 요약, 핵심 역량, 핵심 성과, 자기소개서에서는 재직 기업명 제거 → 역할/기간으로 대체
- 자기소개서 본문에서 모든 사례 앞에 재직 기업명을 prefix로 붙이지 말 것. 예: "디***에서 마케팅 AI MVP..." → "마케팅 AI MVP..." (이력서 표에서 이미 매핑되므로 자소서에서는 사례/사실 중심)
- 납품처/고객사명(SKT, U+, KT, S전자, 정부기관 등)은 어디서든 유지 가능
- 회사명 마스킹: 디카르고 → 디***, 아젠텍 → 아**, 삼성전자 → S전자

### 3b. 자기소개서 추가 룰

- **지원 기업 정보를 기사 수준으로 나열 금지**: 회사의 매출/투자/IPO/임직원 수/세부 사업 라인업을 리서치 보고서처럼 줄지어 나열하지 말 것. 자소서는 본인 동기와 적합성을 말하는 곳이지 회사 리뷰가 아님. 회사 현재 상황은 1-2문장으로 요약 후 본인 적합성으로 전환.
- **"차별화 지점입니다" / "차별화 포인트입니다" 금지**: 자기 가치 매김 패턴. 사실 진술로 끝내고 판단은 읽는 사람에게 위임.
- **"~축의 교차" / "N축 교차 역량" 컨설팅 문체 금지**: 본인 역량을 "N축 교차"로 자기 매김하는 패턴. 사실/사례로 직접 진술.

### 4. 서명/마무리 금지

- "한순호 드림", "한순호 올림" 등 서명 라인 불필요
- 자기소개서 말미에 감성 마무리 문장 불필요

### 5. 구조 규칙

- 경력 타임라인, 경력 상세 모두 **시간 역순**(최신→과거) 정렬
- 서술형 장문 문단보다 **나열형(bullet)** 선호
- 최종 제출 문서와 하네스 산출물은 **폴더로 분리**: `최종제출/`, `하네스/`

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

**작업 디렉터리**: 기본 `./기업별-지원/{기업명}_{포지션명}/`. 사용자가 다르게 지정하면 그 경로.
완료 후 산출물 정리: `최종제출/` (resume.md, cover-letter.md), `하네스/` (spec.md, critique.md, generator_report.md, final_slop_sweep.md)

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

4. 마일스톤마다 사용자 보고
   - spec 승인 / 각 스프린트 PASS / 전체 완료 / 블로킹
   - 세부 내부 토론은 공유하지 않는다.

5. 안전 게이트 (Sprint S3 기업리뷰 비권장 / Sprint S5 적합성진단 부적합 시)
   - 사용자에게 계속 진행할지 명시적으로 확인.

6. **최종 AI Slop Sweep (S7 PASS 직후 필수 게이트)**
   - S7이 PASS 되어도 **완료 선언 금지**. 바로 전용 Evaluator를 디스패치한다.
   - 이 세션은 S7 Evaluator와 반드시 **다른 서브에이전트**이며, `critique.md`를 읽지 않는다.
     (기존 Evaluator의 판정에 감염되어 관대해지는 것을 막는다.)
   - 입력: `spec.md`, S7 산출물 이력서 파일, 원본 이력서 경로, `sprint_contract.md` (S7).
   - 프롬프트: `references/evaluator-prompt.md`의 **Mode 4 — Final AI Slop Sweep** 섹션.
   - 출력: `final_slop_sweep.md` (PASS / FAIL + 증거·수치).
   - 시그널: `SLOP_SWEEP_READY: final_slop_sweep.md`
   - FAIL 시: Generator 새 세션에 `spec.md + sprint_contract.md + final_slop_sweep.md`만 전달하여
     S7 이력서 재작성. 재작성 후 반드시 다시 Slop Sweep 통과해야 한다. 최대 3회, 초과 시 사용자에게 에스컬레이션.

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
| S5 | 적합성 진단 | `{기업명}_{포지션}_적합성진단_리포트.md` | 부적합 판정 시 사용자 확인 |
| S6 | 채용 채널 추천 | `{기업명}_{포지션}_채용채널_추천.md` | 사용자 채널 선택 대기 |
| S7 | 맞춤 이력서 작성 | `{기업명}_{포지션}_{채널}_이력서.{포맷}` | 최종 사용자 확인 |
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
  S1: {기업명}_기업리서치_리포트.md
  S2: {기업명}_기업리뷰_리포트.md
  S3: {기업명}_{포지션}_포지션분석_리포트.md
  S4: {기업명}_이력서분석_리포트.md
  S5: {기업명}_{포지션}_적합성진단_리포트.md
  S6: {기업명}_{포지션}_채용채널_추천.md
  S7: {기업명}_{포지션}_{채널}_이력서.{포맷}
  S7.5: final_slop_sweep.md   ← 최종 AI Slop 게이트 (전용 Evaluator)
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
