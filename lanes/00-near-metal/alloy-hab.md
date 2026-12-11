# alloy-hab

```json
{
  "id": "alloy-hab",
  "name": "Alloy + Hardware Awareness Benchmark (execution-tested hardware docs for coding agents)",
  "lane": "00-near-metal",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.16421"
  ],
  "license": "paper",
  "metal": 5,
  "determinism": 2,
  "revvel_hit": "When a wr:code task targets kernels or uncommon hardware, hand the coder a catalog of execution-tested primitives (not raw vendor manuals) and a short pre-check of what the model already knows; pattern only.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-11",
  "updated": "2026-12-11"
}
```

**Beyond the Headers** -- arXiv **2612.16421** (submitted 2026-12-10). HAB: 17 execution-free questions that predict a model's kernel pass rate on a target (Spearman rho 0.62; every pair scoring >=95% passed 100% of unassisted GPU matrix tasks). Alloy: execution-tested kernel primitives, appended to manuals or served by a lookup tool. On a RISC-V many-PE research accelerator, correct-and-fast (>=80% of best known) GEMM/Dual-GEMM from Kimi K3.1 went 5% -> 55%; interactive lookup cut token cost per passing kernel 4.9x vs the appended catalog and 12.1x vs vendor manuals.

**Revvel hit:** low today (revvel-standards ships no kernels). Keep as the rule for any future near-metal deliver:* work: give the coder verified primitives, not manuals; probe knowledge before synthesis. No pipeline change.

**Honesty:** CAN-PARTIAL. Verified 2026-12-11 (America/Denver): arXiv API abstract and HTML (200). No code link found in the HTML.
