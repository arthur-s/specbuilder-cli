# SpecBuilder CLI (`sb`)

Official standalone CLI for **[SpecBuilder](https://specbuilder.pro)** — Requirements Knowledge Graph & Traceability Platform.

`sb` brings deterministic specification checks, `@spec` inline anchor management, code drift & AST divergence detection, MR Stack Slicing, and CI/CD quality gates into your terminal and pipelines — as a single zero-CGO binary with no LLM calls.

> **Using SpecBuilder with AI agents (Antigravity, Claude Code, Cursor, ChatGPT)?**
> SpecBuilder Cloud exposes a native Streamable HTTP MCP endpoint (`https://specbuilder.pro/mcp`), so you can connect your AI agent directly without installing `sb`. Install `sb` when you want CI/CD gates (`sb lint`, `sb drift`, `sb ci verify-mr`), local `0 ms` git hooks (`sb hooks install`), Brownfield `@spec` onboarding, or a local `stdio` MCP router (`sb mcp`).

---

## Installation

### macOS & Linux

```sh
curl -fsSL https://specbuilder.pro/install.sh | sh
```

Install a specific version or custom directory:

```sh
SB_VERSION=v0.1.0 SB_INSTALL_DIR="$HOME/.local/bin" curl -fsSL https://specbuilder.pro/install.sh | sh
```

### Windows (PowerShell)

```powershell
irm https://specbuilder.pro/install.ps1 | iex
```

### Direct Download (GitHub Releases)

Prebuilt archives for **macOS** (`arm64`, `amd64`), **Linux** (`amd64`, `arm64`), and **Windows** (`amd64`, `arm64`) along with `checksums.txt` (SHA-256) are published on the [Releases](https://github.com/arthur-s/specbuilder-cli/releases) page.

Verify your installation:

```sh
sb version
```

---

## Quick Start

1. Issue a contour-isolated API token in SpecBuilder (**Settings → AI Connection & Tokens**).
2. Authenticate a local profile (stored in `~/.config/specbuilder/credentials.yaml`, outside git):

```sh
sb auth login \
  --profile prod \
  --endpoint https://specbuilder.pro \
  --token sb_live_<YOUR_TOKEN>
```

3. Bind your repository via `.specbuilder.yaml` (safe to commit to git — contains no secrets):

```sh
sb init \
  --profile prod \
  --env live \
  --endpoint https://specbuilder.pro \
  --org <ORG_SLUG> \
  --project <PROJECT_KEY>
```

4. Check connectivity and project status:

```sh
sb status
```

---

## Core Commands

| Command | Description |
| :--- | :--- |
| `sb init` | Create `.specbuilder.yaml` in a repository (and optional `@spec` rules block in `AGENTS.md` via `--agents-md`). |
| `sb auth` | Manage local contour-isolated token profiles (`login`, `status`, `logout`). |
| `sb status` | Verify server contour and show project overview metrics. |
| `sb context` | Fetch a deterministic Role × Screen / focus `coding_brief` context bundle. |
| `sb search` / `sb impact` | Hybrid RU/EN FTS + `pg_trgm` + `pgvector` search and bounded blast-radius impact analysis. |
| `sb lint` | Run deterministic graph linter (exits `1` on errors — ready for CI). |
| `sb drift` | Verify that specification `code_refs` and `automation_ref` exist on disk (exits `1` on drift). |
| `sb anchors` / `sb scan` | Scan, sync, verify `@spec` inline anchors, compute CI test impact, and onboard Brownfield repos (`inventory`, `inject`, `blame-ignore`). |
| `sb ci verify-mr` | Deterministic PR/MR gate with Markdown **MR Spec Passport** and JUnit verification. |
| `sb plan-slices` | Slice unimplemented features into 2–6 atomic vertical/layered MRs with PR checklists. |
| `sb hooks` / `sb divergence` | `0 ms` async `post-commit` AST fingerprinter & Reverse Sync hotfix divergence workflow. |
| `sb snapshot` / `sb export` | List/create/diff release snapshots and export Markdown, JSON, or Word (`.docx`). |
| `sb project push` | Safely transfer a project bundle across SpecBuilder instances with `--dry-run`. |
| `sb mcp` | Local `stdio` MCP router proxying to `/mcp` with `.specbuilder.yaml` defaults and local divergence overlay. |
| `sb version` | Print CLI version and build metadata (`--json`). |

---

## Documentation

- **Developer, MCP & CLI Guide (EN):** https://specbuilder.pro/docs/en/guides/developer-mcp
- **Руководство разработчика, MCP и CLI (RU):** https://specbuilder.pro/docs/ru/guides/developer-mcp
- **SpecBuilder Platform:** https://specbuilder.pro
