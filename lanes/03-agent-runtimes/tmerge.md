# tmerge

```json
{
  "id": "tmerge",
  "name": "TMerge (serializable concurrent agents)",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.14219",
    "https://github.com/WukLab/merge4agent"
  ],
  "license": "Apache-2.0",
  "metal": 3,
  "determinism": 4,
  "revvel_hit": "Several agents on one workspace with the result of running them one at a time: each branch drafts on a fork; merge replays cheap tool calls on the latest commit and reuses recorded model replies whose input is unchanged. Pattern for parallel wr:code sub-tasks without merge conflicts.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**TMerge** -- arXiv **2612.14219** (submitted 2026-12-09, WukLab). Each agent task (or human) runs in a virtualized fork of a base workspace. To merge, TMerge re-executes the branch's cheap tool calls on the latest committed workspace and reuses each recorded model reply whose rebuilt input is unchanged, calling the model again only where it changed ("validated replay"). Claimed on 40 task groups (OSWorld, WorkBench, AppWorld, TerminalBench, WebArena): 32% faster than serial on average and up to 61% faster than existing solutions, with serial-equivalent correctness.

**Revvel hit:** only relevant if a WR is ever split across parallel coders (handoff-prereg says default to one coder). The reusable idea is the record: (input hash -> model reply) lets a replay skip unchanged LLM calls, which also fits the replay record lane. Pattern only.

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract + HTML (repo link); GitHub repo API (Apache-2.0, created 2026-12-09, untagged) and README opening. Not run.
