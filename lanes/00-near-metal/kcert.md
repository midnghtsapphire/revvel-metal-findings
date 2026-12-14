# kcert

```json
{
  "id": "kcert",
  "name": "KCert: a verified optimizing compiler for GPU kernels",
  "lane": "00-near-metal",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.18795"
  ],
  "license": "paper: arXiv non-exclusive; no code link seen",
  "metal": 5,
  "determinism": 5,
  "revvel_hit": "Untrusted agents search over schedules of verified MLIR passes instead of writing raw CUDA; every accepted kernel is memory-safe, race-free and bit-exact (or within a proved bound) for all inputs its contract admits.",
  "honesty": "CANNOT (no code yet)",
  "acquired": "2026-12-14",
  "updated": "2026-12-14"
}
```

**KCert** -- arXiv **2612.18795** (submitted 2026-12-11). MLIR-to-MLIR GPU compiler; each pass proved once in Rocq against a formal GPU execution model; applicability check in milliseconds without compiling or running. 96 verified passes bootstrapped from 250 KernelBench kernels; geomean up to **2.10x** over PyTorch Eager and **1.42x** over torch.compile (per abstract); agent frameworks searching KCert pass schedules passed held-out checks on 25/25 tasks with **30-41% lower LLM API cost**.

**Revvel hit:** the strongest form of "LLM out of the correctness path": the agent picks among proved transforms, a checker accepts. Same shape as compiled-ai / plancompiler for the wr:code coder. Only relevant to revvel if kernel work ever lands; pattern note otherwise.

**Honesty:** CANNOT (no code yet). Verified 2026-12-14 (America/Denver): arXiv abs (200) and HTML v1 (200); no repository link found in the HTML. Not built or run.
