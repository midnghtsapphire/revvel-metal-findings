# aid-guard

```json
{
  "id": "aid-guard",
  "name": "AID-Guard: stateful authorization for delegated agent effects",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2608.21159"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "One approval = one reserved use for the exact request; unknown outcome keeps it reserved; switching idempotency id needs evidence the original cannot settle. Pattern for retrying wr:code -> PR creation without duplicate PRs or re-asking.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**AID-Guard: Stateful Authorization for Delegated Agent Effects** -- arXiv **2608.21159** v2 (revised 2026-12-15; revised protocol and evaluation). An approval reserves one use for the exact request; if the reply is lost, the host retrieves the result under the original id; an unknown outcome keeps the use reserved; a single successor may inherit it under a new id only with evidence the original did not and cannot settle. Stripe Test Mode: a cancelled payment replaced under a new id with a single charge.

**Revvel hit:** the deliver:* step that opens a draft PR / applies labels after a timeout is the same problem. Keep an approval-use record keyed by the exact request hash in state; on timeout, look up by original key before retrying. Insertion point 2.

**Honesty:** CAN-PARTIAL. Verified 2026-12-16 (America/Denver): arXiv abs (200), v2 listed. HTML not opened; no code found.
