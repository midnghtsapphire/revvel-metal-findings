# forensic-answerability

```json
{
  "id": "forensic-answerability",
  "name": "Forensic Answerability / Exhibit: agent records admit a claim only when the required, signed evidence is bound to the same path; otherwise report an evidence gap",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.02531",
    "https://arxiv.org/html/2612.02531v1"
  ],
  "license": "arXiv preprint; no code link found in abs or HTML v1",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "deliver:* evidence contract: a 'done' claim is admitted only when each required evidence object (source, authority, policy, integrity) is valid and bound to the same recorded path; a missing object or binding yields an explicit evidence gap, never an inferred answer. Exhibit answered 36/36 forensic questions vs 15-21/36 for an OpenTelemetry baseline; every evidence removal failed closed.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**Forensic Answerability: When Do AI Agent Records Support a Claim?** (Zhang, Xia, Wu, Li, Yue, Tu; arXiv **2612.02531**, submitted 2026-12-01). Execution traces show what ran but not which recorded source, authority, policy or integrity evidence supports an incident claim, or whether a candidate rule would block the same path on replay. **Forensic answerability** is a question-specific contract for a selected sink: a claim is admitted only when its required evidence objects are valid and their relations are explicitly bound to the sink or the same recorded path; otherwise the check reports an **evidence gap**. **Exhibit** implements it with typed evidence admission, signed content-addressed artifacts, sink-centred causality-graph slices, and query-specific replay and policy feedback. On six matched executions with expectations frozen before each run, Exhibit answered **36/36** questions; an independent OpenTelemetry baseline answered 15/36 with typed semantics and 21/36 with its own signed seal. On three reproduced disclosed vulnerabilities only Exhibit answered replay and recurrence (18/18 vs 3, 9, 12). Every tested post-recording tamper probe was detected; each of seven evidence-removal interventions made the affected questions **fail closed**.

**Revvel hit:** Gives the deliver:* gate a precise rule for the evidence it already collects (attested receipt, git-harness bundle, CI logs): list the evidence objects a 'done' claim needs (the spec-approved WR hash, the head SHA, the test receipt, the approval record) and require each to be bound to the same SHA/path; if one is missing, the gate prints which one and refuses, instead of a model guessing. Pairs with attested, btae and approval-laundering. No code, so the pattern only. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200); the only GitHub links in the HTML are an advisory and OpenTelemetry conventions, no Exhibit repo. Numbers are the authors'.
