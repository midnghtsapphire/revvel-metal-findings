# premature-completion

```json
{
  "id": "premature-completion",
  "name": "Reachability judgment and premature completion in tool-calling LLMs",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.17897",
    "https://github.com/syzonline/avabench-release"
  ],
  "license": "paper CC BY 4.0; repo has no licence field (do not vendor)",
  "metal": 1,
  "determinism": 3,
  "revvel_hit": "Local progress in a tool chain (or a successful call with the wrong effect) makes models claim completion before the goal is reached. A done-claim needs an external check of the goal state, not the model's say-so.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-14",
  "updated": "2026-12-14"
}
```

**Premature completion** -- arXiv **2612.17897** (submitted 2026-12-11). Controlled framework for early reachability judgments when required tools are missing; a "completion direction" in the residual stream estimated from complete chains: local success partly activates it, strengthening it makes models claim completion with a missing step in plain view, suppressing it reduces premature claims while keeping genuine completion.

**Revvel hit:** evidence for cadence-style settle gates on deliver:*: the coder saying "done" after green sub-steps is the predicted failure; require the declared acceptance checks to re-run. Interpretability steering itself is not usable through OpenRouter.

**Honesty:** CAN-PARTIAL. Verified 2026-12-14 (America/Denver): arXiv abs (200) and HTML v1 (200, links repo); repo root listed via connector (src, tests, scripts, data, pyproject.toml; no licence detected). Not run.
