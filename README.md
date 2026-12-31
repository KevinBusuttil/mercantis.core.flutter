# Mercantis Core — Flutter

**Current priority — 31 December 2026:** Team app/backend delivery first.
Follow the [Team delivery plan](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter/blob/main/docs/team/TEAM_FIRST_DELIVERY_PLAN.md); Team RC/GA precede deferred
Solo release work. Preserve shared correctness and Solo's independent/offline,
non-finance-user requirements. This priority change does not complete any
release or device/pilot gate.

> **Architecture update — 31 December 2026:** Core and Hub source are integrated
> into [Atlas Solo](https://github.com/KevinBusuttil/neuradix.atlas.solo.flutter)
> and [Atlas Team](https://github.com/KevinBusuttil/neuradix.atlas.team.flutter),
> each a complete Flutter application with a distinct interface. The revised
> [architecture and plan](docs/evolution/README.md) include Solo's firm requirement
> for independent operation by owners without finance knowledge.
> This repository is retained as a historical source/compatibility reference.
> New product runtime/UI work belongs in the two integrated apps.

> The offline-first, metadata-driven platform layer for building business applications. Flutter port targeting iOS/iPadOS, macOS, and Windows 11.

## Overview

Atlas's architecture evolution and Phase 0 baseline are documented in the [Core evolution guide](docs/evolution/README.md), which links the canonical architecture, phased plan and Claude Code prompt in Atlas Solo and Team. Preserve current functionality and keep Solo simple, standalone and fully usable offline; the new shared Rust components are a target, not an already completed migration.

Mercantis Core Flutter is a complete Dart/Flutter port of the Mercantis Core Swift/SwiftUI application. It provides the same foundational infrastructure — document engine, metadata-driven schemas, offline-first sync, workflow engine, expression evaluator, and multi-level permissions — built for cross-platform deployment.

## Target Platforms

| Platform | Target | Status |
|----------|--------|--------|
| iOS / iPadOS | iOS 17+ | ✅ |
| macOS | macOS 14+ | ✅ |
| Windows | Windows 11 | ✅ |

## Repository Structure

Monorepo managed with [Melos](https://melos.invertase.dev/):

```
packages/
  mercantis_core/        # Pure Dart — headless engine (no Flutter dependency)
  mercantis_core_ui/     # Flutter — metadata-driven UI shell
app/                     # Flutter dev shell (uses both packages)
```

## Key Capabilities

- **Metadata-driven documents** — Every entity is a DocType. No schema migrations for business data.
- **Offline-first sync** — Every write produces a MutationRecord; a mutation log drives cloud sync.
- **Declarative plugin model** — Apps are AppManifest objects. Business logic runs in a sandboxed expression engine.
- **Multi-level permissions** — DocType → field → row → workflow action, evaluated at runtime.
- **Workflow engine** — State-machine transitions with role guards and condition expressions.
- **Document lifecycle** — Submit/cancel/amend flow for submittable DocTypes.
- **Expression engine** — Sandboxed AST-based evaluator for boolean conditions and formula fields.
- **Conflict resolution** — Last-Write-Wins, Version-Checked Merge, Append-Only policies per DocType.

## Getting Started

```bash
dart pub global activate melos
melos bootstrap
cd app && flutter run
```

## Related Repositories

- [mercantis.hub.flutter](https://github.com/KevinBusuttil/mercantis.hub.flutter) — First-party ERP app built on this platform
- [mercantis.core.app](https://github.com/KevinBusuttil/mercantis.core.app) — Original Swift/SwiftUI implementation
