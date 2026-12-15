# vharness

```json
{
  "id": "vharness",
  "name": "vHarness: Verus-verified microkernel for agent harnesses",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.20556"
  ],
  "license": "paper CC BY 4.0; no code link found in abs or HTML",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "Async safety (no mis-paired tool results, no tool calls running after cancel) lives in a small, verifiable harness core; verified kernel blocked 63/63 failure scenarios and 52% of historical harness bugs at ~1 ms/turn.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-15",
  "updated": "2026-12-15"
}
```

**vHarness** -- arXiv **2612.20556** (submitted 2026-12-13). Defines *async safety* for agent harnesses (e.g. mis-paired tool results burn tokens; unrevoked tool calls modify files after cancellation). Splits a small per-session harness kernel, proved in Verus (three-layer: interrupt-safe causal refinement per call, induction over call sequences, composition with an async host model), from unverified host services. Applied to Pi and DeepSeek Harness (veriPi, veriDSH): all 17,719 upstream tests pass, 63/63 evaluated failure scenarios blocked, 440 of 846 (52.0%) historical bugs prevented, ~1 ms turn latency (<0.5% end-to-end).

**Revvel hit:** design rule for any runner we own (openrouter-coder loop): keep tool-call/result pairing and cancellation in one small state machine with a run-to-completion step, separate from I/O; record it in state.schema.json (insertion point 2). Use the verified kernel only if code is released.

**Honesty:** CAN-PARTIAL. Verified 2026-12-15 (America/Denver): arXiv abs (200) and HTML v1 (200); no repository link found (only gVisor/runc cited). Not run.
