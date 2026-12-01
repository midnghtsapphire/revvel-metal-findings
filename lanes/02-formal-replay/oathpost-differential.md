# oathpost-differential

```json
{
  "id": "oathpost-differential",
  "name": "One Policy, Four Interception Points: differential testing of agent governance (Oathpost)",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.40820",
    "https://arxiv.org/html/2611.40820v1"
  ],
  "license": "arXiv preprint; ancillary files on arXiv (measurement harness, generated cases, raw results); no public Oathpost repo found (GitHub repo search 'oathpost' empty, 2026-12-01)",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "existing deliver:* gate tests: if the same policy is enforced at more than one point (MCP gateway, pre-tool hook, CI job), replay one case set through every point and diff decision + audit record; include integers >= 2^53 and dropped-argument cases, and compare the recorded request, not just allow/deny. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-01"
}
```

**One Policy, Four Interception Points: Differential Testing of Agent Governance** (Shaw; arXiv **2611.40820**, submitted 2026-11-30; 41 pages, ancillary harness + cases + raw results). Tests whether one policy means the same thing in-process (SDK), in front of an MCP server, on an egress proxy, and in a coding agent's pre-tool hook, on one system (Oathpost) whose four front-ends call one PDP that cross-checks two policy engines. Replays its test cases plus 1,360 generated cases through all four (1,865 comparisons per run): decisions, rule verdicts and audit records matched the SDK path except **one defect**: for an integer argument of magnitude >= 2^53 the hook bridge never asked the PDP, so the call was refused with no decision record (fail-closed) or let through as only an "evidence gap" (fail-open). 97 of 217 dropped-argument faults were caught only by comparing the recorded request, not the decision. Of loaded engine mutants, the two engines disagreed for 66% and 25% survived every case. Median decision latency 39.5 ms (SDK) to 91.8 ms (MCP), one laptop.

**Revvel hit:** a cheap, deterministic test shape for the gate we already have: one case set, every enforcement point, diff everything (decision, rule, recorded request). JSON numbers past 2^53 and dropped args are the regression cases to add. Pairs with tool-call-smuggling (parse once) and agent-evidence-vectors.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-01 (America/Denver): arXiv abs and HTML v1 opened; ancillary files listed, not downloaded. Numbers are the author's.
