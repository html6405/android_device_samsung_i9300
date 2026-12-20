# LineageOS 21 for Samsung Galaxy S III (GT-I9300)

This tree targets the international Exynos Galaxy S III (GT-I9300, `i9300` / `m0`).

- [ROM releases and changelogs](https://github.com/html6405/android_device_samsung_i9300/releases)
- [Report an issue](https://github.com/html6405/android_device_samsung_i9300/issues)
- [Exynos4 repartitioning tool](https://github.com/html6405/exynos4-repartition)

## Installation and updates

Use a recovery built for the GT-I9300 and verify the ROM filename and checksum against the release. Back up your data before installing. Follow the instructions for the chosen release, especially when moving from another ROM.

The regular LOS21 ZIP fits the stock 1.5 GiB SYSTEM partition. Repartitioning is optional if you need extra SYSTEM space for add-ons. The built-in Updater checks the existing html6405 OTA server. Its changelog and issue links point to this repository.

## microSD storage

Android erases the selected microSD card when switching between portable and internal storage. Back up the card first. On a GT-I9300 test device, Android formatted a card as internal storage and mounted the same encrypted volume read-write after a reboot.

## Known limitations

- Wi-Fi can take longer to connect or show intermittent SDIO timeouts. Include the build number, reproduction steps and a bug report when reporting this.
- The regular 1.5 GiB OTA has no verified microG add-on retention path. The original Play Store can put this 1 GB device under heavy memory pressure.
