# cuverflo

```json
{
  "id": "cuverflo",
  "name": "CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels",
  "lane": "00-near-metal",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.29125"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 5,
  "determinism": 5,
  "revvel_hit": "Near-metal verification & deliver:* anti-tampering pattern — lock the spec + trusted axioms outside agent edit rights, scan compiled output (PTX/IR) for disallowed instructions, and cross-check runtime execution against a verified oracle to block reward hacking.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**CuVerFlo: An Agentic Harness for Generating Formally Verified Rust CUDA Kernels** -- arXiv **2612.29125** (submitted 2026-12-17, preprint; cs.SE/cs.PL). Combines Verus with `kfloat` (a library of trusted single-precision floating-point axioms) and a trusted GPU execution model. The harness feeds Verus verifier output back to the coding agent while deterministically rejecting specification modifications and unauthorized proof assumptions, scanning compiled PTX for incompatible instructions, and running verified kernels on a GPU against a verified oracle. Evaluated with frontier agents on 30 Rust CUDA kernel tasks across five operation groups under a fixed verifier-call budget; the best agent solves all 30/30 tasks, passing hardened tests designed to catch reward hacking.

**Revvel hit:** Directly transferable anti-reward-hacking harness architecture for `deliver:*` (insertion point 5): (1) immutable spec/check files, (2) static scan of the compiled artifact, (3) oracle differential run. Also a near-metal reference if Revvel ever generates Rust/GPU kernels.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). No code repo linked in abstract; full PDF not read.
