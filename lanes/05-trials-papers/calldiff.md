# calldiff

```json
{
  "id": "calldiff",
  "name": "CallDiff: shotgun tool-call parsing bypasses whole-turn authorization",
  "lane": "05-trials-papers",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.17987"
  ],
  "license": "paper only; no code link seen",
  "metal": 3,
  "determinism": 4,
  "revvel_hit": "An atomic approve-the-whole-turn gate is only sound if it sees every emitted call; serving parsers silently drop undeclared/malformed calls and forward the allowed one. Gate on raw model bytes with a total, fail-closed recognizer.",
  "honesty": "CAN-PARTIAL (pattern)",
  "acquired": "2026-12-14",
  "updated": "2026-12-14"
}
```

**CallDiff** -- arXiv **2612.17987** (submitted 2026-12-11). AST audit of all 42 SGLang 0.5.23 tool-call detectors plus an 11-parser matrix: five inconsistent security classes; fixed-byte replay isolates the parser hop on 24/24 SGLang records (vLLM 0/24); token-boundary fuzzing finds 1,023/1,356 SGLang streaming divergences (Ollama 58/58 invariant). qwen25 parser fails open on up to 10/12 malformed/duplicate-key cases; their Total Fail-Closed Recognizer: 0/12 fail-open, 16/16 stream invariance.

**Revvel hit:** extends tool-call-smuggling / parsegap: if any self-hosted path parses coder tool calls, the approval gate must see the raw call list (count calls before and after parsing; mismatch = deny the turn). Hosted OpenRouter path: log raw tool_calls array, not the parsed subset.

**Honesty:** CAN-PARTIAL (pattern). Verified 2026-12-14 (America/Denver): arXiv abs (200) and HTML v1 (200); no code link found. Not run.
