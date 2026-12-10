# git-signoff

```json
{
  "id": "git-signoff",
  "name": "git-signoff (Git Signoff Attestation)",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.13894",
    "https://github.com/jerrylin96/git-signoff",
    "https://github.com/jerrylin96/git-signoff/releases/tag/v0.5.0"
  ],
  "license": "MIT",
  "metal": 2,
  "determinism": 3,
  "revvel_hit": "Merge-side human accountability: before merge the agent interviews the human on what changed and why; a tamper-evident attestation lands in git history plus a CI badge. Optional for the deliver:* PRs Audrey merges herself; not a gate for bot-merged green PRs.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**git-signoff** -- arXiv **2612.13894** (submitted 2026-12-08). Harness-agnostic protocol that inverts review: before merging, the agent interviews the human (Socratic reverse-interview) on the diff, and the result is recorded as a tamper-evident attestation in git history with an "attested by humans" CI badge -- or says plainly that the human skipped. Distinct from DCO `--signoff` and from an approve button.

**Revvel hit:** fits Audrey's "draft PRs, Audrey merges" rule as an optional aid on the PRs she reviews; does not replace agent-approval-check or spec-guard and adds no pipeline. Pattern + skill, not a dependency.

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract + HTML (repo links); GitHub repo API (MIT, created 2026-08-05, last push 2026-12-08), releases (latest v0.5.0 2026-09-10; verify-v1.x tags), README opening. Not run.
