# LineageOS 24.0 (Android 17) — Unofficial ROM for Motorola `malmo` (Moto G85 5G)

**Device:** Motorola malmo (Moto G85 5G, XT2427-1), Qualcomm SM6375 "blair", A/B
**Base:** LineageOS 24.0, Android 17 (SDK 37), security patch 2026-11-01, vendor 2026-09-01, kernel 6.1.145-Mantecado
**Work window covered:** 2026-10-20 (device tree import) → 2026-11-27
**Status:** daily-driver capable; camera post-processing and SELinux enforcement still open

---

LineageOS-24.0-20261127-UNOFFICIAL-malmo
---

## Highlights

- **Full Android 17 bring-up from scratch** for a device with no official Lineage support: device tree, vendor blobs, VINTF, sepolicy, kernel from Motorola's OSS source.
- **Working UDFPS with local HBM** — a native `fodbridge` daemon lights only the fingerprint area of the panel, with 270–300 ms touch-to-unlock.
- **Dolby Atmos (DAX/DAP) fully working** — stock UUIDs, stock malmo tunings, custom AOSPA UI; verified DAP processing on the global output session.
- **Adaptive 120↔60 Hz refresh** implemented in the framework after the vendor DPPS path was proven dead on the OSS kernel.
- **Hardware gestures**: chop-chop flashlight, twist-for-camera, lift-to-silence, double/triple back-tap, double-tap-to-turn-off-flashlight.
- **Enhanced HDR brightness** enabled at the panel/framework level (pending flash validation).
- **NFC, VoLTE and VoWiFi** working with the correct stock configuration.
- **Suspend kernel panic fixed** (Motorola charger driver race) — 5/6 forced suspends without panic.

---

## 1. Bring-up & build system

- Complete device tree: A/B, boot header v4, prebuilt kernel + DTBO, 9.1 GB `super`, 128 MiB recovery, density 400, target-level 8, LZ4 ramdisk.
- Blob extraction pipeline (`extract-files.py` + `proprietary-files.txt`) with section filters and post-extract fixups (Moto Camera, `motosignature`, `moto-core-services`, panel blobs, jar relocation to `system_ext`).
- **Kernel built from Motorola OSS source** (`kernel-msm-MMI-W1UOS36H.35-39-7`, Linux 6.1.145) with `gki_defconfig + blair_GKI + moto-blair + moto-blair-malmo`, `CONFIG_LOCALVERSION="-Mantecado"`.
- Soong OOM workaround: builds run inside `systemd-run --scope` with `MemoryHigh=8G` and unlimited swap so `soong_build` is not OOM-killed.
- **VINTF fixed for FCM 8**: deprecated HIDL display allocator entries removed, AIDL-only path kept; validated with `checkvintf --check-compat` on 5 SKUs.
- VoLTE/VoWiFi overlays and stock CarrierConfig (85 carriers) injected on every build so they survive `repo sync`.
- **RRO overlay port from stock**: 130 stock runtime overlays imported as prebuilts (build-system registration in progress).
- No camera app shipped by default (`PRODUCT_NO_CAMERA := true`); Moto Camera 4 is provided as a separate package.

## 2. Camera

- **Auxiliary cameras exposed**: `ro.vendor.qti.va_aosp.support=1` makes CamX expose `UltrawidePhysicalCam` and macro (3 cameras instead of 2); package allowlist for auxiliary access moved to `odm.prop` to avoid duplicate property conflicts.
- **Moto Camera 4 from the community vendor** (7 repos, `android-17` branch), replacing the failed stock-camera transplant (`libmotopostprocclient.so` `dlopen` failure).
- **Crash root-caused**: SIGSEGV in `McfBGSnapshotPr` (`libmcf-jni.so`) after OPE fails to get the LTM DC buffer; isolated to the app's post-processing, not the HAL (direct camera ID 2 capture produced 16 mm JPEGs with no LTM error, with both stock and OSS kernels).
- **Workaround shipped in testing**: `mcf_debug_allow=false` restores 0.5x/macro/diorama capture at the cost of Portrait and Night Vision; `camera-build-patch/` packages the four missing Moto libs plus a boot-time init service to apply it.
- Known failures: slow motion (`ArithmeticException: divide by zero` in `VideoHelper.getRecorderDataForMode`), front video, timelapse, and gesture/CLI launch (`NoClassDefFoundError`).
- Video recordings use AMR-NB audio (~12.8 kbps) despite AAC profiles being present in `media_profiles_blair.xml`.

