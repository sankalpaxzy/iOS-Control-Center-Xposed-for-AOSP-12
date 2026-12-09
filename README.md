# iOS-16-style Control Center — LSPosed module for LineageOS 19 (Android 12)

Recreates the **iOS 16 control-center layout** inside your LineageOS Android 12 SystemUI:
pull down the shade and quick settings are replaced by a single-page control center
over a **translucent black background (default 40 %, adjustable) with no blur behind it**,
tuned for **1080 x 1920** phones. It deliberately shows **no time, date or battery** —
your status bar already draws those — so the panel starts directly with the content.

Icons are loaded live from the **ROM's own resources** and the names match exactly
what stock A12 ships *and* what **Iconify's icon-pack overlays replace**
(`IconifyComponentIPAS*.overlay` / `IconifyComponentIPSUI*.overlay`), so an installed
Iconify icon pack themes the tiles automatically — nothing is replaced or bundled.

Built and verified against the LineageOS 19 `SystemUI` source you supplied
(`com.android.systemui.qs.QSPanel`, `QSContainerImpl`, `BlurUtils`,
`NotificationShadeWindowControllerImpl`).

---

## What you get (mirrors the iOS 16 reference screenshot)

| Element | Detail |
|---|---|
| Background | Translucent black scrim, 0–95 % opacity (default 40 %), rounded corners, **no blur** |
| **No header** | No clock / date / battery / network-speed row — the status bar already draws them |
| Row 1 | **2 × 2 connectivity circles** (airplane, cellular data, Wi-Fi, Bluetooth) + tall **media card** (track title + prev / play / next) |
| Row 2 | **Portrait-lock + hotspot squircles** and the wide **Focus pill** (Do-Not-Disturb) on the left; two **vertical sliders** (brightness, volume) side by side on the right |
| Rows 3–4 | **4 × 2 shortcut squircles**: flashlight, timer, calculator, camera, location, dark mode, screenshot, low-power mode |
| Icons | ROM drawables resolved at runtime — names picked so **Iconify icon packs (RRO overlays) theme them**; canvas glyph fallback only for names the ROM doesn't ship |
| Colors | iOS palette: blue Wi-Fi/BT, green data/hotspot, orange airplane, red rotation lock, indigo Focus, yellow low-power |
| Animations | Color-crossfade activation (300 ms), icon scale-pop, press scale-down with springy release, ripple, optimistic tap feedback |
| Trigger | Stock pull-down — the control center replaces quick settings inside the shade |
| Collapsed shade | Stock mini tiles hidden (optional) |

Timer opens the clock, calculator and camera launch their apps, screenshot uses the
ROM's `ScreenshotHelper`; long-press a toggle to open the matching settings page.

## How it hooks (Android 12 SystemUI)

1. `QSPanel.setUsingHorizontalLayout(boolean, ViewGroup, boolean)` — called once when
   the shade attaches (`switchTileLayout(true)`). After it returns, the module hides the
   stock children (tile layout, footer, media host), adds `ControlCenterView`, zeroes
   the QSPanel padding and the QS scroll view's collapsed-header inset.
2. `QSPanel.setBrightnessView(View)` — the stock brightness slider is hidden; the module
   renders its own.
3. `QuickQSPanel` (subclass of `QSPanel`) — its mini tiles and footer actions are hidden.
4. **No blank strip on top:** `QSContainerImpl.updateResources()` pads the QS scroll view
   with `Utils.getQsHeaderSystemIconsAreaHeight()` (the collapsed-header offset) — that
   inset survived even with the header hidden and was the "space at the top". Every
   `updateResources` overload is hooked to re-zero the inset afterwards, and
   `ControlCenterView` re-asserts it on every layout pass. `QSPanel.updateResources()`
   is hooked too so the stock `qs_panel_padding_top` never comes back.
5. Blur removal:
   * `BlurUtils.blurRadiusOfRatio()` → always `0`
   * `BlurUtils.applyBlur()` → radius forced to `0`
   * `BlurUtils.supportsBlursOnWindows()` → `false`
   * `NotificationShadeWindowControllerImpl.setBackgroundBlurRadius(int)` → `0`
6. Tile functionality runs inside the SystemUI process, so it inherits SystemUI's
   privileged permissions (Wi-Fi/BT/data/hotspot/night light/battery saver/flashlight).
