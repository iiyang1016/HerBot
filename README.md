# Hermes Android Port Source

This branch is intentionally reduced for an Android port of Hermes Desktop.

It is not a second copy of the full Hermes Agent monorepo. The Python agent runtime remains a separate backend and should be reached through the Hermes gateway, exactly as Hermes Desktop does.

## What is kept

- `reference/desktop/` — Hermes Desktop renderer, Electron capability/orchestration reference, assets, and the canonical Desktop design/engineering guides.
- `reference/shared/` — shared Hermes gateway client/types used by Desktop and browser surfaces.
- `reference/portal/` — Hermes web/dashboard source and Nous visual conventions for brand/UI reference.
- `AGENTS.md` — implementation rules for the Android port.

## What was intentionally removed

The full Python agent/runtime source, CLI/TUI, tools, evals, tests, Docker files, CI workflows, contributor/docs trees, release artifacts, bootstrap installer, desktop E2E suites, PR screenshots, and unrelated monorepo packages are not needed to design and implement the Android client.

## Target

Build a native Android Hermes client that preserves Hermes Desktop behavior and visual identity as closely as Android allows. Do not redesign the product. Use `reference/desktop/DESIGN.md` as the visual/interaction authority and `reference/desktop/AGENTS.md` as the architecture authority. Use `reference/portal/` to keep the result aligned with the Nous/Hermes visual language.

The Android app should talk to the Hermes gateway rather than reimplementing agent/model/tool logic inside the UI.

Source snapshot: `iiyang1016/HerBot` main at `59795c40fff95b3029b8f2b02164da892429070f`.
