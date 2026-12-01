# flowsh

```json
{
  "id": "flowsh",
  "name": "Flowsh: an information-flow-controlled shell for AI agents",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.41839",
    "https://arxiv.org/html/2611.41839v1",
    "https://github.com/microsoft/fides-gateway"
  ],
  "license": "arXiv preprint; no Flowsh code link in abs or HTML v1 (checked 2026-12-01). Related MCP IFC gateway prototype microsoft/fides-gateway is MIT (no releases or tags)",
  "metal": 4,
  "determinism": 4,
  "revvel_hit": "wr:code coder shell runner (self-hosted runner only): label inputs (untrusted issue/PR text vs repo files) and ask for approval only when a consequential command could be influenced by untrusted data or send data out; reference for a later trial, not a new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-01"
}
```

**Flowsh: An Information Flow-Controlled Shell for AI Agents** (Kim, Trampert, Köpf, Kolluri, Tople, Zanella-Béguelin; arXiv **2611.41839**, submitted 2026-11-30). Extends information-flow control to the agent's shell: a dynamic runtime monitor tracks IFC labels across command execution and persistent files using **eBPF + OverlayFS** for the filesystem and a man-in-the-middle proxy for network, keeping one label for the agent context. Approval is requested only when IFC cannot guarantee that a consequential action is free of untrusted influence or that data does not reach an unauthorized reader. On Terminal-Bench and curated scenarios: **5-23x fewer approval requests** than sandboxes, utility preserved, approval requested for every unsafe action (authors). The paper cites `microsoft/fides-gateway` (MIT, "research prototype of an MCP gateway for propagating information-flow control labels and deterministically enforcing policies in agents"; created 2026-06-01, last push 2026-11-18, no releases).

**Revvel hit:** near-metal (kernel-level eBPF) version of the parsegap/ShellPlan lesson: decide on observed effects, not on the command string. For revvel-standards this only applies if the coder runs on a self-hosted runner; until then, borrow the rule "untrusted WR/PR text taints the run; a tainted run cannot push or call out without the gate". fides-gateway is the MCP-side counterpart to watch.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-01 (America/Denver): arXiv abs and HTML v1 opened; fides-gateway page 200 and repo API (license, dates, no releases/tags). Not run.
