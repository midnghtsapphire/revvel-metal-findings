# toast

```json
{
  "id": "toast",
  "name": "TOAST: requirement compilation and trusted refinement against prompt injection",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.17952",
    "https://anonymous.4open.science/r/AgentPI-86A6"
  ],
  "license": "paper CC BY 4.0; code licence unknown (anonymous link returned 403 to fetch)",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "Compile the user request into a security requirement DSL before any tool output is read; only data from trusted writers may refine it; a harness checks every state-changing call against the current requirement. No model reading untrusted text decides whether a call runs.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-14",
  "updated": "2026-12-14"
}
```

**TOAST** -- arXiv **2612.17952** (submitted 2026-12-11). Trust follows who can write the data, not what it says; request preconditions are fixed before values are known. AgentDojo + AgentDyn, four agent models, important-instructions / tool-knowledge / adaptive attacks vs six system-level and four prompt-level defenses: on AgentDyn keeps >= 86% of undefended utility under attack, attack success 21.1-44.6% -> **<= 3.6%**, utility under attack up to 43.5 points above the strongest system-level defense at comparable runtime.

**Revvel hit:** the spec-approved WR *is* the compiled requirement: derive the deliver:* allowed effects from it before the coder reads issue comments or web pages, let only maintainer-authored inputs refine it. Same direction as escrow-clean-state and explicit-authz-scope, with a refinement step those lack.

**Honesty:** CAN-PARTIAL. Verified 2026-12-14 (America/Denver): arXiv abs (200) and HTML v1 (200, links anonymous.4open.science/r/AgentPI-86A6, which returned 403 to the fetcher; contents not seen). Not run.
