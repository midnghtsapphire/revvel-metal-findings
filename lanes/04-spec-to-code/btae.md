# btae

```json
{
  "id": "btae",
  "name": "BTAE: Bottom-Up Traceable Agentic Engineering (Engineering Protocol Engine)",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.40640",
    "https://arxiv.org/html/2611.40640v1"
  ],
  "license": "arXiv preprint; 'companion reference implementation and reproducible benchmark suite are described in the manuscript' but no public code link found in abs or HTML v1 (checked 2026-12-01)",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "deliver:* gate evidence: accept a test result only when its JUnit artifact is bound by SHA-256 to the current head and spec revision (stale runs are not evidence); approvals are signed (Ed25519) and waivers time-bounded; protected paths fail closed. Shapes for schemas/ and the existing gate; no new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-01"
}
```

**BTAE: Bottom-Up Traceable Agentic Engineering via Deterministic Knowledge Graphs and Four-Dimensional Epistemic Governance** (Yang, Li; arXiv **2611.40640**, submitted 2026-11-30). Argues agent scaffolds let stale test runs, silent architecture drift, risk self-downgrades and unverified host claims pass completion gates. Tracks four states per engineering entity: design approval, implementation mapping, verification execution, and defeasible validity (ATMS slices). The Engineering Protocol Engine pairs a Directory-Merkle knowledge graph with a fail-closed governance plane: risk floors and protected paths from blast radius, **Ed25519 approvals**, time-bounded ADR waivers, **JUnit artifacts bound to SHA-256 manifests**, hash-chained audit log. On its own 7,338-LOC repo and a 620-trial fault-injection benchmark: 10/10 **byte-identical rebuilds** (132.2 ms; 57.5 ms incremental), conditional false acceptance 49.5% (Git+CI+static baseline) -> 11.1% with anchored policy boundaries, 0/60 false rejections (authors).

**Revvel hit:** closest paper yet to the spec-approved -> deliver:* contract: approval, mapping and verification are separate signed facts, and a test pass only counts if bound to the current hash. Borrow the four-field state for `schemas/state.schema.json` and the "stale evidence is not evidence" rule in the gate. Pairs with truthgate, consumer-time-validity, attested.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-01 (America/Denver): arXiv abs and HTML v1 opened; no code link seen. Numbers are the authors'.
