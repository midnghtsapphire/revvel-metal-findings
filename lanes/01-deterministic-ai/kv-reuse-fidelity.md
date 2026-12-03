# kv-reuse-fidelity

```json
{
  "id": "kv-reuse-fidelity",
  "name": "Fast but Forgetful: approximate cross-agent KV-cache reuse silently changes security-review decisions",
  "lane": "01-deterministic-ai",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.03697",
    "https://arxiv.org/html/2612.03697v1",
    "https://github.com/ips610/KV-Cache-Security-Analysis"
  ],
  "license": "MIT harness (GitHub API); no tags; upstream KVCOMM / CacheBlend fetched at pinned commits",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "Determinism warning for any self-hosted reviewer/gate model: approximate KV reuse (KVCOMM, CacheBlend) gave 2.52x TTFT but changed 40.6-85.7% of security reports and silenced 21.7-89.5% of findings, mostly FAIL -> NOT APPLICABLE. A gate verdict must come from exact dense inference with identical inputs; never from a cache-reuse fast path.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review** (Singh, Mahajan, Singh, Singh; arXiv **2612.03697**, submitted 2026-12-02; NeurIPS 2026 AIWILD workshop). Model, code, prompt and decoding held fixed; approximate cross-context KV reuse compared against identical-input exact dense inference. Over 533 paired gate-hit executions on three open-weight models, **KVCOMM** reused 65.8% of validator calls for a mean **2.52x TTFT** speedup, yet **changed 40.6-85.7% of security reports** and **silenced 21.7-89.5% of dense vulnerability findings**, creating at most 5.3% new ones; most suppressed findings went **FAIL -> NOT APPLICABLE**. **CacheBlend** shows the same pattern; on PrimeVul both suppress dense detections of externally labelled vulnerabilities. Harness: Python 3.10, one H100 in the authors' runs; README fetches KVCOMM at commit `48ca0b37` and CacheBlend at pinned commits.

**Revvel hit:** Rule for the spec-approved / deliver:* reviewer if it is ever self-hosted (or a multi-agent setup shares caches): gate verdicts run with exact dense inference, batch-invariant mode on, and no approximate KV/prefix reuse across agents; record the serving flags in the gate's evidence. A directional failure (findings vanish, not appear) is the worst kind for a merge gate. Pairs with vllm-batch-invariance, infer-determinism and detent. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200; repo link read from HTML); GitHub repo page 200, repo API (MIT, created 2026-08-31, pushed 2026-10-04) and README read. Not cloned or run. Numbers are the authors'.
