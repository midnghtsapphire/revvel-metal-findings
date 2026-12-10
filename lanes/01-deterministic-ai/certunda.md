# certunda

```json
{
  "id": "certunda",
  "name": "Certunda / Idemcore (certified-rounding bit-identical inference)",
  "lane": "01-deterministic-ai",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.12468",
    "https://github.com/idemcore/idemcore-verifier",
    "https://github.com/idemcore/idemcore-verifier/releases/tag/v0.4.0",
    "https://idemcore.net"
  ],
  "license": "Apache-2.0 (verifier)",
  "metal": 5,
  "determinism": 5,
  "revvel_hit": "Specify the result, not the kernel: correctly rounded inference so any two compliant implementations give identical bits; a standalone verifier checks run logs of per-position SHA-256 digests. Shape to copy for a replay record that names no engine.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**Certunda** -- arXiv **2612.12468** (submitted 2026-12-08). Instead of pinning every component to the same kernels (batch invariance), it specifies **correctly rounded inference**: every stored value is the exact result of its operation rounded once, so independent implementations agree bit-for-bit. Fast tensor-core arithmetic is kept; a rigorous error bound from a validated hardware model certifies most outputs and only 2-8% of linear-layer outputs are recomputed; an integer base-2 running max makes FlashAttention BF16 probabilities tiling-independent. Claimed: Llama-3.1-8B-Instruct gives the same bits on H100 and MI300X across batch sizes, TP degrees and decoding modes; RL rollouts from MI300X rescored on H100 agree on every log-prob (vLLM vs HF differ on >90% of tokens). Cost: 1.6-2.2x the uncertified kernel at small batch.

The paper links **idemcore/idemcore-verifier** (Apache-2.0, release v0.4.0 2026-11-20, last push 2026-12-04): "Check, without trusting us, that two machines produced bit-identical LLM inference"; run logs are per-position output digests plus one chained SHA-256 digest. The engine itself is not in that repo.

**Revvel hit:** the cleanest spec-level idea for a replay record: record digests that any compliant engine must reproduce, rather than an engine/GPU fingerprint. Pattern only until an engine is open.

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract + HTML (verifier link); verifier repo API (licence, release, push) and README opening. Engine licence and availability not checked. Not run.
