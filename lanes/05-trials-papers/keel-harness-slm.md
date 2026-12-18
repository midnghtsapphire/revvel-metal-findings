# keel-harness-slm

```json
{
  "id": "keel-harness-slm",
  "name": "KEEL: Harness Engineering as a Capacity Substitute for Small Language Models on Commodity Hardware",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.27703"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "Validates moving every deterministic spec decision out of the LLM and into inspectable software (compiled-ai / invert-solver-control); shows richer unstructured context alone increases hallucination, so keep wr:code packets lean and typed.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**Harness Engineering as a Capacity Substitute for Small Language Models on Commodity Hardware** -- arXiv **2612.27703** (submitted 2026-12-15, listed 2026-12-18; cs.SE). Formalizes a harness as (context function, action interface, control policy, acceptance function) and proposes KEEL, a six-layer reference architecture (semantic context, typed intent compilation with text-anchored entity linking, deterministic temporal grounding, coverage contracts, budgeted control with graceful degradation, and model-free output verification). Ablated on five 4-bit quantized open-weight models (0.8B--4B) on a 4-core CPU without a GPU: full harness raises accuracy from 17--37% to 75--85% for 0.8--2B models, and a harnessed 1B model beats a raw 4B model at ~1/4 latency. Notably, richer context alone increased hallucination, while deterministic temporal grounding lifted relative-date queries to 100%.

**Revvel hit:** Empirical backing for keeping deterministic validation, grounding, and coverage contracts in `revvel-standards` code instead of stuffing prose into prompts — especially if running cheaper/local models on CPU or Oracle metal.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). Synthetic warehouse ablation; no code repo linked in abstract; full PDF not read.
