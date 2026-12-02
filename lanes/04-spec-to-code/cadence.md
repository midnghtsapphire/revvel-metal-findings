# cadence

```json
{
  "id": "cadence",
  "name": "Cadence",
  "lane": "04-spec-to-code",
  "status": "active",
  "urls": [
    "https://github.com/thomas-powers-jr/cadence/releases/tag/v1.76.0",
    "https://github.com/thomas-powers-jr/cadence/releases/tag/v1.75.0",
    "https://github.com/thomas-powers-jr/cadence/releases/tag/v1.74.0",
    "https://github.com/thomas-powers-jr/cadence/releases/tag/v1.73.0",
    "https://github.com/thomas-powers-jr/cadence",
    "https://www.npmjs.com/package/@thomas-powers-jr/cadence-core",
    "https://github.com/thomas-powers-jr/cadence/releases/tag/v1.69.1",
    "https://github.com/thomas-powers-jr/cadence/releases/tag/v1.70.0",
    "https://github.com/thomas-powers-jr/cadence/releases/tag/v1.72.0"
  ],
  "license": "MIT",
  "metal": 1,
  "determinism": 3,
  "revvel_hit": "deliver:* — Node/TS settle gate: declared acceptance criteria are re-derived from real evidence (task state, test results, diffs) and `cadence settle run --auto` exits 1 instead of accepting the agent's self-report of done; same engine over CLI, Claude Code/Codex hooks, and `cadence mcp serve`",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-10-06",
  "updated": "2026-12-02"
}
```

**Cadence** -- verification layer for AI-assisted development. A DRAFT→BUILD→SETTLE loop: work starts with declared acceptance criteria, moves through explicit tasks, and cannot settle until configured quality gates re-check the repo state. The README demo shows an agent gutting a failing assertion to turn CI green; the settle gate still refuses, naming the AC and the dodge, exit 1. One core engine behind three surfaces: the `cadence` CLI, host adapters (Claude Code reference adapter with edit-time boundary gates; Codex), and a stdio MCP server (`cadence mcp serve`, imperative loop only). Gate profiles (`auto` / `standard` / `strict`) control whether `draft approve` needs an interactive human; non-TTY contexts refuse unless explicitly overridden. TypeScript, Node ≥ 22, pnpm/turbo monorepo; MIT; npm **@thomas-powers-jr/cadence-core 1.69.0** (published 2026-10-04); repo tip `0b1c8335a1246ca3cf7614ccd6f0f3615d8db41b` (2026-10-04); ~2★, 19 open issues.

**Revvel hit:** first Node-native entry in this lane, so it sits on the same runtime as the revvel-standards coder path. Use it at the `deliver:*` end: map WR acceptance criteria into Cadence's declared ACs and make `settle run --auto` a required check beside existing CI, so a coder that marks work done without evidence stays red. It is the same existing pipeline with one more check, not a second pipeline. Keep **linebreak-gate** / **spec-guard** as the `spec-approved` human gate; Cadence covers "is done actually done".

**Honesty:** CAN-PARTIAL. Verified 2026-10-06 (America/Denver): GitHub live, MIT LICENSE, npm 1.69.0 live (first publish 2026-08-02). The out-of-box `mock` verifier is deterministic but, per the README, only checks that each AC links to a test, which is not real verification. Real semantic verification goes through an AI verifier (Anthropic, local model, or host CLI), which is non-deterministic, so only the deterministic gates (build/test must pass, task state, diff evidence) should be allowed to block. Very young project with heavy release churn (v1.69 in two months); pin the version.

**Update 2026-10-12:** npm `@thomas-powers-jr/cadence-core` is now **1.70.0** (published 2026-10-10 16:49 MDT). **Pin floor 1.69.1** (release 2026-10-08 18:48 MDT): security patch moving cadence-core's production `@modelcontextprotocol/sdk` dependency from `^1.29.0` to `^1.31.0` for **GHSA-6qxp-vccf-f47h** (high, OAuth client token leak in SDK `>=1.12.0 <1.31.0`; cadence only uses stdio, but the vulnerable client shipped in every install) and pinning the lockfile past `GHSA-jqcg-44mw-7w3h` (critical, `proxy-addr` IP spoofing via the SDK's express). An existing consumer lockfile keeps the old `proxy-addr`, so refresh it, not just the cadence version. 1.70.0 adds read-only `cadence assurance report` (rolls `.cadence/phases/**/*-SUMMARY.json` into ungradable / gradable-ungraded / graded counts, per-gate ran/skipped/not-recorded, bypass counts; `--json` with `schemaVersion`) — usable as a deliver:* evidence artifact. Repo tip `998356d4fff75e4f6ca92d02a8d959c98af63a1c` (2026-10-10); MIT, not archived. Verified 2026-10-12 via npm registry + GitHub releases.

