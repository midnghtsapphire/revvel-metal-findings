# kvbytepack

```json
{
  "id": "kvbytepack",
  "name": "KVBytePack (prompt-cache break finder)",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.14019",
    "https://github.com/mynotwo/kvbytepack"
  ],
  "license": "Apache-2.0",
  "metal": 3,
  "determinism": 4,
  "revvel_hit": "Agent-loop speed: finds the exact byte where a multi-turn prompt diverges (timestamps/UUIDs at byte zero, key reordering, missing cache_control) and applies deterministic fixes; CI action. Byte-stable wr:code prompts keep provider prompt-cache hits.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-10",
  "updated": "2026-12-10"
}
```

**KVBytePack** -- arXiv **2612.14019** (submitted 2026-12-08), same author as bitexact-llm. Zero-dependency Python SDK, CLI, local dev proxy and CI action that pinpoints the byte offset where consecutive agent prompts diverge (jsonb key reordering, per-request timestamps/UUIDs at byte zero, sliding windows, content-block array flips, omitted Anthropic `cache_control` breakpoints) and applies deterministic fixes. Claimed: `kvbytepack fix` resolves five of six reproduced GitHub issues, lifting prompt-cache hit rates from 0-66% to 76-87%; `audit` flags the unfixable sliding-window case. Also a byte-exact KV-tensor codec (KVZ1) and an offload ROI model.

**Revvel hit:** if the wr:code coder or any fleet bot assembles its own prompts, keep the static prefix (system prompt, standards excerpt, tool schemas) byte-stable and put volatile fields (timestamps, run ids) last; a KVBytePack-style diff in CI catches regressions. Cheapest speed win in this scrape; no pipeline change (insertion point 5, an optional job).

**Honesty:** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): arXiv API abstract + HTML (repo link); GitHub repo API (Apache-2.0, last push 2026-12-09), latest GitHub release v0.3.0 (2026-12-04) and tags up to v0.5.0; PyPI `kvbytepack` 404. Not run.
