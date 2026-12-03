# semantic-firewall-mcp

```json
{
  "id": "semantic-firewall-mcp",
  "name": "Semantic Firewall for MCP: intent-bound authorization with a signed per-task passport and an MCP proxy",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.03586",
    "https://arxiv.org/html/2612.03586v1",
    "https://github.com/instabaines/semantic-firewall-mcp"
  ],
  "license": "MIT (GitHub API); no tags; last push 2026-10-20",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "Bind the deliver:* coder's MCP calls to the spec-approved task: a trusted issuer signs a per-task passport (ES256 JWT: tools, resources, audience, sender key); the proxy rejects anything outside it and holds high-risk calls for a human. Passport checks stopped every tested scope/resource escalation; Tamarin proof shows a plain proof-of-possession that does not cover the request body lets one observed proof authorize a different call.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**Right Intent, Malicious Action: Intent-Bound Authorization for Model Context Protocol Tool Calls** (Amure, Sanni; arXiv **2612.03586**, submitted 2026-12-02). MCP authorization decides at token issuance which tools a client may call and never sees the task. Here a trusted issuer signs a **per-task passport** listing permitted tools and resources; **SemFW**, an MCP proxy, rejects any call outside it, asks a local inspector model whether the remaining calls serve the task, and sends flagged high-risk calls to an authenticated human. On a fixed corpus the passport checks **stopped every tested scope and resource escalation**; the inspector cut in-scope misuse from 100% to at most 4.2% while passing 85.3-88.2% of benign calls; tracking where destination arguments came from cut AgentDojo false alarms 32.4% -> 6.9%. A **Tamarin** model proves authenticated issuance, confinement and approval integrity, and shows that a standard proof of possession that does not cover the request body lets an observed proof authorize a different call. Authors note it is untested whether passports let agents finish clean tasks. Repo README: ES256 passport with `cnf.jkt` sender constraint, DPoP-style proof with replay cache, decision order method allowlist -> tool scope -> resource binding -> inspector -> allow / human approval / block.

**Revvel hit:** Deterministic half only: when spec-approved fires, mint a passport from the approved WR (allowed tools, repo, paths, labels) and have the existing MCP gate (mcp-gate / verax / agent-gate) refuse any call outside it; bind approvals to the request body, not just the token (same lesson as approval-laundering). Skip the LLM inspector for the gate decision. Reference code only; no tags. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200; repo link read from the abstract comment and HTML); GitHub repo page 200, repo API (MIT, created 2026-03-27, pushed 2026-10-20 17:37 MDT) and README read. Not cloned or run. Numbers are the authors'.
