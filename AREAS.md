# OpenClaw Subsystem Map

A functional map of the OpenClaw codebase, organized by what the code *does*, not where it lives.
Use this to find your focus when joining the maintainer team, or to identify unclaimed areas that need an owner.

> **How to claim an area**: Announce your focus in `#maintainers` on Discord. Start by reviewing PRs in that area before making changes. See the [New Maintainer Guide](https://github.com/openclaw/maintainers).

---

## Architecture Overview

OpenClaw is a hub-and-spoke system. The **Gateway** is the orchestration center — every message, agent invocation, and user action flows through it. Everything else is either a subsystem the Gateway coordinates, or a foundation layer everything depends on.

```mermaid
---
config:
  flowchart:
    useMaxWidth: false
    wrappingWidth: 500
---
graph TD
    surfaces(["User Surfaces<br/><i>CLI · Web UI · Mobile Apps</i>"])

    surfaces ==>|"RPC / WebSocket"| gw

    gw{{"GATEWAY<br/><i>hub & orchestrator</i>"}}

    gw --> agents["Agents<br/><i>AI runtime & tools</i>"]
    gw --> channels["Channels<br/><i>messaging platforms</i>"]
    gw --> plugins["Plugins<br/><i>extension SDK & registry</i>"]
    gw --> nodes["Nodes<br/><i>companion devices</i>"]

    agents & channels & plugins & nodes -.- cross["Cross-cutting<br/><i>Security · Media · Memory · Automation</i>"]
    cross -.- foundation["Foundation<br/><i>config · infra · types · build</i>"]

    style gw fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style surfaces fill:#6ab04c,stroke:#3d7a2a,color:#fff
    style agents fill:#e17055,stroke:#b04632,color:#fff
    style channels fill:#fdcb6e,stroke:#c9a030,color:#333
    style plugins fill:#a29bfe,stroke:#6c5ce7,color:#fff
    style nodes fill:#00cec9,stroke:#009e9a,color:#fff
    style cross fill:#fff,stroke:#b2bec3,color:#555,stroke-dasharray:5 5
    style foundation fill:#636e72,stroke:#2d3436,color:#fff
```

---

## 1. Gateway

The orchestration hub. Every operation flows through here — message routing, agent dispatch, plugin lifecycle, session management, auth, and RPC method handlers.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Server & Protocol** | WebSocket server, RPC method dispatch, heartbeat, health | `src/gateway/server*.ts`, `src/gateway/protocol/` |
| **Routing & Sessions** | Message routing (channel → agent), session lifecycle, session keys, send policies | `src/routing/`, `src/sessions/`, `src/config/sessions/` |
| **Auth & Access** | Token/password auth, gateway access control | `src/gateway/auth*.ts`, `src/pairing/` |
| **Channel Wiring** | Channel plugin loading, channel lifecycle within gateway | `src/gateway/server-channels.ts`, `src/channels/plugins/` |
| **Daemon** | Background process supervision, restart logic | `src/daemon/` |

| Owner(s) | Coverage |
|----------|----------|
| Josh Avant | Core, server, auth, routing, sessions, daemon |
| Jonathan Taylor | Features, bugs, RPC methods |

---

## 2. Agents

The AI runtime. Agents are spawned by the Gateway, execute tools, run skills, and communicate via the Agent Control Plane (ACP). Agent code does NOT directly touch channels — the Gateway mediates.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Agent Runtime** | Agent spawning, lifecycle, scope/workspace, child process management | `src/agents/agent-scope.ts`, `src/agents/acp-spawn*.ts` |
| **ACP (Agent Control Plane)** | Client/server protocol, persistent bindings, session mapping, delegation | `src/acp/` |
| **Tools** | Tool registry, execution framework, built-in tools | `src/agents/tools/`, `src/agents/bash-tools.exec-*.ts` |
| **Skills** | Skill loader, registration, bundled skill management | `src/agents/skills/`, `skills/` |
| **Sandbox** | Process isolation, filesystem/network sandboxing, Docker sandbox | `src/agents/sandbox/` |
| **Models & Providers** | Model discovery, provider config, auth-profile resolution, provider builders. `src/providers/` is a thin helper layer (token exchange utilities); the bulk of provider orchestration lives in agent code | `src/agents/models-config.providers*.ts`, `src/agents/*-models.ts`, `src/agents/auth-profiles/`, `src/providers/` |
| **Schema** | Agent definition schema, validation | `src/agents/schema/` |

| Owner(s) | Coverage |
|----------|----------|
| Tyler Yust | Spawning, subagents, cron integration |
| Josh Avant | Core runtime, tools, security |
| Vincent Koc | Hooks integration, telemetry |
| Onur Solmaz | Dev workflows, ACP integrations |
| Gustavo Madeira Santana | Multi-agent orchestration |

---

## 3. Channels

Unified abstraction for messaging platforms. All channels implement the `ChannelPlugin` interface with adapters (messaging, streaming, threading, mentions, actions). The Gateway loads channels through a registry — it never imports channel-specific code directly.

Each channel has up to three layers: core implementation (`src/`), extension plugin (`extensions/`), and documentation (`docs/channels/`).

### 3a. Channel Framework

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Registry & Adapters** | Channel plugin interface, adapter types, registration | `src/channels/plugins/`, `src/channels/registry.ts` |
| **Inbound Dispatch (auto-reply)** | Core inbound message pipeline — every message from every channel monitor flows through `dispatchInboundMessage()`. This is NOT optional automation; it is how messages reach agents. Hooks fire as side effects within this pipeline. | `src/auto-reply/` |
| **Onboarding** | Channel setup flows, pairing, configuration wizards | `src/channels/plugins/onboarding/` |
| **Actions** | Platform-specific message actions (react, pin, etc.) | `src/channels/plugins/actions/` |
| **Routing Integration** | Channel-to-agent routing, allowlists, match rules | `src/channels/plugins/channel-config.ts` |

| Owner(s) | Coverage |
|----------|----------|
| Josh Avant | Framework, registry, routing integration |
| -- | Inbound dispatch (auto-reply) **unclaimed** |

### 3b. Individual Channels

| Channel | Core | Extension | Docs | Owner(s) | Status |
|---------|------|-----------|------|----------|--------|
| Discord | `src/discord/` | `extensions/discord/` | `docs/channels/discord.md` | Shadow | Owned |
| Telegram | `src/telegram/` | `extensions/telegram/` | `docs/channels/telegram.md` | Jos, Ayaan Zaidi | Owned |
| IRC | -- | `extensions/irc/` | `docs/channels/irc.md` | Vignesh | Owned |
| BlueBubbles | -- | `extensions/bluebubbles/` | `docs/channels/bluebubbles.md` | Tyler Yust | Owned |
| MS Teams | -- | `extensions/msteams/` | `docs/channels/msteams.md` | Onur Solmaz | Owned |
| Tlon/Urbit | -- | `extensions/tlon/` | `docs/channels/tlon.md` | Josh Lehman | Owned |
| Slack | `src/slack/` | `extensions/slack/` | `docs/channels/slack.md` | -- | **Unclaimed** |
| Signal | `src/signal/` | `extensions/signal/` | `docs/channels/signal.md` | -- | **Unclaimed** |
| iMessage | `src/imessage/` | `extensions/imessage/` | `docs/channels/imessage.md` | -- | **Unclaimed** |
| WhatsApp | `src/web/`, `src/whatsapp/` | `extensions/whatsapp/` | `docs/channels/whatsapp.md` | -- | **Unclaimed** |
| LINE | `src/line/` | `extensions/line/` | `docs/channels/line.md` | -- | **Unclaimed** |
| Matrix | -- | `extensions/matrix/` | `docs/channels/matrix.md` | -- | **Unclaimed** |
| Mattermost | -- | `extensions/mattermost/` | `docs/channels/mattermost.md` | -- | **Unclaimed** |
| Google Chat | -- | `extensions/googlechat/` | `docs/channels/googlechat.md` | -- | **Unclaimed** |
| Feishu | -- | `extensions/feishu/` | `docs/channels/feishu.md` | -- | **Unclaimed** |
| Nextcloud Talk | -- | `extensions/nextcloud-talk/` | `docs/channels/nextcloud-talk.md` | -- | **Unclaimed** |
| Nostr | -- | `extensions/nostr/` | `docs/channels/nostr.md` | -- | **Unclaimed** |
| Synology Chat | -- | `extensions/synology-chat/` | -- | -- | **Unclaimed** |
| Twitch | -- | `extensions/twitch/` | `docs/channels/twitch.md` | -- | **Unclaimed** |
| Zalo | -- | `extensions/zalo/`, `extensions/zalouser/` | `docs/channels/zalo.md` | -- | **Unclaimed** |
| Voice | -- | `extensions/voice-call/`, `extensions/talk-voice/` | -- | -- | **Unclaimed** |

---

## 4. Plugins & Extensions

The runtime composition layer. Plugins extend OpenClaw without modifying core. Extensions are workspace packages that use the Plugin SDK — core never imports extension code directly.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Plugin SDK** | Public API contract for extensions (channels, models, skills, hooks) | `src/plugin-sdk/` |
| **Registry & Discovery** | Plugin loading, resolution, lifecycle management | `src/plugins/registry.ts`, `src/plugins/discovery.ts` |
| **Plugin Runtime** | Execution context, hook runner, phase hooks | `src/plugins/runtime/`, `src/plugins/hooks.ts` |

| Owner(s) | Coverage |
|----------|----------|
| Josh Avant | Registry, runtime, SDK |
| Vincent Koc | Hook system integration |

### Non-channel Extensions

| Extension | Description | Owner(s) | Status |
|-----------|-------------|----------|--------|
| ACPX | ACP extensions, control plane skills | Jonathan Taylor | Owned |
| Diagnostics (OTEL) | OpenTelemetry telemetry | Vincent Koc | Owned |
| Lobster | Internal integration | Vignesh | Owned |
| Memory Core | Core memory features | Vignesh | Owned |
| Memory LanceDB | Vector storage backend | -- | **Unclaimed** |
| Copilot Proxy | Microsoft Copilot proxy | -- | **Unclaimed** |
| Device Pair | Device pairing management | -- | **Unclaimed** |
| Diffs | Diff/patch utilities | -- | **Unclaimed** |
| LLM Task | LLM task execution | -- | **Unclaimed** |
| Open Prose | Prose integration | -- | **Unclaimed** |
| Phone Control | Phone device control | -- | **Unclaimed** |
| Thread Ownership | Conversation ownership tracking | -- | **Unclaimed** |
| Google Gemini CLI Auth | Gemini authentication | -- | **Unclaimed** |
| Minimax Portal Auth | Minimax authentication | -- | **Unclaimed** |
| Qwen Portal Auth | Qwen authentication | -- | **Unclaimed** |

---

## 5. Nodes

Companion devices that connect to the Gateway as `role: "node"` and expose command surfaces via `node.invoke`. Nodes have their own protocol, execution model, capability negotiation, and cross-platform implementation — they are not just "another client of the gateway."

A substantial subsystem with purpose-built code spanning gateway protocol, headless daemon, shared mobile libraries, CLI tooling, and native app implementations.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Gateway Protocol** | Dedicated RPC methods (`node.pair.*`, `node.invoke`, `node.list`, etc.), role-based auth, node registry, command policy, invoke sanitization | `src/gateway/server-node-*.ts`, `src/gateway/node-*.ts`, `src/gateway/protocol/schema/nodes.ts` |
| **Node-Host Runtime** | Headless daemon — connects as `role: "node"`, exposes capabilities, handles invocations, enforces local approval policies | `src/node-host/` |
| **CLI Tooling** | `nodes status`, `nodes invoke`, `nodes run`, `nodes canvas`, `nodes camera`, `nodes screen`, `nodes location`, `nodes notify`, `nodes push` | `src/cli/node-cli/`, `src/cli/nodes-cli/` |
| **Shared Kit** | Swift framework — `GatewayNodeSession` actor, capability enums, invoke protocol definitions | `apps/shared/OpenClawKit/` |
| **Native App Integration** | iOS, macOS, Android apps present themselves as nodes with platform-specific capabilities | `apps/ios/`, `apps/macos/`, `apps/android/` |
| **Node Docs** | Pairing, remote hosts, approval system, command families | `docs/nodes/` |

| Owner(s) | Coverage |
|----------|----------|
| Tyler Yust | macOS node, node-host |
| Ayaan Zaidi | iOS node |
| Nimrod Gutman | iOS/macOS node |
| -- | Android node, node-host daemon, CLI tooling **unclaimed** |

---

## 6. Cross-cutting

Concerns that span multiple subsystems rather than living in one place. Changes here often ripple across agents, channels, plugins, and nodes.

### 6a. Security

Security is not a single module — it's a concern woven through multiple layers. The trust model is "personal assistant" (one trusted operator, not multi-tenant).

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Gateway Auth** | Token/password authentication, access control | `src/gateway/auth*.ts` |
| **Trust & Pairing** | Device identity, pairing approval, trust store | `src/pairing/` |
| **Secrets** | Secret ref resolution, credential storage, decryption | `src/secrets/` |
| **Audit** | Command logging, tool policy enforcement | `src/security/` |
| **Sandbox Policies** | Agent isolation, filesystem/network restrictions | `src/agents/sandbox/` |
| **Secret Scanning** | CI/CD secret detection baseline | `.detect-secrets.cfg`, `.secrets.baseline` |
| **Security Docs** | Trust model, threat model, SECURITY.md | `SECURITY.md`, `docs/security/` |

| Owner(s) | Coverage |
|----------|----------|
| Josh Avant | Gateway auth, secrets, audit |
| Mariano Belinky | Security policy, iOS security |
| Vincent Koc | Agent security, hooks security |
| Seb Slight | Runtime hardening, formal verification |

### 6b. Media & Understanding

Content processing pipeline. Agents request media operations through the Gateway, which dispatches to the appropriate processor.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Media Pipeline** | Base64, fetch, FFmpeg, file handling | `src/media/` |
| **Vision & Audio** | Image understanding, audio transcription (Deepgram, OpenAI, Gemini) | `src/media-understanding/` |
| **Browser Automation** | Playwright/Puppeteer, web navigation, screenshots | `src/browser/` |
| **Link Understanding** | URL extraction, content preview, link analysis | `src/link-understanding/` |
| **TTS** | Text-to-speech synthesis (ElevenLabs, Deepgram, etc.) | `src/tts/` |

| Owner(s) | Coverage |
|----------|----------|
| -- | **Entirely unclaimed** |

### 6c. Memory

Persistent knowledge storage and retrieval. Handles embeddings, vector search, chunking, temporal decay, and multi-provider embedding support (OpenAI, Gemini, Ollama, Mistral, Voyage).

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Memory System** | QMD format, embedding storage, batch operations, vector search, chunking, MMR, query expansion | `src/memory/` |
| **Context Engine** | Pluggable context orchestration slot. Resolved once per agent run for context assembly, compaction, and ingest. Built-in default (`legacy`) is a thin facade over existing agent-runner compaction logic. Swappable via `plugins.slots.contextEngine`. | `src/context-engine/` |
| **Memory Extensions** | Backend implementations (LanceDB, in-memory, etc.) | `extensions/memory-core/`, `extensions/memory-lancedb/` |

| Owner(s) | Coverage |
|----------|----------|
| Vignesh | Memory system (QMD), memory-core extension |
| -- | Context engine slot, LanceDB backend **unclaimed** |

### 6d. Automation

Event-driven and scheduled execution. Hooks fire on lifecycle events (invoked as side effects within the inbound dispatch pipeline); cron runs on independent schedules.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Hooks** | Lifecycle events (agent-start, model-override, phase-hooks), bundled hooks (session-memory, command-logger, boot-md) | `src/hooks/` |
| **Cron** | Scheduled job runner, frequency-based triggers, isolated agent turns | `src/cron/` |

| Owner(s) | Coverage |
|----------|----------|
| Vincent Koc | Hooks |
| Tyler Yust | Cron |

---

## 7. User Surfaces

How users interact with OpenClaw. All surfaces talk to the Gateway via RPC or WebSocket — they never access agents, channels, or plugins directly.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **CLI** | Command tree, argv parsing, subcommands (gateway, message, agent, config, etc.) | `src/cli/`, `src/commands/` |
| **TUI & Terminal** | Terminal UI, colors, tables, progress bars, formatting | `src/tui/`, `src/terminal/` |
| **Web Control UI** | Lit-based control panel (chat, settings, channels, status) | `ui/` |
| **Canvas / A2UI** | Rich agent-to-UI rendering, HTML/CSS/JS canvas | `src/canvas-host/` |
| **Onboarding** | First-run wizard, channel setup, config flows | `src/wizard/` |
| **iOS App** | SwiftUI mobile (includes ShareExtension, Watch, Widget) | `apps/ios/` |
| **macOS App** | SwiftUI desktop (menubar, gateway hosting) | `apps/macos/` |
| **Android App** | Kotlin/Jetpack Compose mobile | `apps/android/` |
| **Shared Kit** | Swift shared code for iOS/macOS | `apps/shared/OpenClawKit/` |

| Owner(s) | Coverage |
|----------|----------|
| Josh Avant | CLI core, commands |
| Gustavo Madeira Santana | CLI, web UI, multi-agent UX |
| Val Alexander | Web UI, canvas, UX design |
| Vignesh | TUI |
| Tyler Yust | macOS app |
| Ayaan Zaidi | iOS app |
| Mariano Belinky | iOS app |
| Nimrod Gutman | iOS app, macOS app |
| -- | Android app, onboarding/wizard **unclaimed** |

---

## 8. Foundation

Shared infrastructure that every layer depends on. Changes here have the widest blast radius.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Config** | YAML schema, validation, defaults, agent workspaces, channel configs | `src/config/` |
| **Infra** | Path handling, platform abstraction, port discovery, Bonjour/Tailscale, temp dirs, restart | `src/infra/` |
| **Logging** | Structured logging with subsystem context | `src/logging/` |
| **Process** | Shell command execution, child process management, command queuing | `src/process/` |
| **Types & Utils** | Shared TypeScript interfaces, helper functions | `src/types/`, `src/utils/`, `src/shared/` |
| **Compat** | Legacy compatibility, migration helpers | `src/compat/` |
| **i18n** | Internationalization, locale handling | `src/i18n/` |

| Owner(s) | Coverage |
|----------|----------|
| Josh Avant | Infra, process, types, compat |
| Jos | Config |
| Seb Slight | Logging |
| Christoph Nakazawa | Types (JS infra) |
| -- | i18n **unclaimed** |

---

## 9. Build & CI

Build tooling, test infrastructure, CI/CD pipelines, and developer experience.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Build System** | tsdown, TypeScript config, workspace packages | `tsdown.config.ts`, `tsconfig.json`, `package.json`, `pnpm-workspace.yaml` |
| **Lint & Format** | Oxlint, Oxfmt, pre-commit hooks | `.oxlintrc.json`, `.oxfmtrc.jsonc`, `.pre-commit-config.yaml`, `git-hooks/` |
| **Test Infrastructure** | Vitest config, helpers, mocks, fixtures, coverage | `vitest.*.config.ts`, `test/`, `src/test-helpers/`, `src/test-utils/` |
| **CI Workflows** | GitHub Actions (CI, CodeQL, Docker, labeling, stale) | `.github/workflows/`, `.github/actions/` |
| **Docker** | Container builds, sandbox images, compose | `Dockerfile*`, `docker-compose.yml`, `docker-setup.sh` |
| **Scripts (CI/Release)** | Release validation, CI helpers, version checks | `scripts/release-check.ts`, `scripts/ci-*` |
| **Scripts (PR Workflow)** | PR review, prepare, merge automation | `scripts/pr*`, `scripts/committer` |
| **Scripts (Mobile)** | iOS signing, macOS packaging, notarization | `scripts/ios-*`, `scripts/package-mac-*`, `scripts/notarize-*` |
| **Installers** | Cross-platform install scripts | `scripts/install.sh`, `scripts/install.ps1` |
| **Label/Issue Management** | GitHub label sync, auto-labeling, issue templates | `scripts/sync-labels.ts`, `.github/labeler.yml`, `.github/ISSUE_TEMPLATE/` |

| Owner(s) | Coverage |
|----------|----------|
| Christoph Nakazawa | Build, lint, test infra, CI |
| -- | Docker, installers, label management **unclaimed** |

---

## 10. Documentation

User-facing and contributor docs. Hosted on Mintlify at docs.openclaw.ai.

| Subarea | What it covers | Touches |
|---------|---------------|---------|
| **Getting Started** | Bootstrapping, first-run, lore | `docs/start/` |
| **Concepts & Architecture** | Agent loop, workspaces, compaction, routing | `docs/concepts/` |
| **Gateway & Security Docs** | Architecture, auth, trust model, threat model | `docs/gateway/`, `docs/security/` |
| **Channel Docs** | Per-channel integration guides | `docs/channels/` |
| **CLI Reference** | Command documentation | `docs/cli/` |
| **Platform Guides** | iOS, macOS, Android, Docker, VPS setup | `docs/platforms/`, `docs/install/` |
| **Plugin & Tool Docs** | Plugin development, agent tools, ACP | `docs/plugins/`, `docs/tools/` |
| **Provider Docs** | LLM provider setup guides | `docs/providers/` |
| **Web & Dashboard** | Web UI, TUI, WebChat docs | `docs/web/` |
| **Automation Docs** | Hooks, cron, Gmail, monitoring | `docs/automation/` |
| **Debug & Diagnostics** | Debugging guides, diagnostic flags | `docs/debug/`, `docs/diagnostics/` |
| **i18n Pipeline** | Translation pipeline, glossaries, zh-CN/ja-JP | `docs/.i18n/`, `docs/zh-CN/`, `docs/ja-JP/` |
| **Design & Proposals** | Architecture proposals, experiment notes | `docs/design/`, `docs/refactor/`, `docs/experiments/` |
| **Reference** | API reference, releasing, session management | `docs/reference/` |

| Owner(s) | Coverage |
|----------|----------|
| Val Alexander | Getting started, plugins, web, UX docs |
| Seb Slight | Install, debug, diagnostics, security docs |
| Josh Avant | Gateway, concepts, CLI, reference |
| Jonathan Taylor | Gateway features |
| -- | Provider docs, tool docs, i18n pipeline, design proposals **unclaimed** |

---

## Unclaimed Areas by Impact

### High Impact
Areas with active user demand and significant codebase surface.

- **Android App & Node** — entire mobile platform + Android node, no dedicated maintainer
- **Slack** — one of the most popular messaging platforms, core channel unmaintained
- **Signal** — privacy-focused channel, growing user demand
- **WhatsApp** — high-demand, spans core (`src/web/`, `src/whatsapp/`) + extension
- **Media & Understanding** — entire content processing pipeline (vision, audio, browser, TTS)
- **Node CLI & Daemon** — node-host daemon, 21-file CLI surface, no dedicated owner
- **Docker / Containerization** — deployment infrastructure, sandbox images

### Medium Impact
Valuable areas with moderate traffic.

- **iMessage** — macOS-native, niche but loyal user base
- **LINE** — strong demand in Asian markets
- **Onboarding / Wizard** — first-run UX, critical for new user retention
- **Inbound Dispatch** — core message pipeline (`dispatchInboundMessage`), no dedicated owner
- **Memory LanceDB** — vector storage backend
- **Context Engine** — plugin slot for context orchestration, unclaimed
- **i18n** — internationalization (deferred per VISION.md but foundational)

### Community Extensions
Lower maintenance burden, good entry points for new maintainers.

Matrix, Mattermost, Google Chat, Feishu, Nextcloud Talk, Nostr, Synology Chat, Twitch, Zalo, Voice Call

### Infrastructure Gaps
- Provider docs, tool docs, installers, secret scanning config, label/issue management, design proposals

---

## How This Map Was Built

Derived from functional analysis of the codebase — tracing import chains, dependency flows, and module boundaries rather than assuming 1:1 directory-to-area mappings. Cross-referenced with:
- Maintainer list in [`CONTRIBUTING.md`](https://github.com/openclaw/openclaw/blob/main/CONTRIBUTING.md)
- Auto-labeler config in [`.github/labeler.yml`](https://github.com/openclaw/openclaw/blob/main/.github/labeler.yml)
- Project direction in [`VISION.md`](https://github.com/openclaw/openclaw/blob/main/VISION.md)
- Trust model in [`SECURITY.md`](https://github.com/openclaw/openclaw/blob/main/SECURITY.md)

Last updated: 2026-03-08
