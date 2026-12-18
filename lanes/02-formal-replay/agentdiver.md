# agentdiver

```json
{
  "id": "agentdiver",
  "name": "AGENTDIVER: Auditing LLM Agent Execution from a Program-Analysis Perspective",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.28485"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "standards/ & skills — compile revvel-standards SOPs and skills once into an Agent Control-Flow Graph (ACFG) so static, runtime, and post-hoc prerequisite/taint audits run over a shared IR instead of re-prompting an LLM judge.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**AGENTDIVER: Auditing LLM Agent Execution from a Program-Analysis Perspective** -- arXiv **2612.28485** (submitted 2026-12-16, preprint; cs.PL). Treats natural-language directives (SOPs, reusable skills, safety policies) as computer programs and the LLM agent as their stochastic interpreter. Compiles unstructured directives once into a shared Agent Control-Flow Graph (ACFG), enabling control-flow and data-flow analyses (taint analysis, program slicing) across static, runtime, and post-hoc auditing. Across four agent-auditing tasks (including runtime policy violation), AgentDiVer reports state-of-the-art auditing effectiveness while cutting downstream auditing latency by 74.7% and token cost by 51.8% after one-time compilation.

**Revvel hit:** Directly complements `compiled-ai`: compile `revvel-standards` SOPs/skills once into an IR (insertion point 3) so `deliver:*` checks for skipped prerequisites or tainted inputs run deterministically over the graph rather than paying per-run LLM judge latency.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). No code repo linked in abstract; full PDF not read.
