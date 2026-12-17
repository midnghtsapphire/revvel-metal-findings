# filtered-gumbel-sampling

```json
{
  "id": "filtered-gumbel-sampling",
  "name": "Filtered Gumbel Sampling (FGS)",
  "lane": "00-near-metal",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.26706"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 5,
  "determinism": 5,
  "revvel_hit": "Replayable seeded sampling made cheaper on GPU: one fast log upper bound per token, full Gumbel score only for candidates; bit-exact winner and score. Reference for deterministic/replayable inference if the fleet self-hosts vLLM.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**Filtered Gumbel Sampling: Accelerating Reproducible Token Selection in Large Language Models** -- arXiv **2612.26706** (submitted 2026-12-16, preprint; cs.LG). Replaying a model needs the exact token each random draw picked. Gumbel-Max evaluates two nested logs per token; FGS uses one fast log as an upper bound and stops once a candidate's full score beats all remaining bounds, with small GPU groups searched in parallel and a full-group fallback. Proven < 1.297 full evaluations per eligible group in expectation (real arithmetic); bounds checked separately in floating point. On H100 at batch 128: 1.51x over the Gumbel Substitution sampler, 1.17x on vLLM's sampling routine; reproduced the token and every bit of the winning score in all 16,384 decisions per device and matched all 5,120 vLLM tokens tested. At batch 1 the original vLLM routine is slightly faster.

**Revvel hit:** Near-metal reference only for now: relevant if a self-hosted vLLM path needs seeded, replayable sampling for audit (pairs with vllm-batch-invariance). No change to revvel-standards today.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); no code link on the abs page.
