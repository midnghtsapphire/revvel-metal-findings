# kedgespec

```json
{
  "id": "kedgespec",
  "name": "KedgeSpec / Agent Control as Code (ACaC): one declarative spec for hard policies, mandates, tenets and post-action obligations, compiled to harness, gateway and execution plane",
  "lane": "04-spec-to-code",
  "status": "watching",
  "urls": [
    "https://arxiv.org/abs/2612.03493",
    "https://arxiv.org/html/2612.03493v1",
    "https://github.com/openkedge/kedgespec",
    "https://github.com/openkedge/kedgespec/releases/tag/v0.9.0a2",
    "https://arxiv.org/abs/2612.06013",
    "https://github.com/tlaplus/model-checker-hardening"
  ],
  "license": "Apache-2.0 (GitHub API + pyproject); version 0.9.0a2 in pyproject; first tag v0.9.0a2 (GitHub prerelease, 2026-12-04, at b3d184e55c44); not on PyPI (404); repo created 2026-11-29",
  "metal": 1,
  "determinism": 4,
  "revvel_hit": "spec-approved as one versioned control file: hard policies (refuse), mandates (must do), tenets (prefer) and post-action obligations (follow-up) compiled to every enforcement point, so the prompt and the gate can't drift apart; prose-only rules caused 19/25 unnecessary escalations vs 0/25 with structured preflight. Borrow the four-part shape for the existing standards/ file; no new pipeline.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**Agent Control as Code: A Declarative Specification for Cross-Plane Agent Governance** (He, Yu; arXiv **2612.03493**, submitted 2026-12-02). Operational rules scattered across reasoning harnesses, authorization gateways, coordination services and execution targets drift apart ("authority drift" admits unauthorized actions, "discretion loss" blocks delegated ones). ACaC is an implementation-independent contract over four primitives N = (H, M, T, O): **hard policies, mandates, defeasible tenets, post-action obligations**. Against independent oracles: native **Cedar** evaluation matches across 6,144 bounded states (5/5 defects caught, corroborated with Z3), Python and **TLA+/TLC** model checking verify revocation, split-store recovery, draining and global composition with zero violations (11,114 TLC states; 9/9 Python and 5/5 TLC mutants caught). In a live LLM study replayed from retained logs, prose-only rules triggered unnecessary escalations (19/25 on one model, 6/25 on another); structured preflight eliminated them (0/25); cumulative feedback reached 60/60 authorized resolutions vs 11/60 baseline. Reference implementation **KedgeSpec** (Apache-2.0, `0.9.0a2`, pre-release, single small org, 0 stars at check time) ships a language reference, conformance suite, formal/ and eval/ folders, and examples for reviewing an exact approval and reconciling an uncertain effect.

**Revvel hit:** revvel-standards keeps rules in prose (standards/) and in workflow logic separately; that is the drift this paper measures. Borrow the shape, not the package: express the wr:code / spec-approved / deliver:* rules as one versioned file with the four parts (refuse-always, must-do, prefer, follow-up-after-merge) and generate both the coder's preflight text and the gate's checks from it (insertion point 3: standards/ + shapes). Pre-release alpha with no tags: pin a commit SHA if ever trialled. Pairs with governspec and compiled-ai. No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): arXiv abs + HTML v1 opened (200; repo link from the abstract comment); GitHub repo page 200, repo API (Apache-2.0, created 2026-11-29 23:30 MST, pushed 2026-12-02 16:31 MST, head b3d184e55c44), README and pyproject.toml (`version = "0.9.0a2"`) read; PyPI JSON for `kedgespec` returned 404. Not cloned or run. Numbers are the authors'.

**Update 2026-12-04 -- first tag v0.9.0a2 (prerelease); TLC verdicts need a cross-check.**

- `openkedge/kedgespec` published GitHub **prerelease v0.9.0a2** (2026-12-04 01:51 MST), tag at **`b3d184e55c44`** (the same head read on 12-03). Release notes: native Cedar 4.12.2, restricted Boolean OPA snapshots (OPA 1.23.0), optional OpenAI Agents SDK 0.26.2 / LangGraph 1.2.24 adapters; opt-in local SQLite restart profile that commits approval consumption, accounting, effect, receipt and recovery duty in one transaction, with exact single-use approval. Main has moved on (head `0e9d62c587b7`, 2026-12-04 01:43 MST). Still not on PyPI (404).
- **FuzzTLA** (Igor Konnov, arXiv **2612.06013**, submitted 2026-12-03 09:25 MST; code `tlaplus/model-checker-hardening`, Apache-2.0): differential testing of TLC vs Apalache, and single-worker vs multi-worker TLC where Apalache lacks a feature. August-December 2026 runs found 110 issues, including **4 defects causing incorrect verdicts in TLC (one a race condition)**, 17 in Apalache and 4 SANY parsing bugs. KedgeSpec's headline "TLA+/TLC 11,114 states, 0 violations" rests on TLC.

**Revvel hit (2026-12-04):** if kedgespec is ever trialled, pin tag `v0.9.0a2` (or its SHA `b3d184e55c44`), not main. Any revvel use of a TLC "0 violations" result as spec-approved evidence should record the TLC version and re-run single-worker (`-workers 1`) to rule out the race class; a model-checker verdict is evidence, not proof of the checker. No second pipeline.

**Honesty (2026-12-04):** CAN-PARTIAL. Verified 2026-12-04 (America/Denver): kedgespec tags and releases API (v0.9.0a2 body read), commits API (head), PyPI JSON 404; arXiv abs + HTML v1 for 2612.06013 (200; abstract and reference list read); `tlaplus/model-checker-hardening` repo API (Apache-2.0, pushed 2026-12-04 01:41 MST). FuzzTLA not cloned or run; which TLC versions carry the defects was not checked (**unverified**).
