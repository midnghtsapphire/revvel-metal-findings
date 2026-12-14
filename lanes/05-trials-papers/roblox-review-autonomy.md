# roblox-review-autonomy

```json
{
  "id": "roblox-review-autonomy",
  "name": "Roblox AI code review: correctness vs blast radius for autonomous merges",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.17494"
  ],
  "license": "paper CC BY 4.0; internal system, no code",
  "metal": 1,
  "determinism": 2,
  "revvel_hit": "Govern autonomous merges on two separate axes: code correctness and blast radius, with team-encoded guardrails; measured at 400k+ PRs.",
  "honesty": "UNKNOWN (industry report, not reproducible)",
  "acquired": "2026-12-14",
  "updated": "2026-12-14"
}
```

**Roblox AI code review** -- arXiv **2612.17494** (submitted 2026-12-09). Reviewer platform where each team encodes standards and risk boundaries; >400,000 PRs reviewed, ~30,000/week; engineers act on 73% of findings, 91% of clean sign-offs hold up, >15,000 PRs landed autonomously under engineer-defined guardrails; serving-stack work cut average review cost >86% and median latency 3x (per abstract).

**Revvel hit:** matches the owner rule "merge clean green PRs silently" -- add an explicit blast-radius class (paths, workflows, secrets, deletes) separate from the correctness verdict; only low-blast-radius PRs qualify for silent merge. Industry self-report; treat numbers as maintainer claims.

**Honesty:** UNKNOWN (industry report, not reproducible). Verified 2026-12-14 (America/Denver): arXiv abs (200) and HTML v1 (200); no artifact. Not run.
