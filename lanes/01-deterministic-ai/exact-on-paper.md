# exact-on-paper

```json
{
  "id": "exact-on-paper",
  "name": "Exact on Paper: certify a serving change under batch-invariant kernels, not by accuracy",
  "lane": "01-deterministic-ai",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.29663",
    "https://arxiv.org/html/2611.29663v1",
    "https://doi.org/10.5281/zenodo.24433980"
  ],
  "license": "CC-BY-4.0 (Zenodo preprint copy)",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "self-hosted coder only: before changing a serving flag (prefix caching, chunked prefill, speculative decoding, KV dtype) run the wr:code replay set under VLLM_BATCH_INVARIANT=1 and require identical text; never accept 'accuracy unchanged'. Keep FP8 KV cache off for replayed runs. Otherwise compare against a scheduling floor from >= 3 replicas.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-26"
}
```

**Exact on Paper: Which LLM Serving Shortcuts Flip Graded Answers, Measured Against the Noise of Reordering the Same Requests** (Sharven Rane; arXiv **2611.29663**, submitted 2026-11-22, cs.LG; Zenodo doi:10.5281/zenodo.24433980). Qwen3 4B Instruct on **vLLM 0.33.0**, one GPU, nine single-feature configurations plus five reference replicas, 3,380 graded requests from five benchmarks. With default kernels every configuration keeps accuracy within one point; the seven 'exact' features flip 1.47%-1.78% of graded outcomes, none above the scheduling floor (same requests, different order) of 1.72%; FP8 KV cache flips 3.36%, as many as FP8 weights. With **batch-invariant kernels (`VLLM_BATCH_INVARIANT=1`)** all seven exact features, speculative decoding included, reproduce the reference text on every request; FP8 KV cache still flips 3.91%. A gate comparing a single replica pair rejected an unchanged configuration.

**Revvel hit:** gives vllm-batch-invariance a concrete acceptance test: under BI kernels the floor is zero, so any text diff on the replay set is a real change. Limits (author): one 4B model, one engine version, one consumer GPU.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): arXiv abs + HTML v1 opened (engine version and env var read from the HTML), Zenodo record API (CC-BY-4.0). No code link found; not run.
