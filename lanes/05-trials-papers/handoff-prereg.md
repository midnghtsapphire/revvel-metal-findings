# handoff-prereg

```json
{
  "id": "handoff-prereg",
  "name": "What Survives Preregistered Testing in Multi-Agent Handoffs? (single context beats parallel subagents on cost, never loses on quality)",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.04274",
    "https://arxiv.org/html/2612.04274v1"
  ],
  "license": "arXiv preprint; no code link found in abs or HTML v1 (seven hash-frozen preregistered layers per the comment)",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "wr:code design evidence: across 8,000+ workflows, 9 models, exact scoring with no LLM judge, no handoff-interface effect (brief vs full request, summary vs structured record, reread at merge) held up across task sets; a single agent reading the whole spec-approved WR was the cheapest design for every model and never dominated on quality and cost. Start from one coder with the full WR; don't split it.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**What Survives Preregistered Testing in Multi-Agent Handoffs?** (Chen, Zhu, Wang, Wang; arXiv **2612.04274**, submitted 2026-12-02; 50 pages, seven preregistered hash-frozen layers v3-v9). Problem: an orchestrator splits a request across parallel subagents, each part passes its own check, but the merged plan breaks a joint constraint ("accepted, but wrong"). Over **8,000+ workflows and nine models, scored exactly with no LLM judge**, they varied whether subagents see the full request or a brief, return summaries or structured records, and whether the merger rereads the request. **No interface effect held up across task sets.** Rereading at merge helped Qwen3-8B on the original tasks (+5.6 points, Holm p = 0.028) but not on fresh tasks (+2.4, p = 0.44); visibility and handoff-form effects varied across task sets (I^2 = 86% / 87%). Two early effects were instrument artefacts (empty summaries; an orchestrator that answered instead of delegating). A replication on five new models kept every contrast within +/-10 points. **A single agent reading the whole request was the cheapest design for every model and never dominated**; with one frontier model it cost under a fifth of any parallel design.

**Revvel hit:** For the wr:code -> deliver:* handoff: default to one coder that receives the full spec-approved WR (not a brief), and only split work when a measured task set shows a gain; when anything is split, the deliver:* gate re-checks the joint acceptance criteria on the merged result, because each part passing its own check proved nothing here. Same first author as green-ci-swallowed. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200); no code or data link found in either. Numbers are the authors'.
