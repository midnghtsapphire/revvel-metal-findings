# sater-requirements-oracle

```json
{
  "id": "sater-requirements-oracle",
  "name": "SATER: requirements as the oracle for acceptance-test generation",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.22161"
  ],
  "license": "paper CC BY-NC-ND 4.0; RAW benchmark release not linked in abs/HTML",
  "metal": 1,
  "determinism": 2,
  "revvel_hit": "Acceptance tests must be generated from the requirements/design, never from the implementation under test, or defects become expected results. Generate deliver:* acceptance checks from the spec-approved WR before code exists.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-15",
  "updated": "2026-12-15"
}
```

**SATER** -- arXiv **2612.22161** (submitted 2026-12-14, SANER 2027). Execution-free acceptance-test generation as MCTS lookahead over specified behaviour: Elite agent proposes actions, Model agent predicts state from the design, Critic judges validity/coverage from the requirements, Discriminator validates trajectories. Releases RAW (10 Android apps with requirements, design docs and practitioner-validated scenarios). Improves coverage and scenario quality over single-agent RAG baselines across backbones including lightweight ones (no single headline number in the abstract).

**Revvel hit:** principle more than tool: the acceptance checks for deliver:* come from the WR spec at spec-approved time and are frozen (pairs with qed-leaf, cadence DRAFT criteria); the coder never edits them. Multi-agent MCTS itself is too nondeterministic to put in the gate.

**Honesty:** CAN-PARTIAL. Verified 2026-12-15 (America/Denver): arXiv abs (200) and HTML v1 (200); no code/benchmark URL found. Licence is non-commercial/no-derivatives (paper only).
