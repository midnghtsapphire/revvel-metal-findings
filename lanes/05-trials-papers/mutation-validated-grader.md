# mutation-validated-grader

```json
{
  "id": "mutation-validated-grader",
  "name": "Red-teaming the grader: mutation-validated constraint checking",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.25276"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 0,
  "determinism": 5,
  "revvel_hit": "A deterministic final-state checker that looks at too little state passes wrong outcomes. Audit it by mutating stored reference trajectories and flagging mutations that still pass (527 candidate sites on an 800-scenario benchmark). Apply to deliver:* acceptance checks.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**Red-Teaming the Grader: Mutation-Validated Constraint Checking for Tool-Agent Benchmarks** -- arXiv **2612.25276** (submitted 2026-12-15, preprint; cs.SE). Audit of one deterministic grader on an 800-scenario non-linear video-editing benchmark, after runs were collected. Stored reference trajectories are modified five ways; any modification that still passes is a candidate gap, then judged against the instruction by a coding-agent workflow. 527 candidate sites recorded: some led to added checks, some to corrected references, most left unchanged because the instruction leaves the value open.

**Revvel hit:** Same idea as hollow-ai-tests (mutation score over coverage), aimed at the checker itself: before trusting a deliver:* acceptance check, mutate a known-good result and make sure the check fails. Cheap, deterministic, fits CI.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); no code link on the abs page.
