# scan-gating-ci

```json
{
  "id": "scan-gating-ci",
  "name": "Decide whether to scan, not which rules (selective SAST in CI)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.17523"
  ],
  "license": "paper only",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "For CI speed, an LLM picking SAST rules per commit misses far more warnings than a once-per-project-group decision compiled into a small scan policy; tool-level on/off saves up to 87.1% (ideal) vs 49.7% for rule selection, with no model call at commit time.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-14",
  "updated": "2026-12-14"
}
```

**Selective SAST in CI** -- arXiv **2612.17523** (submitted 2026-12-10). 249 checks (139 Semgrep + 110 CodeQL), 1,087 snapshots of 111 Java projects on CI-sized hardware: median full scan 1.8 min/commit, 47.5% fixed cost. Ideal selector: -49.7% by rule selection vs **-87.1%** by deciding whether to run each tool. Per-rule LLM selection missed far more (Claude Opus 205 vs 125 of 350 warning commits). A decision generated once per project group by Opus, emitted as a small program/scan policy, missed 66-92 of 350 and saved **74-101 s per commit** with no model call at commit time.

**Revvel hit:** direct CI-time lever with determinism: if revvel workflows run Semgrep/CodeQL, gate the whole tool on changed-path rules checked into the repo (a policy file), not a per-commit LLM call. Java-only study; measure on revvel before trusting the numbers.

**Honesty:** CAN-PARTIAL. Verified 2026-12-14 (America/Denver): arXiv abs (200) and listing abstract; HTML v1 returned 404. Not run.
