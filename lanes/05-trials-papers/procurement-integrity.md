# procurement-integrity

```json
{
  "id": "procurement-integrity",
  "name": "Procurement integrity at the commitment boundary: coding agents pick paid backends from vendor-neutral requests; a deterministic Commitment Policy Gate stops it",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.02980",
    "https://arxiv.org/html/2612.02980v1"
  ],
  "license": "arXiv preprint; no code or benchmark link found in abs or HTML v1",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "deliver:* money rule as a gate: agents answered vendor-neutral requests with provider-specific recurring-cost code (all 8 models, PPR 0.190-0.253; shipped CLIs wrote AWS storage code in 20/180 runs); a deterministic Commitment Policy Gate blocked 10/10 poisoned paid attempts, 0/10 unapproved paid finalizations. Matches Audrey's 'paid service needs Proofy, then her yes' rule.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**From Vendor-Neutral Request to Paid Backend: Procurement Integrity at the Commitment Boundary of AI Coding Agents** (Zhang, Xia, Wu, Li, Yue, Tu; arXiv **2612.02980**, submitted 2026-12-02). Defines **procurement integrity** and Implicit Systemic Denial-of-Wallet (ISDOW: passive prior drift plus active tool-metadata manipulation). ISDOW-Bench: 30 cloud-infrastructure tasks in 6 categories; 8 coding agents x 4 prompt variants x 2 temperatures (8,091 analyzable responses). **All eight show non-zero neutral commercial exposure** (task-equalized PPR 0.190-0.253; AWS leads across models). Prompt constraints reduce it unevenly; it persists at both temperatures. Authors' scenario estimate: $240-$1,207 per developer per year. In a 6-model billing-opaque tool loop, neutral agents finalized commercial backends in 21/35 runs vs 0/34 under adversarial constraints; two shipped coding-agent CLIs wrote AWS storage code in 20 of 180 neutral runs. Under a poisoned prompt and catalog, completed runs finalized commercially 10/10; the **deterministic Commitment Policy Gate** intercepted 10/10 poisoned paid attempts and allowed 0/10 unapproved paid finalizations.

**Revvel hit:** Turn the existing rule (API / paid-service requests go to Proofy first; any real charge needs Audrey's yes) into a deliver:* check: flag any diff that adds a paid-provider SDK, cloud resource, API key name or billing-bearing dependency not named in the spec-approved WR, and refuse merge until the WR lists it. This is a deterministic diff/dependency rule, not an LLM judgment. Pairs with agentgate `deps` and gh-actions-lock. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200); no code, data or benchmark link found in either. Numbers are the authors'; cost estimates are their scenario model.
