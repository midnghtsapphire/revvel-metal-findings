# capproof

```json
{
  "id": "capproof",
  "name": "CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.28569"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "spec-approved -> wr:code -> deliver:* — treat the agent and proof synthesizer as untrusted; a deterministic verifier checks authority rooted in the human grant, attenuated across typed transitions, and a durable ledger issues a single-use ExecutionLease bound to the canonical action (at-most-once, no silent retry on unknown effect).",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents** -- arXiv **2612.28569** (submitted 2026-12-17, preprint; cs.CR). Targets *authority laundering* (documents, tool outputs, memory, delegation, or metadata treated as persistent/replayable permission for side effects). Both the agent and proof synthesizer are untrusted. A deterministic verifier checks that authority is rooted in a structured grant, attenuated across typed transitions, and bound to the canonical action; a durable ledger reserves a consumable capability and issues a sink-checked `ExecutionLease`. Across two deterministic reproductions of a 400-case benchmark, 185/200 attacks reach a safe terminal resolution (remaining 15 crash/retry cases retain unknown external-effect status with at most one lease and no automatic retry), and 200/200 paired benign controls commit. On a sealed 50-attack set, 0 confirmed or possible unauthorized effects occur (44/50 benign controls post-fix). In 48 controlled runtime runs, deny/ask never reach the executor; TLC finds no invariant violation in the finite instance; foreground MCP message/file paths add ~80 ms median latency.

**Revvel hit:** Tightens the `spec-approved` -> `deliver:*` side-effect boundary (pairs with `spec-guard`, `gh-aw-safe-outputs`, `homi-gate`): bind side-effecting steps to a consumable, canonical-action-bound lease in `schemas/state.schema.json` so crash/retry cannot double-execute. No second pipeline.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). Claims at-most-once authorization (not exactly-once external effects) on foreground MCP message, file, and command-template paths. No code repo linked in abstract; full PDF not read.
