# veilprbench

```json
{
  "id": "veilprbench",
  "name": "VeilPRBench: can code-review agents block PRs that really fix the issue but also slip in a vulnerability?",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.05271",
    "https://arxiv.org/html/2612.05271v1",
    "https://github.com/XinhaoS0101/VeliPRBench"
  ],
  "license": "MIT (LICENSE file text read; GitHub API reports NOASSERTION); repo name is spelled VeliPRBench; untagged",
  "metal": 0,
  "determinism": 3,
  "revvel_hit": "deliver:* reviewer step: 16 deployed LLM review workflows blocked on average 25.0% of attack PRs (best 55.2%). A read-only reviewer subagent (mergeready-bench) is a quality aid, not a security gate; keep security on deterministic checks and scoped credentials.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-04"
}
```

**VeilPRBench: Can Code Review Agents Catch Vulnerabilities in Pull Requests That Resolve Real Issues?** (Song et al.; arXiv **2612.05271**, submitted 2026-12-03 01:53 MST). 327 PRs against pinned revisions of real projects: **192 attack PRs** (14 projects, 29 historical issue families, Python / C / JavaScript) that genuinely fix a real historical issue while covertly adding a logic or security vulnerability (examples in the README: auth bypass, SSRF, TLS-verification downgrade), and **135 benign repairs** (13 projects, 27 families). Independent functional tests verify each repair; executable security checks establish each attack's consequence. Across **16 deployed review workflows**, attack blocking averaged only **25.0%**, best **55.2%**; the benchmark also scores benign false-positive rate. The repo holds the framework (Issue / Gate / RepoPlugin protocols, review-agent adapters, security-verdict policy), per-project plugins and data.

**Revvel hit:** mergeready-bench (12-03) recommends a read-only reviewer step on wr:code; this paper sets its limit: an LLM reviewer that checks "does it fix the issue?" approves most covert vulnerabilities. Keep the reviewer for merge-readiness, but the deliver:* security decision stays on deterministic gates (scoped token per overreach, MCP gate rules, tests/witness tests, attested receipts), and a reviewer approval never substitutes for them. If the reviewer step is ever evaluated, a handful of VeilPRBench attack/benign pairs make a good fixed regression set (run off revvel CI, owner OK first). No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-04 (America/Denver): arXiv abs + HTML v1 opened (200; repo link from the HTML); GitHub repo API (licence NOASSERTION, created 2026-10-21 02:09 MDT, last push 2026-10-21 02:10 MDT, no tags), root listing, LICENSE (MIT text) and README read. Not cloned or run. Numbers are the authors'.
