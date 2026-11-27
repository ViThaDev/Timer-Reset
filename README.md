# Timer Reset

[![Latest release](https://img.shields.io/github/v/release/ViThaDev/Timer-Reset?label=release&color=3b82f6)](https://github.com/ViThaDev/Timer-Reset/releases/latest) [![macOS](https://img.shields.io/badge/platform-macOS-1e293b)](https://github.com/ViThaDev/Timer-Reset/releases/latest) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ViThaDev-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/ViThaDev)

**Timer Reset** is a lightweight native macOS utility that resets a configured preference plist date and updates matching folder timestamps — either manually with one click or automatically in the background.

## Features

- **One-Click Manual Reset (`Reset to Today`)** — Updates the configured preference date and target folders immediately.
- **Automatic Background Schedule** — Runs a lightweight macOS background helper (`TimerResetWorker`) that checks every 240 hours after `FirstRunDate` and updates automatically.
- **Safe Local Operation** — Never follows symbolic links, runs 100% locally on your Mac, and does not send any data over the network.

## Screenshot

<!-- Drag and drop your Timer Reset screenshot here in the GitHub editor -->

## Download

You can get the latest `.dmg` installer **[here](https://github.com/ViThaDev/Timer-Reset/releases/latest)**.

## Installation

1. Open the downloaded `.dmg` and drag **Timer Reset.app** into **Applications**.
2. If macOS Gatekeeper warns on first launch (ad-hoc signed build), run once in Terminal:
   ```bash
   xattr -cr "/Applications/Timer Reset.app"
   ```
3. Open **Timer Reset** from Applications. If you enable **Automatic check**, click **Open Background Settings** and allow Timer Reset in **System Settings → Login Items & Extensions**.

## Disclaimer

For general macOS preference and timestamp management only. Provided "as is" without warranty of any kind.
