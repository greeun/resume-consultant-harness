# Resume Consultant Harness

A Claude Code skill that produces a company-tailored resume using a **Planner → Generator → Evaluator** three-agent harness — adapted from Anthropic's *[Harness Design for Long-Running Application Development](https://www.anthropic.com/engineering/harness-design-long-running-apps)* (Prithvi Rajasekaran, 2026).

> **[한국어 README](README.ko.md)** · Version: see [VERSION](VERSION) · Changelog: [CHANGELOG.md](CHANGELOG.md)

---

## Why This Exists

Ask any AI to "write me a resume for this job" and you get the same output every time:

- Empty adjectives — *passionate, results-driven, detail-oriented, team player*
- Abstract nouns with no referent — *business impact, synergy, organizational capability*
- Rule-of-three AI rhythm — *"designed, implemented, and deployed"* on every bullet
- Hallucinated metrics — *"improved efficiency by 37%"* with no source
- The generator cheerfully rates its own mediocre output as "great"

Hiring managers detect AI-written resumes in under three seconds and throw them away.

The root cause — identified by Anthropic in the code domain — is **self-evaluation bias**: generators confidently praise their own work on subjective tasks where there is no compiler error or test failure to contradict them. Resumes are *more* subjective than code.

This skill solves it by **separating generation from evaluation** across distinct agent roles, and by adding a dedicated final AI Slop sweep that re-verifies the resume from scratch.

---

## Architecture

```
                      ┌─────────────┐
                      │   Planner   │
                      │  spec.md    │
                      └──────┬──────┘
                             │
             ┌───────────────▼───────────────┐
             │     Sprint Loop  S1 … S7      │
             │                               │
             │  Generator ──► deliverable    │
             │       │                       │
             │       ▼                       │
             │  Evaluator ──► critique.md    │
             │       │                       │
             │    PASS ╱╲ FAIL ──► rewrite   │
             │       ╱  ╲                    │
             │      ▼    └───────────────────│
             │  next sprint                  │
             └───────────────┬───────────────┘
                             │
                             ▼
                 ┌───────────────────────┐
                 │   S7.5 — Final AI     │  ← independent
                 │   Slop Sweep          │    subagent
                 │   (new Evaluator)     │
                 └───────────┬───────────┘
                             │
                          PASS ╱╲ FAIL ──► S7 rewrite
                             ╱  ╲
                            ▼    └── (max 3 rounds)
                   tailored_resume.{md|pdf|docx}
```

### Three Roles

| Role | Input | Output | Rule |
|------|-------|--------|------|
| **Planner** | Company + recruiting URL + existing resume | `spec.md` with sprint contracts | Resolve ambiguity; never output generic templates |
| **Generator** | `spec.md` + current sprint contract | Sprint deliverable + `generator_report.md` | Must NOT self-grade; must honor banned-word list |
| **Evaluator** | `spec.md` + contract + deliverables | `critique.md` with 1–5 scores + AI Slop probes | Must NOT soften criticism; must run all adversarial probes |

### Four Grading Criteria

| Criterion | What It Checks | Weight |
|-----------|---------------|--------|
| **Honesty & Evidence** | Every claim verifiable in the existing resume or cited; no fabrication | **2×** |
| **Originality & Insight** | This resume cannot be pasted into another company application | **2×** |
| **JD-Fit** | Required qualifications mapped to real experience; no keyword stuffing | 1× |
| **Craft** | Clean structure, correct language, channel-format compliance | 1× |

A sprint passes only when **every criterion scores ≥4** with no blocking issues. The final AI Slop Sweep applies even stricter thresholds.

---

## Sprint Sequence

| # | Sprint | Deliverable | Safety Gate |
|---|--------|-------------|-------------|
| S1 | Company research | `{company}_research.md` | — |
| S2 | Company reputation review | `{company}_review.md` | User confirm if "not recommended" |
| S3 | Position analysis | `{company}_{position}_position.md` | — |
| S4 | Existing resume analysis | `{company}_resume_analysis.md` | — |
| S5 | Fit diagnosis | `{company}_{position}_fit.md` | User confirm if "poor fit" |
| S6 | Channel recommendation | `{company}_{position}_channels.md` | User channel choice |
| S7 | Tailored resume authoring | `{company}_{position}_{channel}_resume.{format}` | Final user confirm |
| **S7.5** | **Final AI Slop Sweep** | `final_slop_sweep.md` | Cannot declare done without PASS |
| S8 (opt) | Browser auto-fill | Submission-ready screenshots | Never auto-submit |

---

## The Two Headline Features

### 1. Zero AI Slop policy

