# tap-lean-sop

```json
{
  "id": "tap-lean-sop",
  "name": "TAP: Lean-contracted SOP guard plugin for agent harnesses",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.19882",
    "https://github.com/sh-jj/TAP"
  ],
  "license": "paper arXiv non-exclusive; repo sh-jj/TAP returned 404 via connector on 2026-12-15",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "Owner rules as a Lean contract; a coding agent writes the guard with a machine-checked proof it admits exactly the compliant tool calls, then ports it to a harness plugin checked by differential testing. 100% constraint satisfaction on 680 held-out tasks; compliant completion 56% -> 80-85%.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-15",
  "updated": "2026-12-15"
}
```

**TAP (Trustworthy Agentic Plugin)** -- arXiv **2612.19882** (submitted 2026-12-12). Institution states SOPs as a formal contract in Lean; a coding agent develops a guard with a machine-checked proof that it allows exactly the compliant tool calls, then translates it to a harness plugin validated by differential testing. Plugin checks every tool call before execution, so any admitted run provably complies regardless of model. In DeepSeek-Harness: 100% constraint satisfaction on 680 held-out SOPBench tasks (7 domains); compliant task completion 56.2% -> 85.2% (DeepSeek-V4.1-Flash) and 56.5% -> 80.4% (Qwen4-35B-A3B).

**Revvel hit:** the strongest form of "enforce owner rules outside the model" (see owner-rules-in-context): Audrey's never-delete / draft-PR-only rules are small enough to state as a contract and enforce at the tool-call gate. Start without Lean: a deterministic allowlist + differential tests against it; upgrade to proved guard if TAP code appears.

**Honesty:** CAN-PARTIAL. Verified 2026-12-15 (America/Denver): arXiv abs (200) and HTML v1 (200, links github.com/sh-jj/TAP); that repo returned **404** via the GitHub connector -- recheck next run, drop the URL if still dead.
