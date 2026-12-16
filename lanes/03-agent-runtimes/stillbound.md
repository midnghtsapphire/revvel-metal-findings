# stillbound

```json
{
  "id": "stillbound",
  "name": "Stillbound: resource obligations for opaque agent tools",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.23645"
  ],
  "license": "paper arXiv non-exclusive; no artifact found",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "A gateway builds the exact view and allowed changes a tool gets (object/field/operation grants) and checks lasting obligations (e.g. never-delete) against pending earlier requests. Maps to the owner's never-delete rule enforced at the tool gateway, not by prompt.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**Not Done Yet: Preserving Resource Obligations for Opaque Agent Tools** -- arXiv **2612.23645** (submitted 2026-12-15, preprint). The owner grants objects, fields and operations; the tool picks how to do the task; a gateway constructs what the tool may see and change and, when an operation creates a lasting obligation, checks whether earlier pending requests could still break it. Field projection kept a protected value out of 18/18 reports (vs 6/6 leaks endpoint-only). In a migration case a current-access-only gateway deleted the source before an earlier write revoked access to the recovery copy; Stillbound kept it.

**Revvel hit:** "never delete, retire by comment" and "draft PRs only" are lasting obligations. Enforce them in the tool gateway with field/operation projection and a pending-request check, then differential-test. Pairs with aeif-guard-integrity, spec-guard.

**Honesty:** CAN-PARTIAL. Verified 2026-12-16 (America/Denver): arXiv abs (200), HTML v1 (200; only third-party GitHub links). No code found.
