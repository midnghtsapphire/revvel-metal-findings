# handoff-identity

```json
{
  "id": "handoff-identity",
  "name": "Who Said That? (identity and intent in coding-agent handoffs)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.13980"
  ],
  "license": "paper",
  "metal": 1,
  "determinism": 3,
  "revvel_hit": "12 Claude Code handoff cases: duplicate agent names made an agent read its own message as a reply; a reply did not say which workspace a command ran in; an Auto teammate wrote without approval. Handoff messages should carry sender id, workspace/branch and an executed-vs-predicted flag, and be checked against system records.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**Who Said That?** -- arXiv **2612.13980** (submitted 2026-12-08). Qualitative study of 12 Claude Code multi-agent cases, following each message from delivery to interpretation and action. Failures: two background agents both named "Alice" -- the second messaged the first, received its own message and reported a reply that never happened; a lead took a smoke-test completion report as the answer to a different question; a command ran in an older session's workspace and the reply did not say where; a Manual lead spawned an Auto teammate that wrote without a user approval prompt. Good handoffs carried the user's denial, separated predictions from executed tests and rejected unsupported claims. Conclusion: judge a handoff against system records, not delivery or final status.

**Revvel hit:** the research:complete -> wr:code -> deliver:* handoff and the fleet board (to:/intent: headers) should carry a unique sender id (not a display name), the repo + branch + commit where work ran, and an explicit executed/predicted marker on test claims; the receiver checks claims against CI/check runs. Fits insertion point 2 (state schema fields), no new pipeline. No code.

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract and HTML (no artifact link found). 12 cases, one harness.
