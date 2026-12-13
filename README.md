# Specter CRS

**Specter CRS** is an autonomous Cyber Reasoning System for discovering, verifying, and patching software vulnerabilities in C, C++, and Java projects.

It combines multi-agent LLM workflows with static analysis, fuzzing harnesses, Rust-accelerated coverage parsers, and automated patch verification, alongside a web UI for inspecting agent runs.

> **Cost note:** Running full multi-agent CRS tasks against frontier LLMs can consume significant API credits quickly. Use a smaller model configuration from [configs/](configs/) (such as `models-weak.toml` or `models-very-weak.toml`) when testing locally.

## How It Works

- **Task Server (`crs/task_server/`)** exposes an HTTP API (default port `1324`) to accept target repositories, delta diffs, and SARIF broadcasts.
- **Agents & Analysis (`crs/agents/`, `crs/analysis/`, `crs/modules/`)** explore target codebases, generate proof-of-vulnerability (PoV) inputs, synthesize candidate patches, and validate fixes inside isolated Docker project environments.
- **Native Rust Tooling (`src/`, `utils/jacoco_parser/`, `utils/lcov_parser/`)** accelerates coverage parsing (JaCoCo / LCOV) and heavy analysis paths exposed to Python via PyO3/maturin.
- **Agent Log Viewer (`agent-log-viewer/`)** is a React interface for browsing run logs, agent call trees, tool invocations, timing breakdowns, and per-message token costs.

## Configuration

API keys can be provided either via environment variables or token files under `tokens_etc/`:

- `ANTHROPIC_API_KEY` (or `tokens_etc/anthropic.token`)
- `OPENAI_API_KEY` (or `tokens_etc/openai.token`)
- `GEMINI_API_KEY`
- `GOOGLE_APPLICATION_CREDENTIALS` (or `tokens_etc/application_default_credentials.json`)
- `AZURE_API_KEY` / `AZURE_API_BASE` (or `tokens_etc/azure.token` / `tokens_etc/azure.api`)

Common runtime settings:

- `MODEL_MAP`: path to a model mapping TOML file in [configs/](configs/) (for example, `configs/models-anthropic.toml`)
- `MODEL`: fallback model for agents not specified in `MODEL_MAP`
- `CRS_PORT`: HTTP port for the CRS API (default: `1324`)
- `LOGS_DIR`: output directory for run logs (default: `./logs`)
- `CACHE_DIR`: directory for cached project artifacts (default: `/tmp`)
- `SERIALIZE_AGENTS`: set to `1` to save serialized agent snapshots in logs for debugging

## Running with Docker Compose

Build the image locally:

```bash
docker build -t specter-crs .
```

Start the CRS service:

```bash
docker compose --profile main up --exit-code-from crs-main
```

Send a sample task once the server is listening on `http://localhost:1324`:

```bash
curl -s -X POST "http://localhost:1324/v1/task/" \
  -H "Content-Type: application/json" \
  -d@tests/app/tasks/nginx-asc/full.json
```

If you do not have a competition API server running on `CAPI_URL`, submission ping errors in the logs can be ignored during local testing.

To clean up persistent volumes after code changes:

```bash
docker compose down -v
```

## Tests and Evaluations

Run the test suite or evaluation harness via Docker Compose profiles:

```bash
docker compose --profile test up --exit-code-from crs-testing
docker compose --profile eval up --exit-code-from crs-eval
```

Evaluation outputs are written to `./eval-logs`.

## Agent Log Viewer

To inspect run logs in `./logs` locally:

```bash
cd agent-log-viewer
npm install
npm run dev
```

## Repository Layout

```text
.
├── crs/               Core Python CRS packages (agents, analysis, modules, task server)
├── src/               Rust extension module (crs_rust)
├── utils/             Standalone Rust JaCoCo and LCOV coverage parsers
├── configs/           Model routing profiles
├── projects/          OSS-Fuzz-style challenge project definitions
├── agent-log-viewer/  React UI for inspecting agent traces and costs
├── tests/             Unit, integration, and sample task payloads
├── infra/             Terraform and evaluation dashboard scripts
└── docs/              Architecture and project format notes
```

For architecture details, see [docs/crs-architecture.md](docs/crs-architecture.md).
