# Argon AI Engineer

[![Read in Russian](https://img.shields.io/badge/Read%20in-Russian-2ea44f?logo=googletranslate&logoColor=white)](REAME_RU.md)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![Linux](https://img.shields.io/badge/Linux-x86__64-FCC624?logo=linux&logoColor=black)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-000000?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![Android](https://img.shields.io/badge/Android-APK-3DDC84?logo=android&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![iOS](https://img.shields.io/badge/iOS-unsigned%20IPA-0D96F6?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Engineering copilot for CNC and production engineering.** Get help with
> technical questions, equipment information, DXF preparation, BOM workflows,
> and production documentation in one AI-powered application.

## ✨ About

Argon AI Engineer brings engineering-focused chat and practical tools together
to support everyday CNC and PTO work—from finding relevant technical
information to preparing design and production data.

## 🚀 Installation

Installers fetch the latest available files from the public GitHub release.
Downloads may temporarily return 404 if a release or a particular platform
package has not been published yet.

### 🪟 Windows 11

Use the MSIX bundle when it is included in the latest release:

```powershell
$env:ARGON_INSTALLER_TYPE = "msixbundle"
irm https://ai.argon38.ru/install.ps1 | iex
```

### 🖥️ Windows 10 and Windows Server

Use the MSIX installer when it is included in the latest release:

```powershell
$env:ARGON_INSTALLER_TYPE = "msix"
irm https://ai.argon38.ru/install.ps1 | iex
```

The installer defaults to EXE when no package type is selected. MSIX and
MSIX Bundle are available only when included in the latest release.

### 🐧 Linux

The installer selects an available package for your system:

```sh
curl -fsSL https://ai.argon38.ru/install.sh | sh
```

### 🍎 macOS

Run the installer explicitly with Bash:

```bash
curl -fsSL https://ai.argon38.ru/install.sh | bash
```

## 📥 Downloads for all platforms

The links below follow the latest public release. See the
[releases page](https://github.com/oooargon/ai-engineer-skill/releases/latest)
for packages currently available and their SHA-256 checksums. Direct links are
available only when the corresponding asset has been published.

| Platform | Package | Download |
| --- | --- | --- |
| [![Windows 10](https://img.shields.io/badge/Windows-10-0078D4?logo=windows&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-x64.msix) [![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-appbundle.msixbundle) | Windows 10 \| 11: EXE, x64 / ARM64 MSIX, MSIX Bundle | [EXE](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win64.exe) · [x64 MSIX](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-x64.msix) · [ARM64 MSIX](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-arm64.msix) · [MSIX Bundle](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-appbundle.msixbundle) |
| [![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | x86_64: AppImage, DEB, RPM, TAR.GZ | [AppImage](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.AppImage) · [DEB](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.deb) · [RPM](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.rpm) · [TAR.GZ](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.tar.gz) |
| [![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | Apple Silicon: DMG, PKG, ZIP | [DMG](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-macos-arm64.dmg) · [PKG](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-macos-arm64.pkg) · [ZIP](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-macos-arm64.zip) |
| [![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | APK | [Download](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-android.apk) |
| [![iOS](https://img.shields.io/badge/iOS-0D96F6?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | Unsigned IPA; not an App Store install | [Download](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-ios-unsigned.ipa) |

## 🔐 Checksums

Release checksums are published in
[`sha256sums.txt`](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/sha256sums.txt)
when the file is included in the latest release.

## 📄 License

This project is distributed under the [MIT License](LICENSE).
