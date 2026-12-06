# Configs

| | |
|---|---|
| Status | Placeholder |
| Last reviewed | 2026-12-06 |
| Applies to | Standard configuration files and scripts for club radios |

## What will go here

This folder is empty for now. It will hold files that make every club radio set up the same way, for example:

- **Repeater command lists:** the exact commands from [Firmware and configuration](../docs/repeater/firmware-and-config.md), in a text file you can copy from, one per board type, named `<board>-<role>.txt` (see [Naming conventions](../docs/network/naming-conventions.md#files-in-this-repository)).
- **Channel QR codes** for public club channels only (never private channel keys).
- **3D-print files** for the starter companion case, or a link to where they are kept.
- **Helper scripts**, if the club writes any, each with a short note saying what it does.

## Rules for this folder

- **No secrets.** This repository is public. Never commit admin passwords, private channel keys, Wi-Fi passwords or private keys (`get prv.key` output). Where a file needs a secret, commit a template with an empty value and keep the real file out of Git.
- Each file says which firmware version it was tested with.
- Values must match [Standard settings](../docs/network/standard-settings.md). If they differ, the standard settings page wins; fix the file.
