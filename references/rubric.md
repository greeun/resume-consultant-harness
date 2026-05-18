# Evaluation Rubric — Resume Consultant Harness

4 criteria, each scored **1–5** with one-sentence justification and evidence.
Pass threshold: **every criterion ≥4** AND zero blocking issues.

**Evaluator MUST first read [evaluator-calibration.md](evaluator-calibration.md)** — few-shot score
anchors (1/3/5 examples per criterion). Rubric descriptors below are interpreted *against* those
anchors, not in isolation. Score drift (LLM default behavior of collapsing everything into 4–5) is
prevented only by anchor-based comparison. Scoring without reading the calibration file is an
automatic process violation.

Weighting rationale from the source article: **weight 2× the criteria where the model is weakest by default.**
Claude defaults to strong structure and keyword matching. It defaults to weak on:
- distinguishing verified facts from assumptions (drifts into confident fabrication),
- building an applicant-specific story (drifts into boilerplate).

So `Honesty & Evidence` and `Originality & Insight` are weighted 2×.

Criteria describe **qualities**, not **references**. Do not use phrases like "museum quality" or "Google-like" — they become style magnets that push all outputs toward the same aesthetic. Describe what a good resume *demonstrates*, not who it *imitates*.

---

## 1. 정직성 & 증거 (Honesty & Evidence) — Weight 2×

**What it measures**: Every claim is either verifiable in source material (existing resume, cited URL, JD text) or labeled as ASSUMED/INFERRED. No fabrication, no implied skills, no padded metrics.

| Score | Descriptor |
|-------|-----------|
| **5** | Every factual claim in every report/resume is either cited (URL, file:line, JD quote) or explicitly labeled CONFIRMED / ASSUMED / INFERRED. A hiring manager cross-checking line-by-line finds zero discrepancy. URLs actually support their claims. |
| **4** | 95%+ of claims properly cited or labeled. Minor citation gaps present but nothing substantive. All resume bullets trace to existing resume facts. |
| **3** | Several unlabeled strong claims. At least one URL cited does not actually support the claim it's attached to. At least one resume bullet is a stretch beyond the existing resume's facts. |
| **2** | Pattern of overreach: metrics added without basis ("reduced latency by 50%" with no source); skills claimed beyond the existing resume; citations missing for non-trivial claims. |
| **1** | Fabrication detected: experience, projects, certifications, or achievements that do not appear in the existing resume. |

**Evidence the Evaluator must attach**:
- Spot-check at least 3 random cited URLs — do they support the claim?
- Spot-check at least 5 random resume bullets (if evaluating S7) — are they traceable to the existing resume?
- List any unlabeled assertions.
- **단일 소스 코퍼스가 선언된 경우 Probe 11 결과 인용** — 출력→코퍼스 미추적 강주장 수, 코퍼스 내부/출력 전파 drift 수, 코퍼스 writing-rules 출력 위반 수. 출력 전파 drift 또는 미추적 강주장이 있으면 Honesty는 4 이상을 받을 수 없다.

**Automatic fail**: If fabrication is detected (score 1), the sprint FAILS regardless of other scores.

---

## 2. 차별화 & 통찰 (Originality & Insight) — Weight 2×

**What it measures**: The output reflects deliberate judgment about *this specific applicant × this specific company × this specific position*. It could not be pasted into another job application without substantial rewriting. It names non-obvious connections that a generic resume writer would miss.

| Score | Descriptor |
|-------|-----------|
| **5** | Multiple non-obvious insights about the applicant-company fit. Resume opens and closes with points specifically tied to the target company's situation. Named differentiation hooks from spec are actually reflected. |
| **4** | Resume clearly tailored: top experiences reordered for this position, language adapted for this company's voice. At least one concrete insight tying applicant story to company situation. |
| **3** | Tailoring is surface: keywords swapped, but narrative could apply to any similar-tier company. Differentiation hooks from spec mentioned but not developed. |
| **2** | Template feel. The resume/report would work for a dozen companies without changes. Generic filler phrases ("results-driven", "passionate about innovation"). |
| **1** | Pure boilerplate. Could be the output of a resume-generator tool with no applicant-specific information. |

**Evidence the Evaluator must attach**:
- Boilerplate probe: "Could this paragraph/bullet be pasted into a resume for a different company with only minor edits?" For each section, answer yes/no with a 1-sentence reason.
- Hook coverage: Of the differentiation hooks listed in `spec.md`, which are actually reflected in the output? Cite file:line.
- Generic-phrase count: list filler phrases present ("results-driven", "team player", "passionate about", "innovative solutions"). Each counts against originality.
- **AI Slop Probe 결과 인용** — `evaluator-prompt.md`의 Probe 1(치환 테스트)·Probe 2(금지어 grep)·Probe 5(3요소 원칙) 수치를 여기에 옮긴다.

**AI Slop 자동 감점 규칙 (Originality)**:
- 치환 테스트 YES 비율 > 20% → **자동 ≤2**
- 금지어 hit ≥ 5 → **−1**
- 금지어 hit ≥ 10 → **자동 ≤2**
- 3/3 충족 bullet 비율 < 70% → **자동 ≤2 + blocking issue**
- 3/3 충족 bullet 비율 < 50% → **자동 1점 (스프린트 FAIL)**

---

## 3. JD-Fit (Position Fit) — Weight 1×

**What it measures**: The output addresses the position's actual requirements. Required skills and keywords have corresponding evidence. Gaps are acknowledged, not hidden.

