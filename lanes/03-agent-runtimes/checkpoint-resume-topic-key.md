# checkpoint-resume-topic-key

```json
{
  "id": "checkpoint-resume-topic-key",
  "name": "Testing agent updates against saved checkpoints",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.25364"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "Resumed workflows can attach saved child results to the wrong request after an update changes dispatch order; tool-call ids still look valid. Fix: key resumed results by the stored task identity (topic), validate, then assign caller ids. Test updates against saved checkpoints, not only fresh starts.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**Testing Agent Updates Against Saved Checkpoints: Detecting and Repairing Misassigned Results** -- arXiv **2612.25364** (submitted 2026-12-15, preprint; cs.SE). Native LangGraph checkpoints, two research apps, fixed model/service responses. In Open Deep Research, reordering dispatch keeps fresh-start behaviour but misassigns research on partial recovery; the parent attaches valid tool-call ids to the wrong child results, so id checks miss it. All 30 continuations (5 reorderings x 6 partial-completion patterns) produced wrong associations. A small repair exposes the topic stored in each child checkpoint, validates returned topics, and assembles by topic before assigning caller ids; for unique, unchanged topics it restores correct association.

**Revvel hit:** Handoff rule: when a run resumes from a saved state (NEXT_RUN.md, routine state, checkpoints), join saved results by a stored content key (WR id / issue number), never by position or order, and add a 'resume from saved checkpoint' case to the deliver:* tests. Pairs with aid-guard, lcm-x-occurrence-contract.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200); no code link on the abs page.
