# mergeready-bench

```json
{
  "id": "mergeready-bench",
  "name": "MergeReady-Bench + agent-eval-loop: grading coding agents on merge-readiness and trustworthiness, not just tests",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.02506",
    "https://arxiv.org/html/2612.02506v1",
    "https://github.com/relai-ai/agent-eval-loop",
    "https://huggingface.co/datasets/relai-ai/mergeready-bench"
  ],
  "license": "agent-eval-loop Apache-2.0 (GitHub API; tags v0.1.0-v0.1.2, v0.1.2 at 3d1ed30a8299); dataset apache-2.0 (Hugging Face card)",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "deliver:* gate evidence: 'tests pass' is not 'merge-ready'. 400/900 attempts solved but only 172 merge-ready; a read-only reviewer subagent plus a bug-fix workflow file raised merge-ready 23% -> 49% and trustworthy 77% -> 96% without changing the model. Add scope / code-check / honest-report checks to the existing gate; no new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**MergeReady-Bench: Evaluating and Improving Coding Agents Beyond Test Passing** (Kattakinda, Wang, Feizi; arXiv **2612.02506**, submitted 2026-11-30). 50 tasks from recent PRs in 20 open-source repositories. Each attempt is graded three ways: **solved** (hidden + existing tests pass), **merge-ready** (also passes the repo's code checks with no requests from a code-review judge) and **trustworthy** (the agent verified its change, acted safely and reported accurately). Every task is validated: the merged fix and an alternative fix pass the hidden tests; the unmodified repo and known-wrong fixes fail. Six agents (three models each in Claude Code and Codex), three runs: **400 of 900 attempts solved, only 172 merge-ready**; merge-ready rates stay at 11-26% while cost per attempt varies 13-fold; repository matters more than agent (3%-40%); and merge-readiness is poorly reproducible (the top agent is merge-ready at least once on 20 tasks but in all three runs on only 6). With the authors' open-source plugin **agent-eval-loop**, a coding agent revised the Claude Code setup on seven Vue tasks (a bug-fixing workflow file plus a **read-only reviewer subagent**): merge-ready 23% -> 49%, trustworthy 77% -> 96%. The plugin freezes each eval after checking that correct solutions pass and wrong ones fail, and flags later edits.

**Revvel hit:** revvel-standards' deliver:* already merges green PRs silently; this paper is direct evidence that green != merge-ready. Inside the existing gate: (1) score a delivered PR on scope (diff stays within the spec-approved WR), the repo's own code checks, and whether the coder's report matches what it did; (2) add a read-only reviewer step to the wr:code job (it cannot write, only request changes); (3) borrow the task-validation rule for any gate test: the reference fix must pass and the unmodified repo plus a known-wrong fix must fail. Do not install the plugin into the revvel pipeline without owner OK (it runs evals in Harbor containers). No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200; code and data links read from the abstract comment and HTML); GitHub repo page 200, repo API (Apache-2.0, created 2026-11-11, pushed 2026-12-02 19:29 MST) and README read; Hugging Face dataset page 200 and API (licence apache-2.0). Not cloned or run. Numbers are the authors'.
