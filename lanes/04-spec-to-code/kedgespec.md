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
    "https://github.com/openkedge/kedgespec"
  ],
  "license": "Apache-2.0 (GitHub API + pyproject); version 0.9.0a2 in pyproject; no tags; not on PyPI (404); repo created 2026-11-29",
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
