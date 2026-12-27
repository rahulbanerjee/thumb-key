# Workflow: edit on `top`, build on `poppy`, verify on devices

Same two-host loop as the Olauncher fork (see `~/src/github/Olauncher/docs/workflow.md`);
this doc records what differs for Thumb-Key. `AGENTS.md` is the reference for commands,
serials and gotchas; this is the sequence.

| Role | Host | Has |
|---|---|---|
| Edit | **top** (`~/src/github/thumb-key`) | the repo, agent/editor tooling, ssh to poppy |
| Build | **poppy** (`~/src/github/thumb-key`) | Android Studio JBR (`/opt/android-studio/jbr`), SDK (`~/Android/Sdk`), Gradle, `adb`, both devices |
| Verify | Emulator `Pixel_8a_API_36` (`emulator-5554`) | debug build is default IME; hardware keyboard attached |
| Verify | Pixel 8a (real, wireless adb over Tailscale, `100.91.160.100:<port>`) | release thumb-key is default IME; debug build installed side-by-side |

Two separate clones; nothing reaches poppy until rsynced. Keep both at the same commit.

## 0. Check state

```bash
git status --short && git rev-parse --short HEAD
ssh poppy 'cd ~/src/github/thumb-key && git status --short && git rev-parse --short HEAD && ~/Android/Sdk/platform-tools/adb devices'
```

The Pixel's port changes; whatever `adb devices` lists as `100.91.160.100:<port>` is the
serial to use. `emulator-5562 offline` is expected.

## 1. Edit on top

Grep first (`AGENTS.md` table). Remember the **ordinal rule**: new enum entries go at the
end; a new layout goes at the end of `utils/KeyboardLayout.kt`.

## 2. Sync to poppy

```bash
rsync -a --delete \
  --exclude build --exclude .gradle --exclude .git \
  --exclude local.properties --exclude run-build.sh --exclude 'app/schemas' \
  ~/src/github/thumb-key/ poppy:src/github/thumb-key/
ssh poppy 'cd ~/src/github/thumb-key && git status --short'
```

`app/schemas/` is written by every build (KSP `room.schemaLocation`) and is git-ignored;
don't ship it either way. The pre-ff guard from the Olauncher doc applies unchanged
(compare blobs against `origin/main`, not `git diff`).

## 3. Build + lint on poppy

```bash
ssh poppy 'cd ~/src/github/thumb-key && export JAVA_HOME=/opt/android-studio/jbr \
  && ./gradlew --no-daemon -q assembleDebug lintKotlin 2>&1 | grep -v "^w:" | tail -15; echo "exit=${PIPESTATUS[0]}"'
```

Cold builds download Gradle 9.9.4 / AGP and can take several minutes; warm ones ~1 min.
There are no unit tests to run. Check `app/build/outputs/apk/debug/app-debug.apk` mtime.

## 4. Install on the emulator and exercise the keyboard

```bash
ssh poppy 'A=~/Android/Sdk/platform-tools/adb; S=emulator-5554; D=com.dessalines.thumbkey.debug; M=$D/com.dessalines.thumbkey.IMEService; cd ~/src/github/thumb-key
  $A -s $S install -r app/build/outputs/apk/debug/app-debug.apk
  $A -s $S shell -n "ime enable $M; ime set $M"
  $A -s $S shell -n "input keyevent KEYCODE_HOME; am start -n com.android.settings/.homepage.SettingsHomepageActivity"; sleep 2
  $A -s $S shell -n "input tap 540 200"; sleep 6
  $A -s $S shell -n "dumpsys input_method | grep -m1 mImeWindowVis"      # must be 3
  $A -s $S exec-out screencap -p > /tmp/shot.png'
scp -q poppy:/tmp/shot.png /tmp/shot.png
```

- `mImeWindowVis=1` means bound but not drawn. Causes seen so far: the package was
  force-stopped while selected (fix: `ime set` Gboard, then back), or
  `show_on_screen_keyboard=0` with the emulator's hardware keyboard (fix: set it to 1 —
  the fresh install does that by itself; a phone export does not).
- Type with `input tap` / `input swipe` on key centres and read the field back with
  `uiautomator dump /sdcard/ui.xml` + `grep -o 'text="[^"]*"'`. Key centres depend on the
  active layout/theme; take a screenshot first and multiply preview coords by 1.2.

## 5. Share the screenshot

`poppy:~/src/github/thumb-key-shots/`, served by `./serve.sh` on **port 6567** (6565 is
Olauncher's; 6566 is blocked by poppy's firewall). Start it if down:

```bash
ssh poppy 'pgrep -f "http.server 6567" >/dev/null || (cd ~/src/github/thumb-key-shots && nohup ./serve.sh > serve.log 2>&1 < /dev/null &); sleep 1; pgrep -af "[h]ttp.server 6567"'
```

