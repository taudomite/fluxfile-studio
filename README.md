<p align="center"><img src="stack.svg" width="310" alt="FluxFile Studio"></p>

# FluxFile Studio
**Every file. One workspace.**

![Windows](https://img.shields.io/badge/Windows-Alpha-2563eb)
![Android](https://img.shields.io/badge/Android-Alpha-7c3aed)
![Release](https://img.shields.io/github/v/release/taudomite/fluxfile-studio?include_prereleases)
![Downloads](https://img.shields.io/github/downloads/taudomite/fluxfile-studio/total)
![Stars](https://img.shields.io/github/stars/taudomite/fluxfile-studio)

This is the official distribution repository for FluxFile Studio, a closed-source file toolkit. Source code is maintained separately.

The alpha includes PDF organization, image conversion, text cleanup, ZIP archives and checksum reports. Core processing runs locally without uploading documents or requiring an account.

## Downloads

[Official releases and version history](https://github.com/taudomite/fluxfile-studio/releases) · [Report a problem](https://github.com/taudomite/fluxfile-studio/issues)

[Windows x64 installer](https://github.com/taudomite/fluxfile-studio/releases/download/v0.1.0-alpha.2/FluxFile-Studio_0.1.0-alpha.2_windows_x64_setup.exe) · [Android ARM64 APK](https://github.com/taudomite/fluxfile-studio/releases/download/v0.1.0-alpha.2/FluxFile-Studio_0.1.0-alpha.2_android_arm64.apk) · [Alpha notes](https://github.com/taudomite/fluxfile-studio/releases/tag/v0.1.0-alpha.2)

Upgrading from Alpha 1 requires a manual download. Starting with Alpha 2, Settings → Updates lets you select a channel and opt into automatic downloads. Installation requires confirmation.

This preview has no Windows Authenticode certificate. Android device tests are pending. Check its SHA-256 against SHA256SUMS.txt before installing. Keep the original files and review results before sharing.

Please leave personal documents and filenames out of issue reports.

## Workspace preview

The shared alpha interface at desktop width. Native installation testing is still in progress.

![FluxFile Studio alpha workspace](workspace.png)

## Verification

[Android public certificate](android.cer) · [Tauri updater public key](updater.pub)

The updater signature is separate from Windows Authenticode.
