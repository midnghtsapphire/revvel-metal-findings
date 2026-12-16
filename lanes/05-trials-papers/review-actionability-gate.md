# review-actionability-gate

```json
{
  "id": "review-actionability-gate",
  "name": "Actionability prediction gate for agentic code review",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.24188"
  ],
  "license": "paper arXiv; no artifact found",
  "metal": 0,
  "determinism": 3,
  "revvel_hit": "Only 32.8-52.2% of agent review comments get acted on; a prediction gate keeps most actioned comments while filtering noise. Cuts reviewer load on agent-opened draft PRs.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**From Open Source to Industry: An Experience Report on Actionability Prediction for Agentic Code Reviews** -- arXiv **2612.24188** (submitted 2026-12-15; accepted to ICSE 2027). 10,000 OSS and 12,000 Atlassian review comments: 32.8-52.2% of definitively labelled comments are actioned. Fine-tuned predictors match strong zero-shot LLMs with fewer false alarms; a prediction-based gateway keeps most actioned comments while dropping part of the rest.

**Revvel hit:** if a review bot comments on deliver:* draft PRs, gate its comments before they reach Audrey or the coder loop. Model-based, so pin model + temperature 0 and log scores for replay.

**Honesty:** CAN-PARTIAL. Verified 2026-12-16 (America/Denver): arXiv abs (200). HTML not opened; no code found.
