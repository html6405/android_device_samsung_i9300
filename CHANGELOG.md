# I9300 changelog

## LineageOS 21 — 2026-12-20

LineageOS 21 (Android 14) for the Samsung Galaxy S III GT-I9300 (Exynos, m0). This changelog compares the release with the archived LOS21 build from May 31, 2025 (`eng.html64.20250531.221518`).

### Device, USB and connectivity

- Added Melfas double-tap-to-wake, including the Power HAL setting and touchscreen wake event. The battery timeout and charging behavior follow the Exynos4 implementation.
- Switched to the shared legacy USB/MTP setup. Kept the HIDDEN-backed vendor mount and stock 1.5 GiB SYSTEM layout.
- Moved Wi-Fi calibration selection before interface startup. Updated device and shared SELinux rules for Wi-Fi, GPS and touch. Added the confined Wi-Fi sleep control client.
- Switched to the shared Exynos4 NFC prebuilt and corrected the I9300 keypad enable polarity.
- The built-in Updater still checks the existing OTA server. Its changelog and issue links now open this device's GitHub pages.

### Calls and docking

- Updated the Samsung telephony audio path, including narrowband Bluetooth SCO.
- Added analog dock audio routing during calls. The Dialer offers Dock only while it is available. Tested handset earpiece, speaker, dock output and switching back after undocking.
- Enabled dock and undock sounds by default. Desk docking preserves the current app UI mode.

### Camera, video and graphics

- Corrected the overlapping FIMC and MFC memory reservations. Tested camera video recording and playback on the I9300.
- Enabled the Exynos hardware AVC decoder and updated cropped output handling and frame reset after flush. Included MediaCodec dequeue error handling and legacy ION/UMP compatibility fixes.
- Included shared graphics and framework fixes for surface initialization and pending window transactions, plus compatibility reporting for legacy Widevine.

### Kernel, responsiveness and storage

- Set the I9300's default maximum CPU frequency to 1.6 GHz with ondemand. Configured 600 MiB zRAM and shortened the dirty-page expiration interval to five seconds.
- Added ext4 quota support for adopted storage. Registered the GHASH provider before the existing kernel self-tests, resolving the encrypted-volume initialization failure.
- Settings now recognizes a card that is already adopted. The storage service aborts before repartitioning when it cannot tear down an existing volume. Tested encrypted microSD formatting and read-write remount after a restart on two GT-I9300 units.
- Added the sdcardfs `unshared_obb` option for compatibility with legacy OBB directories.

### Optional add-ons and known issues

- Updated the bundled Aurora Store to 4.8.5.
- Added restricted microG compatibility for both Android signing-information APIs. The optional [microG Services + Companion preview](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-companion-unified-preview) provides microG without the original Google Play Store. It was tested on this I9300 release and requires at least 196 MiB free in SYSTEM. Installation on a stock 1.5 GiB physical SYSTEM partition and OTA preservation remain unverified.
- Android security patch level remains August 5, 2024.
- Intermittent Wi-Fi SDIO delays were observed during testing. The USB connection can occasionally need a reconnect after boot.
- Back up your microSD before changing storage mode. Read/write failures and app startup stalls were observed during microSD testing, including after a card disappeared during use. A separate intermittent kernel panic in the internal storage path is still under investigation.

The final signed package booted with SELinux Enforcing on the second handset. Repartitioning is optional for add-ons that require more SYSTEM space.

Source branches: [device](https://github.com/html6405/android_device_samsung_i9300/tree/los21-i9300-release-20261220), [kernel](https://github.com/html6405/android_kernel_samsung_smdk4412/tree/los21-i9300-release-20261220), [vold](https://github.com/html6405/android_system_vold/tree/los21-i9300-release-20261220), [Settings](https://github.com/html6405/android_packages_apps_Settings/tree/los21-i9300-release-20261220).
