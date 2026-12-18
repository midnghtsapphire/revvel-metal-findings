# self-induced-livelock

```json
{
  "id": "self-induced-livelock",
  "name": "Self-Induced Livelock in LLM Agent Harnesses",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.29384"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "deliver:* / agent-fallback loop guard — add a deterministic progress monitor (require new text from unseen tool calls or writes with a new tool+args pair) and calibrate compaction thresholds above the active working-set size so compaction cannot evict required spec/code files into an infinite re-read loop.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**Self-Induced Livelock in LLM Agent Harnesses** -- arXiv **2612.29384** (submitted 2026-12-17, preprint; cs.SE). When an agent harness compacts older messages into a summary, it can evict a file the model still needs; re-reading that file triggers another compaction that evicts a different file. Replacing the LLM with a deterministic script that reads missing files and acts once all are present still traps the harness in a cycle ("self-induced livelock"). Pre-registered predictions from harness code and calibrated request sizes matched 60/62 outcomes. Loops reproduced in six released harnesses (four ran to timeout; Hermes sent 132M input tokens without a result). A deterministic progress monitor checking for new text from unseen tool calls or writes with a new tool+args combination stopped 48/48 scripted loops, let 48/48 controls finish, and forwarded 86.8%--99.8% fewer tokens on loops. Across 20 harnesses, 2,452/6,011 issues were classified as loop-related (share more than doubled from 2025Q1 to 2026Q3).

**Revvel hit:** Same pipeline, hard stop on runaway token burn: instrument `agent-fallback.yml` / `deliver:*` harness loops with a deterministic unseen-(tool, args) progress monitor and keep compaction thresholds above the active `wr:code` + target-file working set.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). No code repo linked in abstract; full PDF not read.
