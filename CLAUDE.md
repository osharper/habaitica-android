# Habaitica Android — Agent Primer

Fork of [`HabitRPG/habitica-android`](https://github.com/HabitRPG/habitica-android).
Default branch: `main` (kept as upstream's layout for now). Kotlin +
Gradle + Jetpack Compose / Views. Wear OS target in `wearos/`.

## Fork status

This repo was forked into the workspace on 2026-04-19 and is still a
**straight mirror** of upstream — no Habaitica-specific changes yet.
First fork-specific work planned:

- Consume the `rewardAction` payload delivered via APNS/FCM from the
  server. See `habaitica/roadmaps/02-real-life-rewards.md`.
- UI for AI task-assessment chat (mirror of
  `habaitica/website/client/src/components/tasks/aiChatModal.vue`). See
  `habaitica/roadmaps/01-ai-sdk-and-gemini.md`.
- Family-mode role awareness. See `habaitica/roadmaps/03-family-centric.md`.

## Before you start

- Read `../AGENTS.md` and the relevant roadmap over in `../habaitica/roadmaps/`.
- Fork-custom features land on branches named
  `habaitica/<feature>` (or `agent/<agent-name>/<topic>` for auto-commit).
- Keep the branch `main` a faithful mirror of upstream until we declare
  a separate Habaitica default — that decision is open (see roadmap 04).

## Run it

```bash
brew install --cask android-studio
cp habitica.properties.example habitica.properties
cp habitica.resources.example habitica.resources
./gradlew assembleDebug
```

Full setup docs: upstream `README.md` (root of this repo).

## Danger zone

- API base URL changes — we'll need a build variant pointing at our
  server.
- `google-services.json` — **never commit**; fork-specific Firebase
  project needs a separate file.
- Release signing — `signingrelease.properties` must not land in git.

## Upstream sync

- `origin` → `osharper/habaitica-android`
- `upstream` → `HabitRPG/habitica-android`
- Sync cadence: same rhythm as the server repo (weekly fetch, monthly
  merge), per roadmap 00. Conflicts will be fewer here until we start
  modifying code.

## Pointers

- Workspace guide: `../AGENTS.md`.
- Server roadmaps (authoritative for cross-cutting plans): `../habaitica/roadmaps/`.
