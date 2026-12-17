# skill-library-diagnostic

```json
{
  "id": "skill-library-diagnostic",
  "name": "When skill libraries help coding agents: routing, adherence, scope",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.26833"
  ],
  "license": "paper arXiv; tool not located",
  "metal": 0,
  "determinism": 3,
  "revvel_hit": "54 settings: skill libraries change agent behaviour but only 9 settings significantly improve resolution, and only when routing, adherence and verification scope all hold. Broadening verification scope gave +11.3%; better routing/adherence alone did not.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**When Skill Libraries Help Coding Agents: Lessons for Practice** -- arXiv **2612.26833** (submitted 2026-12-16, preprint; cs.SE). Three-condition diagnostic: routing (do relevant skills reach the agent), adherence (does it follow the workflow), scope (does verification cover the task's requirements). Implemented as a lightweight Python tool. 54 settings: 3 libraries x 3 models x 2 harnesses x 3 benchmarks. Only 9 settings show significant resolution gains, all where the three conditions hold. Strengthening routing or adherence changed behaviour without significant gains; broadening verification scope improved resolution by 11.3% on a bug-fixing benchmark.

**Revvel hit:** For revvel-standards/skills and fleet skills: spend effort on what each skill verifies (scope), not more triggers or stricter wording. Pairs with mutation-validated-grader, hollow-ai-tests.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); tool link not found on the abs page.
