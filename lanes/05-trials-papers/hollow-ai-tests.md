# hollow-ai-tests

```json
{
  "id": "hollow-ai-tests",
  "name": "Do AI-Generated Tests Verify Anything?",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.22284"
  ],
  "license": "paper CC BY 4.0; no artifact linked",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "Coverage certifies execution, not verification. A deliver:* gate that accepts agent-written tests on coverage will pass hollow tests; gate on mutation score plus assertion-strength checks instead.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-15",
  "updated": "2026-12-15"
}
```

**Do AI-Generated Tests Verify Anything?** -- arXiv **2612.22284** (submitted 2026-12-14, submitted to IST journal). Eight agent-assisted industrial repos, twenty verification metrics: up to 30% of assertions only check that a value is present; files with full line coverage kill zero mutants; one project's mutation score sits below its own threshold. Fix proposed: replace the coverage requirement with mutation testing and check assertion strength, mock scope and order dependence.

**Revvel hit:** when the wr:code coder writes its own tests, "green + coverage" is not evidence. Add a deterministic mutation-score floor on changed files (tools the paper's HTML cites include pytest-gremlins and go-gremlins) as a CI job (insertion point 5), measured on the same runner before/after. Pairs with premature-completion and cadence settle.

**Honesty:** CAN-PARTIAL. Verified 2026-12-15 (America/Denver): arXiv abs (200) and HTML v1 (200). No paper artifact linked; tool repos cited in the HTML not opened.
