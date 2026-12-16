# ccf-smart-casual

```json
{
  "id": "ccf-smart-casual",
  "name": "Lean Mean Tracing Machines: smart casual verification of CCF",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.24719",
    "https://github.com/microsoft/CCF"
  ],
  "license": "CCF Apache-2.0 (not re-opened this run); paper arXiv",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "Lean specs + agent-written machine-checked proofs + trace validation of production code, run continuously in CI. A production-scale precedent for checking the handoff state machine against recorded runner traces.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**Lean Mean Tracing Machines: Continuous Validation of the Confidential Consortium Framework** -- arXiv **2612.24719** (submitted 2026-12-15). Microsoft's CCF team: specifications in Lean, AI agents constructing machine-checked proofs of protocol properties, and trace validation connecting specs to production code, run continuously. The HTML links concrete microsoft/CCF PRs (#8600, #8693, #8720, #8728, #8824, #8831, #8921).

**Revvel hit:** write the WR -> spec-approved -> wr:code -> deliver:* transitions as a small spec, log each runner transition, and validate traces against the spec in CI (insertion point 5). Agents can draft proofs; the checker decides. Pairs with tigerbeetle-dst, tap-lean-sop, chronicle.

**Honesty:** CAN-PARTIAL. Verified 2026-12-16 (America/Denver): arXiv abs (200), HTML v1 (200); microsoft/CCF latest release ccf-7.0.32 (2026-12-10 UTC) via GitHub connector. Linked PRs not opened; licence not re-read this run.
