# git-harness

```json
{
  "id": "git-harness",
  "name": "git-harness: a Git-native coding agent harness",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.40368",
    "https://arxiv.org/html/2611.40368v1",
    "https://github.com/HJSang/git-harness"
  ],
  "license": "MIT (GitHub API, HJSang/git-harness; no tags or releases; created 2026-11-25)",
  "metal": 2,
  "determinism": 4,
  "revvel_hit": "wr:code replay / evidence: store each coder turn, workspace snapshot and tool output as Git objects under a private ref namespace and attach the single-file git bundle to the deliver:* PR as the forensic record; pattern only until tagged. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-01"
}
```

**Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness** (Sang; arXiv **2611.40368**, submitted 2026-11-30). Zero-dependency Node.js (>= 22.18) harness that maps session trees, file checkpoints, context compaction, subagent worktrees and memory/skills onto Git's object model in isolated refs (`refs/harness/sessions/*`, `refs/harness/agents/*`, `refs/harness/memory`), leaving the user's branches and `git status` clean. Gives atomic conversation-and-code rewind, append-only prompt prefixes (KV-cache stays valid), exact recall of compacted history and **single-file `git bundle` reproducibility**. Terminal-Bench v2.1 (89 tasks): 79/89 vs Pi 76/89 (p = 0.549), median 68.5 s vs 72.9 s, mean API cost -16%; 0.55% median Git overhead; valid forensic bundle on all 89 runs (authors). MIT, repo created 2026-11-25, active (last push 2026-12-01), no tags.

**Revvel hit:** revvel-standards already lives in Git; this is the shape for keeping the coder's run evidence there too, content-addressed and replayable, instead of in a side log. Attach the bundle (or its hash) to the deliver:* PR so the gate and a human can replay the exact run. Pairs with chronicle / agentverify (fixture replay) and attested (signed receipt).

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-01 (America/Denver): arXiv abs and HTML v1 opened; repo page 200, repo API (MIT, dates) and README read. Not cloned or run. Numbers are the author's. Pin a commit SHA if trialled; no tag yet.

**Update 2026-12-03:** still no tag or release. `main` moved 20 commits past `09c0921eaca1` (0 behind), head **`14cc402a1019`** (2026-12-02 17:39 MST). Relevant to the handoff: **`8538793ba8bf`** (2026-12-02 15:59 MST) "cross-user PR/handoff bundles with deterministic secret scrubbing (share/import)" adds `src/session/session-share.ts` (+487) with tests (+176); `14cc402` adds bash `timeoutSec`, a `ResourceMeterHook` and compact tool/RPC (citing Freehand, arXiv 2612.02442); `921f122` adds `--seeds` / `--concurrency` and 95% Student-t CI summaries to the comparison runner; the rest are paper edits. For revvel: a secret-scrubbed bundle is the form the coder's run record would need before it is attached to a deliver:* PR. If trialled, pin `14cc402a1019` or later and read the scrubber's rules first; scrubbing was not checked here. Verified 2026-12-03 (America/Denver): commits API, compare API `09c0921eaca1...14cc402a1019` (ahead 20, behind 0), commit `8538793ba8` file list, repo API (MIT, not archived), tags API (none).
