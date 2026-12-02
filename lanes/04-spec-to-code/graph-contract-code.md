# graph-contract-code

```json
{
  "id": "graph-contract-code",
  "name": "Managing Specification, Not Code: Graph -> Contract -> Code deployment and maintenance (feasibility study)",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.01657",
    "https://arxiv.org/html/2612.01657v1"
  ],
  "license": "arXiv preprint; no code link found in abs or HTML v1 (only GumTree cited)",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "wr:code handoff idea: per-module contracts generated mechanically (zero model tokens) from the approved spec, coder sees only the contract, and a change request becomes a contract diff patched in place (4/4 correct at 7k-22k input tokens vs ~126k for whole source). Fits as a step inside the existing wr:code job, not a new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-02"
}
```

**Managing Specification. Not code: A feasibility study of Graph -> Contract -> Code Deployment and Maintenance** (Yeung; arXiv **2612.01657**, submitted 2026-12-01). The managed unit is the specification: a rulebook plus a few human rulings becomes a typed knowledge graph; per-module contracts are generated from the graph **mechanically, with zero model tokens**; independent coder agents write code from the contracts only; rule tests judge. A change request becomes a graph and contract diff, not a line diff. Board-game rules engine (374 rules, 116 tests): cloud coders 113/116 with interface nodes in the graph (86/116 without); DeepSeek V4 Flash 94/116 one-shot, 103/116 after a no-test repair loop, for under US$0.11; a conventional coder 0/116 without interface names, 87/116 with them. Patching from the contract diff reproduced the reference pass/fail set in 4/4 changes at 7k-22k input tokens (uploading all source: ~126k, also 4/4); regenerating whole modules matched only 2/4. Second test bed (D&D 5e SRD 5.1 combat rules, 299 tests): contract pipeline 288/299 vs 243/299 conventional, but the maintenance token advantage shrinks to ~3x. The author claims addressability, not brevity, and lists what is not shown (fewer defects, CI/CD cost, local-model feasibility).

**Revvel hit:** spec-approved already freezes the WR; this suggests the wr:code step hand the coder a mechanically derived contract (interfaces + rules it must satisfy) instead of the prose WR, and that a WR amendment be delivered as a contract diff and patched in place rather than regenerated. Interface names in the contract mattered most. Pairs with compiled-ai and factorspec. One step inside the existing job; no second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-02 (America/Denver): arXiv abs and HTML v1 opened (200); no code link. Single-author feasibility study on two rule-engine test beds; numbers are the author's.
