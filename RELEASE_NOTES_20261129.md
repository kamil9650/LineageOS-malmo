# LineageOS-24.0-20261129-UNOFFICIAL-malmo

## What's New:
- Android 17 device tree: Complete malmo device tree for SM6375 A/B, including overlays, sepolicy, VINTF, recovery and OTA configuration.
- Kernel: OSS kernel 6.1.145-Mantecado, based on Motorola's MMI kernel source.
- Camera5: Integrated com.motorola.camera5 version 10.0.57.91 as the sole camera application. Camera4 and Aperture disabled.
- Macro photography: Added native macro mode with four selectable types, three physical cameras, BACK_MACRO mapped to camera ID 2, MACRO_MODE_WITH_WIDE=1.515, a dedicated flower icon and DEX patches for Setting.getSupportedValues and CacheBehavior.getKey.
- True 0.5× ultrawide: Uses the physical ultrawide lens (3264×2448, approximately 1.66 mm).
- Adaptive refresh rate: 120 Hz while interacting with the screen, returning to 60 Hz after 2.5 seconds of inactivity. Lock screen operates at 60 Hz.
- UDFPS icon: Always-visible fingerprint icon with 16% background opacity and touch highlighting.
- Status chips: Added VoLTE/VoWiFi indicators and island-style status indicators.
- Display customization: Background blur set to 70 px; lock screen margins and text spacing set to 16 dp.
- Visual assets: Restored 25 visual assets from stock Android 17 firmware, including notification, power menu and fingerprint graphics.
- Bluetooth audio: Integrated AOSP Bluetooth Audio HAL v2 and updated A2DP audio policy.
- CarrierConfig: Expanded carrier support from 85 to 99 carriers, including VoLTE/VoWiFi indicators and status configuration.
- Recovery: Added charging, USB and touchscreen kernel modules; LZ4 ramdisk kept within the bootloader's approximately 19.6 MB limit.
- Kernel compatibility: Android Common Kernel 6.1.182 merge verified against the existing KMI (501/501).

## Fixed Bugs:
- Display refresh rate: Fixed an issue causing the display panel to remain stuck at 90 Hz.
- DPPS: Worked around error -95 by disabling the unsupported dynamic FPS path.
- Powerhint: Removed 128 failed WALT write operations from the powerhint configuration.
- Fingerprint handling: Updated native fodbridge integration, using the panel binder interface for local HBM activation and netlink for touch_down/touch_up events.
- Fingerprint touch state: Added a 150 ms debounce and integrated UdfpsTouchState with sys.udfps.active and sys.udfps.touch properties, allowing SystemUI to track fingerprint activity and touch state.
- Dolby Atmos: Applied pregain and Volume Leveler loop mitigation to the Dolby 3.7 audio stack. DAP remains active.
- Bluetooth audio: Fixed A2DP audio policy configuration. Bluetooth earbuds verified using the SBC codec.
- IMS: Applied an IMS boot initialization fix.

## Known Issues:
- Camera: The HAL does not expose 4K video recording.
- Macro mode: Macro photography currently requires manual activation.
- Portrait mode: MCF-based bokeh processing is unavailable.
- Dynamic FPS: DPPS-based dynamic FPS remains disabled due to the unsupported implementation.
- SELinux: Enforcement status needs confirmation on the final build.
- VoLTE/VoWiFi: Carrier configuration and IMS integration are included, but functionality still requires testing across different carriers and regional variants.
- Bluetooth codecs: SBC playback verified; AAC and other codec combinations require further testing.
- Local Updater: End-to-end OTA installation requires verification.
- 5G status indicator: The 5G indicator intermittently disappears. A potential fix has been implemented but remains unverified.
- Fingerprint sensor: Fingerprint enrollment is accessible, but the scanner does not detect touches reliably.
- Double tap to wake: The feature is not working.
- Front camera: Video recording does not work in the built-in Camera app, although it works in a third-party camera app.
- USB tethering: USB tethering is not working.

## Additional Notes:
- Kernel performance: Sultan/CASS scheduler and memory-management patches are maintained on separate development branches and are not confirmed as part of this final build.
- Memory management: Retained stock zram/moto_swap configuration and removed the vanilla zram.ko module.
- BBR: Kernel BBR support/configuration is still pending.
- Three-finger gestures: Implementation is still pending.
- Camera verification: Macro photo capture verified at 3264×2448, approximately 1.7 mm focal length and 1.5× zoom.
- IMS verification: IMS call state transitions verified: DIALING → ALERTING → ACTIVE.
- Bluetooth: AAC configuration retained; actual codec combinations require further testing.
- VINTF: FCM 8 compatibility configuration uses the AIDL allocator, with deprecated HIDL entries removed.
- OTA: Signed ZIP: lineage-24.0-20261129-UNOFFICIAL-malmo.zip (approximately 1.3 GB). ADB sideload installation is supported; Local Updater requires end-to-end testing.
- Camera package verification: Camera5 macro integration verified inside product.img at /priv-app/MotCamera5-malmo/… (MD5: 5c31de39…).
For a complete list of technical changes, fixes, implementation details, and remaining issues, please refer to the attached CHANGELOG-ROM-en.md.
- 5G connectivity: Potentially fixed by, but remains unverified due to lack of testing.
