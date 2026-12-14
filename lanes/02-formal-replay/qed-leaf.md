# qed-leaf

```json
{
  "id": "qed-leaf",
  "name": "QED_LEAF: fail-closed release gate for Lean 4 proofs",
  "lane": "02-formal-replay",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.17783",
    "https://github.com/vaibhav-baj/QED_LEAF"
  ],
  "license": "Apache-2.0 (code); paper CC BY-NC-ND 4.0",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "Export the spec before any candidate code runs, pin tool versions, allow only approved axioms/compiled code, re-verify outputs after; a proved decision function returns passed/failed/inconclusive. Template for a gate that a coder cannot rewrite the statement it is checked against.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-14",
  "updated": "2026-12-14"
}
```

**QED_LEAF** -- arXiv **2612.17783** (submitted 2026-12-10). Sits on top of Lean 4.35's `lake check` / `lake comparator`: protects theorem statements, fixed tool versions, approved axioms and compiled code only; the Gate exports the specification before running candidate code and re-verifies build outputs afterwards; decision function written in Lean with 20 proved theorems. 23 test cases (20 attacks): every attack rejected/refused, all legitimate candidates passed (one after a profile adjustment); in 5 cases all three comparator modes accepted proofs using forbidden compiled code and the Gate rejected. Riemann Hypothesis formalization (70,418 modules) passed in 8h39m on one node.

**Revvel hit:** the key rule for spec-approved -> wr:code: freeze and export the acceptance spec *before* the coder's code runs, so a candidate can't edit what it is checked against; three-valued verdict (inconclusive is not pass). Pairs with spec-guard, cadence, specguard-lean, leanguard. No pipeline change.

**Honesty:** CAN-PARTIAL. Verified 2026-12-14 (America/Denver): arXiv abs (200), HTML v1 (200, links the repo); GitHub repo metadata via connector: Apache-2.0, created 2026-10-26, last push 2026-12-11, tag `paper-2026-12`, no releases. Not built or run.