Seven symptom types are explicitly banned from the final resume. The Generator must self-check numerically, and the Evaluator re-measures independently.

```
┌────────────────────────────────────────────────────────────────────┐
│                        7 AI Slop symptoms                          │
├────────────────────────────────────────────────────────────────────┤
│  1. Empty modifiers      passionate, results-driven, comprehensive │
│  2. Abstract nouns       business impact, synergy, core competency │
│  3. Rule-of-three rhythm "designed, built, and deployed"           │
│  4. Hallucinated metrics "+37% efficiency" without source          │
│  5. LLM transitions      Furthermore, Moreover, It's worth noting  │
│  6. Self-congratulation  "a valuable learning experience"          │
│  7. AI markdown habits   em-dash spam, unwanted emoji              │
└────────────────────────────────────────────────────────────────────┘
```

**3-element rule** — every bullet must contain all three:
1. Proper noun (company / product / tech / team name — not replaceable)
2. Metric or evidence pointer (duration / scale / line-number reference)
3. Concrete verb (migrated / removed / deployed — abstract verbs banned)

### 2. Final AI Slop Sweep (S7.5)

A dedicated Evaluator subagent runs *after* S7 passes. It does **not** read the prior `critique.md` — this enforces independence and blocks judgment contamination. It re-measures 10 probes plus a fabrication re-audit, all from scratch.

```
S7 Evaluator passes ──► orchestrator spawns NEW Evaluator subagent
                                          │
                        reads only: spec.md, sprint_contract.md,
                                    the resume file, the original resume
                        reads NEVER: the previous critique.md
                                          │
                                          ▼
                        10 probes + fabrication re-audit
                                          │
                                          ▼
                        any one probe fails ──► hard FAIL
                                          │
                                          ▼
                              Generator rewrites S7
                              (max 3 rounds, then user escalation)
```

Probe thresholds are stricter than the S7 rubric: substitution-test YES ratio ≤10% (vs 20%), 3-element coverage ≥80% (vs 70%), hallucinated-precision count = 0.

---

## Harness Tiers

Faithful to the source article's V1→V2 evolution:

| Tier | Structure | Evaluator Passes | Recommended For |
|------|-----------|-----------------|-----------------|
| **Full (V1)** | Per-sprint contract + per-sprint evaluator | 1 per sprint (up to 7+ retries) | Complex career, channel-diverse applications, career pivot |
| **Simplified (V2, source-faithful)** | Generator runs all sprints continuously; Evaluator reviews once at the end | 1 total (+ up to 2 rewrites) | Mid-complexity cases on Opus 4.5/4.6 |
| **Single-session** | One session plays all three roles with harsh self-scoring | — | Small scope, quick draft |

**The final AI Slop Sweep (S7.5) is mandatory in all three tiers** — even Single-session is required to dispatch it as an independent `Agent` call. This is the one point where self-evaluation bias is most dangerous.

---

## Output

```
resume-harness/{company}_{position}/
├── spec.md                        # Planner's contract
├── sprint_contract.md             # Per-sprint acceptance criteria
├── generator_report.md            # Generator's evidence ledger
├── critique.md                    # Evaluator's rubric-graded critique
├── handoff.md                     # Context-reset handoff
├── {company}_research.md          # S1
├── {company}_review.md            # S2
├── {company}_{position}_position.md    # S3
├── {company}_resume_analysis.md   # S4
├── {company}_{position}_fit.md    # S5
├── {company}_{position}_channels.md    # S6
├── {company}_{position}_{channel}_resume.{md|pdf|docx}    # S7
└── final_slop_sweep.md            # S7.5 — final independent gate
```

---

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/greeun/resume-consultant-harness.git \
  ~/.claude/skills/resume-consultant-harness

# Or symlink from an existing clone
ln -s "$(pwd)/resume-consultant-harness" ~/.claude/skills/resume-consultant-harness
```

---

## Usage

Say any of these in Claude Code:

```
"resume harness"
"tailored resume with evaluator"
"이력서 하네스 작성"
"맞춤 이력서 하네스"
"하네스로 이력서 작성"
```

Supply the three required inputs when asked:

1. Target company name
2. Recruiting URL (job posting)
3. Existing resume (file path or URL)

---

## Methodology Source

This skill is a faithful domain port of:

- **Article:** *Harness Design for Long-Running Application Development*
- **Author:** Prithvi Rajasekaran, Anthropic Labs
- **Published:** March 24, 2026

Every principle — role separation, file-based handoff, sprint contracts, rubric-based evaluation, context-reset over compaction, guards against self-evaluation bias and context anxiety — is preserved and mapped to the resume-writing domain.

---

## License

MIT
