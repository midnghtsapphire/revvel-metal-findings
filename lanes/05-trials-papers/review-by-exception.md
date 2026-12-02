# review-by-exception

```json
{
  "id": "review-by-exception",
  "name": "Software Engineering After Human Comprehension? Review the Checks Instead of Code",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.01434",
    "https://arxiv.org/html/2612.01434v1"
  ],
  "license": "arXiv position paper; no code",
  "metal": 0,
  "determinism": 3,
  "revvel_hit": "Policy framing for the existing gates: humans review changes to specs and to verification (tests, gates, workflows, CODEOWNERS) and anything outside pre-authorized change classes; everything else is accepted on independently established checks. Matches spec-approved (human) + deliver:* (checks) + silent-merge of clean green PRs. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-02"
}
```

**Software Engineering After Human Comprehension? Review the Checks Instead of Code** (Treude; arXiv **2612.01434**, submitted 2026-12-01). Position paper. Agents write code faster than people can review it, and faster review does not fix Bainbridge's two problems (humans miss rare failures and lose the skill to intervene). Proposal: **review by exception** -- acceptance rests on independently established verification criteria; human review is required only for changes to specifications and verification mechanisms and for changes outside predefined, authorized classes. Discusses limits and implications for governance.

**Revvel hit:** names the rule revvel-standards already half-follows (humans approve the spec at spec-approved; bots silently merge clean green PRs). Make the exception list explicit in the existing gate: a deliver:* PR that touches tests, gate code, `.github/workflows/`, CODEOWNERS, label rules or the spec itself is never silent-merged (see ci-authority-escalation, answering-is-administering); every other PR inside an authorized class is accepted on checks alone. No data, so evidence comes from green-ci-swallowed / truthgate / soei.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-02 (America/Denver): arXiv abs and HTML v1 opened (200). No experiments; argument only.
