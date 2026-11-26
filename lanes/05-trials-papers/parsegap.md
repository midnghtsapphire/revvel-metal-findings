# parsegap

```json
{
  "id": "parsegap",
  "name": "ParseGap: what coding agents authorize vs what the shell executes (ShellPlan typed execution plan)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.29546",
    "https://arxiv.org/html/2611.29546v1"
  ],
  "license": "arXiv preprint; artifacts redacted until v2 (90-day coordinated disclosure from 2026-11-22)",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "wr:code coder shell allowlist: never approve a command string and pass the raw string to bash. Approve a parsed plan (argv, utility, argument capabilities) and execute that plan; treat 'read-only' utilities with writing/exec flags as not read-only. Applies to the existing coder runner, no new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-11-26"
}
```

**ParseGap: Testing What Coding Agents Authorize and What Shells Execute** (Jieyu Li; arXiv **2611.29546**, submitted 2026-11-22, cs.CR). Coding agents authorize a shell command by parsing the string against a policy, then pass the raw string to a shell, so the gate judges one reading while the shell runs another. ParseGap runs each command through the unmodified vendor checker and GNU Bash 5.2 in a container and flags approved commands with policy-violating effects. Eight production coding agents, 17 root causes at three boundaries: parse (an upstream tree-sitter-bash defect hides a second command from Mistral Vibe and Gemini CLI), utility (every checker permits 'read-only' binaries whose arguments write files or launch programs, 9-47 of 55 cases), and confinement (an allow rule in Codex CLI disables its read-only OS sandbox). Live trials: violations in all 16 agent-model pairs. Proposed fix **ShellPlan**: compile a strict Bash subset once into a typed execution plan and validate utility arguments against positive capability specs.

**Revvel hit:** same rule as tool-call-smuggling for shell: the thing approved must be the thing run. For the wr:code coder: approve and execute an argv plan, not a string; deny-by-default utility flags (e.g. `find -exec`, `git -c`, `sed -i`) unless listed.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): arXiv abs + HTML v1 opened. The paper states full witnesses and artifacts are redacted until v2 after patches; no code link. Numbers are the author's.
