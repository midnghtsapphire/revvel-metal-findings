# mcpfs

```json
{
  "id": "mcpfs",
  "name": "openai/mcpfs: MCP servers mounted as a read-only filesystem (FUSE, or virtio-fs into a VM guest)",
  "lane": "03-agent-runtimes",
  "status": "watching",
  "urls": [
    "https://github.com/openai/mcpfs"
  ],
  "license": "Apache-2.0 (GitHub API); no tags or releases; repo created 2026-12-01; README: developer demo, not production ready",
  "metal": 4,
  "determinism": 2,
  "revvel_hit": "Sandbox shape for the coder: give a VM-guest coder its MCP tools and resources as a read-only virtio-fs mount (tools appear as shell commands, resources as files), so tool access crosses one narrow host->guest boundary instead of network creds inside the sandbox. Demo-grade; pattern only.",
  "honesty": "CAN-PARTIAL",
  "acquired": "2026-12-03"
}
```

**mcpfs** (OpenAI, Rust; repo created 2026-12-01 15:52 MST). Exposes one or more MCP servers as a **read-only filesystem**: mount locally with Linux FUSE (`mcpfs-fusefs`) or serve to a Linux guest over **vhost-user virtio-fs** (`mcpfs-virtiofs`, with a guest helper `mcpfs`). Resource and skill files open with normal Unix tools; each tool appears as an executable taking named options or JSON input. Supports Streamable HTTP (incl. request-scoped SSE) and local stdio servers; bearer token via `MCPFS_BEARER_TOKEN` in the mounting process. The README says plainly: **developer demo, not production ready; only use with MCP servers you trust**; mounting processes the catalog immediately and a slow server delays the whole mount. Build is `cargo build --workspace --locked --release`.

**Revvel hit:** For a sandboxed (VM / microVM) coder in wr:code: mount the approved MCP tools read-only into the guest and keep the credential on the host side, so the coder never holds the token and can only reach the tools the mount exposes; the spec-approved allowlist decides what gets mounted. Not for production now (vendor says demo). Pairs with wassette / act (sandbox runtimes) and agentgate (lock the tool surface). No second pipeline.

**Honesty:** CAN-PARTIAL, watching. Verified 2026-12-03 (America/Denver): GitHub repo page 200, repo API (Apache-2.0, created 2026-12-01, pushed 2026-12-01 15:52 MST, 118 stars at check time, no releases) and README read. Found via an HN story (2026-12-03, not opened). Not cloned or built.