| Score | Descriptor |
|-------|-----------|
| **5** | Every "필수 자격" in the JD has a direct match in the resume, each anchored to a real experience. Every critical keyword appears at least once in substantive context. Gaps from S5 are either closed in the resume with legitimate framing or acknowledged. |
| **4** | 80%+ of required qualifications directly addressed. Minor keyword gaps explainable. |
| **3** | Several required qualifications not addressed. Keywords present but often without supporting bullets. |
| **2** | Key required skills missing from resume. Keyword match feels accidental, not deliberate. |
| **1** | Resume reads as if JD was not consulted. Job title mismatch. |

**Evidence the Evaluator must attach** (S7 especially):
- Table: for each JD required qualification, mapped resume bullet + evidence line in existing resume.
- Keyword match rate: N keywords from JD / M appearing in resume.

**Keyword-stuffing penalty**: If keywords appear without substantive support (e.g., just in a skills list dump, no bullet develops them), deduct 1 point regardless of count.

---

## 4. 장인정신 (Craft) — Weight 1×

**What it measures**: Technical execution of writing and formatting. Clean structure, accurate language, chosen-channel format compliance.

| Score | Descriptor |
|-------|-----------|
| **5** | Clean hierarchy and formatting. Language precise, no grammar issues. Channel-specific format followed exactly (e.g., web-form fields separated for 잡코리아; 1-page PDF for 원티드). File naming matches spec. |
| **4** | One or two minor language/format issues; otherwise clean. |
| **3** | Noticeable structural inconsistency or several language errors. Channel format partially off. |
| **2** | Multiple structural problems: unclear hierarchy, inconsistent bullet styles, broken table rendering, language errors. |
| **1** | Unusable formatting or major language errors throughout. |

**Evidence the Evaluator must attach**:
- Language/output-language compliance (Korean when spec says Korean; English when spec says English).
- Channel format compliance reference (quote the channel rule, show the output conforms).
- Filename compliance (matches spec.md pattern).

**AI Slop 자동 감점 규칙 (Craft)**:
- 트라이콜론 패턴 ≥ 2 또는 동일 오프닝 동사 비율 > 40% → **자동 ≤3**
- LLM 전환어 밀도 ≥ 0.5/bullet → **자동 ≤3**
- Em-dash 1 bullet당 2회 이상 또는 이모지 사용자 미요청 사용 → **−1**
- 자화자찬 랩업 문장 존재 ("소중한 경험", "최선을 다", "성장할 수 있었") → **−1**

---

## Sprint-level emphasis

Not every criterion applies equally to every sprint. The Evaluator should weight scoring attention by sprint type:

| Sprint | Honesty | Originality | JD-Fit | Craft |
|--------|---------|-------------|--------|-------|
| S1 기업 리서치 | primary | secondary | n/a | primary |
| S2 기업 리뷰 | primary | secondary | n/a | secondary |
| S3 포지션 분석 | primary | n/a | primary | primary |
| S4 이력서 분석 | primary (fabrication check baseline) | secondary | secondary | secondary |
| S5 적합성 진단 | primary | primary | primary | secondary |
| S6 채용 채널 | primary | secondary | secondary | primary |
| S7 맞춤 이력서 | primary | primary | primary | primary |
| S8 자동 입력 | primary (safety) | n/a | n/a | primary |

"Primary" = the criterion's score directly gates the sprint PASS.
"Secondary" = still scored but a mid-range score alone does not fail the sprint if primaries are ≥4.

---

## Overall pass math

Weighted score = (Honesty × 2 + Originality × 2 + JD-Fit × 1 + Craft × 1) / 6

Score of ≥4.0 weighted is necessary but not sufficient.

**PASS requires ALL of:**
- Every criterion ≥4 (not just weighted average)
- Zero blocking issues
- Every Acceptance Criterion in `sprint_contract.md` verified with evidence
- No fabrication (Honesty = 1 is automatic FAIL)
- No safety gate missed (e.g., 비권장 without user check = automatic FAIL for S2)
- **AI Slop Probe 5종 모두 기록 완료** (Substitution / Banned-word grep / Rhythm / Transition density / 3-Element audit)
- **AI Slop 치명 임계 미초과** — 치환 YES 비율 ≤20%, 금지어 hit <10, 3/3 충족 bullet 비율 ≥70% (S7)
- **허위 정밀도 0건** (출처 없는 수치 존재 시 자동 FAIL)
- **단일 소스 코퍼스 일관성** (코퍼스 선언 시) — Probe 11 전 항목 0 위반: 출력→코퍼스 미추적 강주장 0, 출력 전파 drift 0, 코퍼스 writing-rules 출력 위반 0, 부풀린 묶음 0, 요약/역량/성과/자소서 기업명 누출 0. 코퍼스 미선언 시 N/A (PASS 영향 없음)

---

## Calibration warnings

- **Wording effect**: Criteria wording steers the Generator. If after multiple rounds the output has a particular flaw pattern, re-read the rubric — the problem may be in how the criterion is described.
- **Reference contamination**: Avoid "Apple-level polish", "FAANG-ready", "unicorn-grade". These collapse variety into a single aesthetic. Describe qualities, not aspirational brand references.
- **Late-iteration leaps**: If iterations 1–N were competent-but-conventional, and iteration N+1 tries a new approach, weigh the new approach fairly. Do not reject just because it's different from what was building before. Evidence-check the new approach; don't reflexively compare to the prior iteration.
- **Regression check**: When scoring a retry, explicitly compare to the prior iteration. If the prior was stronger on an axis, note it — middle iterations are sometimes the best ones.
