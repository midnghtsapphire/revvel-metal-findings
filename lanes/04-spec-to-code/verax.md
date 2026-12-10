# verax

```json
{
  "id": "verax",
  "name": "Verax (@verax-ai/body)",
  "lane": "04-spec-to-code",
  "status": "active",
  "urls": [
    "https://github.com/verax-ai/verax/releases/tag/v0.11.0",
    "https://github.com/verax-ai/verax/releases/tag/v0.10.0",
    "https://github.com/verax-ai/verax/releases/tag/v0.9.0",
    "https://github.com/verax-ai/verax/releases/tag/v0.8.2",
    "https://github.com/verax-ai/verax",
    "https://www.npmjs.com/package/@verax-ai/body",
    "https://verax-ai.com",
    "https://github.com/verax-ai/verax/releases/tag/v0.5.0",
    "https://github.com/verax-ai/verax/releases/tag/v0.5.1",
    "https://github.com/verax-ai/verax/releases/tag/v0.6.0",
    "https://github.com/verax-ai/verax/releases/tag/v0.6.1",
    "https://github.com/verax-ai/verax/releases/tag/v0.8.0"
  ],
  "license": "Apache-2.0",
  "metal": 3,
  "determinism": 5,
  "revvel_hit": "wr:code / deliver:* -- MCP policy gate + signed COSE decision records + effect reconciliation before tool runs; operator approve for held calls. Pin >= 0.8.0: held calls are bound to the hash of the forwarded arguments (approve/retry/ledger/reconcile compare it; unbound rows refused; spend cap counts what was sent). 0.7.0 signed/hash-chained memory, 0.6.1 / 0.6.0 / 0.5.0 fixes still apply",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-10-02",
  "updated": "2026-12-10"
}
```

**Verax** (`@verax-ai/body`) -- MCP “accountable agent body”: every tool call passes a policy gate and leaves a **signed decision record** (COSE_Sign1 Ed25519) before anything runs; effects reconcile against records afterward. Refusals recorded same as approvals; held calls wait for `verax approve` on-machine. `verax verify` reads the ledger offline (signatures + chain). Packages: `@verax-ai/body`, `@verax-ai/proxy`, `@verax-ai/inventory`. Apache-2.0; npm **0.4.1** (~499 weekly downloads); tip `4d17702c7beb2e5d9cd8166dae833d47916acb6f` (pushed 2026-10-02); 0★ repo but active.

**Revvel hit:** optional fail-closed policy shell around tool/MCP side-effects for high-stakes `deliver:*` paths — signed audit beside existing handoff, not a second WR pipeline. Heavier than **agent-gate** (checklist) / **aicontracts** (YAML effects); pair with **homi-gate** for CI shape checks. Requires issuer/JWKS/policy config (no default token).

**Honesty:** CAN-PARTIAL. Verified 2026-10-02 (America/Denver): GitHub Apache-2.0 + npm `@verax-ai/body` 0.4.1 live; STATUS.md is the capability contract — do not claim beyond it. Install boundary is admin-owned copy for real threat model; `verax init --local` is not that boundary. Young (0★).

**Update 2026-10-12:** npm `@verax-ai/body` is now **0.5.1** (published 2026-10-11 20:54 MDT; 0.4.2–0.4.8 and 0.5.0 landed 2026-10-02 → 2026-10-11 MDT). **0.5.0 (npm 2026-10-11 18:35 MDT) is a breaking, stricter-fail-closed release:** a policy with a key the parser does not know (document, rule, `spend`, `limits`) no longer loads; a `message.send` rule must carry `egress: true` and every top-level `egress` host list must be read by a marked rule, otherwise the policy is refused (`policy-rule-egress-unmarked:<id>`, `policy-egress-unused`) — up to 0.4.8 such a rule loaded and its host was **not checked**; a downstream child message over 10 MiB is refused and the child detached. Automatic anchoring and signed start rows shipped in 0.5.0. 0.5.1 is a demo-prompt fix plus threat-model doc correction, no other source change; also published as `@verax-ai/proxy` / `@verax-ai/inventory` 0.5.1, Docker `veraxai/verax:0.5.1`, MCP registry `io.github.verax-ai/verax` 0.5.1. Action: any trial policy written against 0.4.x must be re-validated on 0.5.1 (move comments out of the file, mark egress rules); pin `@verax-ai/body@0.5.1`. Verified 2026-10-12 via npm registry + GitHub release notes; repo still Apache-2.0, not archived.

