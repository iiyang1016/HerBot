# Android Port Instructions

You are porting Hermes Desktop to Android. Preserve product identity and behavior; do not create a generic AI chat app.

## Product fidelity

1. Treat `reference/desktop/DESIGN.md` as the visual and interaction contract.
2. Treat `reference/desktop/AGENTS.md` as the architecture/state/transport contract.
3. Keep chat as the home surface. Skills, Messaging, Artifacts, settings, profiles, projects, previews, files, review, and terminal concepts should remain recognizable.
4. Preserve Nous/Hermes typography, spacing, icons, tokens, motion intent, empty/error/loading states, overlays, and brand assets where possible on Android.
5. Use `reference/portal/` as additional brand/UI reference so the Android result remains close to the Nous Portal/Hermes ecosystem.

## Android architecture

- Build a real Android app, preferably Kotlin + Jetpack Compose unless the environment strongly requires another Android-native path.
- Do not embed the entire desktop app in a WebView as the primary architecture.
- Do not port Electron itself. Replace Electron-owned capabilities with Android equivalents behind narrow interfaces.
- Keep the same separation of concerns:
  - Android platform layer owns lifecycle, files, intents, permissions, notifications, secure storage, share/open-with, and terminal/process integration where available.
  - UI layer owns navigation, presentation, ephemeral interaction state, and Android adaptation.
  - Hermes backend owns sessions, tools, models, streaming, memory, and agent behavior.
- Use the Hermes gateway protocol/client behavior from `reference/shared/`. Do not duplicate agent/model/tool logic in the app.

## Desktop-to-Android mapping

- Electron preload/capability bridge -> typed Kotlin interfaces/services.
- Electron safe storage -> Android Keystore-backed encrypted storage.
- Desktop filesystem picker/project folders -> Storage Access Framework + persisted URI permissions, with app-private workspace support.
- Desktop WebSocket/HTTP gateway -> Android networking client with lifecycle-aware reconnect and foreground/background handling.
- Desktop notifications -> Android notification channels.
- Desktop deep link `hermes://` -> Android intent filters/app links where suitable.
- Desktop keyboard shortcuts -> Android keyboard shortcuts for hardware keyboards, plus touch-first equivalents.
- Desktop right-side panes -> responsive secondary panes on tablets/foldables and bottom sheets/full-screen destinations on phones.
- Desktop route overlays -> modal/full-screen Compose destinations preserving the same task hierarchy.
- Desktop terminal -> embedded terminal surface only if a real local/remote terminal backend is available; never fake command execution.

## Fidelity rules

- Reuse wording, information architecture, state transitions, and interaction semantics from Desktop unless Android conventions require a change.
- Adapt layout, not identity. Phone/tablet responsiveness should feel like Hermes Desktop compressed into Android, not a redesign.
- Keep loading/error/reconnect/degraded states distinct.
- Background session events must not steal focus or navigate the user.
- Preserve project/session/profile identity semantics and gateway source/capability behavior.
- Maintain streaming tool activity, structured tool summaries, previews, files, voice entry points, settings/onboarding, and connection management.

## Source use

- `reference/desktop/src/` is the main UI behavior and component source.
- `reference/desktop/electron/` is reference-only for machine capabilities and backend orchestration. Reimplement these concepts using Android APIs.
- `reference/shared/` is the transport/types reference.
- `reference/portal/` is supplementary Nous/Hermes brand and dashboard reference.

Before implementing a screen or behavior, inspect the corresponding Desktop source instead of guessing.
