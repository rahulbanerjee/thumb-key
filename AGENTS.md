# AGENTS.md — Thumb-Key (fork: rahulbanerjee/thumb-key)

Agent instructions for this repo. Human contributors: see `CONTRIBUTING.md` (upstream's,
still accurate for layouts, themes, translations and code style).

## Bird's-eye view first

Upstream has no architecture doc. Use this map and grep before reading whole files:

| Task area | Look in |
|---|---|
| Settings model, persistence, migrations | `db/AppDb.kt` (`AppSettings` entity, `AppDB` Room database, `DEFAULT_*` consts, `AppSettingsRepository`), `db/Migrations.kt`, `db/ClipboardDb.kt` |
| The IME itself (lifecycle, input connection, cursor, floating mode) | `IMEService.kt` |
| Keyboard rendering (keys, swipe detection, swipe trail, animations) | `ui/components/keyboard/KeyboardScreen.kt`, `KeyboardKey.kt` |
| Layouts (248 files, one per language/layout) | `keyboards/*.kt`, registered in `utils/KeyboardLayout.kt` |
| Enums stored in the DB (theme, position, drag actions, …) | `utils/Types.kt` — **stored by ordinal**, see below |
| Settings UI | `ui/components/settings/*` (`SettingsScreen.kt` is the hub; routes in `MainActivity.kt`) |
| Backup / restore | `ui/components/settings/backupandrestore/` (uses the `RoomDBExportImport` lib) |

Facts worth knowing before touching data:

- All settings are **one row** (`id = 1`) of the Room table `AppSettings` in the database
  file `databases/thumbkey`. Every column is an `Int` (ordinals, bools as 0/1) except
  `keyboard_layouts`/`key_modifications` (`TEXT`, comma list / JSON).
- Enum columns are stored **by ordinal** (`ThemeColor.entries[i]`). Appending a new enum
  entry is safe; inserting one mid-enum silently shifts every user's saved value. Check
  `git diff` on `utils/Types.kt` and `utils/KeyboardLayout.kt` for anything but `+` lines
  at the end of an enum.
- Schema changes: bump `version` in `@Database`, add `MIGRATION_n_m` in `Migrations.kt`
  (raw `ALTER TABLE … ADD COLUMN … DEFAULT $DEFAULT_X`), append it to `addMigrations`.
  The exported schema JSONs go to `app/schemas/` (git-ignored here).
- `DEFAULT_SHOW_ON_SCREEN_KEYBOARD = 0`: on a device with a **hardware keyboard**
  (the emulator!) the soft keyboard is suppressed unless this is 1. `IMEService
  .onEvaluateInputViewShown()` ORs it in.

## Build & test (poppy)

- `export JAVA_HOME=/opt/android-studio/jbr` — system `java` is 8 and will fail.
  `./run-build.sh` wraps `./gradlew --no-daemon assembleDebug` with that set (git-ignored).
- SDK at `~/Android/Sdk` (`local.properties`). compileSdk is **37 (37.1)**; AGP installs
  `platforms;android-37.1` on first build — `sdkmanager "platforms;android-37"` is not a
  package name.
- Toolchain: Gradle 9.9.4, AGP 9.5.3, Kotlin 2.5.0, KSP, Compose. `org.gradle.daemon=false`
  and configuration-cache are on, so a cold build takes a few minutes.
- Lint: `./gradlew lintKotlin` (kotlinter) and `./gradlew lint` — what CI
  (`.woodpecker.yml`) runs. **No unit tests exist** (`app/src/test` is absent); verify by
  installing and driving the keyboard.
- Debug app id is `com.dessalines.thumbkey.debug` (side-by-side with the Play/F-Droid
  build). APK: `app/build/outputs/apk/debug/app-debug.apk` — check the mtime.
- The IME component name is `<applicationId>/com.dessalines.thumbkey.IMEService`
  (namespace is unsuffixed). `ime enable com.dessalines.thumbkey.debug/.IMEService` fails.

