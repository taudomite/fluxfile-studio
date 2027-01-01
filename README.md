![FluxFile Studio for Windows and Android](banner.svg)

# FluxFile Studio

[![Preview](https://img.shields.io/github/v/release/taudomite/fluxfile-studio?include_prereleases)](https://github.com/taudomite/fluxfile-studio/releases)
![Downloads](https://img.shields.io/github/downloads/taudomite/fluxfile-studio/total)
![Stars](https://img.shields.io/github/stars/taudomite/fluxfile-studio)
![Windows](https://img.shields.io/badge/Windows-x64-305bdc)
![Android](https://img.shields.io/badge/Android-ARM64-1b8966)

Choose a file, run a tool locally, and save a new copy. FluxFile Studio is a closed-source preview. This repository distributes installers, verification materials and documentation.

**[Download Windows x64](https://github.com/taudomite/fluxfile-studio/releases/download/v0.1.0-alpha.2/FluxFile-Studio_0.1.0-alpha.2_windows_x64_setup.exe)** · **[Download Android ARM64](https://github.com/taudomite/fluxfile-studio/releases/download/v0.1.0-alpha.2/FluxFile-Studio_0.1.0-alpha.2_android_arm64.apk)** · [All releases](https://github.com/taudomite/fluxfile-studio/releases) · [Changelog](CHANGELOG.md)

## Windows preview

![Windows workspace, search and document tools](preview.gif)

These captures show a development build. The public Alpha 2 build does not include the page organizer or OCR shown here.

[Light workspace](workspace.png) · [Dark workspace](dark.png) · [Page organizer](pages.png) · [Offline recognition](ocr.png)

## What is available in Alpha 2

| Capability | Windows x64 | Android ARM64 |
| --- | --- | --- |
| Merge, rotate, extract and optimize PDFs | Experimental | Experimental |
| Convert and resize images | Included | Included |
| ZIP creation and listing | Included | Included |
| Restricted ZIP extraction | Included | Unavailable |
| Text, inventory and checksum tools | Included | Included |
| English and Vietnamese | Included | Included |
| Update checks and optional automatic download | Preview | Preview |

## Installation

1. Choose the matching asset in [GitHub Releases](https://github.com/taudomite/fluxfile-studio/releases). Compare the file hash with the release SHA256SUMS.txt.
2. On Windows 10 or 11 with WebView2, run the verified installer. Authenticode is pending. Windows may show an unknown publisher.
3. On Android 7 or newer with ARM64, open the verified APK and review the system prompt. Physical-device validation is pending.
4. Install manually from Alpha 1. In Alpha 2, choose Settings → Updates → Alpha for preview checks. Confirm installation yourself.

Keep your originals. Use trusted PDFs only. Complex forms, bookmarks and links may be lost. The app does not certify digital signatures. Update checks contact GitHub. File processing is local.

[Android certificate](android.cer) · [Updater public key](updater.pub) · [Security](SECURITY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Distribution terms](DISTRIBUTION.md)