URL: **http://100.118.178.89:6567/<file>.png**; naming `NN_<device>_<what>.png`
(`01_emu_thumbkey_default.png`, `50_emu_typed.png`). Start a new numbering per topic;
don't `pkill -f` the server from an ssh one-liner (it kills the ssh shell).

## 6. Pull / apply settings

Phone → poppy (release build, use the app's own export; phone must be unlocked):

```bash
ssh poppy 'A=~/Android/Sdk/platform-tools/adb; P=100.91.160.100:<PORT>
  $A -s $P shell -n "am start -n com.dessalines.thumbkey/.MainActivity --es startRoute backupAndRestore"; sleep 3
  $A -s $P shell -n "input tap 319 378"; sleep 4          # Backup database
  $A -s $P shell -n "input tap 926 2274"; sleep 5          # SAVE in Downloads
  $A -s $P shell -n "ls -la /sdcard/Download/*thumb-key*"
  $A -s $P pull /sdcard/Download/<date>-thumb-key.zip ~/src/github/thumb-key-phone-backup-<date>/'
```

Poppy → emulator (debug build, direct file write):

```bash
ssh poppy 'A=~/Android/Sdk/platform-tools/adb; S=emulator-5554; D=com.dessalines.thumbkey.debug; G=com.google.android.inputmethod.latin/com.android.inputmethod.latin.LatinIME; M=$D/com.dessalines.thumbkey.IMEService
  $A -s $S push thumbkey_v28.db /data/local/tmp/thumbkey >/dev/null
  $A -s $S shell -n "ime set $G; am force-stop $D"
  $A -s $S shell -n "run-as $D sh -c \"cd databases && rm -f thumbkey* && cat /data/local/tmp/thumbkey > thumbkey\""
  $A -s $S shell -n "ime set $M"
  $A -s $S shell -n "am start -n $D/com.dessalines.thumbkey.MainActivity"; sleep 5   # Room migrates
  $A -s $S shell -n "am force-stop $D; run-as $D cat databases/thumbkey" > after.db'  # verify user_version
```

To find which value of a foreign export breaks something, use
`~/src/github/thumb-key-phone-backup-<date>/apply_stepwise.py` (fresh fork DB as base,
one column per cycle, stops at the first failure, screenshots each step).

## 7. Stop and ask before touching the Pixel

Report what was verified on the emulator, then on "go":

```bash
ssh poppy 'A=~/Android/Sdk/platform-tools/adb; P=100.91.160.100:<PORT>; D=com.dessalines.thumbkey.debug; M=$D/com.dessalines.thumbkey.IMEService; cd ~/src/github/thumb-key
  $A -s $P install -r app/build/outputs/apk/debug/app-debug.apk        # side-by-side
  $A -s $P shell -n "ime enable $M"                                      # user switches manually
  ...push DB as in step 6 (databases/ exists only after first launch)...'
```

Never `ime set` on the phone and never uninstall `com.dessalines.thumbkey` — the user
switches IMEs by hand and keeps the release build as fallback.

## 8. Commit and push (on explicit request only)

Stage exact files, sentence-case subject, body says why, `git push origin main`; sync poppy
per step 2 so both clones end on the same commit.

## Cheat sheet

```bash
# sync
rsync -a --delete --exclude build --exclude .gradle --exclude .git --exclude local.properties --exclude run-build.sh --exclude app/schemas ~/src/github/thumb-key/ poppy:src/github/thumb-key/
# build
ssh poppy 'cd ~/src/github/thumb-key && export JAVA_HOME=/opt/android-studio/jbr && ./gradlew --no-daemon -q assembleDebug lintKotlin 2>&1 | grep -v "^w:" | tail -15; echo "exit=${PIPESTATUS[0]}"'
# emulator: install, select IME, open a text field, screenshot
ssh poppy 'A=~/Android/Sdk/platform-tools/adb; S=emulator-5554; D=com.dessalines.thumbkey.debug; cd ~/src/github/thumb-key && $A -s $S install -r app/build/outputs/apk/debug/app-debug.apk && $A -s $S shell -n "ime enable $D/com.dessalines.thumbkey.IMEService; ime set $D/com.dessalines.thumbkey.IMEService; input keyevent KEYCODE_HOME; am start -n com.android.settings/.homepage.SettingsHomepageActivity" && sleep 2 && $A -s $S shell -n "input tap 540 200" && sleep 6 && $A -s $S exec-out screencap -p > /tmp/shot.png' && scp -q poppy:/tmp/shot.png /tmp/shot.png
# publish
scp -q /tmp/shot.png poppy:~/src/github/thumb-key-shots/NN_emu_what.png && curl -s -o /dev/null -w "HTTP %{http_code}\n" http://100.118.178.89:6567/NN_emu_what.png
```
