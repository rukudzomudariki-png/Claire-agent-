<p align="center">
  <a href="https://github.com/rukudzomudariki-png/Claire-agent-">
    <img src="assets/branding/claire-banner.svg" alt="Claire" width="440" height="64">
  </a>
</p>
<p align="center">Claire — an open-source AI coding agent.</p>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.de.md">Deutsch</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.it.md">Italiano</a> |
  <a href="README.da.md">Dansk</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.pl.md">Polski</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.bs.md">Bosanski</a> |
  <a href="README.ar.md">العربية</a> |
  <a href="README.no.md">Norsk</a> |
  <a href="README.br.md">Português (Brasil)</a> |
  <a href="README.th.md">ไทย</a> |
  <a href="README.tr.md">Türkçe</a> |
  <a href="README.uk.md">Українська</a> |
  <a href="README.bn.md">বাংলা</a> |
  <a href="README.gr.md">Ελληνικά</a> |
  <a href="README.vi.md">Tiếng Việt</a>
</p>

---

## About

Claire is an open-source AI coding agent. It is built from the OpenCode codebase and is being developed as its own product under the name Claire.

Claire is not OpenCode, and it is not Hermes Agent. OpenCode remains the upstream technical foundation; Claire is the product identity being developed on top of it.

## Project status and technical foundation

- **Product:** Claire — open-source AI coding agent
- **Technical foundation:** OpenCode codebase
- **Repository:** https://github.com/rukudzomudariki-png/Claire-agent-
- **License:** MIT

Claire is in active development. Development currently takes place from source; Claire does not yet have independent distribution infrastructure (no published package, release channel, or download site).

## Capabilities

Claire provides the following capabilities, as implemented in the codebase:

- AI-powered chat coding agent (command-line and web interfaces)
- Built-in agents: `build` (full-access development) and `plan` (read-only analysis), plus a `general` subagent
- Desktop application (Electron)
- Web application (Solid)
- Console application (SolidStart)
- Stats site
- Slack bot integration
- GitHub Action integration
- Visual Studio Code extension
- Extensible plugin system (Effect and Promise APIs)
- Support for multiple LLM providers (OpenAI, Anthropic, Gemini, Amazon Bedrock, Azure OpenAI, and OpenAI-compatible endpoints)
- Client SDKs (`@opencode-ai/client`, `@opencode-ai/sdk-next`) and LLM core (`@opencode-ai/llm`)

## Architecture at a high level

Claire is organized into workspace-scoped packages:

- `packages/opencode` — V1 implementation (session, LLM, control plane)
- `packages/core`, `packages/cli`, `packages/tui` — V2 implementation (Effect-based)
- `packages/app` — web application
- `packages/console/app` — console application
- `packages/desktop` — Electron desktop application
- `packages/stats` — stats site
- `packages/slack` — Slack bot integration
- `packages/llm` — LLM core
- `packages/client`, `packages/sdk-next` — client SDKs
- `packages/plugin` — plugin system

Sessions, model resolution, tool registry, permissions, and filesystem locations are scoped to a running session. The V2 architecture keeps durable prompt admission separate from model execution.

## Installation

Claire has no published package or download site. Develop from source:

```bash
git clone https://github.com/rukudzomudariki-png/Claire-agent-.git
cd Claire-agent-
bun install
bun run dev
```

The `dev` script runs the CLI from `packages/cli`. Other dev entrypoints:

- `bun run dev:desktop` — desktop application
- `bun run dev:web` — web application
- `bun run dev:console` — console application

## Build and test

Build and test instructions are per-package. Run from the package directory:

```bash
# Typecheck (from the repository root)
bun run typecheck

# Lint
bun run lint

# Build the web application
bun --cwd packages/app run build

# Build and package the desktop application
bun --cwd packages/desktop run build
bun --cwd packages/desktop run package
```

Tests must be run from individual package directories, not the repository root:

```bash
bun --cwd packages/app run test
```

## Desktop application

Claire includes an Electron desktop application (`packages/desktop`). It is developed and distributed from source in this stage; there is no standalone download yet.

## Documentation

Documentation that exists in this repository:

- [Contributing](./CONTRIBUTING.md)
- [Security](./SECURITY.md)

There is no separate published documentation site for Claire yet. Package-level details live in each package's `README.md` and `AGENTS.md` files.

## Contributing

If you're interested in contributing to Claire, please read [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting a pull request.

## Upstream attribution and license

Claire is built from the OpenCode codebase. It is not written entirely from scratch, and this repository makes no claim to the contrary.

- Copyright notices and the MIT [LICENSE](./LICENSE) remain intact.
- Third-party notices and legally required references to upstream components are preserved.
- Package names, imports, environment variables, APIs, and internal configuration keys that reference "opencode" are retained because they are required by the current implementation.

The product identity is Claire; OpenCode is acknowledged as the upstream technical foundation.