7. Stock icons are resolved with `Resources.getIdentifier` inside the SystemUI
   process. Icon names are chosen to overlap with Iconify's overlay sets:
   framework `ic_wifi_signal_4`, `ic_signal_cellular_4_4_bar` (IPAS) and SystemUI
   `ic_bluetooth_connected`, `ic_hotspot`, `ic_location`, `ic_cast`, `ic_data_saver`,
   `ic_alarm`, `ic_volume_media`, `ic_screenrecord`, `ic_qs_sync`,
   `ic_qs_battery_saver`, `ic_brightness_full` (IPSUI). Screenshot uses the ROM's own
   `ScreenshotHelper`; Location / battery saver use the same hidden APIs the stock
tiles use.

## Build

Requirements: Android Studio (Giraffe or newer recommended; older IDEs back to
Electric Eel also work) with an Android SDK platform 33+ installed. **JDK 17 or
JDK 21** — either works.

The project uses **Gradle 8.9 + AGP 8.5.2**. The Gradle wrapper downloads the
distribution automatically on first sync. This combination runs fine on both
JDK 17 and JDK 21, so the IDE's *Gradle JVM* setting no longer causes sync
failures (the old Gradle 7.6.4 setup crashed Android Studio versions that
check Gradle/JDK compatibility with `NoSuchElementException` in
`GradleJvmSupportMatrix`).

```bash
# from the project root
./gradlew :app:assembleRelease   # or open in Android Studio and Build > Build APK(s)
```

APK: `app/build/outputs/apk/release/app-release-unsigned.apk`
Sign it (debug signing works fine for local use):

```bash
apksigner sign --ks ~/.android/debug.keystore \
  --ks-pass pass:android app-release-unsigned.apk
```

## Install & enable

1. Install the APK (signed).
2. Open **LSPosed** → Modules → enable *ColorOS Control Center*.
3. Scope: **Android SystemUI** (pre-declared in the manifest).
4. Reboot (or restart SystemUI) once so the module loads.
5. Pull down the shade — enjoy the ColorOS control center.

