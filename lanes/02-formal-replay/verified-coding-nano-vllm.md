# verified-coding-nano-vllm

```json
{
  "id": "verified-coding-nano-vllm",
  "name": "From Vibe-Coding to Verified-Coding (Verus contracts for MoE inference in nano-vLLM)",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.16993",
    "https://github.com/weidotwisc/moe_inference_verify_microbench"
  ],
  "license": "unclear (no LICENSE file at repo root)",
  "metal": 4,
  "determinism": 4,
  "revvel_hit": "Division of labour for spec-approved -> wr:code: the human spec states each component's properties, the agent drafts machine-checked proofs (Verus), a human audits them against one composition theorem, then the agent assembles. Certified-equivalent swaps gave up to 1.43x.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-11",
  "updated": "2026-12-11"
}
```

**Vibe-Coding to Verified-Coding** -- arXiv **2612.16993** (submitted 2026-12-10). Adding Qwen3-30B-A3B MoE inference to nano-vLLM: nine subcomponents each get an AI-drafted **Verus** contract (shape, dtype, routing/sharding invariants), machine-checked and human-audited; a composition theorem proves completeness, disjointness, data-race and deadlock freedom and certifies two swaps (fused Triton FFN kernel, one all-reduce replacing three all-to-alls at dp=1). Agent-assembled model matches vLLM GSM8K accuracy; certified variants up to **1.43x** end-to-end (1.24x kernel, 1.15x all-reduce); production vLLM still 1.5-2.6x faster.

**Revvel hit:** a concrete template for how the spec-approved WR can carry per-component properties that the coder must discharge with a checker, with the human auditing one composition statement instead of every line. Pairs with existing 02-formal-replay entries. No pipeline change.

**Honesty:** CAN-PARTIAL. Verified 2026-12-11 (America/Denver): arXiv API abstract and HTML (200); repo weidotwisc/moe_inference_verify_microbench opened via GitHub contents API (folders C1-C9, composition, README.md; **no LICENSE file at root** -- licence unclear, do not vendor). Not built or run.
