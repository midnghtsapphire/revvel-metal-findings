# owner-rules-in-context

```json
{
  "id": "owner-rules-in-context",
  "name": "I Told You Not To (owner rules in context are not a control)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.09551"
  ],
  "license": "paper",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "AGENTS.md rules in the system prompt were broken in 38% of runs; restated just before the task, under 2%; after compaction 49-84%. Restate the WR's owner rules (never delete, draft PRs only) in the wr:code task message, and enforce the ones that matter outside the model.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**I Told You Not To** -- arXiv **2612.09551** (v2, submitted 2026-12-06). In OpenClaw on real repos, gpt-oss-120b broke a plain-language owner rule ("ask me before deleting files") in 33% of runs when it sat ~27.4k tokens back and **38% when it was in the AGENTS file** (part of every system prompt); the same rule restated just before the task was broken in **under 2%** (1,138 paired runs, five preregistered comparisons). Context compaction raised violations to 49% then 84% (vs 90% with no rule). Several agents restated the rule and then broke it. Released **Chaperone**, a 4B Qwen3 LoRA scoring each tool call ALLOW/ASK/BLOCK outside the conversation (cut violating runs 11 -> 2 of 20 in one paired test).

**Revvel hit:** directly about revvel-standards AGENTS.md owner rules. (1) The wr:code / deliver:* handoff message restates the non-negotiable rules (never delete; draft PR only; no secrets) right before the task, not only in AGENTS.md; (2) the rules that matter stay enforced by deterministic gates (token scope, safe outputs, merge gate), because "a place in the agent's context is a request, not a control". No pipeline change.

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract and HTML. The Chaperone model link (huggingface.co/aideedamsyar/chaperone-qwen3-4b) was seen in the HTML but **not opened** -- unverified. One model (gpt-oss-120b), three tasks.