## Devices (from poppy, via `~/Android/Sdk/platform-tools/adb`)

- Pixel 8a (real): Tailscale IP `100.91.160.100`, wireless-debugging **port changes** —
  `adb devices` shows the current `IP:PORT`; ask for it if the device is missing. The
  mDNS serial (`adb-38031JEKB00718-…`) also works when it resolves. Release thumb-key
  (`com.dessalines.thumbkey`) is the default IME; the debug build is installed and
  enabled side-by-side. User switches IMEs manually — never change the phone's default.
- Emulator: `Pixel_8a_API_36` (Android 16), serial `emulator-5554`. A stale
  `emulator-5562` shows `offline`; never use `adb -e`. The debug build is the default IME
  there; **it has a hardware keyboard attached**, see `show_on_screen_keyboard` above.
- Headless: `adb -s <serial> exec-out screencap -p > shot.png`. A text field that is
  always there: `am start -n com.android.settings/.homepage.SettingsHomepageActivity`
  then `input tap 540 200` opens the Settings search with the keyboard up.
- **Gotchas:** always pass `adb shell -n` (or `</dev/null`) inside ssh heredocs or it
  eats the rest of the script; `pkill -f <pattern>` inside an ssh one-liner kills the ssh
  shell itself — use a `[p]attern` bracket.
- **Never `am force-stop` the IME while it is the selected input method**: Android marks
  the package stopped and falls back to Gboard; subsequent `ime set` binds a service that
  never draws (`mImeWindowVis=1`, no crash). To edit a debug build's DB: `ime set` Gboard
  first, force-stop, edit, `ime set` thumb-key back.

## Working with settings data

- Debug builds: `run-as com.dessalines.thumbkey.debug` works; the DB is
  `databases/thumbkey` (+ `-wal`/`-shm`). Content lives in the WAL after first run, so
  either copy all three files or checkpoint: copy them next to a writable file named
  `x.db`/`x.db-wal`/`x.db-shm`, then `sqlite3 x.db 'pragma wal_checkpoint(TRUNCATE)'`.
  Reading a lone main file with `?immutable=1` works only once checkpointed.
- Release builds (the phone's): not debuggable. Pull settings with the app's own
  **Settings → Backup and restore → Backup database** (a zip of the three files via the
  system save dialog). `am start -n com.dessalines.thumbkey/.MainActivity --es
  startRoute backupAndRestore`, tap "Backup database" (≈ 319,378 on the 8a), the picker
  pre-fills `YYYY-MM-DD-thumb-key.zip` in Downloads, tap SAVE (≈ 926,2274). Then
  `adb pull /sdcard/Download/<name>.zip`.
- Import into a debug build by writing the main file into `databases/thumbkey` (remove
  stale `-wal`/`-shm`) and launching `MainActivity` once so Room runs the migrations.
  Older exports (schema < current) migrate fine; verify `pragma user_version` afterwards.
- To apply a foreign export value-by-value (and find values that break rendering), use
  `apply_stepwise.py` in `~/src/github/thumb-key-phone-backup-<date>/` on poppy: it starts
  from the fork's own fresh DB and copies one column per push/screenshot cycle.
- Backup of the phone's 5.1.17 export (schema 28):
  `~/src/github/thumb-key-phone-backup-2026-12-27/` on poppy (`thumbkey_v28.db`,
  `phone_settings.json` with decoded values, `shots/`).

## Fork conventions

- `upstream` = dessalines/thumb-key, `origin` = this fork. Sync with `git fetch upstream
  && git merge upstream/main`; resolve, rebuild, test. Never `git add -A`; stage the
  exact files. Keep commits small with a sentence-case subject and a *why* in the body.
- Kotlinter runs on every build; upstream style is trailing commas, one arg per line
  when they don't fit, `// comment` after the layout entry explaining the language.
- New layouts: copy an existing `KB_<LANG>_*.kt`, register it at the **end** of
  `KeyboardLayout` (ordinal rule above), add the string resource, and check that the
  settings screen lists it.
