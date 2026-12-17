# blocking-receive-wakeup

```json
{
  "id": "blocking-receive-wakeup",
  "name": "Blocking receive in a child process: waking harness-invoked agents",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.25264"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 4,
  "determinism": 4,
  "revvel_hit": "Fleet coordination without polling: an agent parks a small C99 program on a shared append-only log (inotify, per-member cursor, claims by exclusive file create, presence by held lock); it exits when a message for its seat arrives. Polling bills the whole context per poll; the parked child makes no model call.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**Waking a Harness-Invoked Agent: A Blocking Receive in a Child Process and the Token Cost of Polling Instead** -- arXiv **2612.25264** (submitted 2026-12-15, preprint; cs.SE/cs.DC). A CLI-harness agent has no process between turns, so the missing primitive is a wakeup. The agent parks a child C program that sleeps on an inotify watch over a shared log and exits on a message for its seat -- the one signal a harness already turns into an invocation. Measured on two models: billed tokens per poll equal the full context (mostly cache reads), so an idle seat costs polls/hour x context, cents to tens of dollars an hour for an empty board. Transport: append-only log in one directory, writer lock, per-member cursor, claims as exclusive file creation, presence as held locks; under 1,000 lines of C99, no heap allocation; send-to-wake ~2 ms regardless of log size. Pilot: three agent seats on one log jointly repaired a SWE-bench Verified issue (official harness: resolved).

**Revvel hit:** Directly relevant to GIT-FLEET cost: scheduled routines and members that wake to poll a board pay full context each time. Same pipeline, cheaper wait: a file-log + inotify wakeup on the local box (CARESSE) for handoff labels instead of timed polls. Pairs with lcm-x-occurrence-contract (append-only log replay) and aid-guard (exclusive claims).

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); no code link on the abs page; HTML not opened.
