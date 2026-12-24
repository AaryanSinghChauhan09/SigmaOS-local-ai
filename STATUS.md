# SigmaOS-local-ai — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-local-ai` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** SigmaOS local-AI engine for running LLMs locally
- **Working State:** **Implemented & Tested**
- **Component Metadata:** Name `local-ai` · Version `0.1.0` · Kind `component` · Category `sigmaos`
- **Declared Maturity:** `Unspecified` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** No
- **Test Evidence:** 1 dedicated test file(s) under tests/
- **Next Milestone:** Tracked under `## What's next` below
- **Primary Language & Build:** `Shell / Config` (no build manifest)
- **Codebase Footprint:** 3 source file(s), 6817 non-empty LOC, 1 dedicated test file(s), Unit/Inline Tests: Yes
- **CI Workflows:** `images.yml`, `validate.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-local-ai.git` · Last Commit: `414e41f (2026-12-07) ci: lowercase ghcr.io image namespace — Docker requires lowercase repo names` · Dirty Paths: 2

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** sigmaos-local-ai
- **Consolidation / Suite Status:** Standalone (not part of a consolidated suite in `CONSOLIDATION.toml`)
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Registered
- **GitHub Wiki Staging (`wiki/`):** Present & Clean
- **Reverse Dependents (0):** None
- **Declared Dependencies (0, 0 unresolved):**
- None declared (`depends_on = []`).

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Run `bash -n` on every shell script and enforce `set -euo pipefail`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (AI, Machine Learning, Data Science & Agents)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** Polars & Apache Arrow (zero-copy DataFrame pipelines); llama.cpp & vLLM (quantized local inference & KV-cache budgets); Jupyter & LangGraph (reproducible notebooks & stateful agents).

- Enforce deterministic seeds, explicit tensor/schema validation, and bounded memory/VRAM budgets.
- Sandbox any agent-invoked code or tool execution with strict filesystem and network boundaries.
- Support streaming execution and resumable checkpoints for long-running pipelines.
- Verify numerical stability, empty/NaN edge cases, and tool-failure handling in unit tests.

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Maintain `cargo test` / CI green status and keep `COMPONENT.toml` & `wiki/` synced with fleet changes.

### 4.2 Architecture & Feature Roadmap (AI, Machine Learning, Data Science & Agents)

1. Implement streaming inference/DataFrame iterators with explicit memory/VRAM budgets and resumable checkpoints (Polars/llama.cpp pattern).
2. Sandbox agent tool execution with capability-restricted filesystem/network boundaries.
3. Add deterministic numerical stability, NaN/empty-input, and tool-failure regression tests.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Implemented`
- **Test evidence:** GitHub Actions CI workflow present (.github/workflows)
- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