**Update 2026-10-19:** npm `@verax-ai/body` is now **0.6.1** (npm 2026-10-17 10:19 MDT; GitHub release v0.6.1 10:26 MDT, commit `90f9b066a394`); **0.6.0** landed 2026-10-16 (npm 08:52 MDT, release 09:07 MDT, commit `a7264bdcf565`). Both also published as `@verax-ai/proxy` / `@verax-ai/inventory`, Docker `veraxai/verax`, MCP registry `io.github.verax-ai/verax`. License still Apache-2.0 (npm metadata).

- **0.6.0 security:** `verax verify` printed ledger text raw, so a ref in the unsigned `index.jsonl` could carry terminal escapes or a line break that printed a fake `VERIFIED` line above the real `NOT VERIFIED`; all printed lines now escape those code points (#224). The `verax approve` prompt now also escapes variation selectors, zero-width/combining/unassigned code points, so a held call cannot hide text from the operator (#223). **New:** **pinned tool definitions for downstream children** (`pins: "sha256:<digest>"` + `verax downstream pin`): a child that changes a pinned description or schema stops the body at its next start, and the signed start row names each child's manifest for `verax verify` (#218); an optional passkey **operator door** for approving held calls from another device (off unless `VERAX_OPERATOR_DOOR` is set; loopback listener behind your own TLS; release notes say it has had code reviews but no independent attack round); `verax operator list/remove` with signed removal records (#210, #217, #225). Downstream start refusal now exits 78.
- **0.6.1 security:** `verax reconcile --channel card` and the panel's ledger API read an approved spend's amount/currency/payee from the **unsigned** `approvals.jsonl` queue; a row edited after approval was reported as matched. A queue row now lends those fields only when its tool-name+arguments hash equals the `requestHash` on the signed decision; otherwise "unknown" (#229). Approving itself was not affected (it already checked the queue row against the signed request). Bad `VERAX_POLICY_FILE` paths now exit 78 with one line.

**Revvel hit (2026-10-19):** the 0.6.0 downstream pin is the same idea as **agentgate**'s lock and **mcp-hangar**'s digest pin, but enforced at start and recorded in the signed ledger. The 0.6.1 fix is the general lesson for any deliver:* receipt: only read approved values from the signed record, never from the mutable queue next to it. Pin `@verax-ai/body@0.6.1` for any trial.

**Honesty (2026-10-19):** CAN-PARTIAL. Verified 2026-10-19 (America/Denver) via npm registry JSON (versions + times), GitHub releases API bodies for v0.6.0 and v0.6.1, release pages 200. Not run.

**Update 2026-10-23:** npm `@verax-ai/body` **0.7.0** (npm 2026-10-23 07:19 MDT; GitHub release v0.7.0 07:25 MDT). **Security:** in 0.6.1 `memory.get` served `tenants/<tenant>/memory/<id>.json` exactly as stored and nothing checked the bytes, so an attacker who could write the state directory (no key needed) could edit, forge, roll back or swap memory records and the signed get-record agreed with the edited file (#234). Now each memory revision is an immutable file and every commit is a signed, hash-chained line in `memory-commits.jsonl`; a damaged chain fails closed, and `memory.get` refuses with `memory-integrity-mismatch` / `-missing` / `-unattested` / `-history-unavailable` (no body returned). A signed memory head goes to the keys dir or `VERAX_MEMORY_HEAD_DIR`; a whole-state-dir rollback is only caught if keys or head live outside the state dir (`verax doctor` warns). **Added:** on an integrity failure the body halts new gateway tool calls and can send a signed alarm to `VERAX_ALARM_WEBHOOK_URL` (#238); release notes admit someone with state-dir write can delete the halt switch and alarm outbox. `npm run sbom` writes a CycloneDX SBOM.

**Revvel action:** pin **>= 0.7.0** for any trial that uses verax memory; keep the keys directory (or `VERAX_MEMORY_HEAD_DIR`) outside the state directory. Policy-only trials are unaffected, but there's no reason to start below 0.7.0. Verified 2026-10-23 via npm registry and GitHub release notes; repo still Apache-2.0.

**Update 2026-10-30 -- 0.8.0 (security):** GitHub release 2026-10-29 12:20 MDT; npm `@verax-ai/body` 0.8.0 12:15 MDT. **#251:** a held call is now bound to the hash of the arguments that will actually be forwarded; approve, retry, the ledger API and reconcile all compare against that hash. `verax approve` refuses an unbound row (`approve-row-unbound`), the operator door refuses it (`row-unbound`), and the spend cap counts the amount actually sent. Before this, what the operator approved and what ran could differ. Also: data/result classes and media handling (#247, #249; masker `@conarium-ai/mask` pinned 0.3.5; images and audio reach the agent as blocks) and dependency advisories cleared (body-parser 2.4.0, fast-uri 3.1.9, zod 4.6.7; #243).

**Revvel action:** pin **>= 0.8.0** (==0.8.0) for any trial that uses held calls / operator approval; this is the same approved-call = dispatched-call rule the **agent-evidence-vectors** approval-binding corpus tests. The 0.7.0 advice (keys outside the state dir) still applies. Verified 2026-10-30 (America/Denver) via GitHub releases API body, release and PR #251 pages 200, npm registry JSON (0.8.0 time); repo still Apache-2.0.

**Update 2026-11-05 -- 0.8.2 (fixes, script-visible):** GitHub release 2026-11-04 14:16 MST; npm `@verax-ai/body` 0.8.2. `verax halt` / `resume` on a wrong path used to print `halted`, exit 0 and leave the body allowing calls; they now exit 1 with `not-a-state-dir` and create nothing (same fix for `verax watch --on-silence halt`, which now reports `halt-failed`, exit 3). `verax witness --help` used to start a real witness and write a private key and token into a `--help` directory; help flags now print help and exit 0. `verax verify` no longer ends with a bare `VERIFIED` unless keys, tail checkpoint and anchored rollback are all covered; a default install ends `VERIFIED (internal consistency only)`. Summary separators changed from the middle dot to `|`; `--json` unchanged.

**Revvel action (2026-11-05):** pin **==0.8.2** for any trial. Any script checking verify output must read `--json` or the exit code, not an exact `VERIFIED` last line. If `verax witness --help` was ever run on <=0.8.1, stop that process and delete the `--help` directory (it holds a key). 0.8.0 / 0.7.0 advice still applies.

**Honesty (2026-11-05):** CAN-PARTIAL. Verified 2026-11-05 (America/Denver): GitHub releases API body v0.8.2; `npm view @verax-ai/body version` = 0.8.2. Not run.

**Update 2026-11-26 -- 0.9.0** (GitHub release 2026-11-20 11:33 MST; npm `@verax-ai/body` 0.9.0, 11:30 MST; repo still Apache-2.0). Adds an offline period report (`verax report <stateDir> --from --to`, counts only what `verax verify` attested; prints a SHA-256 digest of the report), checkpoint registration as RFC 9943 Signed Statements over SCRAPI, a hosted anchoring client (token from a file only), RS256 agent tokens (RSA < 2048, HS256-with-RSA-key, PS256 and `alg: none` refused), 401 instead of 400 for a non-URL audience, pipe output flush fix, Alpine image. **Before upgrading:** `@cedulon/*` 0.16.0 refuses non-deterministic CBOR at new operator enrolment; a state dir anchored over SCRAPI writes v2 anchor rows that **0.8.2 cannot read** (no downgrade). SECURITY.md now says Business-tier-and-above customers get security patch releases for 12 months per release.

**Revvel action (2026-11-26):** no security fix forces a move; keep **==0.8.2** for trials. ==0.9.0 only if the offline period report is wanted, and then do not use SCRAPI anchoring unless staying on 0.9.x.

**Honesty (2026-11-26):** CAN-PARTIAL. Verified 2026-11-26 (America/Denver): GitHub releases API body v0.9.0, repo API (license, pushed), npm registry JSON. Not run.

**Update 2026-12-01 -- 0.10.0 and 0.11.0** (GitHub releases 2026-11-29 08:25 and 15:58 MST; npm `@verax-ai/body` 0.10.0 2026-11-28 16:07 MST, 0.11.0 2026-11-29 15:57 MST, npm `latest` = 0.11.0; repo still Apache-2.0). Neither release note calls itself a security fix.
- **0.10.0:** canary credentials (`verax canary add` / `plant memory`; a tool call carrying the fake value, raw or encoded, is a signed deny `canary-exfiltration` and by default a halt); **session taint on by default** (after a `reads-untrusted` call, an `egress` call in the same session is held for an operator; unlabelled downstream tools count as both unless `unlabelledDownstream: "neither"` or `toolLabels`); `verax policy rehearse --policy <file>` re-evaluates recorded decisions under a proposed policy, writes nothing (exit 0 no change, 1 change, 2 error); an HTTP downstream with no credential is refused (`downstream-http-credential-required` / `-undecided`) unless marked `"unauthenticated": "acknowledged"`. A policy that does not mention the new keys keeps its hash.
- **0.11.0:** **model pin** (`verax model pin` hashes the weights file, writes a content-addressed manifest; a changed or missing file refuses that brain and writes a signed `verax.model-incident.v1`); **tool description scan** on `downstream pin` / attach (fixed rules: phrases addressing the model, other tools' names, `.ssh`, `.env`, `id_rsa`, credentials, URLs, e-mails, >2048 bytes; default `record`, `"toolDescriptionFindings": "refuse"` blocks start); install hardening (elevated commands also refuse `LD_PRELOAD`, `LD_LIBRARY_PATH`, `DYLD_*`, `OPENSSL_*`, etc.; Linux install chowns the code tree to root; Windows checks parent `node_modules`). **Before upgrading:** installed services need `uninstall --keep-state` + `install --force` and get a new agent token; `agents[].model` on the roster is now read and a malformed one invalidates the roster; a new downstream pin of the same child has a different digest.

**Revvel action (2026-12-01):** still no security fix forcing a move; keep **==0.8.2** for trials. If a fresh trial is started, start at **==0.11.0** (not 0.9.x/0.10.0): `policy rehearse` is the deterministic "would this policy change any past decision" check the deliver:* gate wants before a policy edit, and the tool-description scan + model pin cover the MCP tool-lock and model-SHA rules already in hits/. Expect session taint to hold read-then-send flows; label tools explicitly. Do not move an existing 0.8.2 state dir without reading the 0.9.0 SCRAPI no-downgrade note.

**Honesty (2026-12-01):** CAN-PARTIAL. Verified 2026-12-01 (America/Denver): GitHub releases API bodies v0.10.0 and v0.11.0, release pages 200, repo API license, npm registry JSON (dist-tags, times). Not run.


**Update 2026-12-10 -- 0.12.0 / 0.13.0 / 0.13.1 (security).** **0.13.0** (2026-12-09) fixes three faults: an approved call could **run twice** under overlapping retries (GHSA-h9pw-wqcj-j3c3), an approved call could run again after a ledger index rebuild, and an approved spend could drop out of the daily cap; it also adds an amount condition to rules and a `policy-changed` refusal for a pending approval made under a different policy hash. **0.13.1** (same day) repairs a ledger index that 0.12.0 or earlier rebuilt and cuts a torn last index line after a crash. **0.12.0** (2026-12-06) adds `verax crypto` and moves cross-spawn past GHSA-ghv9-86vm-4v8m (critical) and ws past GHSA-37g9-w4hg-h9qr (dev only).

**Revvel action (2026-12-10):** the double-run fix hits exactly the "one approval, one effect" property a deliver:* gate depends on. **New pin: ==0.13.1** for any trial (was ==0.8.2 / start-at 0.11.0). Read the 0.9.0 SCRAPI no-downgrade note before moving an old state dir.

**Honesty (2026-12-10):** CAN-PARTIAL. Verified 2026-12-10 (America/Denver): GitHub releases API bodies v0.12.0, v0.13.0, v0.13.1 (opening + keyword lines); npm registry `@verax-ai/body` latest 0.13.1. Advisory pages not opened. Not run.
