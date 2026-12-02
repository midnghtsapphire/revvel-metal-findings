# approval-laundering

```json
{
  "id": "approval-laundering",
  "name": "Agent Approval Laundering: Transitive Effects Beyond the Approved Invocation",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2609.28586",
    "https://arxiv.org/html/2609.28586v2"
  ],
  "license": "arXiv preprint (v1 2026-09-23, v2 2026-12-01); no code or benchmark link found in the abs or HTML v2 page",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "An approval that names the exact command (npm run build, pnpm install --frozen-lockfile) can still launch effects nobody approved via lifecycle scripts, build backends, hooks or MCP config. For deliver:* / spec-approved: the approval record lists the expected effect classes (network, file writes outside paths, process spawn) predicted from the repo at that SHA, and a later change to any expansion source (package.json scripts, git hooks, Dockerfile, workflow) voids it. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-02"
}
```

**Agent Approval Laundering: Transitive Effects Beyond the Approved Invocation** (Zhang, Xia, Wu, Yue, Zhang, Cheng, Tu; arXiv **2609.28586**, v1 2026-09-23, **v2 2026-12-01**). An approval record can name the approved command exactly while omitting an effect of the workflow that command starts (npm/pnpm lifecycle scripts, PEP 517 backends, Cargo build scripts, Docker, Git hooks, IDE tasks, MCP config). With `npm run build` fixed, a change only in the pre-approval script decides whether it stays local or fetches from the network; no record-only policy can tell the two apart. Across 111 approval-object/trace pairs, residual (uncovered) records fall from 40 (explicit fields) to 17 (command semantics) to 13 (adding decision-time metadata); across 11 fixed-SHA project runs the ladder reaches zero metadata residuals. Prospective **effect-bound records** commit frozen, source-backed effect predictions before authorization: on 17 holdout workflows, macro recall 0.926 / precision 0.941, residual effect instances 10 -> 3. The evaluated policy asks for another approval in 17/18 protocol cases; a stricter added-effect rule cuts that to 7/18. A Claude Code hook can carry one frozen record on an existing permission path.

**Revvel hit:** spec-approved and deliver:* approvals are approvals of a command/PR, not of its effects. Cheap, deterministic additions to the existing gate: (1) the approval record carries the head SHA plus the hashes of expansion sources (package.json scripts, lockfile, `.github/workflows/`, git hooks, Dockerfile) and the expected effect classes; (2) any change to those sources after approval voids it (same idea as consumer-time-validity and ci-authority-escalation); (3) the coder runner denies network from install/build unless the record lists it. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-02 (America/Denver): arXiv abs and HTML v2 opened (200); no code or artifact link in either. First seen in today's cs.SE replacement listing. Numbers are the authors'.
