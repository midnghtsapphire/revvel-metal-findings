# answering-is-administering

```json
{
  "id": "answering-is-administering",
  "name": "When Answering Is Administering: permission replies that rewrite coding-agent policy",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.32195",
    "https://arxiv.org/html/2611.32195v1"
  ],
  "license": "arXiv preprint; artifact link is an anonymous.4open.science repo (401 when opened 2026-11-26)",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "spec-approved / deliver:* approval path: whoever answers an approval (bot, relay, remote service) may grant this one call only and must never change the policy or deny rules later calls are checked against. Any policy-file or label-rule change goes through a separate human-only path with recorded authorship. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-26"
}
```

**When Answering Is Administering: Permission Replies That Rewrite Coding-Agent Policy** (Fei et al.; arXiv **2611.32195**, submitted 2026-11-24, cs.CR). Claude Code lets plugins and remote services answer permission prompts and documents that an answer cannot override the operator's deny rules. Over a whole run that fails: one answer can carry a policy update that deletes the deny rule protecting the project's secrets; later calls then read them, in that session and the next, even inside the vendor's strict sandbox. Root cause: only updates that add or replace allow rules are checked, and the deletion leaves the same record as an operator edit, so the runtime cannot tell who wrote a rule. The authors prove two tight bounds: a runtime that cannot tell who wrote a rule may accept only updates that keep every denied call denied; one that records authorship may let each party remove only its own restrictions. The bounds predicted the outcome in all thirteen permission designs across ten agent systems (Codex, Gemini CLI, opencode, Goose predicted before running). A survey of 2,227 marketplace plugins found two that send policy updates.

**Revvel hit:** revvel-standards' approval answer (label, `/approve`, bot reply) must be scoped to one call and carry no policy change. Rule changes (`.github/`, CODEOWNERS, label rules, allowlists) are a separate human path and stay control-plane (see ci-authority-escalation). Pairs with spec-guard / agent-approval-check.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): arXiv abs + HTML v1 opened. Anonymous artifact link returned 401; code not seen or run.
