# hercules-rebuke

```json
{
  "id": "hercules-rebuke",
  "name": "Hercules' Rebuke: Mission-Scoped Runtime Monitoring for LLM Agents",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.28020"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "spec-approved mission file — enforce explicit WR constraints by deterministic value matching, and when an underspecified parameter requires human approval, admit only that concrete value rather than widening the standing policy.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**Hercules' Rebuke: Mission-Scoped Runtime Monitoring for LLM Agents** -- arXiv **2612.28020** (submitted 2026-12-17, preprint; cs.CR). Captures user-stated constraints in a task-specific mission file, enforces explicit constraints via deterministic value matching, and asks the user to approve unspecified parameter values sourced from untrusted content. Crucially, approval admits the concrete value without expanding standing authorization rules. Evaluated on AgentDojo (explicit constraints alone catch 84/185 attacks; with simulated careful user, 154/185), Progent traces (stops 176/195 attacks with 6/52 clean blocks vs Progent's 151 attacks and 20 clean blocks), and live Janus (0 attacks executed under alignment-aware user).

**Revvel hit:** Clean policy rule for `spec-approved` WRs (insertion point 3, alongside `capproof` and `spec-guard`): concrete-value-only approvals prevent scope creep across retries.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). No code repo linked in abstract; full PDF not read.