Tweaks (open the app's launcher icon):

* Background opacity 0–95 % (default 40 %)
* Disable background blur (on by default — this is the "no blur" guarantee)
* Show/hide brightness slider, stock mini tiles, stock shade header

Settings apply on the **next pull-down** — no reboot needed.

## Notes & troubleshooting

* **"Unable to find method DependencyHandler.module"** — that error means the project
  was synced with a *local* Gradle older than 7.5 instead of the wrapper. Fix:
  File > Settings > Build, Execution, Deployment > Build Tools > Gradle and set
  *Gradle from: gradle-wrapper.properties* (or *Use Gradle from: wrapper*), then
  re-sync. If a stale daemon is also involved: `./gradlew --stop` (or kill all
  Java processes) and re-sync.
* **`NoSuchElementException` at `GradleJvmSupportMatrix` during sync** — an IDE
  bug where the Gradle/JDK compatibility check crashes (typically Gradle 7 + a
  JDK the checker doesn't pair with it, e.g. JDK 21 picked up from a global
  `~/.gradle/gradle.properties` `org.gradle.java.home` override or a stale
  daemon). This project is now on Gradle 8.9 / AGP 8.5.2 which supports JDK 17
  and 21 alike, so the crash is gone. If you ever see it again: run
  `./gradlew --stop`, check `~/.gradle/gradle.properties` for a Java home
  override, and make sure *Gradle from: gradle-wrapper.properties* is selected.
* AGP 8.5.2 needs Android Studio Giraffe or newer. On an older IDE, either
  update the IDE or downgrade both `build.gradle` classpath and wrapper together
  (AGP 7.4.2 + Gradle 7.6.4, on JDK 17 only).
* The module is written for the LineageOS 19 (Android 12) SystemUI source you
  provided. Hook points match those exact classes. A different SystemUI version may
  need adjustments.
* If nothing appears: check the LSPosed log for `[ColorOS CC]` lines. Common causes:
  module not enabled, scope missing, or SystemUI not restarted after enabling.
* If tiles stay gray: some ROM builds hide the reflective `@SystemApi`s
  (`setDataEnabled`, `isWifiApEnabled`, `setNightModeActivated`, `setPowerSaveMode`);
  the module falls back to Settings writes where possible and never crashes the shade.
* The shade scrim behind the panel is stock behavior (the wallpaper dims when you pull
  down); the module's own background opacity is controlled separately in settings.
* Hotspot/night-light/battery-saver tiles depend on hidden framework APIs being callable
  from the SystemUI process — they degrade gracefully if a ROM blocks them.

## Project layout

```
ColorOSControlCenter/
├── app/                        # the LSPosed module
│   └── src/main/java/com/coloroscc/module/
│       ├── ControlCenterModule.java   # Xposed hook entry (QS injection, no-blur)
│       ├── CCSettingsActivity.java    # settings app (opacity, toggles)
│       ├── ui/                        # ControlCenterView, tiles, slider, icons
│       └── tiles/TileManager.java     # state + toggles, media keys, ringer, data usage, battery
└── xposed-api/                 # compile-only stubs of the legacy Xposed API
```

## If the control center does not show up (device debugging)

The module logs every step to the LSPosed log. Open **LSPosed Manager → Logs**
(LSPosed tab, not the system log) and filter for `[ColorOS CC]`:

| Log line you see | Meaning |
|---|---|
| `Module loaded in com.android.systemui` | hooks installed fine |
| `RemotePreferences initialized (live settings sync enabled)` | settings bridge to the module app is up |
| `pref changed: <key>` | a setting was changed in the module app and was applied live |
| `Injecting ColorOS control center into QSPanel` | QS injection started |
| `CC: content built OK (shortcuts=8)` | the whole view tree was built |
| `ColorOS control center injected OK` | view attached to the stock panel |
| `CC: buildContent FAILED` + stack trace | exact line that broke — send this log |
| `ControlCenterView construction FAILED - stock QS kept` | construction failed; stock QS stays usable |

No `[ColorOS CC]` lines at all means the module did not load: check that it is
enabled in LSPosed, that the scope includes **System UI**, and that the newly
built APK (versionCode 5) actually replaced the previous install
(`adb shell dumpsys package com.coloroscc.module | grep version`).

Changes in v3.1 (top space root cause, ROM-exact icons, media card layout):
- **the top blank strip is now actually fixed.** v3.0 zeroed the panel
  paddings only at injection time and on `updateResources()` — but the real
  culprit is `QSPanel.updatePadding()`, which re-applies
  `qs_panel_padding_top` (48dp!) on **every panel re-attach**: each
  `setUsingHorizontalLayout()` call (which fires on every
  `switchTileLayout(true)` from the controller, i.e. after unlocking,
  rotating, or any config change) runs
  `updateMargins() -> updatePadding()` and silently restores the strip.
  v3.1 hooks `QSPanel.updatePadding()` itself, so every restore path is
  closed, and `ControlCenterView` re-zeroes the QSPanel padding on every
  layout pass as a belt-and-suspenders measure;
- **tile icons use the exact resources the stock QS tiles use.** Verified
  against the LineageOS 19 sources: `AirplaneModeTile` → framework
  `ic_qs_airplane`, `BluetoothTile` → framework `ic_qs_bluetooth`,
  `RotationLockTile` → framework `ic_qs_auto_rotate`, `DndTile` →
  `ic_qs_dnd`, `FlashlightTile` → `ic_qs_flashlight`, `UiModeNightTile` →
  `ic_qs_ui_mode_night`, `BatterySaverTile` → `ic_qs_battery_saver`
  (all `com.android.internal.R.drawable.*`). These framework `ic_qs_*`
  names are exactly what Iconify's icon-pack overlays replace — resolving
  them (v3.0 resolved look-alike SystemUI names or fell back to canvas
  glyphs) is what makes airplane / bluetooth / rotate / Focus / flashlight /
  dark / low-power now render with your Iconify icons. Screenshot got
  framework `ic_screenshot`; calculator keeps the canvas glyph (no stock
  drawable exists);
- **media player card layout fixed:** the prev / play / next buttons were
  hugging the card's bottom-left with a large dead gap. Each button now sits
  centered in its own equal-width third of the card (evenly spread), and the
  controls row takes all height below the title and centers vertically —
  matching the reference. The card self-sizes square until the height-sync
  pass runs, so there is no first-frame collapse.

Changes in v3.0 (iOS 16 layout, no header, Iconify icons, no top space):
- **iOS-16-style single page** replacing the old ColorOS two-page layout:
  2 × 2 connectivity circles + tall media card, portrait-lock/hotspot squircles
  + Focus pill, two **vertical** brightness/volume sliders, 4 × 2 shortcut grid
  (flashlight, timer, calculator, camera, location, dark mode, screenshot,
  low-power). Sizes are weight-driven, so it scales to 1080 × 1920 and any other
  resolution; media card / Focus pill / slider heights sync to the square tiles
  in one post-layout pass;
- **no header at all** — no time/date/battery/network row (the status bar
  already draws them), no settings/power circles;
- **Iconify icon-pack icons actually apply now:** the old build requested icon
  names this ROM never ships, so most tiles fell back to hand-drawn canvas
  glyphs. Tile icon names now match both the LineageOS 19 resources *and*
  Iconify's `IPAS`/`IPSUI` overlay sets (checked against Iconify's overlay
  sources), so Wi-Fi/cellular/hotspot/location/alarm/volume/battery-saver/
  data-saver/screen-record/etc. render with your installed pack; remaining
  names (airplane, rotate, DND, flashlight, dark) use the ROM's own drawables
  and fall back to canvas glyphs only if missing;
