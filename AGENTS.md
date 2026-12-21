# Project guidance for AI coding agents

## Project
This is the public OpenLauncher Android project. Treat its checked-in source as the implementation source of truth.

## Working rules
- Before changing code, inspect the relevant modules, Gradle configuration, Android manifest and
  existing architecture.
- Prefer small, reviewable changes. Explain the plan before multi-file refactors.
- Do not silently change package IDs, signing, min/target SDK, Gradle/AGP/Kotlin versions, or app permissions.
- Preserve offline-first behaviour and compatibility with aftermarket Android head units, including older Android versions where the project supports them.
- Unit tests exist for the TPMS wire protocol, the low-pressure alarm decision
  (`TpmsAlarmLogicTest.kt`) and the chime cadence (`TpmsChimeCadenceTest.kt`)
  (`app\src\test\java\com\openlauncher\app\tpms\`)
  and for the multi-page widget grid engine — placement, page resize guards, duplicate
  instance ids, legacy migration (`app\src\test\java\com\openlauncher\app\data\GridLayoutTest.kt`;
  the engine itself lives in `app\src\main\java\com\openlauncher\app\data\GridLayout.kt`, framework-free);
  and for the two weather backends' response → `WeatherState` mapping plus the met.no
  symbol-code → WMO translation (`app\src\test\java\com\openlauncher\app\data\WeatherForecastParseTest.kt`;
  pure DTOs, no network);
  and for the Now Playing artwork-contrast decision — average luminance vs the dim
  overlay threshold (`app\src\test\java\com\openlauncher\app\ui\widget\NowPlayingContrastTest.kt`;
  internal pure helpers in `NowPlayingWidget.kt`);
  and for the Now Playing queue/highlight/inline-layout/volume helpers — queue
  current-row highlight, inline-queue ≥4×4 gate, volume-percentage rounding
  (`app\src\test\java\com\openlauncher\app\ui\widget\NowPlayingQueueTest.kt`) plus the
  shuffle custom-action matcher (`app\src\test\java\com\openlauncher\app\model\NowPlayingCustomActionTest.kt`,
  helper `findShuffleActionIndex` in `model\NowPlayingState.kt`);
  and for the device-diagnostics report's pure helpers — head-unit vendor-package
  classification and sensor-type naming (`app\src\test\java\com\openlauncher\app\data\DeviceInfoReportTest.kt`;
  pure helpers split out of `data\DeviceInfoReport.kt`; the Context-driven collector in
  `data\DeviceInfoCollector.kt` is device-verified only);
  and for the sidebar GPS status icon's strength mapping — satellites-used-in-fix tiers
  plus the accuracy fallback (`app\src\test\java\com\openlauncher\app\data\GpsStrengthTest.kt`;
  pure `data\GpsStrength.kt`; the GnssStatus plumbing in `util\LocationCompassManager.kt`
  is device-verified only);
  and for the APP OVERLAY (freeform PiP) card's pure decision helpers — launch-mode chain,
  card-rect math, AOSP bundle-key constants, launch-log ring buffer
  (`app\src\test\java\com\openlauncher\app\ui\widget\PipFreeformTest.kt`;
  framework-free helpers in `ui\widget\PipFreeform.kt`; the Context/ActivityOptions launch chain
  in `ui\widget\PipWidget.kt` is device-verified only); plus the device report's freeform verdict /
  resizability / su-summary helpers (`DeviceInfoReportTest.kt`);
  and for the APP EMBED card's pure decision core — engine-chain order, system-uid/API(29+)/perms
  gates, API-30 `MANAGE_ACTIVITY_STACKS` vs API-31 name, fully-on-screen embed-rect rule
  (multi-page pagers lay off-page cards out off-screen), never-dead-tap fallback, log ring
  (`app\src\test\java\com\openlauncher\app\ui\widget\TaskEmbedTest.kt`; framework-free
  `ui\widget\TaskEmbed.kt`; the reflective engine `ui\widget\TaskEmbedEngine.kt` is
  device-verified only — see `docs\float-window-research.md` §G for the ROM dex ground truth:
  this SPD fork's framework.jar has NO ActivityView/LaunchCookie/SurfaceControlViewHost but DOES
  have `android.window.TaskEmbedder` + `TaskOrganizerTaskEmbedder` + `VirtualDisplayTaskEmbedder`
  + `TaskOrganizer` whose `ITaskOrganizer.onTaskAppeared` hands the task leash SurfaceControl
  directly — all hiddenapi-BLOCKED but uid-1000-exempt, reached by reflection via a dynamic-Proxy
  `TaskEmbedder$Host` over the card view);
  and for the MULTI-EMBED per-card assignment rules (several EMBED cards, each its own app;
  legacy `embed_app_package` = fallback for cards without a per-card entry) — pure
  `embedPackageFor` + serialize/parse in `data\AppSettings.kt`
  (`app\src\test\java\com\openlauncher\app\data\EmbedAssignmentTest.kt`);
  and for the tyre-card phone web server's wire contract - hotspot-AP host picking, request-line
  parsing, the `/tpms.json` payload (raw kPa + display value, null-not-zero for unknown wheels,
  staleness, the shared `alarmingWheels` verdict, dot-decimal numbers), routing incl. the
  CSP-critical `/theme.css` + `/app.js` asset routes, and accent-token injection with hex
  sanitising (`app\src\test\java\com\openlauncher\app\tpms\TpmsWebReportTest.kt`; pure
  `tpms\TpmsWebReport.kt`; the `ServerSocket` transport `tpms\TpmsWebServer.kt` and the PWA
  assets under `app\src\main\assets\tpmsweb\` are device-verified only);
  and the MAP (LIVE) card's pure helpers — OSM user-agent, accuracy-tiered initial zoom,
  `geo:` handoff URI, lat/lon format
  (`app\src\test\java\com\openlauncher\app\ui\widget\MapCardLogicTest.kt`; pure `ui\widget\MapCardLogic.kt`;
  the osmdroid `AndroidView` card body in `ui\widget\MapNativeWidget.kt` is device-verified on the
  real SPD unit 2026-11-18 (real Mapnik tiles over unit Wi-Fi + green GPS position dot at the unit's
  location). Gotchas from the prototype: keep the card's controls inside the native view subtree —
  classic AndroidView draws views OVER sibling Compose overlays — and Material Button inflation
  crashes under the launcher's DeviceDefault theme).
  JVM only, no device. No `app\src\androidTest` sources. Run them locally with
  `java -cp gradle\wrapper\gradle-wrapper.jar org.gradle.wrapper.GradleWrapperMain :app:testDebugUnitTest`
  and build with the same wrapper plus `:app:assembleDebug` (this checkout has no `gradlew.bat`).
  CI (`.github\workflows\build-apk.yml`) runs both on every push/PR.
  Report exactly what was and was not verified.
- Install and drive the app over adb (`:app:installDebug`, then
  `am start -n com.openlauncher.app/.MainActivity`). The local AVD is an API 37 phone, not a head
  unit: it has no vehicle bus, no MCU broadcast service and no real GPS. Emulator results never
  prove a car-hardware feature works.
- Do not invent hardware protocols. For USB/serial/HID devices, inspect USB descriptors and real captured traffic before implementing a decoder.
- For TPMS, separate device discovery/transport, protocol decoding, sensor state, persistence, alarms, and UI. Handle permission denial, unplug/replug, reconnect, malformed packets, stale readings, and sensor-ID learning.
- Keep Car Nebula decompiled material in the sibling `reference\car-nebula-decompiled` folder. It is reference material only. Do not copy proprietary source, assets, keys, or code into this project. Reimplement behaviours independently and respect applicable licences and rights.
- Never commit decompiled files, APKs, credentials, local model files, logs containing personal data, or hardware captures with identifying information.
- Before editing, inspect `git status` and preserve the user's uncommitted work.

## Branch model and test APKs (set up 2026-11-08, on fork `MarcelQ/openlauncher`)
- `dev` = default integration branch; day-to-day feature work goes here (direct pushes allowed).
  `main` = stable; updated only by merging `dev` via PR (branch protection: no direct/force pushes).
  Upstream `origin` is still `dw2lam/openlauncher` (fetch with `git fetch origin`).
- Never commit APKs (see working rules). Installable debug APKs live in GitHub Releases as rolling
  prereleases, updated by CI on every push: tag `dev-latest` (asset `openlauncher-dev-debug.apk`) and
  tag `main-latest` (asset `openlauncher-main-debug.apk`). For other branches, CI uploads an
  `apk-<branch>-<sha>` workflow artifact (requires GitHub login to download).
- Download straight onto a head unit:
  `https://github.com/MarcelQ/openlauncher/releases/download/dev-latest/openlauncher-dev-debug.apk`
- Installing a debug APK makes the app a HOME candidate on the head unit; if that is not wanted,
  revert with `adb shell cmd package set-home-activity <previous launcher>`.
- **Debug signing is shared**: CI and local debug builds sign with `keystore\debug.keystore`
  (untracked — gitignored; CI restores it from the Actions secret `DEBUG_KEYSTORE_B64`). This is
  what lets rolling-release APKs update each other on the device — Android refuses installs over a
  different signature. Release signing remains unset (no release keystore anywhere). If the local
  copy is lost, regenerate with the keytool command documented in `app\build.gradle.kts` and re-set
  the secret (`gh secret set DEBUG_KEYSTORE_B64 --repo MarcelQ/openlauncher`). Never commit it.
  Devices still running an APK signed with an older throwaway debug key need ONE manual uninstall
  before a shared-key build installs.
- **Privileged experiment build (`aospDebug` build type, added 2026-11-17)**: for head units whose
  ROM silently downgrades freeform launch requests to fullscreen (the real SPD unit does, even with
  `enable_freeform_support`/`force_resizable_activities` = 1 and a reboot — the vendor fork strips
  the check for normal apps). The `android:sharedUserId` in `AndroidManifest.xml` is a placeholder:
  empty in debug/release, `android.uid.system` only in `aospDebug` (applicationId
  `com.openlauncher.app.aosp`, coexists with the normal app, no uninstall needed; the
  `src\aospDebug\AndroidManifest.xml` merger overlay strips its HOME/USB intent-filters
  (`tools:node="removeAll"`) and renames it "Open Launcher AOSP-TEST" so it is a plain
  drawer-launchable app — SPD launchers hide HOME apps and two identically-named launchers
  confused the 2026-11-17 test). Signed with the
  **public AOSP testkey** via `keystore\platform.jks` (alias `platform`, store/key passwords
  `android`; gitignored; CI restores it from Actions secret `AOSP_PLATFORM_KEYSTORE_B64`; recreate
  from the public testkey files `build/target/product/security/platform.{pk8,x509.pem}` on the
  aosp-mirror `platform_build` repo: DER PKCS8 + PEM cert → JKS via keytool/JDK, NEVER from
  `reference\car-nebula-decompiled`). CI publishes rolling prerelease `aosp-test-latest`
  (asset `openlauncher-aosp-test-debug.apk`) on dev pushes; the in-app updater must never offer this
  channel (signature mismatch with the normal app). Reading of the experiment: install SUCCEEDS =
  the ROM platform is signed with the public AOSP testkey → launcher runs as uid 1000, hidden-API
  `setLaunchWindowingMode` and `ACTIVITY_EMBEDDING` become available; install fails with
  `INSTALL_FAILED_SHARED_USER_INCOMPATIBLE` = ROM uses a private key, this path is closed.
  **VERDICT on the dev's SPD trinket unit (2026-11-17): install via the unit's browser failed with
  "App not installed" → private key → the privileged path is CLOSED on this unit** (DEFINITIVE
  2026-11-18 from the local capture: `framework-res.apk` + `SettingService.apk` in
  `reference\unit-20261118\` are platform-signed by `CN=release, OU=Zhantang, O=Zhantang` SHA-256
  `5304915c4bb7baca…2888cb7` (Zhantang = the solution vendor) — NOT the AOSP testkey
  (`c8a2e9bc…`), so no testkey-based system-uid APK (ours OR the third-party mini-aa
  system-release) can ever install there; cert dumps saved at
  `reference\unit-20261118\props\unit_platform_cert.txt`).
  **SUPERSEDED 2026-11-19 (late): the path RE-OPENS via a leaked BSP private key.** The matching
  `platform.pk8`/`platform.x509.pem` pair for that exact cert is public on GitHub in two unrelated
  leaked SPD/SPRD BSP tool repos (`Transsion-simg2imgTool/simg2imgTool` →
  `tools/SPRC/security/release/`, and `jingpad-bsp/vendor_sprd_tools_ota` →
  `otatool/build/target/product/security/release/`; copies byte-identical). Verified with an
  openssl modulus comparison that the pk8 belongs to the unit's cert, and the same SHA-256 appears
  in Monorail's Dec-2022 disclosure of 10 leaked OEM platform certs used to sign malware (the
  vendor never rotated it). Local copies live OUTSIDE the repo at `reference\unit-20261118\keys\` —
  NEVER commit them, never sign anything for distribution with them (bench testing on the dev's own
  unit only). DONE 2026-11-19: re-signed + installed on the unit — install SUCCEEDED (leaked key
  works end-to-end), and at uid 1000 the ROM no longer downgrades freeform launch (the round-1
  EMBED test showed Maps as a movable window because the engine had not engaged yet, see §G).
  Next step: re-sign the built `app-aospDebug.apk` with
  `apksigner sign --key <pk8> --cert <pem>` and install on the unit → expected uid 1000 →
  app embedding becomes testable via the ROM's OWN embedding stack — NOT mini-aa's
   `TaskOrganizer`+`SurfaceControlViewHost` (SurfaceControlViewHost/ActivityView/LaunchCookie do
   NOT exist on this framework; the dex-verified engine is `android.window.TaskEmbedder` +
   `TaskOrganizerTaskEmbedder`/`VirtualDisplayTaskEmbedder`, see `docs\float-window-research.md`
   §G). Implemented 2026-11-19 as the APP EMBED card: grid type `EMBED_APP`, DataStore key
   `embed_app_package`, reflective engine `ui\widget\TaskEmbedEngine.kt`, pure decisions +
   TaskEmbedLog ring in `ui\widget\TaskEmbed.kt` (JVM-tested). MULTI-EMBED (66baf10): engine
   sessions are a Map keyed by card token; several EMBED cards run concurrently, each assigned
   its OWN app via `embedAppPackages` (WidgetInstance.id → package; legacy key stays the fallback
   for cards without an entry). First session takes the TaskOrganizer engine, additional ones the
   VirtualDisplay engine (server binds default-display tasks to the last organizer registered for
   the mode — peekLast, dex-verified §G; private virtual displays can't collide AND their tasks
   stay RESUMED unfocused = native "prevent the embedded app from stopping" a la mini-aa).
   On non-system builds the card
   degrades to tap-to-open APP OVERLAY behaviour and NEVER auto-launches — gate/fallback/
   Diagnostics ring AVD-proven. **UNIT-PROVEN LIVE 2026-11-19 (rounds 4-6, direct wireless adb, commit 44a1466): Maps + Stremio rendered LIVE in EMBED cards on the SPD unit (mode=multi-window task RESUMED+FOCUSED while the launcher task stays RESUMED — the fork multi-resumes on the default display; vendor top bar stays on top; touch reaches the app, user-confirmed). Key unit facts: DisposableEffect(embedToken) re-key used to self-destruct sessions (fixed: key on Unit); Compose interop never lays out late-added children — forceLayout() the container or the anchor SurfaceView stays 0x0 with no surface; ROM TaskEmbedder members are protected (findMethod walks getDeclaredMethod); this fork has NO ViewRootImpl.getWindow() — use the mWindow field; tap-exclude contract = push the CARD REGION (empty region = launcher eats touches); server ignores setLaunchBounds for mode-6 tasks and base resizeTask(II) is a STUB — the vendor sizing path is notifyBoundsChanged() (Host.getScreenBounds -> offsetTo(0,0) -> WCT.setBounds), now called at onTaskCreated + on resize; only ONE mode-6 task per display is VISIBLE (second launch flips the first visible=false) so extra cards MUST use the VirtualDisplay engine (vdFirst); task-focus grid-relayout churn fixed with settle/grace delays in the widget effects. Full details docs\float-window-research.md §G.1.** Bench queue: two EMBED cards concurrently (second must log `organizer engine busy` -> VirtualDisplay engine) + resize a live card (notifyBoundsChanged re-size). Round-6 APK Taildropped to iphone-15. The re-signed staging copy at
   `reference\unit-20261118\keys\openlauncher-aosp-zhantang-signed.apk` (the release and
  build type stay for other QCM units that may use the public testkey; do not re-litigate this
  unit). Follow-up probe shipped instead: Diagnostics now enumerates the vendor float-window stack
  (`com.spd.floatwindow` activities/receivers + exported flags + main activity). **FINDINGS from the
  unit's 2026-11-17 22:15 report: `com.spd.floatwindow` v11 has ONE exported MainActivity with no
  MAIN/LAUNCHER filter (invisible in app drawers; `getLaunchIntentForPackage` null) and three
  exported receivers (WindowBroadcastReceiver, BluetoothPairBroadcastReceiver,
  LocalChangeBroadcastReceiver — action strings unknown).** Settings.System keys
  `FLOAT_BUTTON_ABS_X/Y`, `SETTINGS_SHORTCUT_FLOAT`, `SIDEBAR_APPS_FLOAT_BUTTON`,
  `SETTING_LRC_FLOAT_WINDOW_MODE` suggest the feature is a draggable on-screen button opening a
  float-window UI. **2026-11-18 FINAL VERDICT (unit adb forensics + pulled-APK dex analysis, full
  writeup in `docs\float-window-research.md`): `com.spd.floatwindow` is BROKEN on this ROM — its
  classes.dex lacks androidx.constraintlayout, so MainActivity AND the service crash-loop
  (`ClassNotFoundException`), and `Settings.Global/hide_error_dialogs=1` hides the crash dialog
  (that was "opens for a second and bounces back"); its exported receivers are only
  BOOT/SCREEN_ON/BLUETOOTH/LOCALE and `FloatWindowService.onStartCommand` takes no extras →
  interop DEAD. The real app-float feature lives in SpdSystemUI (`com.spd.window.shortcut.FloatButtonWindow`
  / `FloatSourceWindow`: 9 hardcoded app buttons doing plain fullscreen `startActivity` handoff,
  plus back/home/power/volume keys), toggled LIVE by `SpdStatusBarViewManager` ContentObservers on
  Settings.System `SETTINGS_SHORTCUT_FLOAT`/`SIDEBAR_APPS_FLOAT_BUTTON` (both 0 on the unit;
  `FLOAT_BUTTON_ABS_Y` = -138 parked off-screen). **2026-11-18 unit correction: third-party apps
  CANNOT write those keys directly — the SPD unit rejects all four with IllegalArgumentException
  ×4 (the "modify system settings"/WRITE_SETTINGS grant covers only allowlisted keys; the vendor's
  own Settings app writes these because `com.spd.setting` has `sharedUserId=android.uid.system`).
  In-app interop shipped instead: that app's EXPORTED `SettingService` AIDL — independent client in
  `util\VendorSettingService.kt` (descriptor com.spd.setting.aidl.ISettingService, putInt tx=26 /
  getInt tx=27, codes 40033/40040 = SHORTCUT_FLOAT_ENABLE/SIDEBAR_APPS_FLOAT_ENABLE; server-side
  GeneralControllerImpl packed-switch base 0x9c41 maps them to exactly the two enable keys). The
  Diagnostics "Toggle Vendor Float Sidebar (Dev)" button = direct writes first (other ROMs), then
  vendor-service fallback, verdict by RE-READING the raw keys, runs on IO (diagScope). Pure helpers
  `vendorSidebarToggleValues` + `vendorSidebarServiceWrites` are JVM-tested. No vendor service code
  exists for the FLOAT_BUTTON_ABS position keys — un-parking needs one `adb shell settings put
  system FLOAT_BUTTON_ABS_Y 160` (adb shell uid is privileged). **PROVEN ON UNIT 2026-11-18 15:56:
  the toggle enabled via the service and SystemUI drew BOTH overlays live over the launcher — the
  draggable circle (FloatButtonWindow: Recent Apps/Clear/Voice/±volume/Home/Back/Mute panel) and
  the app sidebar (FloatSourceWindow: YouTube/Chrome/Navi/Radio app buttons). The enable keys
  persist in Settings.System, so the panels survive reboot; dragging the circle should make
  SystemUI itself re-write the ABS position keys (verify next adb session). AVD remains the
  no-service graceful path only.** The unit's bootloader is ALREADY UNLOCKED (`ro.boot.flash.locked=0`,
  `verifiedbootstate=orange`) and the build is debuggable (`ro.debuggable=1`, `ro.secure=0`,
  `ro.adb.secure=0`) → `adb root` likely works → the remaining route to true floating app windows
  on this unit is the revertible experiment staged in `tools\freeform-root-experiment\` (declare
  the missing `android.software.freeform_window_management` system feature in
  /system/etc/permissions + boot-image backup rules). If freeform still downgrades after that,
  the SPD fork is unfixably deep for this unit: ship handoff cards + a native osmdroid map card.
  The freeform launch chain itself stays for ROMs that keep AOSP behavior (verified on API 37 AVD).
  Related unit fact: no `com.android.documentsui` exists on it, so every SAF
  (`OpenDocument`/`GetContent`) call site must go through `util\SafPicker.kt`.**
  The Settings ▸ Diagnostics report's `process uid` line confirms uid 1000 without adb.
  (AVD caveat: the API 37 Google-Play AVD rejects this APK exactly with that error — its system
  uses Google keys — which is the expected negative control, not a bug.)
- **In-app updater** (Settings ▸ Updates, `data\UpdateChecker.kt` + `data\ApkDownloader.kt`): polls
  `api.github.com/repos/MarcelQ/openlauncher/releases/tags/<dev-latest|main-latest>` and offers the
  channel's APK (user picks dev or main; debug builds default to dev). Requires the CI release NOTES
  to carry the marker line `versionCode=N versionName=X commit=<sha>` — produced by the
  `:app:printVersionInfo` Gradle task inside `build-apk.yml`. **If the workflow's notes step or the
  regex in `UpdateChecker.kt` change, keep both in sync** (decision logic: `UpdateCheckerTest.kt`).
  The app's own build is identified by `BuildConfig.GIT_SHA` (auto via `git rev-parse` at
  configuration time; "unknown" off git). Downloads need `REQUEST_INSTALL_PACKAGES` (user must also
  allow "install unknown apps" on API 23+).
- **PRIVATE AOSP release channel (added 2026-11-20, commit 0fc2642)**: the platform-signed
   bench build (`.aosp` applicationId) updates over GitHub WITHOUT the key or signed APKs ever
   going public. Rolling tag `aosp-latest` (asset `openlauncher-aosp-debug.apk`) lives in the
   releases-only PRIVATE repo `MarcelQ/openlauncher-aosp` (empty placeholder commit only —
   never push source there). Publish path is the WORKSTATION script
   `C:\Users\Marcel\CarLauncherLab\tools\sign-and-publish-aosp.ps1` (builds aospDebug, re-signs
   with `reference\unit-20261118\keys\SPRCrel_platform.*`, HARD-aborts unless the signer cert
   matches `5304915c…2888cb7`, writes the same `versionCode=… commit=…` NOTES marker, `gh release`
   uploads). CI has no involvement and must never gain any platform-key secret. In-app:
   `UpdateChannel.AOSP` is offered ONLY on `.aosp` installs (`availableUpdateChannels`,
   JVM-tested); downloads fail closed without a token — private assets fetch via
   `api.github.com/repos/<repo>/releases/assets/<id>` + `Accept: application/octet-stream` with
   the user's fine-grained read-only PAT (contents:read on that repo only) stored in DataStore key
   `update_token` (Settings ▸ Updates ▸ "GitHub token (read-only)", masked, never logged, never in
   Diagnostics). `.gitignore` blocks `*.pk8`/`*.pem` repo-wide. NEVER make that repo public,
   NEVER attach key material to GitHub in any form (secret/artifact/gist).

## Real head unit — hardware profile (from the Settings ▸ Diagnostics report, 2026-11-15)

The developer's actual head unit was captured with the in-app device report. Use this as the
reference device profile; it corrects several assumptions. Personal/credential values that
appeared in the dump (vendor Wi-Fi AP password, factory password) are deliberately NOT recorded
here — never copy them into code, issues or commits.

- **Unit**: Qualcomm "trinket" (SDA/QCM665-class) reference board — brand `qti`, board/device/product
  `trinket`, hardware `qcom`, kernel `4.14.190-perf+`, 8 cores, arm64-v8a, ~6 GB RAM
  (≈2 GB free), 128 GB storage (≈87 GB free). Baseband `BP10.005(SC668SEMUAR02A05)` — Quectel/
  SC668-class 4G LTE module; telephony + SIM present.
- **Android**: API 30 (Android 11 base, fingerprint `qti/trinket/trinket:11/RKQ1.211119.001/…`,
  security patch 2021-10-01) although `Build.VERSION.RELEASE` reports "14" — **trust SDK_INT
  (30), not the release string**. Not an `android.hardware.type.automotive` build, no
  `android.car` framework, UI mode = desk. Keep minSdk 21 compatibility; API 30 is the real floor
  to test against.
- **Screen**: 1280x720 px @ 212 dpi (1.325x, xdpi 248) ≈ 966 x 543 dp, ~6" panel, **native
  landscape** (`rotation = 0`), 60 Hz, capacitive (`jadard-touchscreen`). Layout target: 720p
  landscape; the settings-rail sizing comment's "1440px @ 3.5" worst case does not apply to this
  unit — dp height here is 543, not 411.
- **Sensors**: only accelerometer + gyroscope (STMicro LSM6DSR) plus Qualcomm fusion/virtual
  sensors (game rotation vector, device orientation, pedometer, stationary/motion detect).
  **No magnetometer, no barometric pressure, no proximity/light sensor.** Consequences: the
  compass cannot use a magnetic field — heading must come from GPS motion; the altimeter is
  GPS-altitude only; do not build features that assume TYPE_MAGNETIC_FIELD or TYPE_PRESSURE.
- **Vendor stack is SPD (`com.spd.*`), not szchoiceway.** System apps: `com.spd.radio` +
  `com.spd.spdradio` (FM tuner), `com.spd.media`/`spdmedia`, `com.spd.bluetooth`/`bt`,
  `com.spd.avm` (around-view), `com.spd.dvr`/`spddvr` (dashcam), `com.spd.aircondition` (HVAC),
  `com.spd.carinfo` + `com.spd.carinfo.ui` (vehicle info), `com.spd.txzAdapter`, `com.spd.calibrate`,
  `com.spd.spdeq` (EQ), `com.spd.floatwindow`, `com.spd.uiswitcher`, `com.spd.setting`/`spdsettings`,
  `com.spd.upgrade`, `com.spd.bootlogo`, `com.carletter.car` (phone-link, `carletter_*` settings),
  `com.goodocom.bttek` (Carlinkit/Goodocom phone-mirroring dongle), Huawei HiCar stack
  (`com.huawei.dmsdpdevice`/`hisight`/`nearby`), `com.miniaa.launcher.pro` (AutoKit-style AA).
  → `hasSzchoicewayMcu` is false on this unit: the radio card must use the MediaSession fallback.
  A future SPD radio backend would target `com.spd.radio`/`com.spd.spdradio` (reimplement the
  behaviour independently; do not decompile-and-copy).
- **Steering-wheel controls are vendor-implemented as ADC voltage tables in Settings.System**:
  `SWC_VOLTAGE_{1,2}_{1..15}` (two banks of 15 slots, `255` = unused; bank 1 programmed: 53/84/154/
  194/26/117 → ~6 buttons; bank 2: 26/84/154), paired `AD_VOLTAGE_*` mirrors and `KEY_SWC_STUDY_*`
  learn flags, plus a `gpio-keys` input device (`vid:pid=0001:0001`). Reading those keys via
  ContentResolver/observer is the realistic path to SWC support on this unit — no
  `com.szchoiceway.permission.broadcast` MCU channel here.
- **Vehicle/power signals in Settings.System** (SPD): `SETTING_CURRENT_VOLTAGE = 121` (12.1 V,
  ×10 scaling — 12 V input monitor), `SPD_ACC_OFF_TIME` (epoch ms of last ACC-off → ignition/ACC
  state), `SETTING_LOW_VOL`, `BOOT_FAIL_COUNT`, `SETTING_CANBOX_VERSION` (empty on this unit —
  no CAN box fitted), reverse-camera geometry params `REVERSE_PARA_*` and
  `SETTING_ORIGINAL_REVERSE_MODE` (reverse trigger), HVAC/AVM keys (`SETTING_AVM_*`). These are
  the only vehicle signals this unit exposes — no car sensor manager, no CAN.
- **The unit has an internal battery** (Li-ion 4000 mAh; report showed 80 %, discharging) —
  battery APIs work, but "plugged/status" does not reflect the car's ignition; use `SPD_ACC_OFF_TIME`
  / `SETTING_CURRENT_VOLTAGE` for run-state features instead.
- **Vendor tuning keys** in Settings.System: `SETTING_RADIO_MODE`, `SETTING_RADIO_SORT`,
  `SETTING_LOW_VOL` (subwoofer/volume trims), `SETTING_FRONT_TO_REAR_MIX`, `SETTING_DRIVER_POSITION`,
  `SETTING_DIGITAL_AMPLIFIER_OUTPUT_MODE`, `SETTING_DTS_MODE`, `SETTING_FADE_BALANCE_MODE_DEFAULT`
  (EQ/DSP surface via `com.spd.spdeq`), `SETTING_SPEECH_RECOGNITION` (currently
  `com.google.android.apps.googleassistant`), `SETTING_BLUETOOTH_NAME` (unit advertises as
  vehicle name — do not echo such values into the report). `SETTING_DEVELOPER_MODE` and factory
  password keys exist — treat values as sensitive, do not log them.
- **USB host works** and a serial adapter is attached: `/dev/bus/usb/001/003 vid:pid=1a86:7523
  class=255` → **Qinhai CH340/CH341** USB-serial (class 255 = vendor-specific composite). This is
  the supported CH34x family for TPMS-class sticks; USB host + USB accessory features both present.
- **Bluetooth**: `BluetoothAdapter.isEnabled` threw `SecurityException` — the app declares no
  Bluetooth permission (on API 30 legacy BLUETOOTH perm gates it). Any future Bluetooth feature
  needs a deliberate permission addition (state it explicitly in the change).
- **Sensors/audio config**: audio output + mic present, 48 kHz / 144-frame buffer — fine for the
  chime/soundboard; `volume music = 4/40` (40-step volume curve).
- **Grants on this unit** (Launcher grants section): Open Launcher IS the default home; location
  fine ✓, notification listener ✓, WRITE_SETTINGS ✓; overlay windows ✗ (harmless — the APP
  OVERLAY card needs no overlay grant) and
  "install unknown apps" ✗ (in-app updater install blocked) — the two the user must grant.
- **Installed apps** (219 total / 19 user): competing launchers `app.carlab.carlauncher` and
  `com.miniaa.launcher.pro`; user apps include Spotify, Waze, VLC, Stremio, LocalSend,
  `app.morphe.*` (YouTube ReVanced fork), `btools.routingapp` (BRouter), Google Assistant,
  an Alpicool smart-fridge controller pair (`com.alpicool.news`,
  `com.alpicoolneutral.fridge.controller`) → fridge integration is a plausible future feature;
  `com.androits.gps.test.pro` (GPS test), `com.ms.ms2160` and `com.dolby.dolby234` (vendor audio).
- Report follow-ups — first batch already implemented with this profile entry: `com.spd.*`,
  `carletter`, `goodocom/bttek/dmsdp/miniaa` and `alpicool` added to
  `DeviceInfoReport.subsystemPatterns`; Settings dump cap raised 120 → 300 rows per table;
  sensor-type map corrected against the unit's evidence (gravity=9, linear-accel=10,
  gyro-uncal=16, device-orientation=27, accel-uncal=35). Still open: an SPD radio backend
  (MediaSession fallback works meanwhile), SWC decoding from `SWC_VOLTAGE_*`, run-state from
  `SPD_ACC_OFF_TIME`/`SETTING_CURRENT_VOLTAGE`.

## CAN bus and vehicle data — verdict and rules (forensics 2026-12-06; full report `docs\can-bus-forensics.md`)

- **This unit has no CAN hardware of any kind.** CONFIRMED at five independent layers of the local
  capture (`reference\unit-20261118\`): kernel `# CONFIG_CAN is not set` (no SocketCAN core → no
  `PF_CAN`, no `can0`, no controller drivers), zero CAN controller/transceiver nodes across 3 base
  DTBs + 17 overlays, no CAN HAL, no CAN service, and **zero CAN traffic in 128k lines** of dmesg +
  logcat. `SETTING_CANBOX_VERSION` is empty (no vendor box fitted). Never plan a "read `can0`"
  feature — there is nothing to read, and no kernel rebuild adds silicon.
- **No Suzuki support anywhere in the vendor stack:** the vendor CANBOX/protocol-box database
  (`CarModel.xml`, 10 box makers × 128 makes / 1226 models) contains **no** Suzuki, Jimny, Maruti,
  Vitara, Baleno, Swift or Ertiga entry (searched in Latin and Chinese 铃木/吉姆尼). The launcher has
  no CAN feature at all today.
- **So vehicle-bus access needs exactly one extra component** (transceiver + controller) permanently
  behind the head unit — not an OBD dongle. Two compatible options: **A** ESP32 (on-chip CAN) +
  SN65HVD230/TJA1050, fed from switched +12 V, frames to the launcher over the unit's own Wi-Fi
  hotspot (no USB port, no signing, no ROM change); **B** a **listen-only** USB-CAN module
  (CDC-ACM/CH340/CP210x — `CONFIG_USB_ACM=y`, `CONFIG_USB_SERIAL=y` are in the kernel and the TPMS
  receiver already proves the userspace path) on the **internal 4-port USB-2 hub** (`1a40:0101`)
  where only one port is used (`1a86:7523` TPMS), so a module does not burn the TPMS port.
  Rejected: vendor SPD CANBOX (no Suzuki entry, proprietary protocol, and its UART side is
  SELinux-closed — only `system_app`/`SpdHalServer` may open `serial_device`/`usb_serial_device`;
  there is no appdomain rule, so an app cannot open those nodes), platform-signed UART workarounds
  (bench-only, and the loom pin is UART anyway), reflashing a kernel with `CONFIG_CAN`.
- **Gate before any CAN code:** three multimeter tests decide whether the open tail-loom pair is the
  car's bus at all — ≈60 Ω H↔L powered off, continuity to OBD-II pin 6 (CAN-H) and pin 14 (CAN-L),
  DC levels with ignition ON (CAN-H ≈2.5–2.75 V, CAN-L ≈1.25–1.5 V, ≈2 V across). Never feed CAN
  levels into the unit's QUP UART pins (SoC-level logic, not transceiver-wired).
- **Direct-tap safety rules (non-negotiable):** listen-only/silent mode (a normal CAN tool joins in
  with ACKs on a live vehicle bus); do **not** add a third 120 Ω terminator (both bus ends are
  already terminated); tap at a connector without cutting wires, keep the twisted pair, fuse the
  +12 V feed, common ground with the head unit. Diagnostics, if ever polled, are **read-only**
  (`1A/18/19/21/22/3E`) behind an off-by-default switch — the ABS module's `30 …` commands
  physically actuate brake valves and the pump and must never be sendable by our code.
- **Every Jimny signal ID in that report is third-party and unverified on our car** (bigjimny.com is
  other owners' OBD/scan-tool and PCAN reports; on the Jimny the passive broadcasts and the
  diagnostic replies are different worlds because the central gateway keeps everyday broadcasts off
  the OBD socket — which is exactly why a direct tap is the right instinct). Implementation rule:
  capture raw frames on **our own JB74** first (idle, drive, 2H→4H→4L→2H, reverse, brake, lights),
  decode offline, build the signal table from our own log, and render any unconfirmed value as `—`,
  never as a plausible number.
- **Vehicle data that already works with zero new hardware** (CONFIRMED on the unit): the 12 V rail
  from the unit's own MCU (`SETTING_CURRENT_VOLTAGE = 121` → 12.1 V, watchable with a
  ContentObserver), ACC/ignition state (`SPD_ACC_OFF_TIME`), and the MCU's resistor-ladder ADC
  inputs — the latter are a place to wire physical gear/4WD switches if a signal never shows up on
  the bus.
- **Implementation shape when the hardware arrives:** a `canbus\` package mirroring the proven TPMS
  layering (transport / framing / signal DB / snapshot / alarms / card), a `"VEHICLE"` card,
  `/vehicle.json` on the existing TPMS phone web server, and Diagnostics probes. JVM tests cover
  framing and math; the transport and the card need the car.
- **Still unverified (say so in any PR):** those loom pins, live `ip link`/`/dev` state, whether the
  exported `com.spd.carinfo` service is bindable by a third-party app, 500 kbit/s timing over this
  unit's USB/Wi-Fi path, and every Jimny signal. Nothing on the unit or in
  `reference\unit-20261118\` was modified during this analysis.
