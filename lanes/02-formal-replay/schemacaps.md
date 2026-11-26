# schemacaps

```json
{
  "id": "schemacaps",
  "name": "SchemaCaps: re-approve a tool when a 'compatible' schema update widens its authority",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.30750",
    "https://doi.org/10.5281/zenodo.24233014",
    "https://zenodo.org/records/24233014"
  ],
  "license": "MIT (Zenodo artefact); paper accepted at ICAART 2027",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "existing MCP tool lock (agentgate.lock / mcp-hangar `pin --check`): besides digest drift, re-bind (re-approve) only when the new input schema is not a subschema of the approved one, i.e. an argument was added or widened. Fewer false alarms than pinning the whole schema, catches what 'compatible' lets through. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-26"
}
```

**SchemaCaps: When a Compatible Tool Update Silently Widens an AI Agent's Authority** (Ameur, Bouzefrane, Banerjee; arXiv **2611.30750**, submitted 2026-11-23; accepted ICAART 2027). Tools approved for an agent keep changing their JSON input schemas; of 8 surveyed MCP clients and scanners none is observed or documented to re-approve a tool whose input schema widens (two not determinable). Defines non-amplification over the schema-visible coordinates and a re-binding rule decided by subschema inclusion. Evidence: a Coq proof of composition, 48 regression tests, an exact-reference benchmark, and a pilot on 604 releases of 39 public MCP servers: 412 of 580 compatible schema changes widen some coordinate; at least 76 add or widen an authority-bearing argument. On existing tools the rule asks 645 re-approvals vs 1,197 for pinning the input schema (2,004 with descriptions) and 617 for plain compatibility. Behaviour change behind an identical schema is out of reach. Artefact on Zenodo (record 24233014, MIT, 2026-11-14): corpus, re-binding rule, checker benchmark, proxy and Coq proof (`schemacaps-artifact-v1.0.4-camera-ready.zip`).

**Revvel hit:** the coder's MCP tool surface is already locked (agentgate / mcp-hangar digest pin). Add a subschema check so a widening change forces a human re-approval, while a narrowing change does not. Test against mcp-digest-vectors.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): arXiv abs opened (HTML v1 404), Zenodo record page 200 and record API (title, MIT, file name). Artefact zip not downloaded or run.
