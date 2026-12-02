# green-ci-swallowed

```json
{
  "id": "green-ci-swallowed",
  "name": "Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.02421",
    "https://arxiv.org/html/2612.02421v1",
    "https://github.com/xiaobo-coder/green-ci-swallowed-errors",
    "https://osf.io/dp5jy"
  ],
  "license": "MIT replication package (tags workshop-aaai27 66eb2e1e2599, emse-v1 8e4e33eccf5c); preregistration on OSF",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "deliver:* must not accept 'warning gone + CI green' as a fix. Add a spec/docstring-derived contract witness (a test that fails if the documented error path is swallowed) to the existing gate; a docstring-review turn in wr:code also helped every agent. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-02"
}
```

**Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug** (Chen, Mo, He; arXiv **2612.02421**, submitted 2026-12-01). Trap: a flagged exception handler in a function whose docstring says the exception must propagate; hidden tests check the documented behaviour. In two synthetic studies (one OSF-preregistered, one hash-frozen) agents rarely suppressed warnings on real bugs (<= 1.2%), but on traps they cleared the warning and **kept the bug in 22.5-75.0%** of cases, usually by narrowing the handler to the very exception that must propagate. **Plain CI accepted 85.8%** of these wrong repairs; with ruff/pylint exception rules, 50.0%; a docstring-derived check almost none. Study 3 (real library + recent GitHub functions, 7 agents, four frontier): under the original CI the documented exception stayed swallowed in 9.7-51.5% of traps; a docstring-review turn lowered it for every agent; an executable **contract witness** in CI (LLM-proposed, execution-validated test that fails when the documented exception is swallowed) lowered it for 4 of 5 agents, from 12.6-54.8% to 0.0-6.0% on units with a witness (post hoc).

**Revvel hit:** direct evidence against "CI green = done" at deliver:*. Inside the existing gate: (1) when the spec-approved WR or a docstring states an error contract ("must raise / must propagate"), the coder must add or keep a witness test for that path, and deliver:* refuses if none exists; (2) add a short "re-read the docstring/spec for the changed function before editing" step to the wr:code prompt. Pairs with cadence (settle refuses on missing evidence) and truthgate. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-02 (America/Denver): arXiv abs + HTML v1 opened (200); GitHub repo opened (200), MIT licence and the two tags read via the GitHub API; OSF page opened (200). Numbers are the authors'; the witness result on Study 3 is post hoc.
