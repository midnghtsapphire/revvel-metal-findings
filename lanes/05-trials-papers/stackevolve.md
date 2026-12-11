# stackevolve

```json
{
  "id": "stackevolve",
  "name": "StackEvolve (verification-first agent optimization of AI systems)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.16914"
  ],
  "license": "paper",
  "metal": 3,
  "determinism": 3,
  "revvel_hit": "deliver:* speed claims are accepted only through a frozen gate: static checks, same-node interleaved AB/BA benchmark with small-sample sequential gating, evidence-only review, whole-step rollback. Parallel coders take file-scoped claim leases in isolated worktrees.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-11",
  "updated": "2026-12-11"
}
```

**StackEvolve** -- arXiv **2612.16914** (submitted 2026-12-10). Parallel coding agents optimize live 8-GPU AI stacks (verl, Slime, vLLM). They coordinate through file-scoped claim leases across isolated worktrees, and a **frozen four-gate core** decides acceptance: static checks, same-node interleaved AB/BA benchmarking with small-sample sequential gating, evidence-only review, and whole-step rollback. Rejected verdicts go back only as read-only context. Reported: blocks timing false positives and benchmark-winning invalid patches before merge; verl coding-agent RL 2.32x whole-step speedup in paired runs (3.81x non-environment across snapshots) at preserved accuracy and BF16 alignment; reused unchanged on 200-step math RL, 1.65x.

**Revvel hit:** the acceptance gate for any deliver:* change that claims a speedup (and for METAL spikes' RESULTS.md): baseline and candidate run interleaved AB/BA on the same machine, accepted only by a sequential test, otherwise rolled back. File-scoped claim leases match the existing one-coder-per-file rule. Pattern only; no pipeline change (insertion point 5 if ever trialled).

**Honesty:** CAN-PARTIAL. Verified 2026-12-11 (America/Denver): arXiv API abstract and arxiv.org/html/2612.16914v1 (200). No code link found in the HTML -- no artifact to pin. Numbers are the authors' own.
