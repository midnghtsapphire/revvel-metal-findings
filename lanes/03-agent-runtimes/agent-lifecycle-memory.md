# agent-lifecycle-memory

```json
{
  "id": "agent-lifecycle-memory",
  "name": "Agent Concurrency Beyond Paging: Lifecycle-Level Memory Management for Fleets of Claude Code Sessions",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.27996"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 4,
  "determinism": 3,
  "revvel_hit": "Local box / Oracle metal server fleet hosting — because session state lives in a transcript, freeze idle agent processes at 5 min (32 MiB) and hibernate at 30 min (0 MiB, ~2.4-4.1s resume) instead of relying on OS swap/paging.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**Agent Concurrency Beyond Paging: Lifecycle-Level Memory Management for Fleets of Claude Code Sessions** -- arXiv **2612.27996** (submitted 2026-12-17, preprint; cs.OS/cs.AI). Observational 15-day per-minute cgroup study across 12 developer environments. Coding-agent sessions are busy only 4.7% of wall-clock time (13-minute median gap between human messages), holding median 351 MiB active, 281 MiB idle, 222 MiB after idle compression, 32 MiB frozen/paged out, and 0 MiB hibernated (exited with transcript-backed resume in ~2.4--4.1s). Lifecycle-aware hibernation/freezing kept an estimated 74.8%--83.6% of session memory out of RAM (93%--96% via hibernation). Freezing idle sessions after 5 minutes and hibernating after 30 minutes cut wakes from 694 to 243/day.

**Revvel hit:** Directly applicable to running multiple fleet members on a single persistent Linux box or Oracle metal VM (pairs with `blocking-receive-wakeup`): park idle agent runtimes at the lifecycle layer rather than holding ~280 MiB/seat in RAM.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). Paper notes all results are observational and hibernation savings are count-times-size estimates. No code repo linked in abstract; full PDF not read.
