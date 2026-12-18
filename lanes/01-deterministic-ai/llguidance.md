# LLGuidance

```json
{
  "id": "llguidance",
  "name": "LLGuidance",
  "lane": "01-deterministic-ai",
  "status": "active",
  "urls": [
    "https://github.com/guidance-ai/llguidance",
    "https://guidance-ai.github.io/llguidance/llg-go-brrr",
    "https://github.com/microsoft/llguidance",
    "https://pypi.org/project/llguidance/1.11.0/",
    "https://pypi.org/project/llguidance/1.9.1/"
  ],
  "license": "MIT (PyPI license_expression for llguidance 1.9.1; was UNKNOWN until 2026-12-15)",
  "metal": 4,
  "determinism": 5,
  "revvel_hit": "Cage Project v2 / OUTPUT_TYPE / MCP tool JSON so OpenRouter cannot emit illegal fields",
  "honesty": "CAN",
  "acquired": "2026-08-22",
  "updated": "2026-12-18"
}
```

v1.0.0 (2025-06-23). CFG / JSON Schema constrained decoder. Claimed ~50µs/token on their blog. Shipped in OpenAI Structured Outputs, vLLM, SGLang, llama.cpp, Chromium.

Same automaton idea as XGrammar and GBNF, closer to the serving path Revvel already pays for (OpenRouter → OpenAI-class structured outputs).

**Revvel hit:** bind `OUTPUT_TYPE` enums, viability-gate JSON, MCP tool schemas. Structure is the determinism lever. `temperature=0` + `seed` is best-effort (OpenAI `system_fingerprint` can still diverge).

**Vs XGrammar / GBNF:** use LLGuidance when the call already goes through a vendor structured-output API. Keep GBNF for local llama.cpp. Do not stack three masks on one request.

**2026-12-15 pin correction:** the "v1.0.0 (2025-06-23)" line above is stale (kept per never-delete). PyPI latest is **1.9.1** (uploaded 2026-09-30), licence expression **MIT**; PyPI project URLs now point at **github.com/microsoft/llguidance** (guidance-ai/llguidance URL kept above; not re-opened this run). The GitHub releases list had come back empty via the connector on 2026-12-14, so PyPI is the pin source. Nothing new in the last 11 weeks; no action beyond using >= 1.9.1 in any trial. Verified 2026-12-15 (America/Denver): pypi.org/pypi/llguidance/json and /1.9.1/json (200).

**2026-12-18 pin update (1.11.0):** PyPI and crates.io both moved from 1.9.1 (via 1.10.1) to **1.11.0** (published 2026-12-17 13:53 MST, MIT). Recent `guidance-ai/llguidance` commit `e981107` (PR #498) splits the C API into `llguidance_c_impl` and `llguidance_c` and stops copying `llguidance.h` into `target/` (note: GitHub `releases/latest` still returns 404; use PyPI/crates.io as the pin source). Pin any local trial to >= 1.11.0. Verified 2026-12-18 (America/Denver): PyPI `/pypi/llguidance/json` + `/project/llguidance/1.11.0/` (200), crates.io `/api/v1/crates/llguidance` (200), GitHub connector `listCommits` on `guidance-ai/llguidance`.
