# Mirrd for Mac — releases

This repository holds the released builds of the Mirrd Mac app. It contains no source code.

## Install

Download **mirrd.dmg** from the [latest release](https://github.com/9iftedminds/mirrd/releases/latest), open it, and drag Mirrd into Applications. Mirrd needs macOS 26.5 or later.

## Updates

Once installed, Mirrd updates itself. It checks this repository's latest release every few hours, downloads new versions in the background, and asks you to restart when one is ready. You can also choose **Mirrd › Check for Updates…** at any time.

Each release has:

- `mirrd.dmg` — the installer, for a first install
- `Mirrd-<build>.zip` — the update the app downloads
- `appcast.xml` — the update feed the app reads

Every build is signed with Developer ID, notarized by Apple, and its update is signed with the Mirrd update key.
