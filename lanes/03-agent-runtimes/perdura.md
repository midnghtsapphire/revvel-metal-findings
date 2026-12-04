# perdura

```json
{
  "id": "perdura",
  "name": "Perdura: CodeAct harness where the model decides and the runtime keeps task state (resumes after a kill; per-job receipts)",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.05288",
    "https://arxiv.org/html/2612.05288v1",
    "https://github.com/R0k1e/perdura-agent",
    "https://github.com/R0k1e/perdura-agent/releases/tag/v0.1.0"
  ],
  "license": "Apache-2.0 (GitHub API; release v0.1.0 at 1b6a4690b7, published 2026-12-04 03:23 MST)",
  "metal": 1,
  "determinism": 3,
  "revvel_hit": "Pattern only: keep wr:code task state in the runtime (files/labels/state.schema.json), not in the transcript; same score at 11-38% lower cost and resume after a crash. Supports the bot-restart problem without adopting the product.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-04"
}
```

**Perdura: The Model Decides, the Runtime Keeps State** (Wang et al.; arXiv **2612.05288**, submitted 2026-12-03 02:05 MST). Today's harnesses keep a transcript and leave the model to work out at every step what holds now. Perdura is a **CodeAct** harness whose runtime keeps the state of the task (actions are code, so the state is the state of a running program) and shows the model a projection of it. Against four widely used harnesses it lies on the score-cost Pareto frontier in **7 of 8** model-benchmark settings. Without its state mechanisms a strong model holds its score within run-to-run variation at **11-38% higher cost**, and a runtime **killed mid-task resumes from its stored state**. The open-source product (v0.1.0) adds a dashboard, waits on a file / time / user decision, and a per-job **receipt** (request, wait and decision history, deliverables, time, cost). It can use OpenRouter-compatible endpoints; the Linux sandbox needs `--prepare-system` (sudo), otherwise jobs run under permission checks only.

**Revvel hit:** pattern, not adoption. revvel-standards already keeps state in labels and `schemas/state.schema.json` (insertion point 2); this is evidence for keeping wr:code progress there (and in committed files) rather than in a long agent transcript: lower cost and a restart resumes instead of losing hours, which matches Audrey's "bots get rebooted and lose everything" problem. The receipt shape (asked / happened / delivered / cost) fits the deliver:* PR evidence block. Do not install Perdura on the box or in CI without owner OK (it is a full agent product with its own dashboard). No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-04 (America/Denver): arXiv abs + HTML v1 opened (200; code link from the abstract comment); GitHub repo API (Apache-2.0, created 2026-10-25 20:23 MDT, pushed 2026-12-04 04:24 MST), releases API (v0.1.0) and README read. Not cloned or run. Numbers are the authors'.
