# OpenViking — Agent Guidance

Repo: `dashashifrina/OpenViking` (fork of `volcengine/OpenViking`) — an open-source context
database for AI agents. Memories, resources, and skills live on one virtual filesystem under
`viking://` URIs; content is processed into L0/L1/L2 tiers and retrieved via directory-aware
search. AGPL-3.0 licensed.

## Stack

| Layer | Technology | Notes |
|---|---|---|
| Server + core | Python 3.10+ (FastAPI, uvicorn, pydantic, litellm) | package `openviking`; entry `openviking-server` → `openviking_cli.server_bootstrap` |
| CLI client | Rust (`crates/ov_cli`) | `ov` binary, installed to `openviking/bin/ov` |
| Filesystem core | Rust (`crates/ragfs*`) built with maturin | `ragfs_python.abi3.so` → `openviking/lib/` |
| Vector engine | C++17 + CMake ≥3.15 (GCC 9+/Clang 11+) | abi3 modules (sse3/avx2/avx512) in `openviking/storage/vectordb/engine/` |
| Web UI | `web-studio/` — Vite SPA (Node 20, npm) | built bundle served at `/studio` |
| Bot framework | `bot/` — VikingBot (Python + Node .mjs) | optional extra `bot` |
| SDKs | `sdk/` — Go, Python, TypeScript | |
| Docs | `docs/` — VitePress (en/zh/ja) | |
| Package manager | uv (`uv.lock`); pip fallback | Python ≥3.10, Rust ≥1.91.1 required for source builds |

## Commands

All commands run from repo root. Toolchain prerequisites: Python 3.10+, Rust 1.91.1+
(rustup), CMake 3.15+, g++ 9+ (C++17), Node 20+, uv.

```bash
# 1. Python dependencies (test extra = pytest & friends)
uv sync --frozen --extra test
uv pip install setuptools setuptools_scm cmake wheel maturin

# 2. Native build: C++ engine + ragfs binding (skip ov CLI, stub it like CI does)
export OV_SKIP_OV_BUILD=1 SETUPTOOLS_SCM_PRETEND_VERSION_FOR_OPENVIKING=0.3.22.dev0
mkdir -p openviking/bin && touch openviking/bin/ov && chmod +x openviking/bin/ov
uv run python setup.py build_ext --inplace

# 3. (Optional) real Rust CLI instead of the stub
cargo build --release -p ov_cli && cp target/release/ov openviking/bin/ov

# 4. Server config: ~/.openviking/ov.conf (JSON). Minimal dummy-key mode works for
#    server + filesystem CRUD; semantic processing needs real provider keys
#    (Volcengine / OpenAI / Kimi / GLM / Ollama). Or run: uv run openviking-server init
#    then: uv run openviking-server doctor

# 5. Start server (default port 1933)
ROOT_API_KEY=test-root-api-key SERVER_PORT=1933 uv run python -m openviking.server.bootstrap

# 6. Health check
curl http://127.0.0.1:1933/health   # {"status":"ok","healthy":true,...}

# 7. CLI (after step 3): configure once, then use
uv run ov language en
cat <user-key> | uv run ov config add custom --name local-dev --url http://127.0.0.1:1933 --api-key-stdin --account <acct> --user <user> --activate
uv run ov status && uv run ov ls viking://user/<user>/resources/

# Tests / lint (CI lite selection)
uv run pytest -q -o addopts='' tests/vectordb/ tests/test_config_loader.py tests/test_server_config_loader.py
uv run ruff check openviking/ openviking_cli/
```

Docker alternative (prebuilt image, needs Docker): `docker compose up -d` — server on
1933, Caddy proxy on 1934. Not usable in the current sandbox (no Docker).

## Ports

| Port | Service |
|---|---|
| 1933 | OpenViking HTTP server (API + `/studio` UI + `/openapi.json`) |
| 1934 | Caddy reverse proxy (docker-compose deployments only) |

## Environment variables

| Variable | Purpose |
|---|---|
| `ROOT_API_KEY` | Root API key the server is started with (admin operations) |
| `SERVER_PORT` | Server listen port (default 1933) |
| `OPENVIKING_CONFIG_FILE` | Override path to `ov.conf` (default `~/.openviking/ov.conf`) |
| `OV_SKIP_OV_BUILD=1` | Skip Rust ov CLI build during `setup.py build_ext` |
| `OV_SKIP_RAGFS_BUILD=1` | Skip ragfs-python native build |
| `OV_SKIP_STUDIO_BUILD=1` | Skip web-studio npm build |
| `SETUPTOOLS_SCM_PRETEND_VERSION_FOR_OPENVIKING` | Pin version when repo has no git tags |

## Auth model (api_key mode)

Root API keys (`server.root_api_key` in `ov.conf`) can only call admin APIs. Data APIs
(filesystem/content) need a user key: `POST /api/v1/admin/accounts` with the root key
creates an account + admin user and returns `user_key`; use it as
`Authorization: Bearer <user_key>`.

## Codebase map

See [codebase-map.md](codebase-map.md).

## Local Verification Summary

Validated on 2026-08-21 in sandbox `cmp_18tqf7MI` (snapshot below):

- **Build**: `uv sync --frozen --extra test` OK; C++ engine built (sse3/avx2/avx512 abi3
  modules); `ragfs_python.abi3.so` built via maturin; real `ov` CLI built via
  `cargo build --release -p ov_cli`; web-studio SPA built during install.
- **Server**: `openviking-server` healthy on 127.0.0.1:1933 —
  `{"status":"ok","healthy":true,"version":"0.3.22.dev0","auth_mode":"api_key"}`.
- **Primary flow (HTTP API)**: provision account/user → mkdir → write (create mode) →
  ls → read → rm recursive, all `status:ok` with correct content round-trip.
- **Primary flow (ov CLI)**: `ov mkdir` / `ov write --mode create` / `ov ls` / `ov read` /
  `ov rm --recursive` all succeed against the local server.
- **UI**: `GET /studio` → 200 (built SPA); `GET /openapi.json` → 200.
- **Tests**: `uv run pytest -q -o addopts='' tests/vectordb/
  tests/test_config_loader.py tests/test_server_config_loader.py` — **303 passed** in 68s.
- **Lint**: `ruff check openviking/ openviking_cli/` — 18 pre-existing findings
  (import order / unused vars), all auto-fixable, left untouched.
- **Known limitation**: embedding/VLM providers use dummy keys (CI "minimal configuration"
  mode), so semantic processing (L0/L1 generation, vector indexing, `ov find`) cannot run
  locally without real provider keys or a local Ollama.

## Sandbox snapshot

- Snapshot ID: `cguak5u6khniapfffs0y:default`
- Captured: 2026-08-21T17:54:41Z
- Contains: built dev stack (venv with deps, C++ engine, ragfs binding, ov CLI,
  web-studio bundle), `~/.openviking/ov.conf` (dummy-key minimal config), server verified
  healthy before capture.
