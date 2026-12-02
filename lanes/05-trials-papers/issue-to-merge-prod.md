# issue-to-merge-prod

```json
{
  "id": "issue-to-merge-prod",
  "name": "Measuring an Autonomous Issue-to-Merge Pipeline in Production: Cost, Autonomy, and What the Instrumentation Missed",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.01448",
    "https://arxiv.org/html/2612.01448v1",
    "https://gitlab.com/heytul/paper-agents",
    "https://gitlab.com/cxi-lmai/ci-agent-platform"
  ],
  "license": "Paper arXiv. Analysis package gitlab.com/heytul/paper-agents: Apache-2.0 (code) / CC-BY-4.0 (data). Pipeline gitlab.com/cxi-lmai/ci-agent-platform: PolyForm Noncommercial 1.0.0 (read for ideas only; do not vendor)",
  "metal": 1,
  "determinism": 3,
  "revvel_hit": "wr:code -> deliver:* is the same shape (one issue label starts the coder on stock CI). Borrow measurement only: autonomy = merged agent PRs with no human commit, recovered before squash; cost from the biller, not the agent; 'escalated' as the intervention predictor. Observer-side metrics (forge + billing data) survived; producer-side instrumentation never emitted. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-02"
}
```

**Measuring an Autonomous Issue-to-Merge Pipeline in Production** (Chumchal, Koněrza, Kočí; arXiv **2612.01448**, submitted 2026-12-01). Five months of a label-triggered issue-to-merge pipeline on a live research data management app, on stock forge CI (no agent platform). Cost: $961.24 billed per API key plus an estimated $256.80 for an earlier period. Autonomy measured as "no person had to commit before merge", recovered from pre-squash histories that squash-on-merge had destroyed: **67.9%** of merged agent-authored requests needed no human commit. Implementation is **31.0%** of the attributable cost; review is 0.9352-1.601x implementation. Escalation predicts intervention: **76.0%** of escalated requests needed a human commit vs **12.5%** of the rest. Negative result: the producer-side instrumentation built to answer the reliability questions never emitted anything; observer-side instrumentation (what the forge and biller record anyway) did.

Code: the analysis package and inputs are public at `gitlab.com/heytul/paper-agents` (Apache-2.0 code, CC-BY-4.0 data; paper reports release v1.0.1). The generalised pipeline is `gitlab.com/cxi-lmai/ci-agent-platform` (Claude Code driven, 15 agents, GitLab supported, GitHub "experimental"; **PolyForm Noncommercial 1.0.0**, so read only, do not copy into revvel-standards). Its README cautions that the coder runs with `--dangerously-skip-permissions` and should only run on maintainer-approved issues on an isolated ephemeral runner.

**Revvel hit:** this is the closest published production measurement of the wr:code -> deliver:* shape. Three cheap, read-only moves inside the existing pipeline: (1) count autonomy as "merged agent PR with no human commit", and capture the commit list before squash-merge discards it; (2) take cost from the provider bill, not from agent self-reports; (3) treat "escalated" as the flag that predicts a human will have to step in. Build metrics from data GitHub already records (labels, PR commits, check runs) first; don't rely on the agent to emit telemetry. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-02 (America/Denver): arXiv abs and HTML v1 opened (200); both GitLab projects opened (200) and their licences read from the GitLab API. Numbers are the authors'. The DOI archive link in the paper (doi.org/10.48700/6fgsq-zhp60) returned 500 at check time and is not cited.
