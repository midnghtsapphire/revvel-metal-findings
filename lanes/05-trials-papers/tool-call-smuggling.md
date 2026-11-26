# tool-call-smuggling

```json
{
  "id": "tool-call-smuggling",
  "name": "Tool-call smuggling: guard and executor parse the same tool-call JSON differently",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.30624",
    "https://arxiv.org/html/2611.30624v1"
  ],
  "license": "arXiv preprint; artifact link is an anonymous.4open.science repo (401 when opened 2026-11-26)",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "existing deliver:* MCP gate (mcp-hangar / verax / mcp-gate): parse each tool call once, keep only the fields of the approved schema (JSON text inside string arguments included), and hand those exact bytes, sealed with the call ID, to the executor. Add duplicate-key and disguised-key cases to the gate's tests. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-26"
}
```

**Oops!... I Parsed It Again: Tool-Call Smuggling Against LLM Agents** (Santos-Grueiro, Romero-Ruiz; arXiv **2611.30624**, submitted 2026-11-23, cs.CR). The same tool-call bytes are parsed by provider, gateway, SDK, framework, guard and executor; JSON leaves choices open (e.g. which copy of a repeated key counts). When guard and executor choose differently, the guard approves one call, the executor runs another, and the audit log names the approved one. Six divergence classes; a differential harness feeds identical bytes to 17 pinned parser/validator configurations and most pairs disagree on some inputs, including two official MCP SDKs. On tau-bench and AgentDojo tasks, an in-transit attacker cancels another customer's reservation and creates a file the guard blocks by name. Models do not write duplicate keys into the call itself but copy one verbatim into JSON text inside an argument, which a Python guard and a Go executor read differently. Fix (authors): parse once, keep only approved-schema fields, seal with the call ID; stopped all 7,412 crafted inputs.

**Revvel hit:** this is the approval-binding rule (approved call = dispatched call) at the parser layer. In the existing deliver:* gate: (1) one canonical parse, re-serialize the approved fields, dispatch those bytes, never the raw string; (2) reject duplicate keys and unknown fields; (3) add the duplicate-key / nested-JSON-text cases next to the agent-evidence-vectors approval-binding corpus in the gate's tests.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): arXiv abs + HTML v1 pages opened (200). The anonymous artifact link returned 401; code not seen or run. Numbers are the authors'.
