# CLAUDE.md

Guidance for Claude Code working in this repo, on your own computer or in the cloud.
Full project history, traps and owner steps are in @HANDOFF.md — read it before larger changes.

## Project

**Solo Leveling** — a gamified, offline-first personal life OS for Android, built with Flutter.
Internal name and package id stay `nizam` / `com.habeeb.nizam` so updates install over the existing app. **Never rename them.**

Stack: Flutter 3.35.7 / Dart 3.9.2, Riverpod 3, go_router 17, drift 2.28 (SQLite), Kotlin native code in
`android/app/src/main/kotlin/com/habeeb/nizam/`.

## Layout

- `lib/app/` — app launch, router, shell
- `lib/core/` — db (drift, schema v3), ai (Gemini), background jobs, native bridge, notifications, settings, theme, time
- `lib/features/<module>/{domain,data,ui}` — one folder per module
- `test/{domain,data,widget,generated_migrations}`
- `drift_schemas/v1..v3.json` — schema snapshots for migration tests

## Commands

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # regenerate drift code
flutter analyze
flutter test
dart format -l 120 lib test                                # then regenerate app_db.g.dart (see below)
flutter build apk --release --target-platform android-arm64
flutter run                                                # phone connected over USB with USB debugging on
```

Before every commit: `flutter analyze` is clean and `flutter test` passes.

## Hard rules

1. **Never hand-edit or `dart format` `lib/core/db/app_db.g.dart`.** CI checks it is byte-identical to the generator output.
   After formatting or changing tables, regenerate it:
   ```bash
   rm lib/core/db/app_db.g.dart && dart run build_runner clean && dart run build_runner build --delete-conflicting-outputs
   ```
2. Schema changes: bump the schema version in `app_db.dart`, add a migration step, and add the new `drift_schemas/vN.json` snapshot.
3. Never commit secrets: `config/*.json` (except `nizam.example.json`), `*.jks`, `*.keystore`, `android/key.properties`, `.env*`.
   The Gemini key lives only in `flutter_secure_storage`.
4. XP ledger is one row per (day, source) — keep awards idempotent.
5. Use the notification id ranges listed in HANDOFF.md §2; don't overlap them.
6. Bottom sheets use `useRootNavigator: true`. `file_picker` uses static `FilePicker.pickFiles`.
7. Don't bump the pinned/overridden packages (permission_handler, image, workmanager set, Kotlin 2.2.20, AGP 8.9.1) without a reason and a green build.
8. Every module must stay switchable off in Me → Modules.

## Where work happens

The owner works in claude.ai/code cloud sessions on the `daily-hq` environment, which already has this repo attached
and Flutter + the Android SDK installed by its setup script (`export PATH=/opt/sdk/flutter/bin:$PATH ANDROID_HOME=/opt/sdk/android`).
Don't ask them to connect a repository, attach their computer, or run things locally. Just do the work in the session.

## Git

Work on a branch, not `main`. Open a PR to `main`; CI ("Build APK") builds the arm64 and universal APKs.
