---
name: local-dev
description: How to build and run the OpenViking dev stack in this sandbox — deps, native builds, server, CLI, tests, and known limitations.
---

# Local Dev — OpenViking

Validated 2026-08-21 in sandbox `cmp_18tqf7MI` (snapshot `cguak5u6khniapfffs0y:default`).

## Toolchain prerequisites

- Python 3.10+ (3.13 in sandbox), uv, Rust 1.91.1+ via rustup, CMake 3.15+, g++ 9+
  (C++17), Node 20+ (npm, for web-studio). Docker is NOT available in this sandbox —
  `docker-compose.yml` (prebuilt image path) cannot be used; build from source instead.

## Setup (fresh sandbox)

```bash
# one-time tool installs
curl -LsSf https://astral.sh/uv/install.sh | sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable --profile minimal

# deps
export PATH="$HOME/.local/bin:$HOME/.cargo/bin:$PATH"
uv sync --frozen --extra test
uv pip install setuptools setuptools_scm cmake wheel maturin

# native build (C++ engine + ragfs; stub ov CLI like CI does)
export OV_SKIP_OV_BUILD=1 SETUPTOOLS_SCM_PRETEND_VERSION_FOR_OPENVIKING=0.3.22.dev0
mkdir -p openviking/bin && touch openviking/bin/ov && chmod +x openviking/bin/ov
uv run python setup.py build_ext --inplace
# → openviking/storage/vectordb/engine/_x86_*.abi3.so + openviking/lib/ragfs_python.abi3.so

# real ov CLI (recommended; replaces the stub)
cargo build --release -p ov_cli && cp target/release/ov openviking/bin/ov
```

Note: the fork has no git tags, so `SETUPTOOLS_SCM_PRETEND_VERSION_FOR_OPENVIKING` must be
set or setuptools-scm fails to derive a version. web-studio is built automatically during
`uv sync` (npm); skip with `OV_SKIP_STUDIO_BUILD=1` if Node is unavailable.

## Server config

`~/.openviking/ov.conf` (JSON). Minimal dummy-key mode (mirrors CI `api_test.yml` when no
secrets are present) starts the server and supports all filesystem CRUD; only semantic
processing (embeddings/VLM) fails with 401s:

```json
{
  "server": { "root_api_key": "test-root-api-key" },
  "vlm": {
    "provider": "volcengine", "api_key": "dummy-vlm-api-key",
    "model": "doubao-seed-2-0-mini-260215",
    "api_base": "https://ark.cn-beijing.volces.com/api/v3"
  },
  "embedding": {
    "dense": {
      "provider": "volcengine", "api_key": "dummy-embedding-api-key",
      "model": "doubao-embedding-vision-251215",
      "api_base": "https://ark.cn-beijing.volces.com/api/v3",
      "dimension": 1024, "input": "multimodal"
    }
  }
}
```

For real semantic processing, replace keys with Volcengine/OpenAI/Kimi/GLM credentials or
point at local Ollama (`openviking-server init` wizard handles this).

## Start & verify

```bash
ROOT_API_KEY=test-root-api-key SERVER_PORT=1933 \
  nohup uv run python -m openviking.server.bootstrap > /tmp/openviking-server.log 2>&1 &
curl http://127.0.0.1:1933/health   # expect {"status":"ok","healthy":true,...}
```

Startup logs show expected 401 embedding errors in dummy-key mode (collection schema
abstracts); the server is still healthy.

## API auth (api_key mode)

Root key is admin-only. For data APIs, provision a user key first:

```bash
curl -s -X POST http://127.0.0.1:1933/api/v1/admin/accounts \
  -H 'Authorization: Bearer test-root-api-key' -H 'Content-Type: application/json' \
  -d '{"account_id":"onboarding","admin_user_id":"dev"}'
# → result.user_key; use as: Authorization: Bearer <user_key>
```

## CLI setup

```bash
uv run ov language en   # one-time; CLI refuses commands before this
cat <user_key> | uv run ov config add custom --name local-dev \
  --url http://127.0.0.1:1933 --api-key-stdin --account onboarding --user dev --activate
uv run ov status
```

## Verified flows (2026-08-21)

- HTTP API CRUD: `POST /api/v1/fs/mkdir` → `POST /api/v1/content/write` (mode `create`)
  → `GET /api/v1/fs/ls` → `GET /api/v1/content/read` → `DELETE /api/v1/fs?uri=…&recursive=true`
  — all `status:ok`, content round-trips exactly. (`mode:"replace"` 404s on a missing file —
  use `create` for new files.)
- CLI CRUD: `ov mkdir` / `ov write --mode create --content …` / `ov ls` / `ov read` /
  `ov rm --recursive`.
- `GET /studio` → 200 (built SPA), `GET /openapi.json` → 200.
- Tests: `uv run pytest -q -o addopts='' tests/vectordb/
  tests/test_config_loader.py tests/test_server_config_loader.py` → 303 passed.
- Lint: `uv run ruff check openviking/ openviking_cli/` → 18 pre-existing findings
  (auto-fixable; do not "fix" them in unrelated PRs).

## Known limitations

- No Docker in sandbox → compose/Caddy path (port 1934) untested.
- Dummy provider keys → semantic pipeline (L0/L1 abstracts, vectors, `ov find`,
  `ov add-resource --wait`) cannot complete; queue shows errors. Content CRUD is unaffected.
- `ov status` reports "Connected (Unhealthy)" in dummy-key mode — the unhealthy component
  is the semantic queue, not the server.