- **the top blank strip is gone for good:** besides hiding
  `QuickStatusBarHeader`, the module now zeroes the QS scroll view's
  `getQsHeaderSystemIconsAreaHeight()` top inset (re-applied by every
  `QSContainerImpl.updateResources` call — hooked) and the stock QSPanel
  padding (`qs_panel_padding_top`, restored by `QSPanel.updateResources` —
  also hooked). `ControlCenterView` re-asserts both on every layout pass;
- iOS color palette (blue/green/orange/red/indigo/yellow) replaces the ColorOS
  green accents.

Changes in v2.3 (icon packs + stock header cleanup):
- **Iconify / RRO icon-pack support:** tile icons are no longer force-tinted
  white. They are drawn exactly as the ROM resource provides them, so icon
  packs installed as runtime-resource overlays (Iconify's SystemUI icon packs,
  media player icons, etc.) now show their real colors; on/off state is shown
  with icon alpha (70 % / 100 %). Applies to tiles, the ringer pill, header
  circles and media buttons. The page-2 shortcut circles now resolve ROM
  icons too (`ic_device_display`, `ic_volume_media`, ...) instead of canvas
  glyphs. Brightness/volume knob icons keep their contrast tint on the light
  slider knobs;
- **Stock shade header hidden:** the old `QuickStatusBarHeader` layers above
  the QS scroll view and reserves layout height in `QSContainerImpl`
  (`expansion * (height - headerHeight) + headerHeight`) - that was the
  lingering stock edit/power/settings row and the "space on top for a while".
  The module now sets it GONE (verified against this ROM's `qs_panel.xml`:
  QSPanel -> NonInterceptingScrollView -> QSContainerImpl, header id
  `header`), which hands the control center the full height. Toggleable
  live: "Hide stock shade header" in the module app.

Changes in v2.2 (Iconify-style live settings sync):
- settings are now served to SystemUI through the module's
  `CCPrefsProvider` + the `remotepreferences` library (exactly how Iconify
  does it): change a setting in the module app and the open shade updates
  instantly - no reboot, no re-pull. `bg_alpha` just repaints the scrim,
  layout prefs rebuild the whole tree in place;
- works regardless of file permissions and before the first unlock after
  reboot (device-protected storage + direct-boot aware provider), with
  `XSharedPreferences` kept as a fallback and hard defaults as the last
  resort;
- the settings app migrates old settings to device-protected storage once.

Changes in v2.1 (fixes the "v2 never showed up" bug):
- **Root cause (from the 2026-12-09 LSPosed log):** `BaseTileView`'s
  constructor called the *virtual* `applyFraction(0f)`. Java dispatched that
  call to `LargeTileView.applyFraction`, which touches `mTitle`/`mSubtitle`/
  `mIconCircle` — fields that are still `null` while `super()` runs. The
  resulting `NullPointerException` (`LargeTileView.java:101`) made
  `buildContent` fail on every QS injection, so the module kept the stock QS
  every time. The line is now removed (inactive visuals are painted directly,
  each subclass calls `applyFraction(mFraction)` at the end of its own
  constructor) and both subclasses null-guard their overrides;
- new offline **constructor smoke test** (`work/stubs/CtorSmoke.java`, run by
  `scripts/build_cc.sh`): it constructs the real `SmallTileView`,
  `LargeTileView` and the full `ControlCenterView` on the desktop stubs. The
  old AWT preview only *draws a picture* of the control center and never built
  the views, which is why this crash was invisible offline;
- `XSharedPreferences` "reload failed" noise is now logged once: on first run
  the prefs file does not exist until you save a setting in the module app
  once (defaults — 40 % opacity — are used meanwhile).

Changes in v2.0:
- verified every hook + icon name against the ROM's own SystemUI source;
- hotspot toggle now uses the ROM's own `TetheringManager.startTethering` path
  (with legacy fallbacks), matching `HotspotControllerImpl`;
- ringer / Wi-Fi / airplane / dark-mode / power icons now resolve to the actual
  drawables this ROM ships (`ic_volume_ringer*`, `ic_statusbar_wifi`,
  `ic_lock_airplane_mode_enabled`, `ic_qs_ui_mode_night`, `ic_settings_power`);
- versionCode bumped to 2 so the build reliably replaces an older install;
- stage-by-stage logging + construction failure now falls back to stock QS.
