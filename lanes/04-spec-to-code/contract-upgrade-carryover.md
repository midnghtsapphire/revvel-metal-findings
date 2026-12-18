# contract-upgrade-carryover

```json
{
  "id": "contract-upgrade-carryover",
  "name": "Old-Unit Tool Histories and First-Call Encoding Errors After a Contract Upgrade",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.28359"
  ],
  "license": "not stated (paper only; no repo linked in abstract)",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "schemas/state.schema.json & wr:code contract upgrades — never rely on an upgrade notice or expiration banner alone when a schema's semantics/units change; either clear prior tool-call history on schema version bump or deterministically rewrite prior receipts into the new schema view.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-18",
  "updated": "2026-12-18"
}
```

**Old-Unit Tool Histories and First-Call Encoding Errors After a Contract Upgrade** -- arXiv **2612.28359** (submitted 2026-12-17, preprint; cs.SE/cs.AI). Evaluates Qwen2.5-3B-Instruct and Llama-3.1-8B-Instruct on a frozen 240-task benchmark spanning eight unit-conversion directions and seven history conditions when a tool changes numeric units without renaming the function or fields, even with an explicit upgrade notice and new-unit quantity in the target request. Retaining three old-unit exchanges triggers 72.3% (Qwen2.5-3B) and 83.3% (Llama-3.1-8B) exact old-encoding first-attempt errors; clearing history or substituting unrelated exchanges drops errors to 0.0%. Appending expiration annotations to obsolete receipts fails to prevent carryover, whereas normalizing prior tool calls into schema-consistent new-unit views eliminates errors on Qwen2.5-3B (0%) and cuts them by 90% on Llama-3.1-8B.

**Revvel hit:** When bumping `schemas/state.schema.json` or `wr:code` packet fields (insertion point 2), bump the field/schema version or deterministically migrate/drop prior tool-call receipts from agent context; a prose deprecation notice is not a guard.

**Honesty:** CAN-PARTIAL. Verified 2026-12-18 (America/Denver): arXiv abs (200). Evaluated on 3B/8B models; frontier models not reported in abstract. No code repo linked in abstract; full PDF not read.
