# checker-approval-gap

```json
{
  "id": "checker-approval-gap",
  "name": "Silent miscompilation behind formal-checker approval (LLM-VeriOpt / Alive2)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.19294",
    "https://github.com/carrotProgrammer/llmveriopt-AE"
  ],
  "license": "paper arXiv non-exclusive; AE repo has no licence file in root (do not vendor)",
  "metal": 4,
  "determinism": 4,
  "revvel_hit": "A formal gate is only as strong as its bounds: under Alive2's default loop bound 46/65 approved loop rewrites failed a deeper check and 32 ran wrong. Undecided must count as reject, and gate configs (bounds, timeouts) are part of the spec.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-15",
  "updated": "2026-12-15"
}
```

**Checker approval != correctness** -- arXiv **2612.19294** (submitted 2026-12-11, AICS workshop @ AAAI-27). Audits LLM-VeriOpt, an LLVM optimizer that uses Alive2 as both training reward and output gate: on loops, 46 of 65 checker-approved rewrites (71%) fail a deeper check and 32 produce wrong results (factorial returns 2 instead of 6). The shallow default bound looked best on every visible signal (most approvals, fastest, no timeouts). Deeper checking with undecided = reject blocks every error but cuts approved loop optimizations from 65 to 16 of 99. Prompt injection was the smaller risk (13/75 return-0 rewrites, all rejected).

**Revvel hit:** any verifier in the deliver:* path (SMT, Lean, schema, test runner) must pin its bounds/timeouts in the spec and treat inconclusive as fail (same rule as qed-leaf). Never let the same checker be both the coder's reward and the merge gate without an independent behavioural check.

**Honesty:** CAN-PARTIAL. Verified 2026-12-15 (America/Denver): arXiv abs (200), HTML v1 (200, links AE repo); AE repo root listed via connector (inference, models, reproduce_figures, requirements.txt; no LICENSE). Not run.
