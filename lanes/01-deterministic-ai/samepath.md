# samepath

```json
{
  "id": "samepath",
  "name": "SamePath (full-stack deterministic LLM serving)",
  "lane": "01-deterministic-ai",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.11575",
    "https://github.com/Afterglow231/SamePath"
  ],
  "license": "Apache-2.0",
  "metal": 5,
  "determinism": 5,
  "revvel_hit": "Self-hosted reviewer/coder only: bit-identical BF16 tokens and log-probs across NVIDIA generations and NVIDIA+AMD at 55-81% of default throughput; the strongest answer yet to greedy-eval-noise. Code not released yet.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**SamePath** -- arXiv **2612.11575** (submitted 2026-12-07). Serving system (SGLang v0.5.21 fork) that enforces one invariant at every layer: each output value is computed by the same operations in the same order regardless of batching, scheduling or parallelism. Three tiers (Family, Cross, XV) trust progressively fewer hardware ops: Hopper+Blackwell, four NVIDIA generations, NVIDIA with AMD. Claimed across eight GPU types and four models: 60-81% of default non-deterministic throughput within a family, up to 55% across vendors, up to 2.6x (Family) / 2.0x (XV) faster than SGLang's same-GPU deterministic mode.

**Revvel hit:** only matters if wr:code or the reviewer ever runs on self-hosted GPUs; it would remove the "same GPU model" condition from the 12-04 replay rule. Watch for the code drop, then trial on one model.

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract + HTML (repo link); GitHub repo API (Apache-2.0, created 2026-12-07, untagged) and README, which says code, kernels and check-gate scripts land "within ~2 weeks". Numbers are the paper's; nothing to run yet.
