# OpenViking — Codebase Map

Folder-level overview (depth ≤ 2). Repo root: `dashashifrina/OpenViking`.

| Path | Purpose |
|---|---|
| `openviking/` | Python server + core SDK package |
| `openviking/server/` | FastAPI app, routers (filesystem, content, resources, sessions, search, admin, skills, snapshot, webdav, …), auth, API keys |
| `openviking/core/` | Core data models and directory abstractions |
| `openviking/storage/` | Storage layer: viking_fs, vectordb engine bindings, queuefs, transactions |
| `openviking/retrieve/` | Retrieval system (directory-recursive semantic search) |
| `openviking/ingest/` | Ingestion pipeline |
| `openviking/parse/` | Resource parsers and detectors (web crawler, docs, code) |
| `openviking/models/` | Embedding and VLM backends (Volcengine, OpenAI, Ollama, …) |
| `openviking/session/` | Session management and compression |
| `openviking/resource/` | Resource processing and watch management |
| `openviking/connector/` | Data connectors |
| `openviking/integrations/` | Agent integrations |
| `openviking/pyagfs/` | AGFS Python SDK (loads vendored ragfs native lib) |
| `openviking_cli/` | Server bootstrap, CLI wrappers, setup wizard, config utils |
| `crates/` | Rust workspace |
| `crates/ov_cli/` | Rust `ov` CLI client |
| `crates/ragfs/` | Rust AGFS/RAGFS implementation |
| `crates/ragfs-python/` | maturin Python binding for ragfs |
| `crates/ragfs-cache-*` | Cache backends: redis, mooncake, yuanrong (+sys FFI) |
| `src/` | C++ extension sources (abi3 vectordb engine, CMake) |
| `third_party/` | Native third-party dependencies (e.g. agfs) |
| `web-studio/` | Studio web frontend (Vite SPA), served at `/studio` |
| `bot/` | VikingBot agent framework (Python + Node bridge/skills) |
| `sdk/` | Client SDKs: Go, Python, TypeScript |
| `benchmark/` | Benchmark suites (LoCoMo, tau2, RAG, retrieval, vectordb perf) |
| `tests/` | Python + integration test suites (pytest); `tests/api_test/` runs against a live server |
| `examples/` | Usage and integration examples |
| `docs/` | VitePress docs (en/zh/ja) + design docs |
| `agent-plugins/` | Agent plugin package (MCP servers + skills) |
| `integrations/` | External integrations |
| `deploy/` | Deployment assets (Helm) |
| `docker/` | Docker build support files + entrypoint |
| `npm/` | npm CLI package wrapper |
| `scripts/` | Development and maintenance scripts |
| `build_support/` | Build helpers (versioning, x86 profiles) |
| `.github/` | CI workflows (build, test lite/full, api_test, docs, releases) |
| `.agents/`, `.claude-plugin/` | Agent plugin metadata |
| Root files | `pyproject.toml` + `setup.py` (Python build), `Cargo.toml` (Rust workspace), `Makefile` (build targets), `docker-compose.yml`, `Dockerfile`, `Caddyfile`, `uv.lock` |
