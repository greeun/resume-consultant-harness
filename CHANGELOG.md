# Changelog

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
