# LineageOS-24.0-20261201-UNOFFICIAL-malmo

## What's New:
- Kernel: Updated OSS kernel to 6.1.172-Mantecado, with built-in BBR congestion control support.
- BBR Network Tuning: Added malmo_tuning.sh to enable BBR, fq_codel and scheduler/network optimizations at boot.
- SELinux: Added androidboot.selinux=enforcing to the build configuration. Runtime enforcement still requires flash and AVC validation.
- Fingerprint: Improved native UDFPS integration using fodbridge, with local HBM activation through Binder and touch event handling through Netlink.
- Fingerprint UI: Integrated UdfpsTouchState and sys.udfps.* properties for improved fingerprint icon and touch-state handling.
- Display & UI: Refined adaptive refresh rate, background blur, lock screen spacing and fingerprint icon appearance.
- VoLTE / VoWiFi: Expanded CarrierConfig support to 99 operators, including status indicators and IMS configuration.
- Camera: Continued Camera5 integration with native macro mode and physical ultrawide camera support.
- Recovery: Updated recovery with charging, USB and touchscreen kernel modules.
- eSIM: Verified eSIM functionality.
- Wear OS: Bluetooth pairing and connection with the phone verified.

## Fixed Bugs:
- Fingerprint handling: Improved local HBM activation and fingerprint touch event handling through native fodbridge integration.
- Fingerprint touch state: Added 150 ms debounce and SystemUI integration to improve fingerprint activity detection.
- IMS: Improved IMS initialization and boot handling. 
- Telephony: Verified IMS call functionality with successful DIALING → ALERTING → ACTIVE state transitions.
- VINTF: Fixed FCM 8 compatibility configuration using the AIDL allocator and removed deprecated HIDL entries.
- Display: Refined adaptive refresh rate behavior, including 120 Hz during interaction and 60 Hz after inactivity.
- Dolby Atmos: Retained the Dolby 3.7 DAP audio stack with pregain-loop and Volume Leveler mitigation.

## Known Issues:
- Macro mode: Macro photography currently requires manual activation.
- Portrait mode: MCF-based bokeh processing is unavailable.
- Dynamic FPS: DPPS-based dynamic FPS remains unverified. The unsupported implementation has been worked around to avoid error -95.
- SELinux: The build is configured with Enforcing, but the installed ROM is still running in Permissive mode. Flash validation and AVC checks are pending.
- VoLTE/VoWiFi: IMS call functionality verified. CarrierConfig supports 99 operators, but compatibility across different carriers and regional variants still requires testing.
- Bluetooth codecs: SBC playback verified. AAC and other codec combinations still require further testing.
- Local Updater: End-to-end OTA installation still requires verification.
- 5G status indicator: The 5G indicator intermittently disappears. A potential fix has been implemented but remains unverified.
- Fingerprint sensor: Improved native fodbridge integration with local HBM and touch event handling. Real-world touch detection reliability still requires testing.
- Double tap to wake: The feature is not working.
- Front camera: Video recording does not work in the built-in Camera app, although it works in a third-party camera app.
- USB tethering: USB tethering is not working.
- Three-finger gestures: Not yet integrated.
- Battery: No notification for low or critical battery levels.

## Additional Notes:
- Kernel performance: Sultan/CASS scheduler and memory-management patches are maintained on separate development branches and are not confirmed as part of this final build.
- Memory management: Retained stock zram/moto_swap configuration and removed the vanilla zram.ko module.
- BBR: Compiled into the 6.1.172-Mantecado kernel (`CONFIG_TCP_CONG_BBR=y`). The `malmo_tuning.sh` script enables BBR and scheduler/network tuning at boot. Flash validation and performance measurements are still pending.
- Three-finger gestures: Implementation is still pending.
- Camera verification: Macro photo capture verified at 3264×2448, approximately 1.7 mm focal length and 1.5× zoom.
- IMS verification: IMS call state transitions verified: DIALING → ALERTING → ACTIVE.
- Bluetooth: AAC configuration retained; actual codec combinations require further testing.
- VINTF: FCM 8 compatibility configuration uses the AIDL allocator, with deprecated HIDL entries removed.
- OTA: Signed ZIP: lineage-24.0-20261201-UNOFFICIAL-malmo.zip (approximately 1.3 GB). ADB sideload installation is supported; Local Updater requires end-to-end testing.
- Camera package verification: Camera5 macro integration verified inside product.img at /priv-app/MotCamera5-malmo/… (MD5: 5c31de39…).
- For a complete list of technical changes, fixes, implementation details, and remaining issues, please refer to the attached CHANGELOG-ROM-en.md.
- Keyboard: The issue may be caused by the stock keyboard (developer's assessment).
