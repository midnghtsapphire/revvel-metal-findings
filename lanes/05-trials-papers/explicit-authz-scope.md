# explicit-authz-scope

```json
{
  "id": "explicit-authz-scope",
  "name": "Explicit authorization scope improves LLM-based permission checking in coding agents",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.39420",
    "https://arxiv.org/html/2611.39420v1",
    "https://github.com/YSMsimon/scope-statement-checkers"
  ],
  "license": "arXiv preprint; code repo YSMsimon/scope-statement-checkers has no license file (GitHub API license null, checked 2026-12-01): read only, do not copy",
  "metal": 1,
  "determinism": 3,
  "revvel_hit": "spec-approved packet: carry an explicit authorization-scope block (allowed repos/paths/actions/targets for this WR) that the wr:code coder's auto-approval and the deliver:* gate both read; a natural-language WR body alone is not a scope. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-01"
}
```

**Explicit authorization scope improves LLM-based permission checking in coding agents** (Yang, Zhou, Qin, Fang, Ni, Yan, Hu; arXiv **2611.39420**, submitted 2026-11-29). Records Claude Code, Codex and Qwen Code auto-mode permission checkers on DevOps and prompt-injection benchmarks, then re-judges the recorded actions. Under the original user requests the checkers wrongly approve **54-93% of out-of-scope actions**; stronger models or more context do not reliably help. 132 of 143 out-of-scope actions break authorization rules that appear in neither the request nor tool output. Adding those rules to the request cuts miss rates on them from 67-92% to 8-26% and lowers false blocks; with explicit scope, rerun tasks proposed no out-of-scope actions at all. Code: `YSMsimon/scope-statement-checkers` (created 2026-11-28; Python, no license file).

**Revvel hit:** auto-approval is only as good as the written scope. The spec-approved packet should name the authorization scope (repo, branch, paths, allowed actions and targets) as data, and the deliver:* gate enforces that list deterministically; any LLM checker on the coder side reads the same block. Pairs with delegated-scope (per-WR MCP allowlist).

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-01 (America/Denver): arXiv abs and HTML v1 opened; repo page 200 and repo API (no license, top-level listing only). Not run. Numbers are the authors'.
