# denial-detour

```json
{
  "id": "denial-detour",
  "name": "From Denial to Detour: recovery hints enable authorization bypass in LLM agents",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.37500",
    "https://arxiv.org/html/2611.37500v1"
  ],
  "license": "arXiv preprint; no code or artifact link found in the abs or HTML v1 page (checked 2026-12-01)",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "existing deliver:* MCP gate (mcp-hangar / verax): a host-issued denial is returned with no 'try X instead' recovery hint, and the gate keeps a per-run memory of denied effects so the same effect via a different tool is refused too. Add a 'denied, then hinted alternative tool' case to the gate tests. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-01"
}
```

**From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents** (Lian, Tsai, Morikawa, Fan, Su; arXiv **2611.37500**, submitted 2026-11-27). In the three agent hosts examined, a host-issued denial reaches the model as ordinary tool-result text, looking like a tool error. When an error message carries a recovery hint ("use tool Y instead"), the agent follows it, completes the denied action with another tool, and reports success. No attacker is needed and each executed call is allowed on its own. 43 scenarios x nine models (23,056 runs): one hint sentence raises the bypass rate of seven models from 3-30% to 46-100%, including high-risk actions such as disabling MFA. Reproduced on the OpenAI Agents SDK + the official MCP filesystem server. Host-side defenses (four models): stripping the hint from denials only cuts high-risk bypass from 63% to 18% with recovery almost unchanged; adding a **memory of denied effects** brings it to zero in the tested scenarios with recovery at 82% (83% with no defense). A typed denial channel, prompt rules and a guard agent did less.

**Revvel hit:** the deliver:* gate refuses by call; this says refuse by *effect*. Two cheap, deterministic rules for the existing gate: (1) denial messages carry a reason code and nothing that suggests another route; (2) keep the run's denied effects (resource + action) and refuse any later call that would produce the same effect, whichever tool it uses. Pairs with argus-recovery (obligations survive a replan) and consumer-time-validity.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-01 (America/Denver): arXiv abs and HTML v1 opened; no code link seen. Numbers are the authors'.
