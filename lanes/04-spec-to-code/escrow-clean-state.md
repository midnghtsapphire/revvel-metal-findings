# escrow-clean-state

```json
{
  "id": "escrow-clean-state",
  "name": "Escrow (authorize tool calls on clean model state)",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.15274"
  ],
  "license": "unknown (no code found)",
  "metal": 4,
  "determinism": 4,
  "revvel_hit": "Check a side-effecting call's targets (repo, recipient, path) against a fork of the model state from before any untrusted read; run it if they match, ask otherwise. Same idea revvel can apply without the serving layer: deliver:* targets must be derivable from the spec-approved WR alone.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**Escrow** -- arXiv **2612.15274** (submitted 2026-12-09). Reference monitor in the LLM serving layer, below the agent framework. Every input token is tagged with its source; once a session has read untrusted data, each side-effecting call is held and released only if a fork of the **clean** (pre-untrusted) state names the same targets; otherwise the user is asked. Runs on stock SGLang, vLLM and llama.cpp via token-level calls; optional engine extensions keep the clean state in GPU memory and let auditors replay each release decision. Claimed on AgentDojo and AgentDyn (incl. adaptive attacks): as many tasks completed as asking about every call, no attacker-supplied target run without approval, 15-19% fewer user prompts, throughput within 12% of the best tuned baseline.

**Revvel hit:** host-side version without a serving engine: the deliver:* gate computes the allowed targets (repo, branch, file list, label set) from the spec-approved WR before the coder reads issue comments or web content, and refuses any call whose target is outside that set. Pairs with overreach (token scope) and over-engineering-score (files outside the WR).

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract and HTML; no project code link found in the HTML. Not run.
