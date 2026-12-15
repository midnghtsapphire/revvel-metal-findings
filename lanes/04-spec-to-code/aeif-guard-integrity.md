# aeif-guard-integrity

```json
{
  "id": "aeif-guard-integrity",
  "name": "AEIF / SAFEHOOK V2: execution integrity of coding-agent guards",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.22175"
  ],
  "license": "paper CC BY 4.0; no code link found in abs or HTML",
  "metal": 3,
  "determinism": 4,
  "revvel_hit": "A hook can deny a tool call after its own script already made the change; the host honours the denial and the effect persists. 16% of 2,639 public hook scripts fail open. Wrap guards so denial and effect are checked per invocation, fail-closed.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-15",
  "updated": "2026-12-15"
}
```

**Who Guards the Guard?** -- arXiv **2612.22175** (submitted 2026-12-14). Agent Enforcement Integrity Framework: evaluates guard effects, host mediation and tool effects per invocation; a Linux oracle (aeif_tracer) observes unmodified guards and reports INCONCLUSIVE when coverage degrades. Of 2,639 public hook scripts in 7 ecosystems: 10 source-verified hook-time injection cases in 9 repos and 422 scripts (16.0%) with static fail-open patterns. Outcome-only, trace-based and self-report baselines all called 6/6 strict decision-effect inconsistencies DEFENDED. Reference wrapper SAFEHOOK V2 (126 live runs, Claude Code / Qwen Code / Codex CLI): canary without a tool target 24/27 bare vs 0/27 wrapped; fail-open target creation 17/21 -> 0/21; overhead +0.77 ms native, +0.92 ms Python.

**Revvel hit:** any pre-tool hook we put on the deliver:* coder (Claude Code / Codex hooks, cadence hooks) must itself be side-effect free and fail closed on timeout or error; audit our hook scripts for fail-open exits before relying on them. A guard's "denied" log is not proof nothing happened.

**Honesty:** CAN-PARTIAL. Verified 2026-12-15 (America/Denver): arXiv abs (200) and HTML v1 (200); no repository link found, so SAFEHOOK V2 is unseen.
