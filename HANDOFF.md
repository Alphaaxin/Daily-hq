# Solo Leveling — hand-off for a new Claude Code session

Read this first in any new session. It says where the project stands, how it is built, the traps already hit, and how to set up a fresh cloud environment.

---

## 1. Project at a glance

| | |
|---|---|
| App | **Solo Leveling**, a gamified personal life OS for Android (one user: Habeeb, Hyderabad) |
| Repo | `alphaaxin/daily-hq` |
| Package id | `com.habeeb.nizam` (internal name stays `nizam`, so updates install over the old app — **never change it**) |
| Stack | Flutter 3.35.7 / Dart 3.9.2, Riverpod 3, go_router 17, drift 2.28 (SQLite), Kotlin native code |
| Status | **All 4 phases built and merged to `main`** (PR #3, merge commit `c7bce46`) |
| Tests | 173 passing, `flutter analyze` clean, release APK builds (~28 MB) |
| Design | Black + gold, fonts Sora / Figtree / IBM Plex Mono, Today = 4 cards |
| Data | Local-first. Google (Calendar, Drive, Gmail) and Gemini are optional, switched on by the user |

### What each phase delivered
- **Phase 1:** shell + design system, Today, Sleep & Wake, Tasks, work profiles, Habits, Water, Salah (offline prayer times via `adhan`), Mood, XP / levels / streaks, Rewards shop, Quick Capture, reminders, Vivo phone-setup walkthrough.
- **Phase 2:** Money (Quick Log from 6 entry points: ₹ button, 4-tap empty space, Quick Settings tile, home widget, floating bubble, app shortcut), budgets, Build Hour, Daily Targets, Focus / Pomodoro, retainer time tracking (CSV/PDF export), azan chimes, morning/evening routines, Google sign-in, 2-way Calendar sync, Drive backup.
- **Phase 3:** Notes (templates, voice notes, Tidy with AI), meeting recorder (foreground service, 10-min m4a chunks, Gemini transcription + Minutes of Meeting, tasks/follow-ups/recap e-mail), People (birthdays, follow-ups), Leads (Google Maps share target), Mail Merge via Gmail.
- **Phase 4:** daily quests, weekly boss, growing plant, streak shields, badges, 8-part Life Score, Year in Pixels, weekly/monthly reviews, reports, Learning tracker, screen-time limits (usage access), smart nudges, Today and Record-meeting widgets.

---

## 2. Code layout

```
lib/
  app/            app.dart (launch + notification routing, resume work), router.dart, shell.dart
  core/
    ai/           gemini_client.dart (REST, x-goog-api-key, responseSchema, Files API >14 MB, withRetry), ai_service.dart
    background/   workmanager jobs (2-hourly sync, mail queue, backup)
    db/           app_db.dart (schema v3) + app_db.g.dart (GENERATED, committed)
    native/       native_bridge.dart, recorder.dart  (method channel "nizam/native")
    notifications/notification_service.dart, reminder_sync.dart
    settings/     app_settings.dart (module toggles + all prefs)
    time/         DayClock (day rolls over at 6 AM, UTC stored, Asia/Kolkata shown)
  features/<module>/{domain,data,ui}
android/app/src/main/kotlin/com/habeeb/nizam/
  MainActivity, NativeChannel, RecordingService, QuickLogActivity, QuickLogTileService,
  BubbleService, MoneyWidgetProvider, TodayWidgetProvider, RecordWidgetProvider, LaunchData
test/domain, test/data, test/widget, test/generated_migrations
drift_schemas/v1..v3.json
```

### Key rules in the code
- **XP ledger:** one row per (day, source) → idempotent. Morning routine multiplier is one extra row worth 20% of the day's other XP.
- **Life Score weights:** tasks 15, habits 12, targets 13, salah 15, sleep 13, water 10, build 12, money 10. Null (off) parts are dropped and the rest rescaled.
- **Notification id ranges:** water 1000, bedtime 3000, budget 4100/4101, backup 4200, mail queue 4201, focus 5000/5001/5010, azan 6000–6029, nudges 7000+, tasks 100000+id, follow-ups 200000+id, birthdays 300000+id.
- **Secrets:** Gemini key only in `flutter_secure_storage`. Google OAuth client id is pasted in the app. Nothing secret is ever committed (`.gitignore` blocks `config/*.json`, `*.jks`, `key.properties`).
- Every module can be switched off in Me → Modules.

---

## 3. Traps already hit (don't repeat)

1. **Never run `dart format` over `app_db.g.dart`.** CI checks the generated file is byte-identical. After formatting, always:
   ```bash
   rm lib/core/db/app_db.g.dart && dart run build_runner clean && dart run build_runner build --delete-conflicting-outputs
   ```
   (A plain `build_runner build` may not rewrite it.)
2. Format with `dart format -l 120 lib test`, then regenerate as above.
3. `home_widget` was removed (JVM-target errors). Widgets use our own channel + SharedPreferences `nizam_widgets`.
4. `file_picker` 11: use static `FilePicker.pickFiles`, not `.platform`.
5. Pinned/overridden: `permission_handler ^12.0.1`, `image >=4.5 <4.6`, workmanager overrides (platform_interface 0.9.3, android 0.9.2, apple 0.9.4), Kotlin 2.2.20, AGP 8.9.1.
6. Drift data class for `Bosses` is `BossesData`.
7. Migration v1→v3 adds `focus_sessions.learning_id` only when `from >= 2`.
8. Bottom sheets use `useRootNavigator: true`.
9. GitHub: the MCP GitHub server is retired. Use `gh api` REST only (no `gh pr`, GraphQL is refused).

---

## 4. Build and test commands

```bash
export PATH=/opt/sdk/flutter/bin:$PATH ANDROID_HOME=/opt/sdk/android
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter analyze && flutter test
NIZAM_SHOTS=/tmp/shots flutter test test/widget        # phone-size screenshots
flutter build apk --release --target-platform android-arm64
```

CI (`.github/workflows/android.yml`, "Build APK") runs on push: pub get → generated-code check → analyze → test → sign (if secrets exist) → build → upload arm64 + universal APKs.

---

## 5. Setting up a NEW cloud environment

In claude.ai/code → environment menu → **New environment** (or ask Claude to propose one):

- **Name:** `daily-hq`
- **Repository:** `alphaaxin/daily-hq`
- **Network:** Limited, with package managers ON, plus allowed hosts:
  - `dl.google.com` (Android SDK / Gradle Google repo)
  - `storage.googleapis.com` (Flutter SDK + engine artifacts)
  - `maven.google.com`, `repo.maven.apache.org`, `plugins.gradle.org`, `services.gradle.org` (Gradle)
  - `pub.dev`, `pub.dartlang.org` (Dart packages)
  - `github.com`, `objects.githubusercontent.com` (downloads)
- **Setup script** (installs Flutter + Android SDK into `/opt/sdk`; runs as root on each fresh container):
  ```bash
  set -e
  mkdir -p /opt/sdk && cd /opt/sdk
  if [ ! -d flutter ]; then
    curl -sSL https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.35.7-stable.tar.xz | tar -xJ
  fi
  if [ ! -d android/cmdline-tools/latest ]; then
    mkdir -p android/cmdline-tools && cd android/cmdline-tools
    curl -sSLo t.zip https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip
    unzip -q t.zip && mv cmdline-tools latest && rm t.zip && cd /opt/sdk
  fi
  export ANDROID_HOME=/opt/sdk/android PATH=/opt/sdk/flutter/bin:$PATH
  yes | android/cmdline-tools/latest/bin/sdkmanager --licenses >/dev/null || true
  android/cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0" >/dev/null
  git config --global --add safe.directory /opt/sdk/flutter
  if [ -d Daily-hq ]; then (cd Daily-hq && flutter pub get); fi
  ```
  Java 17 must be present (most images have it; otherwise add `apt-get install -y openjdk-17-jdk-headless`).

### Stopping permission prompts (this is what "bypass permissions" means)
These are **Claude Code** prompts, not phone permissions:
- When starting a session, pick permission mode **Auto** or **Bypass permissions** (shown as "Bypass" / "Accept all") in the session's mode selector.
- In a running session, switch mode from the mode picker (or Shift+Tab in the terminal).
- Network/environment changes and secrets still always ask for approval — that can't be turned off.

---

## 6. Starting the new session

1. claude.ai/code → **New session** → choose environment `daily-hq`, repository `alphaaxin/daily-hq`, branch `main`.
2. Choose permission mode (Auto or Bypass).
3. Paste this as the first message:

> Continue the Solo Leveling Flutter app in `alphaaxin/daily-hq`. Read `HANDOFF.md` first and follow its rules (especially never format `app_db.g.dart`). All 4 phases are merged on `main`. Work on a new branch, run analyze + tests before each push, and open a PR to `main` when done. Today's task: <describe it>.

---

## 7. Owner's remaining manual steps

1. **Signing key.** The keystore artifact from "Generate signing key" has expired. Re-run **Actions → Generate signing key (run once)**, download `nizam-signing-secrets-DELETE-AFTER-USE`, then add these 4 repository secrets at Settings → Secrets and variables → Actions:
   `NIZAM_KEYSTORE_B64`, `NIZAM_STORE_PASSWORD`, `NIZAM_KEY_PASSWORD`, `NIZAM_KEY_ALIAS`. Delete the downloaded file afterwards.
2. Re-run **Build APK** on `main`; download `nizam-apk-arm64-<n>`.
3. Uninstall the old test build once, then install the signed APK (later updates install over it).
4. **Google Cloud** (README §4): project, enable Calendar / Drive / Gmail APIs, consent screen in Testing with your Gmail as test user, Android OAuth client (package `com.habeeb.nizam` + SHA-1 from the Build APK summary), Web OAuth client → paste its id in Me → Google account & backup.
5. **Gemini:** key from aistudio.google.com/apikey → Me → AI (Gemini) → Save → Test.
6. **Phone:** allow microphone, Usage access, DND access, Allow Gmail sending (top of Mail); add Today / Record meeting / ₹ widgets and the ₹ Quick Settings tile; follow the Vivo setup screen for battery/autostart.

## 8. Not yet verified on a real phone
Recording with screen off, Gemini calls, Gmail sending, Google sign-in, widgets, Quick Settings tile, bubble, usage stats, background jobs under Vivo battery management. Fix reports from these first.