**Update 2026-10-23:** npm `@thomas-powers-jr/cadence-core` **1.71.0** (2026-10-22 09:23 MDT; 1.70.0 on 2026-10-10). 1.70.0 added read-only `cadence assurance report`, which rolls every settled slice's `SUMMARY.json` into one view of how strongly it was verified (un-gradable, gradable-but-ungraded, graded, refused, unreadable). 1.71.0: when `--allow-code-review-failure`, `--allow-security-audit-failure` or `--force` waves through code-review HIGH or security-audit CRITICAL findings, `SUMMARY.json.gateBypasses` now records an `error` entry per gate, so the slice can never grade `strong`; before, such a bypass left no trace and could grade `strong`. For revvel: if cadence is trialled on deliver:*, treat any `gateBypasses` entry as "not done". Floor stays >= 1.69.1. Verified 2026-10-23 via npm registry and GitHub release notes.

**Update 2026-10-30:** **v1.72.0** (GitHub release 2026-10-29 12:04 MDT; npm 12:09 MDT). Settle now records a checkpoint Stop-gate **force-release** as a `gateBypass`, so the slice's assurance is capped at `mixed` (#581); `handoff` no longer deletes **git-tracked** SESSION docs (#579, a data-loss fix); `doctor` / `onboard` no longer report a missing host-cli verifier as ready (#583). For revvel: same rule as 1.71.0 (any `gateBypasses` entry = not done), now also for forced Stop-gate releases. **Floor raised to >= 1.72.0** if trialled (handoff data-loss fix). Verified 2026-10-30 (America/Denver) via GitHub releases API body and npm registry JSON.

**Update 2026-11-02:** **v1.73.0** (GitHub release 2026-10-30 11:25 MDT; npm 11:26 MDT). The draft-read gate now checks `draftReadHash` -- SHA-256 of the DRAFT text with BOM stripped and line endings normalized -- instead of only the file mtime, so an edited draft must be re-read before approval (#590); new `cadence state save|load|list` snapshots, with `load` treating a snapshot as untrusted input (#591); BOM / CRLF parsing fixes (#588). For revvel: the content-hash read check is the same idea as spec-approved binding to the exact spec bytes. Floor stays **>= 1.72.0**; 1.73.0 is fine to take. Verified 2026-11-02 (America/Denver) via GitHub releases API body, release page 200 and npm registry JSON.

**Update 2026-12-02:** three releases since 1.73.0 that earlier scrapes missed. **v1.74.0** (GitHub release 2026-11-12 11:25 MST; npm 11:28 MST): new `verification.fallback` config; set to `"refuse"` and a verifier seam that cannot reach its real provider (missing key, unset endpoint, host CLI that will not launch, timeout) fails instead of silently settling on a **mock** verdict; deep-verify / code-review / security-audit become gate refusals (`settle run` exits non-zero) and spec/plan review make `cadence spec approve` / `draft approve` exit 1. Default stays mock-with-notice and `cadence init` does not write the key. Also a Claude Code `PreCompact` hook record (needs `cadence doctor --fix --wire-host`; add `.cadence/local/` to `.gitignore`). **v1.75.0** (2026-11-17 09:48 MST): `--allow-failing-build` / `--force` over a failing `verification.testCommand` now writes an `error` `gateBypasses` entry (grade capped at `mixed`) plus a bounded, control-char-stripped output tail on stderr; before, such a bypass could still grade `strong`. Commands are shown by program only (`pnpm [arguments not shown]`), and the tail never enters SUMMARY or notifier events. **v1.76.0** (2026-11-22 10:15 MST; npm 10:26 MST): host-cli review agents spawned with isolation flags (`codex exec ... --ignore-user-config`, `claude -p ... --setting-sources project --strict-mcp-config`) and recorded on the gate entry (narrow claim: global AGENTS.md / CLAUDE.md and project hooks still reach the reviewer); output-tail redaction closes four credential shapes; new `settle run --dry-run` runs the real gates without settling or spending a convergence attempt.

For revvel: if trialled at deliver:*, set `verification.fallback: "refuse"` so a missing verifier can never pass as done, and keep treating any `gateBypasses` entry as "not done" (now also covers failing-test bypasses). No security advisory in these notes. **Floor stays >= 1.72.0**; a fresh trial should start at **1.76.0**. Verified 2026-12-02 (America/Denver) via GitHub releases API bodies, release pages v1.74.0/v1.75.0/v1.76.0 (200) and npm registry JSON (latest 1.76.0).
