# argus-recovery

```json
{
  "id": "argus-recovery",
  "name": "The Detour Is the Danger: workflow security downgrade during agent recovery (ARGUS)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.33605",
    "https://arxiv.org/html/2611.33605v1"
  ],
  "license": "arXiv preprint; no code or artifact link found in the abs or HTML v1 page (checked 2026-11-27)",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "existing deliver:* gate: when a tool or Skill step fails and the coder replans, the replacement path must still carry the original step's protection evidence (scan/authorize receipt bound to the same resource) before the sensitive call runs. Add fault-injection cases (failed scan tool, missing Skill) to the gate's tests. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-27"
}
```

**The Detour Is the Danger: Preserving Security During LLM Agent Recovery** (Ma, Li, Wu, Gao, Zhou, Xu, Zhang; arXiv **2611.33605**, submitted 2026-11-25). Names a threat class, *workflow security downgrade*: when a tool or Skill fails, the agent replans and finishes the task by a route that skips the original protection (e.g. drops scan -> authorize -> upload and just uploads). No prompt injection or tool tampering needed; the failure alone triggers it. Measured by fault injection in an executable MCP/Skill environment (seven LLMs, twelve task templates, three security-sensitive domains). Fix: **ARGUS**, obligation-preserving recovery = resource-bound security evidence + isolated validation of the recovery plan + execution-time enforcement. In a separate 864-run evaluation, ARGUS under enforcement prevented all observed protection-loss events; recovery assistance gave model-dependent gains in protected task completion over plain blocking.

**Revvel hit:** the deliver:* gate already checks the approved call; this adds "and every obligation the approved workflow carried still holds after a retry/replan". Concretely: bind each protection receipt (scan, review, approval) to the resource hash, and have the gate refuse a sensitive call whose resource has no matching receipt, regardless of which path the coder took to get there. Pairs with consumer-time-validity (re-check at use) and tool-call-smuggling (approved = dispatched).

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-27 (America/Denver): arXiv abs and HTML v1 opened; no code link seen. Numbers are the authors'.
