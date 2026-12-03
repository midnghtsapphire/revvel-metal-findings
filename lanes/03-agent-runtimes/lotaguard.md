# lotaguard

```json
{
  "id": "lotaguard",
  "name": "LotAGuard: MCP-to-kernel capability boundaries for coding agents (Linux eBPF + Landlock, Windows Sysmon/ETW)",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.03557",
    "https://arxiv.org/html/2612.03557v1",
    "https://github.com/jeremy1392/LotAGuard"
  ],
  "license": "MIT (GitHub API + README badge); no tags; repo created 2026-11-28",
  "metal": 4,
  "determinism": 3,
  "revvel_hit": "Near-metal runtime boundary for the wr:code/deliver:* coder: links each MCP tool call to the OS process tree (eBPF) and blocks Class-I moves (ungrounded secret reads, writes to .git/hooks / CLAUDE.md / .cursorrules, unexpected exec or egress); 16/16 Class-I attacks caught with 0 false positives, 0 blocking false positives and 1% step-up prompts on 100 SWE-bench Verified tasks. Logic bugs in authorized files stay out of scope by design.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**Living-off-the-Agent: Enforcing MCP-to-Kernel Capability Boundaries** (Canale, Soulis; arXiv **2612.03557**, submitted 2026-12-02; USENIX Security 2027 target). Coding agents spawn shells, run tests, edit config and open sockets, so normal work looks like post-exploitation to EDR (README: 96.4% false-positive sessions for Falco / Sysmon+Sigma). The paper separates **Class-I** cross-boundary compromises (ungrounded secret reads, persistence writes, async child/IPC escapes, dormant rule triggers -- observable at OS and protocol layers) from **Class-II** in-envelope semantic attacks (logic bugs in authorized files, piggybacking on approved endpoints). **LotAGuard** is a sub-millisecond monitor for Linux eBPF and Windows Sysmon/ETW: incarnation-safe causal attribution from MCP tool calls to OS process trees (survives PID recycling and post-response escapes), hunk-blame lineage for rule files (CLAUDE.md, .cursorrules), and task-level evaluation. Results: all Class-I attacks detected (16/16) with zero false positives on AgentDojo and InjecAgent; Class-II 0/4 (outside the envelope by design); on 100 SWE-bench Verified tasks zero blocking false positives, 1% step-up prompts, under 15 KB resident state over a 14-day soak.

**Revvel hit:** If the coder ever runs on Audrey's own Linux box (CARESSE / local-first goal), this is the kernel-side half of the deliver:* evidence: the gate can require that the run's OS trace shows no Class-I event (no reads of .env/.ssh/tokens, no writes to .git/hooks or agent rule files, no unexpected egress). It does not replace diff review or tests (Class-II). It needs root and kernel eBPF (or Sysmon/ETW) on the machine running the coder, so plan it for a self-hosted runner only. Pairs with wassette / act (sandbox) and approval-laundering (hooks as hidden effects). No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200; repo link read from the abstract comment and HTML); GitHub repo page 200, repo API (MIT, created 2026-11-28 15:24 MST, pushed 2026-12-02 09:00 MST, head 00f459cb8a01) and README read. Not cloned or run; needs root/eBPF. Numbers are the authors'.
