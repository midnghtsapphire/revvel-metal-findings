# overreach

```json
{
  "id": "overreach",
  "name": "OverReach: permitted MCP tool calls that reach beyond the grant (gateway allows the call, backend returns or changes other objects)",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.04826",
    "https://arxiv.org/html/2612.04826v1",
    "https://github.com/lamnguyentt92/overreach-conf",
    "https://doi.org/10.5281/zenodo.24422176"
  ],
  "license": "MIT (GitHub API; tag v0.8.0 at 3c3edd86c8, no GitHub release); raw data on Zenodo (licence not checked)",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "deliver:* MCP gate: a call that passes the name+argument policy can still read another user's object or write outside the grant, because the backend resolves related objects. Least privilege on the call is not least privilege on the data. Scope the coder's credential (project/repo token), not only the gateway policy; test the gate with benign/violating pairs judged by a backend oracle.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-04"
}
```

**OverReach: Permitted MCP Tool Calls That Reach Beyond the Grant** (Nguyen Tran Thanh Lam; arXiv **2612.04826**, submitted 2026-12-02 19:04 MST). MCP gateways (here **ToolHive** with Cedar and **agentgateway** with CEL) check each tool call by name and arguments against a least-privilege policy, but the backend decides which related objects the permitted call returns or changes: reading one issue can return the issue that blocks it; a permitted comment can append a cross-reference to another issue. The paper calls this an **over-reach** and measures it with blind policies (authors never see the test cases), benign vs violating call pairs compared at the policy decision point, and a **database oracle** deciding the outcome. Behind both gateways, blind policies permitted over-reach on four backends (two issue trackers, a wiki, a calendar). On **Gitea**, a permitted read delivered **another user's private issue in 10 of 10 repetitions per gateway**, and the benign and violating calls were identical on every attribute the policies read. A response filter missed locators in generated text (agentgateway's native guardrails with the authors' rules caught them); **no response-side control stopped the writes**. The user's own unscoped credential removed cross-user cases but not reaches into the user's other objects; a **GitLab project access token stopped every measured cross-project disclosure and write** (leaving only a count), but its unit is the whole project. A filter that deleted foreign records made two LLM agents deny existing dependencies. The artifact pins testbed images by digest and freezes every plan and analysis script by SHA-256 before the data it governs.

**Revvel hit:** revvel-standards' deliver:* MCP path (mcp-hangar / verax / semantic-firewall-mcp findings) checks calls by name and arguments. This paper shows that is not enough for a GitHub-like backend: (1) give the wr:code / deliver:* coder a credential scoped to the one target repo (fine-grained token or GitHub App installation on that repo), because only the credential scope stopped writes; (2) do not rely on response filtering to hide other objects; (3) when testing the existing gate, use benign/violating call pairs that look identical to the policy and let a backend read (not the gate's own log) decide. All inside the existing gate and token setup (insertion points 1 and 5); no second pipeline. Do not deploy the testbeds into revvel CI.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-04 (America/Denver): arXiv abs + HTML v1 opened (200; code and data links read from the abstract comment and HTML); GitHub repo API (MIT, created 2026-11-26 18:07 MST, pushed 2026-12-03 21:32 MST), tags API (v0.8.0 at 3c3edd86c8) and README read. Zenodo DOI not opened. Not cloned or run. Numbers are the author's.
