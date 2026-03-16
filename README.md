# LINE Ad-Free Dual-App Build

Language:

[English](./README.md) | [日本語](./README.ja.md) | [繁體中文](./README.zh-TW.md)

Integrated LINE build with ad removal and dual-app support.

## Features

- Ad-free experience for a cleaner interface
- Dual-app support for running alongside the original LINE app
- The clone build is renamed to `LINEc` for easier distinction from the original LINE app
- Prebuilt release APKs for easy installation
- Broadcast support via `xplineme.ACTION_MESSAGE` and `xplineme.ACTION_CHAT` for third-party apps to receive and organize message data
- By default, messages older than 30 minutes are not synchronized

## Download

Download the latest APK from the [Releases](../../releases) page.

## Installation

1. Download the latest release APK.
2. Allow installation from unknown sources if your device requires it.
3. Install the APK on your device.
4. Open the app and complete setup as needed.

## Notes

- This repository is mainly used to publish prebuilt release builds.
- Compatibility may vary by Android version, device, and existing LINE installation state.
- Back up important data before installing any modified build.

## Known Issues

- Running the clone build and the original LINE app at the same time may cause connection conflicts, which can lead to missed messages on one side. It is recommended to sign in with different accounts.

## Disclaimer

- This is an unofficial build and is not affiliated with or endorsed by LINE Corporation.
- LINE is a trademark of its respective owner.
