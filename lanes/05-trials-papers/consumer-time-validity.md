# consumer-time-validity

```json
{
  "id": "consumer-time-validity",
  "name": "Consumer-time validity: check a recorded approval or recovered state when it is used, not when it was recorded",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.29004",
    "https://arxiv.org/html/2611.29004v1"
  ],
  "license": "arXiv preprint; no code link found",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "deliver:* dispatch: before acting on spec-approved / wr:code, re-check that the approval still names the current head SHA / revision and has not been superseded or revoked; a stale grant never overwrites a newer revision. Self-hosted: output equality is not proof of correct recovered KV state. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-26"
}
```

**Consumer-Time Validity in Stateful AI Runtimes: Verifying Recovered State and Deferred Authority** (Zhang et al.; arXiv **2611.29004**, submitted 2026-11-21, cs.CR). A cancellation, rollback or approval recorded by one component and relied on by another is not valid just because it was recorded: the consumer may act on something whose identity, status, allocation or target revision has changed. Two forms: **state validity** (on vLLM with LMCache, an interrupted KV load leaves unwritten blocks indexed and a counter rewind desyncs the GPU position, so a second tenant generated a schema-valid tool call naming the wrong tenant in 10/10 fault runs) and **authority freshness** (on a multi-session approval runtime, an unrevoked deferred grant overwrote a newer revision in one admitted live execution). Output equality cannot test state validity (a fault-free run diverged at token 30 from BF16 batching alone while attended-KV digests matched). Proposes consumer-bound recovery contracts and a GPU-free offline trace verifier over scheduler metadata and persisted tool artifacts.

**Revvel hit:** the approval label must bind to the head SHA it approved and be re-checked at dispatch (same idea as agent-approval-check's SHA-bound `/approve`); a grant for an older SHA is void.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): arXiv abs + HTML v1 opened. No code link found. Numbers are the authors'.
