# delta-residue-attribution

```json
{
  "id": "delta-residue-attribution",
  "name": "Delta Residue Attribution: how much do coding agents over-edit, and why",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.34875",
    "https://arxiv.org/html/2611.34875v1"
  ],
  "license": "arXiv preprint; HTML links only third-party tools (github/copilot-cli, boxed/mutmut, SWE-agent/mini-swe-agent, SWE-bench/experiments), no DRA code link seen (checked 2026-11-27)",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "existing CI step after the wr:code coder: revert each hunk of the coder's patch, rerun the spec's tests, and flag hunks whose removal changes nothing as 'unneeded' in the PR body before deliver:*. Cheap, deterministic, test-driven. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-27"
}
```

**How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches** (Goel, Steenhoek, et al.; arXiv **2611.34875**, submitted 2026-11-25). Introduces **Delta Residue Attribution (DRA)**: replay the agent trajectory, trace each unit (block) of the final patch to the step that wrote it, revert each unit and rerun the task tests to decide if it is needed. Applied to 7,660 resolved GitHub Copilot CLI trajectories from 18 models (SWE-bench Verified 6,728; DeepSWE 932), with developer patches graded the same way. Findings (authors'): agent patches are bigger, but on SWE-bench Verified most extra edits are tests (61%) and docs (13%); agent code is on average at least as necessary as developers' (NP_code 0.887 vs 0.864; 0.797 vs 0.785 on DeepSWE). About 11% of agent code units are still unneeded and 89% of those change behavior. Agent-added tests catch 68% of injected bugs (task tests 77%); 5% of injected bugs are caught only by the agent's tests. Debug steps write almost none of the unneeded code.

**Revvel hit:** a revert-and-retest pass is a deterministic reviewer for the openrouter-coder output: it needs only the patch and the spec's tests, no model. Report unneeded hunks on the PR so human review starts there; since most unneeded code changes behavior, they are the riskiest lines. Keep agent-added tests (they catch bugs the task tests miss).

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-27 (America/Denver): arXiv abs and HTML v1 opened. No DRA implementation seen; method is simple enough to spike from the paper. Numbers are the authors'.
