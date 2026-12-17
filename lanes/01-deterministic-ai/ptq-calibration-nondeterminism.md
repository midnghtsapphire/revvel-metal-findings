# ptq-calibration-nondeterminism

```json
{
  "id": "ptq-calibration-nondeterminism",
  "name": "The calibration forward is part of the artifact",
  "lane": "01-deterministic-ai",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.26652"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "Build reproducibility for quantized models: default PyTorch SDPA dispatch picks non-bitwise-reproducible cuDNN kernels during GPTQ calibration, so 'same recipe' builds differ (221/224 tensors) and long-context quality swings .20-.80. Pin backend/dispatch/calibration stream in any model recipe.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**The Calibration Forward Is Part of the Artifact: Build Nondeterminism and Calibration-Execution Sensitivity in Weight-Only LLM Quantization** -- arXiv **2612.26652** (submitted 2026-12-16, preprint; cs.SE/cs.LG). Llama-3.1-8B-Instruct, GPTQ W4A16, default SDPA dispatch: heterogeneous-length calibration samples select cuDNN attention kernels that are not bitwise reproducible across processes. Two builds differ in 221 of 224 packed tensors; six fixed-order rebuilds span .20-.80 on 130K single-needle retrieval (exact McNemar p=4.18e-7) while 32-doc PPL moves only 0.012, so PPL hides it. Deterministic pairs give 100/100 identical outputs. Even bitwise-reproducible builds stay sensitive to calibration execution (4K vs 16K flips by backend). Proposes treating calibration execution, backend and stream as part of the artifact recipe.

**Revvel hit:** Rule for any local-model plan (the 'run off Audrey's machine' goal): a quantized model's recipe must pin attention backend, dispatch and calibration stream, and be checked with a long-context probe, not PPL. No current revvel-standards file uses PTQ, so watching.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); no code link on the abs page.
