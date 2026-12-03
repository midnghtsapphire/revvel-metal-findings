# causal-repair

```json
{
  "id": "causal-repair",
  "name": "Policy-Constrained Causal Repair: a tool-call guard that certifies multi-step recovery plans after ambiguous timeouts",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.00565",
    "https://github.com/vicky157/causal-repair",
    "https://vicky157.github.io/causal-repair/"
  ],
  "license": "MIT (GitHub API + pyproject); pyproject version 0.2.1, head 6ed4b7c8edba; no tags; not on PyPI (404); repo returned 404 on 2026-12-02, public by 2026-12-03",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "deliver:* side effects after a timeout: evaluate the whole recovery plan, not one call, and refuse any plan that can violate policy on any branch; certified plans removed all 56 duplicate-write harms of the nearest compliant repair (safe completion 72.8% -> 80.7%), and single-call approvals carried 3.7x-7x more risk violations. Code now public (MIT).",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**Policy-Constrained Causal Repair for Tool-Using Agents** (Singh, Ganguly, Chen, et al., 19 authors; arXiv **2612.00565**, submitted 2026-11-30). A tool call can follow every policy rule and still cause harm (an authorized retry after a payment timeout charges twice). The guard evaluates **multi-step recovery plans** rather than isolated calls: it discards any plan that can violate policy on any branch, uses randomized logs to bound all candidate risks at once so the guarantee survives selection, and enforces the closest certified plan across later turns. Exact environments: **0% false-certification**; plan enforcement prevents the **3.7x-7x** risk violations of single-call approvals. 600 paired held-out telecom episodes with ambiguous timeouts across five agents: certified plans **eliminated all 56 duplicate-write harms** of the nearest compliant repair and raised safe completion **72.8% -> 80.7%**. Repo README: the guard sits in front of the agent's tools, checks each proposed call against a trusted policy and **repairs** it (fix an argument, ask for an explicit yes, show a trusted record, or return the broken rule) instead of only blocking. First considered 2026-12-02 and skipped because the code link returned 404; the repo is public now.

**Revvel hit:** The deliver:* job's own side effects (apply label, open/merge PR, cut release) are the double-charge case: after a timeout, the next step should be a checked plan (look up whether the label/PR/merge exists, then act once) rather than a blind retry. Borrow the 'repair instead of block' replies for the existing MCP gate: return the broken rule or the trusted record so the coder can fix the call. Pairs with idempotency-recovery (ledger + reconciliation). Untagged; pin a commit SHA if trialled. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs opened (200); arXiv API abstract read; GitHub repo page 200 (it was 404 at the 2026-12-02 check), repo API (MIT, created 2026-11-11, pushed 2026-12-02 11:03 MST), README and pyproject read; project page https://vicky157.github.io/causal-repair/ (200); PyPI `causalrepair` 404. Not cloned or run. Numbers are the authors'.
