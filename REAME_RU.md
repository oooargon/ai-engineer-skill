# ИИ-инженер АРГОН

[![Read in English](https://img.shields.io/badge/Read%20in-English-1f6feb?logo=googletranslate&logoColor=white)](README.md)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![Linux](https://img.shields.io/badge/Linux-x86__64-FCC624?logo=linux&logoColor=black)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-000000?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![Android](https://img.shields.io/badge/Android-APK-3DDC84?logo=android&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![iOS](https://img.shields.io/badge/iOS-unsigned%20IPA-0D96F6?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest)
[![Лицензия: MIT](https://img.shields.io/badge/Лицензия-MIT-blue.svg)](LICENSE)

> **ИИ-помощник для инженеров ЧПУ и ПТО.** Получайте справочную информацию,
> готовьте DXF и спецификации, упрощайте работу с производственной документацией
> в одном инженерном приложении.

## ✨ О приложении

ИИ-инженер АРГОН объединяет инженерный чат и практические инструменты для
повседневных задач ЧПУ и ПТО. Приложение помогает находить техническую
информацию, работать с проектными данными и эффективнее готовить материалы
для производства.

## 🚀 Установка

Установщики загружают файлы из последнего публичного релиза. Ссылки могут
временно возвращать 404, если релиз ещё не опубликован или в нём нет нужного
пакета.

### 🪟 Windows 11

Используйте MSIX Bundle, если он включён в последний релиз:

```powershell
$env:ARGON_INSTALLER_TYPE = "msixbundle"
irm https://ai.argon38.ru/install.ps1 | iex
```

### 🖥️ Windows 10 и Windows Server

Используйте установщик MSIX, если он включён в последний релиз:

```powershell
$env:ARGON_INSTALLER_TYPE = "msix"
irm https://ai.argon38.ru/install.ps1 | iex
```

Если формат не выбран, установщик использует EXE. Пакеты MSIX и MSIX Bundle
доступны, только если они включены в последний релиз.

### 🐧 Linux

Скрипт загружает подходящий доступный пакет:

```sh
curl -fsSL https://ai.argon38.ru/install.sh | sh
```

### 🍎 macOS

Запустите установщик явно через Bash:

```bash
curl -fsSL https://ai.argon38.ru/install.sh | bash
```

## 📥 Загрузки для всех платформ

Ссылки ведут на файлы последнего публичного релиза. Доступные пакеты и их
контрольные суммы SHA-256 смотрите на
[странице релизов](https://github.com/oooargon/ai-engineer-skill/releases/latest).
Прямая ссылка работает, только если соответствующий файл опубликован.

| Платформа | Пакет | Загрузка |
| --- | --- | --- |
| [![Windows 10](https://img.shields.io/badge/Windows-10-0078D4?logo=windows&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-x64.msix) [![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-appbundle.msixbundle) | Windows 10 \| 11: EXE, x64 / ARM64 MSIX, MSIX Bundle | [EXE](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win64.exe) · [x64 MSIX](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-x64.msix) · [ARM64 MSIX](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-arm64.msix) · [MSIX Bundle](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-win-appbundle.msixbundle) |
| [![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | x86_64: AppImage, DEB, RPM, TAR.GZ | [AppImage](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.AppImage) · [DEB](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.deb) · [RPM](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.rpm) · [TAR.GZ](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-linux-x86_64.tar.gz) |
| [![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | Apple Silicon: DMG, PKG, ZIP | [DMG](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-macos-arm64.dmg) · [PKG](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-macos-arm64.pkg) · [ZIP](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-macos-arm64.zip) |
| [![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | APK | [Загрузить](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-android.apk) |
| [![iOS](https://img.shields.io/badge/iOS-0D96F6?logo=apple&logoColor=white)](https://github.com/oooargon/ai-engineer-skill/releases/latest) | Неподписанный IPA; не устанавливается через App Store | [Загрузить](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/argon-ai-engineer-ios-unsigned.ipa) |

## 🔐 Контрольные суммы

Файл с контрольными суммами SHA-256 публикуется в релизе, если он включён в
состав его материалов:
[`sha256sums.txt`](https://github.com/oooargon/ai-engineer-skill/releases/latest/download/sha256sums.txt).

## 📄 Лицензия

Проект распространяется по лицензии [MIT](LICENSE).
