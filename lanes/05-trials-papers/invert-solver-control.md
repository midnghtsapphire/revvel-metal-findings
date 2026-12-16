# invert-solver-control

```json
{
  "id": "invert-solver-control",
  "name": "Advise, Execute, Verify: hand execution to the exact solver",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.23805"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "Solver-as-advisor gave no gain; agent states beliefs and the deterministic solver executes: +16 pts and 5x 3-run reliability. Evidence for keeping the LLM out of execution in the handoff.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift** -- arXiv **2612.23805** (submitted 2026-12-15). In a simulated aerospace certification plant, offering an exact optimizer as an advisory tool while the agent executes gave no gain. Inverting control -- the agent states what it believes the records say, the solver executes -- raised mean score 58.5 -> 74.5 / 100 and 3-run reliability from 2 to 10 of 24 episodes; same direction in two open-weight families (+17.2, +5.2). Counterfactual replays credit disciplined pre-reuse testing (+29.6).

**Revvel hit:** supports compiled-ai / vic-htn: the model fills a typed packet; deterministic code chooses and executes labels, branches and PR actions. Measure 3-run agreement on the same WR before/after.

**Honesty:** CAN-PARTIAL. Verified 2026-12-16 (America/Denver): arXiv abs (200). HTML not opened; no code found.
