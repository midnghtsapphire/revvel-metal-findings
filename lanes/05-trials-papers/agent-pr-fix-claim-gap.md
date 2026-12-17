# agent-pr-fix-claim-gap

```json
{
  "id": "agent-pr-fix-claim-gap",
  "name": "Verification gap in security review of agent-authored PRs",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.25697"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 0,
  "determinism": 3,
  "revvel_hit": "On 74 agent-authored security-fix PRs, merged code supported only 15 of 55 fix claims; agents claim fixes for inapplicable warnings as often as for real ones. A 'fixed' reply must be checked against the merged diff, not accepted.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**Claimed Fixed, Merged, but Verified? The Verification Gap in Security Review of Agent-Authored Pull Requests** -- arXiv **2612.25697** (submitted 2026-12-16, preprint; cs.SE/cs.CR/cs.AI). 120 pre-merge review concerns on 74 agent-authored security-fix PRs, two coders (kappa 0.87). Of 93 security warnings: 57 likely inapplicable, 32 plausible, 4 unassessable. 55 fix claims (22 stated, 33 silent changes). Inapplicable and plausible warnings drew fix claims at similar rates (34/57 vs 18/32). Merged code fully resolved 15 of 18 plausible warnings with a fix claim; overall it supported 15 of 55 claims as repairs (11/22 stated, 4/33 applied changes).

**Revvel hit:** For the merge gate (clean green PRs merged by bots): a review thread marked resolved or a 'fixed' reply is not evidence. Tie each resolved concern to a diff hunk or a test. Backs cadence (evidence over self-report), premature-completion and review-actionability-gate.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); no code link on the abs page.
