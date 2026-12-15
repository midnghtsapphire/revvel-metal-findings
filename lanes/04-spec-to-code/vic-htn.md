# vic-htn

```json
{
  "id": "vic-htn",
  "name": "VIC-HTN: verifiable intent compilation, LLM as untrusted parser",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.21640",
    "https://github.com/kang-hong-29/VIC-HTN-Verifiable-Intent-Compilation-with-LLMs-as-Untrusted-Parsers"
  ],
  "license": "paper arXiv non-exclusive; repo holds README only (no code, no licence) as of 2026-12-15",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "LLM emits only a typed intent; a deterministic envelope completes missing fields, plans (HTN), grounds critical params from a trusted registry and abstains on ambiguity. +9.6-35.1 pts argument correctness; 0/396 infeasible executed, 0/396 feasible refused.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-15",
  "updated": "2026-12-15"
}
```

**VIC-HTN** -- arXiv **2612.21640** (submitted 2026-12-14, AAAI 2027). Neuro-symbolic compiler for DeFi actions: the LLM is an untrusted parser that emits only a typed intent; a deterministic envelope fills or asks for missing fields, plans hierarchically, grounds execution-critical parameters from a trusted registry and pinned state, checks constraints and abstains. RIVET benchmark: 4,300 replay-verified episodes. Across nine parsers (4B-effective to 284B): +9.6 to +35.1 points transaction-argument correctness over each model's best LLM-only baseline; deterministic completion alone outweighs the 12.3-point spread across model sizes; 0/396 infeasible requests executed and 0/396 feasible controls refused.

**Revvel hit:** same shape as compiled-ai / agent-spec for the WR -> wr:code step: the model parses the WR into a typed packet (schemas/, insertion point 2); repo, branch, paths and labels come from a trusted registry, never from model text; missing fields become a QUESTION, not a guess. Evidence that the envelope matters more than model size -> cheaper OpenRouter model is fine.

**Honesty:** CAN-PARTIAL. Verified 2026-12-15 (America/Denver): arXiv abs (200), HTML v1 (200, links repo); repo root via connector contains README.md only. Not run.
