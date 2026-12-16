# nlip-depsguard

```json
{
  "id": "nlip-depsguard",
  "name": "nlip-depsguard: vetting what AI coding agents install",
  "lane": "03-agent-runtimes",
  "status": "active",
  "urls": [
    "https://arxiv.org/abs/2612.23238",
    "https://github.com/qcri/nlip-depsguard"
  ],
  "license": "code MIT; paper CC BY 4.0",
  "metal": 2,
  "determinism": 5,
  "revvel_hit": "An LLM-free allow/warn/block policy guard asked at the tool boundary before every package install, vetting the whole dependency tree. The wr:code coder installs packages; this is the deterministic gate for that.",
  "honesty": "CAN",
  "acquired": "2026-12-16",
  "updated": "2026-12-16"
}
```

**Vetting What AI Coding Agents Install: Threats, Requirements and a Reference Implementation** -- arXiv **2612.23238** (submitted 2026-12-14). Proposes ECMA-434 item 7.3.4 (Third-Party Component Vetting), seven test assertions, and a two-part control: a guard that decides allow / warn / block by policy **without a language model**, and an adapter at the agent's tool boundary (Claude Code hook, LangChain decorator) that asks the guard before each install. The guard vets the full dependency tree against the registry plus public advisory and malware records. 630 runs (2 models, 21 tasks, 9 lead to a risky install): guard recall **100%** on risky install commands vs Claude Code auto mode 12.5% / 9.1%; 14 false alarms in 252 guarded runs (precision 78.5%).

**Revvel hit:** deliver:* runs where the coder may `pip install` get a pre-install hook that calls a policy guard (fail closed on error/timeout). Same shape as gh-aw-safe-outputs: the agent asks, a deterministic component decides. PyPI only today; npm needs a sibling (the paper's HTML cites AikidoSec/safe-chain and DataDog/supply-chain-firewall -- not opened). Trial: replay the paper's 9 risky tasks on our runner with and without the hook; measure blocked installs and added latency per install.

**Honesty:** CAN. Verified 2026-12-16 (America/Denver): arXiv abs (200) and HTML v1 (200); qcri/nlip-depsguard root listed via the GitHub connector (Dockerfiles, nlip_depsguard/, evaluation/, LICENSE); LICENSE raw = MIT. No GitHub release (latest-release 404).
