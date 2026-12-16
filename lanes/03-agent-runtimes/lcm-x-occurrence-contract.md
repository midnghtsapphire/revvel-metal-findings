# lcm-x-occurrence-contract

```json
{
  "id": "lcm-x-occurrence-contract",
  "name": "LCM-X occurrence contract and storage audit for agent memory",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.25039",
    "https://github.com/electricsheephq/lcm-x"
  ],
  "license": "code MIT; paper arXiv non-exclusive",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "Defines 'lossless' for an agent memory/log as an occurrence contract (every transcript occurrence stored once, replay creates none, doubt keeps a marked copy) and audits the store against the host transcript. Same test fits our append-only handoff logs and NEXT_RUN state.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory** -- arXiv **2612.25039** (submitted 2026-12-15; ancillary trace logs and audit records). For LCM-X (a lossless context plugin for Hermes Agent, through v0.30.4): the host replays, retries, merges and restarts the transcript, so the plugin states retention as a contract per message occurrence and audits its store against the host transcript. A stub host reproduced one known shipped loss (a changed reply with no timestamp or id was not stored); on a real gateway every final-transcript row had a stored match, but retries/undos/outside deliveries left extra copies.

**Revvel hit:** our board threads, work logs and handoffs are append-only by owner rule; an occurrence contract plus a replay audit (idempotent key per event, replay must not add rows) is a cheap deterministic CI check for any runner that re-imports a reply (e.g. fleet import retries). Insertion point 2 (state.schema.json event id).

**Honesty:** CAN-PARTIAL. Verified 2026-12-16 (America/Denver): arXiv abs (200), HTML v1 (200); electricsheephq/lcm-x root listed via the GitHub connector; LICENSE raw = MIT; latest release reported v0.32.1 by the connector (date not returned). Audit scripts not run.
