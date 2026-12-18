# sievetok

```json
{
  "id": "sievetok",
  "name": "SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads",
  "lane": "00-near-metal",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.28884"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 5,
  "determinism": 5,
  "revvel_hit": "Near-metal reference for self-hosted LLM/prefix-cache serving — bit-for-bit exact BPE tokenization without unbounded per-worker CPU caches so token-indexed KV caches and prefix-aware routers never hash-drift.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**SieveTok: Stateless, Exact GPU Tokenization for Batch and Online Workloads** -- arXiv **2612.28884** (submitted 2026-12-17, preprint; cs.DC). Exploits two observations: >90% of regex-split pieces are already single vocabulary tokens resolved in one lookup, and skipping merges makes GPU tokenization 3x faster than PCIe feed, leaving two-thirds of SMs free for isolated online request lanes. Uses bit-parallel regex masks, an offline-verified L2 lookup for hits, and batch-deduplicated length-grouped warp merges for misses. Matches plain-text reference token IDs bit-for-bit across six BPE families, exceeds 100 GB/s on modern GPUs (13.5--19.5x faster than prior exact GPU kernels across seven GPU models), achieves sub-ms median latency up to 1 MiB prompts, and serves ~40,000 4 KiB req/s at sub-ms p99 alongside a full-rate batch stream.

**Revvel hit:** Watch-only unless running self-hosted GPU inference; establishes the bit-exact stateless tokenization bar for deterministic prefix-cache routing.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). No code repo linked in abstract; full PDF not read.
