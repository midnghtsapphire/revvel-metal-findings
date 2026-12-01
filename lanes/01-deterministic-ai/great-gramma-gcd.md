# great-gramma-gcd

```json
{
  "id": "great-gramma-gcd",
  "name": "Machine-Checked Grammar-Constrained Decoding (GreatGramma, Lean 4)",
  "lane": "01-deterministic-ai",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2611.38514",
    "https://arxiv.org/html/2611.38514v1",
    "https://github.com/large-loris-models/great-gramma-formalization"
  ],
  "license": "Apache-2.0 (GitHub API, large-loris-models/great-gramma-formalization; no tags)",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "self-hosted constrained decoding only (xgrammar / glrmask paths): add the end-of-stream case from this paper (regex (ab)*a must not accept EOS mid-terminal) to the grammar tests for any spec-approved output grammar; reference proof, not a runtime. No new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-01"
}
```

**Machine-Checked Grammar-Constrained Decoding** (Bhat, Dandu, Park, D'Antoni; arXiv **2611.38514**, submitted 2026-11-28; accepted at CPP 2027). Lean 4 formalization of the GreatGramma GCD algorithm (following Park et al., *Flexible and Efficient Grammar-Constrained Decoding*): an executable next-token checker built from a detokenizing lexer transducer composed with a pushdown parser, proved **sound and complete** (`GCDChecker_correct`) under explicit assumptions on vocabulary, lexer, parser and whitespace. Authors call it the first machine-checked end-to-end correctness proof for an LLM GCD algorithm. The formalization found an **end-of-stream bug** in the published lexer construction (no distinguished start state, so EOS is accepted mid-terminal; `(ab)*a` triggers it) and made the needed *universal separator* assumption explicit. Repo (Apache-2.0) also has reusable verified automata/transducer/PDA components.

**Revvel hit:** not something to run in CI; it is a correctness reference for the masks we already watch. Concrete borrow: an EOS-mid-terminal regression case for any grammar used on spec-approved outputs, and a check that the grammar has a whitespace terminal that ends any lexeme. Overlaps colm-2025-correctness-guaranteed-decode, xgrammar-2, glrmask.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-01 (America/Denver): arXiv abs and HTML v1 opened; repo page 200, repo API (Apache-2.0, last push 2026-09-06) and README read. Not built.
