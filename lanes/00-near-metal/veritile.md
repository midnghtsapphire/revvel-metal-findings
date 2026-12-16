# veritile

```json
{
  "id": "veritile",
  "name": "VeriTile: machine-checked verification of Triton kernels",
  "lane": "00-near-metal",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.23724"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 5,
  "determinism": 5,
  "revvel_hit": "Triton embedded in Lean with formal semantics; kernels copied almost line by line and proved against a spec or reference kernel, with LLM agents doing proof work. Only relevant if revvel ships custom GPU kernels.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents** -- arXiv **2612.23724** (submitted 2026-12-15). Embeds Triton in Lean with a formal semantics so a kernel is transcribed nearly line by line and properties (spec correctness, equivalence to a reference kernel) are stated as theorems; handles floating point explicitly; LLM agents reduce manual proof effort.

**Revvel hit:** low today (no custom kernels in revvel-standards); keep as the near-metal reference for "agent writes, checker proves" next to verified-coding-nano-vllm and checker-approval-gap.

**Honesty:** CAN-PARTIAL. Verified 2026-12-16 (America/Denver): arXiv abs (200); HTML v1 returned 404 this run. No code found.
