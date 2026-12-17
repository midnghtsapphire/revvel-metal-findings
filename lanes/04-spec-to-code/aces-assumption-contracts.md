# aces-assumption-contracts

```json
{
  "id": "aces-assumption-contracts",
  "name": "ACES: assumptions as specification for agent-built query engines",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.26905"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 3,
  "determinism": 4,
  "revvel_hit": "Make every assumption the coder may rely on explicit in the spec as machine-checkable predicates (a specialization contract), then verify by refinement. Prevents over-specialized (wrong) and under-specialized (slow) agent code.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**ACES: Specializing Query Engines with AI Agents under Assumption Contracts** -- arXiv **2612.26905** (submitted 2026-12-16, preprint; cs.SE/cs.MA). Agents can generate workload-specialized query engines, but leave assumptions implicit. ACES states user-permitted assumptions in a specialization contract, models data properties as machine-checkable predicates (abstract relational assumption model), and combines refinement-based verification with witness-guided optimization. Evaluated on TPC-H across five frontier LLMs (numbers in the paper; abstract truncated in this read).

**Revvel hit:** Spec shape for `spec-approved` WRs: an 'allowed assumptions' block of checkable predicates the coder may rely on; anything else is out of scope. Pairs with vic-htn, compiled-ai, sater-requirements-oracle.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); only the first part of the abstract was read; no code link seen.