## 3. Fingerprint (UDFPS)

- Root cause of "sensor doesn't see the finger": the JIIOV HAL declares `halHandlesDisplayTouches=true`, so the framework discards pointer events — the touch must arrive over netlink from `anc_fps_mmi`.
- **`fodbridge`** (custom C++ daemon): minimal binder client for `IDisplayPanel`, turns on **local HBM** on finger down, writes `touch_down`, turns HBM off after 400 ms or on lift, debounces `touch_up` by 150 ms.
- SystemUI publishes `sys.udfps.active` / `sys.udfps.touch`; new `UdfpsTouchState` flow drives a **touch-only lock-screen fingerprint icon** (`config_udfpsIconOnTouchOnly=true`).
- Panel `pixel_pitch` fixed to 63.9 dp (6.67" 1080×2400) — the default produced a huge negative-size UDFPS icon.
- HBM only allowed at 120 Hz by the panel; the UDFPS vote raises the display to max refresh during authentication.
- Goodix variants are detected and left to their own HAL (`vendor.hw.fps.ident=goodix`), avoiding double HBM.
- Measured: 6/7 successful unlocks at fixed 120 Hz, 8/11 without forcing; 270–300 ms end-to-end.

## 4. Doze & gestures

- `DozeSensors` rework for Motorola's single special-trigger sensor (`com.motorola.sensor.double_tap`), decoding values into double-tap or UDFPS long-press without double-registering sensors.
- Screen-off fingerprint (`config_screen_off_udfps_enabled`), AOD disabled by default, doze right after screen-off.
- MotoActions integrated: chop-chop flashlight, flip/lift/hand-wave to silence, ambient display.
- Wrist twist to launch camera; **multi back-tap** (2/3 taps) via `com.motorola.sensor.tap`.
- **Double-tap to turn the flashlight off** using the accelerometer (~500 Hz detector), calibrated to 7/8 detection with zero false positives while walking/rotating/dropping.
- Touch controller left in gesture mode at boot (`17` zero-tap, `49` double-tap).

## 5. Audio & Dolby

- **Volume curves fixed**: a stale `xi:include` for a missing Bluetooth audio policy file made the whole volume policy fall back to `{(0,0),(100,15)}` ("only 0 or 100"). Removing the include restored all 55 curves.
- **Dolby Atmos stack**: `hardware/dolby` (moto-A17 branch) + DolbyUI; `dap`/`dvl`/`gamedap` effects with the stock UUIDs; stock malmo DAX tunings; AudioFX/MusicFX replaced by the Dolby equalizer.
- **Verified on device**: with audio playing, the effect chain shows `dlb_music_listener` (Dolby `dvl`) enabled, and DAP is active on the global output session (`00000`), processing in stereo through the audio HAL. `daxService` is not required for DAP; it would only provide the `dolbyprovider` used by Motorola's own Dolby UI.
- Dolby's Codec2 store is started at `sys.boot_completed` (`zz-dolby-c2-delay.rc`) to avoid a SIGSEGV race with the other C2 stores.
- **Landscape stereo verified**: the Qualcomm HAL swaps speaker channels at 270° and reverts at 0/90°; no app or patch needed.
- Stock QTI audio props, Crystal Talk, offload and fast-track configuration preserved.

## 6. Display, HDR brightness & refresh rate

- **Auto-brightness by nits** restored with the stock 14-level `config_autoBrightnessDisplayValuesNits` curve; previously the framework discarded the mismatched 8-value curve and auto-brightness did nothing.
- Stock `power_profile.xml` (SM6375 clusters, camera/radio/wifi/GPS, 5000 mAh) so BatteryStats can attribute drain.
- **Enhanced HDR brightness enabled (A17 feature)**: `ro.surface_flinger.has_HDR_display=true`, `vendor.display.hwc_disable_hdr` removed, and a `<hdrBrightnessConfig>` block added to the panel's display config (lux→brightness limit map, debounce/ramp, SDR/HDR ratio map). Settings already ships the "Enhanced HDR brightness" switch and intensity slider; **pending build/flash validation**.
- Panel DC dimming handled by `fodbridge` and re-applied after each screen-on.
- **Green video recording fixed** by using the stock gralloc stack (5 libs) instead of the Sedona61 display HAL build.
- **Adaptive refresh 120↔60** implemented in the framework: `PRIORITY_IDLE_REFRESH_RATE`, `IdleRefreshRateObserver` in `DisplayModeDirector`, and `PointerEventDispatcher` to cancel the idle vote on touch. Runtime toggles: `lineage_adaptive_refresh`, `lineage_adaptive_refresh_idle_ms`.
- SurfaceFlinger tuned with stock values (scroll/touch boost, 120 Hz peak, `latch_unsignaled=0`, phase offsets, background blur disabled).

## 7. Connectivity

- **NFC fixed**: the chip is an SN220; pointing `persist.vendor.nfc.config_file_name` at `libnfc-nxp_SN220T.conf` makes `RF_DISCOVER` work and bank cards read (ISO-DEP).
- **VoLTE working**: `config_ims_mmtel_package=org.codeaurora.ims`; verified a 62 s LTE call with no CS fallback.
- **VoWiFi** driven by the stock 85-carrier config; unavailability on a given carrier is a carrier-config limitation, not a ROM bug.
- CN variant build with `mcc=460` CarrierConfig plus a CN-vs-global firmware diff toolkit.
- Wi-Fi: 5/6 GHz, WPA3-SAE/H2E, OWE, ACS, 802.11ax beamforming, MAC randomization, 16 MB TCP buffers.
- Telephony: Qualcomm IWLAN, per-RAT TCP buffers, DSDS, non-removable eSIM on slot 1, stock eUICC capabilities.
- Bluetooth: LE Audio with offload, SBC/aptX/aptX Adaptive/LDAC, full profile set.
- Stock radio properties preserved (SAR, advanced scan, network type 26).

## 8. Power, battery & suspend

- **Suspend kernel panic fixed**: race in `mmi_chrg_manager_probe` (driver bound without `platform_set_drvdata`, NULL write on suspend). Fix installs `modules.blocklist.malmo` (17 modules) and loads drivers in the correct order.
- **Infinite-logo-after-panic fixed**: removed stock init blocks that referenced a missing `apanic_save.sh`.
- Motorola DeviceIdle values, smart battery, decoupled suspend/interactive states, minimum screen-off timeout 8 s.
- Verified with 6 forced suspends: 5 completed, no panic, `boot_id` unchanged, fingerprint still working.

## 9. Recovery (TWRP)

- Split recovery image (erofs at 32 MiB offset) to fit the bootloader's ~19.6 MB lz4-legacy ramdisk limit, with AVB hash footer.
- **`/data` decryption fixed**: RPMB node permissions (`/dev/0:0:0:49456/49476/49488` → `system:system 0660`) before `qseecomd`, plus A14 gatekeeper/keymaster blobs for the A17 ROM.
- **A17 libbinder vs A14 servicemanager**: `liba17compat.so` shim restores the missing `AIBinder_Class_setTransactionCodeToFunctionNameMap` symbol.
- **Vibration fixed**: the device uses an Awinic AW86927, not the QTI vibrator; RAM firmware warm-up service added.
- Recovery USB fixed (`4e00000.ssusb` glue), stripped `vendor_dlkm` modules bundled so the charger/touch/battery drivers bind.
- Diagnostic scripts (`twrpdiag.sh`, `usbdiag.sh`) write atomic boot snapshots to metadata.

## 10. Performance

- Stock SurfaceFlinger tuning (scroll boost 120 Hz, touch boost 90 Hz, 4 acquired buffers, phase offsets).
- QSPM and `libqti-perfd-client` enabled.
- Kernel config merged with Motorola's (`SCHED_MOTO_UNFAIR`, UFS features, battery thermal).
- Stability patches prepared (binder UAF, dma-buf CMA, UFS abort race, HID zero-init, uvcvideo) — **not yet applied to the built image**.

## 11. Android 17 stock analysis & porting notes

- Catalogued and documented every Motorola app in the A17 stock ROM (Moto app, gestures, camera, security, audio, battery, system services) with package names, versions and portability verdicts.
- **MotCamera5 is not portable to malmo**: its algorithm libraries are device/SoC-specific (`_marvel`, SD6475/SM7435) and it requires `motosignature`; the current build already ships the same camera version as stock (9.1.27.59).
- Investigated `MotoLights`, `MotoSstSoundService` (spatial sound, not Dolby), `MotoDolbyDax3`, `MotoSmart5G`, `MotoIotService`, `MotoWifiMetrics` — none are direct wins; three remain research candidates.
- **Dolby audit conclusion**: no missing Java layer; `daxService` only matters if Motorola's Dolby UI is ported.

## 12. Known issues & open items

- **Updater crash** (`SIGABRT` in `GraphicBufferMapper`, "gralloc-mapper is missing") — gralloc stack issue affecting apps that initialize HWUI that way; local OTA install not possible.
- **Dolby E-AC3/Atmos first-attempt failure** right after boot (`c2.dolby.eac3.decoder.eac3` not found) because the delayed C2 store starts after the first request.
- **Camera**: slow motion, front video, timelapse and CLI launch still broken; `camera-build-patch/` not yet merged into the device tree.
- **SELinux**: ROM still boots permissive with ~40 denials (camera → qspmhal/adsprpc, init shell → dontpanic, suspend → RTC/battery); rules needed before enforcing.
- **Kernel**: OSS stability patches still unapplied; exact parity with the stock `Image` not demonstrated.
- **TWRP**: `adb shell` broken in build `3.7.1_14-malmo-20261124` ("Too many symbolic links"); haptics image never flashed.
- **Display patches** (`0001` allocator, `0002` gralloc) must be re-applied after every `repo sync`.
- **VINTF**: `IDrmFactory/wfdhdcp` is declared with no service behind it (~2200 log lines, one ANR) — manifest cleanup pending.

---

LineageOS-24.0-20261129-UNOFFICIAL-malmo
---

**Timeline:** Oct 20 device tree import → Nov 19/23 bring-up (VINTF, audio, fingerprint, camera, recovery, Dolby) → Nov 27 refresh rate/UI → Nov 28 UDFPS, 3rd camera, status chips, BT → Nov 29 Camera5 with macro and final build.

## Base
- Full A17 device tree for malmo (SM6375, A/B), overlays, sepolicy, VINTF, recovery, and OTA.
- OSS Kernel 6.1.145-Mantecado; ACK 6.1.182 merge verified (KMI 501/501).
- Recovery with charging/USB/touch modules and lz4 ramdisk ≤ 19.6 MB.
- VINTF fixed for FCM 8 (AIDL allocator, deprecated HIDL removed).
  
## Display & UI
- Adaptive refresh rate: 120 Hz on touch, 60 Hz after 2.5s idle; 60 Hz on lock screen.
- Background blur set to 70 px, lock screen margins/text set to 16 dp.
- 25 visual assets restored from A17 (notifications, power menu, fingerprint icon, etc.).
- Always-visible UDFPS icon, 16% background opacity, and highlight on touch.
- Status chips: VoLTE/VoWiFi and "island".
- DPPS: fixed error -95 (dynamic FPS off); powerhint cleaned of 128 failed WALT writes.
- Fixed display panel getting stuck at 90 Hz.
  
## Fingerprint
- Native fodbridge: local HBM via binder to panel + touch_down/up via netlink; 150 ms debounce.
- UdfpsTouchState and sys.udfps.active/touch so the icon only reacts when touched.
- sys.udfps.active/touch driven from SystemUI; 400 ms HBM.
  
## Camera
- Wide/macro exposed: ro.vendor.qti.va_aosp.support=1, id 2.
- Camera5 port (com.motorola.camera5 10.0.57.91), set as sole camera app; Camera4/Aperture disabled.
- True 0.5× with wide lens (3264×2448, ~1.66 mm).
- New macro mode: 4 types / 3 physical cameras, BACK_MACRO on id 2, MACRO_MODE_WITH_WIDE=1.515, flower icon, and dex patch (Setting.getSupportedValues + CacheBehavior.getKey). Macro photo 3264×2448, 1.7 mm, 1.5× zoom.
- Limitations: HAL does not expose 4K; macro is manual; portrait mode lacks MCF bokeh.
  
## Audio / BT
- Dolby 3.7 (DAP active) with pregain / Volume Leveler loop mitigation.
- A2DP AOSP HAL v2: BT audio policy fixed; earbuds working on SBC.
- Audio policy, effects, and media profiles tuned; AAC intact.
  
## Telephony
- VoLTE/VoWiFi via TelephonyOverlayMalmo (org.codeaurora.ims).
- CarrierConfig supporting 99 carriers, VoWiFi/VoLTE icons and status.
- IMS boot fix; IMS calls verified (DIALING → ALERTING → ACTIVE).
  
## Kernel / Performance
- OSS Kernel 6.1.145 on MMI base with compatible KMI.
- Scheduler/mm patches (Sultan/CASS on separate branches), WALT/powerhint fixed.
- Stock zram/moto_swap; vanilla zram.ko removed.
- BBR and 3-finger gestures: pending.
  
## Apps / Cleanup
- Camera5 as the only camera.
- malmo Settings/SystemUI/Framework overlays.
  
## Build / OTA
- Signed ZIP: lineage-24.0-20261129-UNOFFICIAL-malmo.zip (1.3 GB).
- Camera5 macro verified inside product.img (/priv-app/MotCamera5-malmo/…, md5 5c31de39…).
- Installable via Lineage Local Updater or adb sideload.

---

LineageOS-24.0-20261201-UNOFFICIAL-malmo
---

**Timeline:** Oct 20 device tree import → Nov 19/23 bring-up (VINTF, audio, fingerprint, camera, recovery, Dolby) → Nov 27 refresh rate/UI → Nov 28 UDFPS, 3rd camera, status chips, BT → Nov 29 Camera5 with macro and final build → Dec 01 Kernel update and various fixes.

## Base
- Android 17 device tree for malmo (SM6375, A/B), overlays, sepolicy, VINTF, recovery and OTA.
- Prebuilt kernel 6.1.172-Mantecado (OSS) with BBR compiled in (CONFIG_TCP_CONG_BBR=y).
- Recovery with load/USB/touch modules, LZ4 ramdisk ≤ 19.6 MB.
- VINTF FCM 8 fixed (allocator AIDL).
  
## Display & UI
- Adaptive refresh: 120 Hz on touch, 60 Hz after 2.5 s; 60 Hz on the lock screen.
- 70 px background blur and 16 dp lock-screen text/margins; 25 A17 visual resources restored.
- UDFPS icon always visible, 16 % background, highlighted on touch.
- VoLTE/VoWiFi chips and the "island"; DPPS without -95; powerhint without failed WALT writes.
  
## Fingerprint
- Native fodbridge: local HBM over binder + touch_down/up over netlink, 150 ms debounce.
- UdfpsTouchState / sys.udfps.* drive the icon.
  
## Camera
- Wide/macro exposed (ro.vendor.qti.va_aosp.support=1, id 2).
- Camera5 (com.motorola.camera5 10.0.57.91) as the main camera; real 0.5× (3264×2448, ~1.66 mm).
- Macro: 4 types / 3 physical cameras, BACK_MACRO on id 2, MACRO_MODE_WITH_WIDE=1.515, flower icon and dex patch. Macro photo 3264×2448, 1.7 mm, 1.5× zoom.
- Limitations: HAL has no 4K; manual macro; portrait without MCF bokeh
  
## Audio / Bluetooth
- Dolby 3.7 (DAP) with pregain-loop / Volume Leveler mitigation.
- A2DP AOSP HAL v2; earbuds on SBC; audio policy, media profiles and AAC intact
  
## Telephony
- VoLTE/VoWiFi via TelephonyOverlayMalmo (org.codeaurora.ims).
- CarrierConfig with 99 operators, icons and VoWiFi/VoLTE status; IMS boot fix; IMS call verified.
  
## Kernel / network
- Kernel 6.1.172 with BBR (tcp_bbr) and fq_codel.
- malmo_tuning.sh enables BBR and scheduler/network tuning at boot.
- ACK 6.1.182 merge verified (KMI 501/501) on a separate branch.
  
## Apps / system
- Camera5 and Moto apps from the vendor; malmo overlays; Settings/SystemUI/Framework tuned.
- 
## OTA
- Signed ZIP lineage-24.0-20261201-UNOFFICIAL-malmo.zip (1.3 GB).
- Camera5 macro verified inside product.img (/priv-app/MotCamera5-malmo/, md5 5c31de39…).
  
## Pending / limitations
- SELinux: the build ships androidboot.selinux=enforcing; the installed ROM is still Permissive — pending flash and AVC validation.
- BBR: compiled into the 6.1.172 kernel; pending flash and measurement.
- 3-finger gestures: not integrated; the port uses Lineage MotoActions (back-tap, double-tap, pick-up, chop/twist).
- 4K: the HAL does not expose it; manual macro; portrait without MCF bokeh.

---

## LineageOS-24.0-20261216-UNOFFICIAL-malmo

## What's New:
- Updated security patches to December 2026.
- Based on Motorola Sedona.
- Includes the same optimizations as other supported devices.
- JioV fully working, thanks to Ivan.
- Initial Moto G85 (malmo) bring-up by Niyush.
- OTA updates should work.
- Dolby Atmos removed.
- Moto Camera removed.
- The original kernel version has been restored: 6.1.145.
- Improved battery management.

## Fixed Bugs:
- Attempted fix for Goodix FOD (fingerprint).
- Fixed microphone issues.
