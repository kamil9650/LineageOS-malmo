# LineageOS-24.0-20261127-UNOFFICIAL-malmo

## What's New:
- Adaptive Refresh Rate (120Hz / 60Hz) – implemented dynamic refresh rate switching.
- Enhanced HDR Brightness – added support for enhanced HDR brightness.
- Hardware Gestures – added Motorola gestures, including Chop-Chop, Twist for Camera, and Double/Triple Back Tap.
- Dolby Atmos – integrated the Dolby Atmos audio stack with original Moto G85 audio configurations.
- Camera Improvements – enabled auxiliary cameras, including ultrawide and macro.
- Improved Fingerprint Experience – enhanced fingerprint sensor handling with Local HBM.
- VoLTE / VoWiFi – added stock carrier configurations for VoLTE and VoWiFi support.

## Fixed Bugs:
- Fixed Dolby Atmos audio processing.
- Fixed volume curves, restoring proper volume control.
- Fixed NFC functionality and card detection.
- Fixed green video recording issue.
- Fixed automatic brightness adjustment.
- Fixed kernel panic during device suspend.
- Fixed boot issues following a kernel panic.
- Improved fingerprint sensor functionality.

## Known Issues:
- SELinux is still running in Permissive mode.
- Some camera features remain non-functional (Slow Motion, Front Video Recording, and Timelapse).
- Dolby E-AC3 decoder may fail on the first attempt shortly after boot.
- Local OTA updates are currently not supported.

## Additional Notes:
- Enhanced HDR Brightness has been implemented but is still pending build and flash validation.
- VoLTE has been verified. VoWiFi availability depends on carrier configuration and operator support.
- Suspend stability was tested with 6 forced suspend attempts: 5 completed without a kernel panic.
- Not all camera features are fully functional yet. Further camera improvements are still in progress.

For a complete list of technical changes, fixes, implementation details, and remaining issues, please refer to the attached CHANGELOG-ROM-en.md.
