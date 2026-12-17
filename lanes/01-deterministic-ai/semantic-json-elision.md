# semantic-json-elision

```json
{
  "id": "semantic-json-elision",
  "name": "Resource-compatible elision of speculative value construction for semantic JSON decoding",
  "lane": "01-deterministic-ai",
  "status": "active",
  "urls": [
    "https://arxiv.org/abs/2612.26115",
    "https://github.com/research-repo-bai/semantic-json-elision"
  ],
  "license": "Apache-2.0 (repo LICENSE)",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "Constraint-engine fast path for structured (JSON) outputs: skip temporary value construction/undo when a candidate token cannot complete a value, with identical constraint decisions and byte-identical outputs. Applies to the wr:code packet / OUTPUT_TYPE JSON path if a local constraint engine is used.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-17",
  "updated": "2026-12-17"
}
```

**Resource-Compatible Elision of Speculative Value Construction for Semantic JSON Decoding** -- arXiv **2612.26115** (submitted 2026-12-16, preprint; cs.SE/cs.CL). Constraint engines check each candidate token so JSON output meets structural and semantic rules; those checks often build a partial value and undo it. The method finds when that construction and undo can be skipped safely, keeping the engine's constraint decisions and resource-limit behaviour. Implemented in two engines (MaskForge, OC-Sidememory). On 24 config fields from 12 repos: geometric-mean 2.34-3.76x faster processing of fixed, complete JSON sequences; with Qwen2.5-Coder-3B-Instruct, full requests 1.16x faster on CPU, 1.24x (single) / 1.32x (batch of 4) with concurrent GPU (Metal) inference. All 1,025 paired generations gave identical token sequences and output bytes. Repo is Rust (Cargo) with a `reproduce.py` and data.

**Revvel hit:** Same pipeline, faster check: if revvel-standards ever runs local grammar/JSON-constrained decoding for the `wr:code` packet (alongside llguidance / xgrammar entries), this is a determinism-preserving speedup of the mask step. Trial = run `reproduce.py` on our packet schema and confirm byte-identical outputs. Pairs with llguidance, xgrammar-2.

**Honesty:** CAN-PARTIAL. Verified 2026-12-17 (America/Denver): arXiv abs (200), GitHub repo root via connector (Cargo.toml, LICENSE, reproduce.py, code/, data/), raw LICENSE = Apache License 2.0. Did not run the code. MaskForge / OC-Sidememory not looked up.
