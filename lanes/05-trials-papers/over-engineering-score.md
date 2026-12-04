# over-engineering-score

```json
{
  "id": "over-engineering-score",
  "name": "Over-Engineering Score (OES): coding agents write 0.67-8.2x the reference patch; a short minimal-change prompt cuts it 40%",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.04613",
    "https://arxiv.org/html/2612.04613v1"
  ],
  "license": "paper only; no code link found in the abstract or HTML",
  "metal": 0,
  "determinism": 3,
  "revvel_hit": "deliver:* diff-scope rule: patch size and files touched vs the spec-approved WR is a cheap deterministic signal (1-1.5x the reference resolves best; >10x resolves 34.8% vs 59.6%). Add the paper's minimal-change sentence to the wr:code prompt and flag deliver:* PRs that edit files the WR did not name.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-04"
}
```

**Don't Over-Engineer It: AI Coding Agents Write Too Much Code, and a Short Prompt Reduces It** (Desai, Wu, Sengamedu; arXiv **2612.04613**, submitted 2026-12-02 13:43 MST; accepted at the AAAI-27 AgenticSE workshop per the abstract comment). Defines the **Over-Engineering Score (OES)**, a family of metrics comparing the size and location of an agent's patch with the reference fix. Over 6,790 agent-task pairs from 14 public agents on SWE-bench Verified: median OES **0.67x to 8.20x** the reference size depending on the agent; a "Goldilocks zone" of **1-1.5x** the reference has the highest resolution rate (**59.6% vs 34.8%** for patches above 10x), and the association persists under difficulty controls. A short system-prompt constraint (make the minimal change; do not add tests, documentation, type annotations, error handling or refactoring unless asked) cut mean OES by **40%** across 14 models from 7 providers (13 of 14; median per-model reduction 43%), mostly by stopping edits to files the reference fix does not touch. Much of what it removes is unrequested test code (excluding test files the reduction is 14%). Input tokens per task fell for 13 of 14 models (up to 42%). Aggregate resolution did not change significantly on any benchmark; per-model effects go both ways.

**Revvel hit:** pairs with mergeready-bench and gated-sdd-audit. Inside the existing gate, no model call: (1) the deliver:* job reports changed files outside the spec-approved WR's file list and the diff size, and holds (not fails) a PR whose diff is far larger than the WR implies; (2) add the minimal-change sentence to the wr:code coder prompt, but keep tests the WR asks for (the reduction is mostly unrequested tests, so do not let the prompt suppress required tests). No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-04 (America/Denver): arXiv abs + HTML v1 opened (200); arXiv API abstract read. No code link in the paper. The OpenReview forum link in the abstract comment (id uNKSiXRkfO) redirected to a bot-check page: **unverified**. Numbers are the authors'.
