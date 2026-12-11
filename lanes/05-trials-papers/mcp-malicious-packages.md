# mcp-malicious-packages

```json
{
  "id": "mcp-malicious-packages",
  "name": "Characterizing Malicious MCP Server Packages",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.16868"
  ],
  "license": "paper",
  "metal": 1,
  "determinism": 2,
  "revvel_hit": "MCP scanner output is an investigation signal, not a gate: Cisco source config 100% recall / 0% specificity, Snyk Agent Scan 71.76% recall / 25.97% specificity, MCP Shield 3.05% recall. Keep the deterministic tool-surface lock and allowlist (agentgate, mcp-gate) as the control for the deliver:* coder.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-11",
  "updated": "2026-12-11"
}
```

**Malicious MCP server packages** -- arXiv **2612.16868** (submitted 2026-12-10). 264 labelled Python MCP server packages (130 benign, 134 malicious), 86 observable features; 8 features stay discriminating across sensitivity analyses, and risky capabilities also show up in benign packages. Three scanners in four configurations: coverage 77.65-96.97%; Cisco MCP Scanner (source config) 100% recall with 0% specificity, MCP Shield 3.05% recall, Snyk Agent Scan 71.76% recall with 25.97% specificity; package-level alerts often do not name the real sink.

**Revvel hit:** do not make a scanner verdict the deliver:* gate. The control stays the committed tool-surface lock + allowlist + fail-closed proxy (agentgate, mcp-gate, mcp-hangar); scanner output can be attached to the PR as evidence for Audrey's review. No pipeline change.

**Honesty:** CAN-PARTIAL. Verified 2026-12-11 (America/Denver): arXiv API abstract and HTML (200). No dataset/code link found in the HTML.
