# splitbench

```json
{
  "id": "splitbench",
  "name": "SplitBench: privilege separation between running a coding agent's tests and judging them",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.27860",
    "https://arxiv.org/html/2611.27860v1"
  ],
  "license": "arXiv preprint; no code link found",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "deliver:* completion gate: the job that runs the coder's tests is not the job that decides pass/fail. Expected results (hidden checks, golden outputs) live where the coder's code cannot read them, and a separate job compares. Extends truthgate's host-record rule. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-26"
}
```

**Who Grades the Agent? Privilege Separation for Coding-Agent Benchmarks** (Houlamy, Favretto, Fernandes, Conti; arXiv **2611.27860**, submitted 2026-11-20, cs.CR). Grading a coding agent usually runs the agent's code, which can then tamper with grading. **SplitBench** separates running a task's tests from judging their results: a trusted grader holds the expected answers, so even code that takes over the whole test environment cannot forge a pass. 180 of 202 Terminal-Bench / DeepSWE tasks port; agrees with native graders on 98.7% of attempts. Against worst-case adversarial agents that can read all grading code but not the answers, SplitBench blocked 75% of attempts (abstract, rest not quoted here).

**Revvel hit:** in the existing deliver:* gate, split test execution and verdict into two jobs with different permissions; the verdict job holds the expected values and never runs coder code. Pairs with truthgate and commit-boundary-eval.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): arXiv abs + HTML v1 opened. No code link found in the HTML; GitHub search for 'SplitBench' found only unrelated repos. Not run.
