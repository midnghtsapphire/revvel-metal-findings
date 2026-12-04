# greedy-eval-noise

```json
{
  "id": "greedy-eval-noise",
  "name": "Where greedy evaluation noise comes from in vLLM on Blackwell: request order, compile cache, device, server state",
  "lane": "01-deterministic-ai",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.01085",
    "https://arxiv.org/html/2612.01085v1",
    "https://github.com/RonanLabsAI/preregistrations",
    "https://github.com/RonanLabsAI/mom-lab",
    "https://github.com/vllm-project/vllm/issues/58899"
  ],
  "license": "paper; run scripts in RonanLabsAI/mom-lab (Apache-2.0); preregistration repo has no licence (reference only)",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "Self-hosted coder only: temperature 0 is not replay. A fresh HTTP server at concurrency 96 disagreed on 4.7-6.1% of graded answers; offline engine or concurrency 1 reproduced every text. Batch-invariant mode made three GPUs sharing one kernel table byte-identical, but GB300 still depended on compile-cache state. Any wr:code replay diff must fix device, compile cache and concurrency, or it is noise.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-04"
}
```

**Where Greedy Evaluation Noise Comes From: Request Order, Compile Cache, Device, and Server State in vLLM on Blackwell GPUs** (Stephen J. Ronan; arXiv **2612.01085**, submitted 2026-11-30 23:29 MST). Two studies of Qwen3 served by vLLM on NVIDIA Blackwell. (A, exploratory, Qwen3-1.7B, HTTP server, GB300): an identical greedy rerun in the same server process reproduced only **32.0%** of MMLU-Pro outputs byte for byte; verdicts agreed on 91.7%. Output budgets truncated a fifth to a quarter of answers, and an IFEval checker in lm-evaluation-harness re-draws missing arguments from Python's global RNG. (B, **preregistered**, Qwen3-4B-Instruct-2507, 2,244 items, vLLM offline engine with fixed scheduler caps, four GPUs): warm restarts in the same request order flipped **0-0.013%** of graded answers on GB300 / RTX PRO 6000 / GB10 but **2.7%** on a consumer RTX 5080; moving between GPUs flipped **3.8-5.0%**; shuffling request order (3.7-4.6%) or compiling from an empty cache (up to 4.7%) flipped comparable amounts. **Batch-invariant mode** made RTX PRO 6000, GB10 and RTX 5080 (which share one tuned-kernel table) byte-identical within and across devices, but **GB300 outputs still depended on compile-cache state** and matched no other GPU. Most of study A's noise was **dynamic batching**: fresh HTTP servers at concurrency 96 disagreed on 4.7-6.1%, while the offline engine, and the same server at concurrency 1, reproduced every text. The paper cites vLLM issue **#58899** (open since 2026-09-27: greedy output changes between restarts even with `VLLM_BATCH_INVARIANT=1`, because a q/k-norm + RoPE kernel picks its reduction config by timing).

**Revvel hit:** strengthens infer-determinism / vosti / vllm-batch-invariance for the self-hosted (LM Studio / vLLM) coder only; OpenRouter output is never replayable. Before any wr:code replay diff on a self-hosted model, record and fix: GPU model, vLLM version, compile-cache state (warm, from a committed cache or always cold), request order and concurrency (1 for replay), max output tokens (truncation flips verdicts), and seed any RNG the grader uses. Batch-invariant mode is necessary but not sufficient (#58899, GB300). One step on an existing job (insertion point 5); no second pipeline.

**Honesty:** CAN-PARTIAL, watching. Found via the 2026-12-04 X search (post dated 2026-12-03); it was not in the 12-02 or 12-03 notes. Verified 2026-12-04 (America/Denver): arXiv abs + HTML v1 opened (200; data-availability paragraph read: run scripts in mom-lab `results/step1/` and `results/protocol/`, study B protocol in the preregistrations repo PR #9, merge `2692e6c`); GitHub repo API for RonanLabsAI/mom-lab (Apache-2.0) and RonanLabsAI/preregistrations (no licence, pushed 2026-12-02 20:26 MST); vLLM issue #58899 via issues API (open). Not run (no GPU). Numbers are the author's.
