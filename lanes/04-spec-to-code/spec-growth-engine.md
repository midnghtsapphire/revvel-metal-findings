# spec-growth-engine

```json
{
  "id": "spec-growth-engine",
  "name": "Spec Growth Engine",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://github.com/grabow/spec-growth-engine/tree/v1-paper",
    "https://github.com/grabow/spec-growth-engine",
    "https://arxiv.org/abs/2610.11725",
    "https://arxiv.org/abs/2606.27045"
  ],
  "license": "Apache-2.0",
  "metal": 1,
  "determinism": 5,
  "revvel_hit": "spec-approved -> wr:code drift floor: one SPEC.md per node with contract, ACs, depends_on and owned code globs; a model-free gate (validate + import-graph drift + lifecycle) blocks a commit whose code imports outside its declared deps, and a node only becomes 'verified' from recorded passing test evidence that a later change voids",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-10-21"
}
```

**Spec Growth Engine** (Hartwig Grabowski, Hochschule Offenburg). Method paper arXiv 2606.27045; implementation paper arXiv **2610.11725** (submitted 2026-10-08). Code: `grabow/spec-growth-engine`, Apache-2.0, Python 3.12 + `uv`, created 2026-10-08 03:52 MDT, last push 2026-10-10 05:39 MDT, 2★, no release tags.

Two layers kept apart:

- **Layer 1, deterministic floor (no model, no API key):** a graph of `SPEC.md` files (system / container / component), each with a contract (provides, invariants, error behaviour), acceptance criteria, `depends_on`, owned code globs and a status. `cli.py gate` runs **validate** (graph well formed, deps point at nodes with contracts, waivers well formed) and **drift** (builds an import graph from the real code for Python, TS/JS, Java/Kotlin, Dart; an undeclared cross-node import blocks; unowned files and dead globs are reported). **Lifecycle:** `specd -> implemented -> verified`, and `verified` needs recorded, passing test evidence stamped with the run start, voided by a later change. `cli.py install-hook` makes it a git pre-commit hook.
- **Layer 2, agent runs:** intent author, planner, coder (Codex CLI) and a reviewer model grow the graph in rounds; a deterministic rule decides whether the run continues. Delegation is set by three switches (draft gate D0/D1/D2, breaking-change delegation, run mode).

**Revvel hit:** borrow layer 1 only. The "status is earned from recorded test evidence, voided by the next change" rule and the import-graph drift check are exactly what a `spec-approved` -> `wr:code` handoff needs to refuse "done" claims that the code does not back. It overlaps **cadence** (settle gate on ACs) and **attested** (signed test receipts); this one adds the structural drift check against declared dependencies. Do not adopt layer 2: it is a second agent pipeline, which revvel-standards must not grow.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-10-21 (America/Denver): repo API (Apache-2.0, not fork/archived), README read raw (`gate`, `install-hook`, `check` commands, layer split), arXiv 2610.11725 abs + HTML (200, code link matches). Not run on the box. Two weeks old, one author, 2★, no releases; Python-only engine, and revvel-standards would need its own `SPEC.md` graph before the gate means anything.

**Update 2026-11-26 -- `v1-paper` tag + harness-plugin rewrite (0.2.0 manifests).** Annotated tag **v1-paper** (2026-11-20 04:33 MST, on commit 242e0d1) marks the state the two arXiv papers describe. Commits e60a993 (2026-11-20 06:27 MST) and 541b417 (08:35 MST): the engine now calls no model and holds no key; a run starts in the agent harness (intent author = the harness agent; planner, coder, reviewer are fresh subagents briefed by the engine), and the engine keeps every check, record and round rule. Installs as a Claude Code plugin (`claude plugin install sge --marketplace grabow/spec-growth-engine`); manifests at version 0.2.0. A seventh skill `/sge:delegate` turns unsupervised delegation on/off and **the agent cannot invoke it** (only the user can). Still no GitHub release.

**Revvel hit (2026-11-26):** the user-only delegation switch is the same shape as spec-approved: an agent cannot grant itself the go-ahead. Borrow that rule and layer 1 (model-free drift floor) only; the plugin itself is still a second agent loop and stays out of revvel-standards. Pin `v1-paper` if the paper-state engine is ever trialled.

**Honesty (2026-11-26):** CAN-PARTIAL, watching. Verified 2026-11-26 (America/Denver): repo API (pushed 2026-11-20, Apache-2.0), tags + annotated-tag API, commits API (two commit messages read). Not run.
