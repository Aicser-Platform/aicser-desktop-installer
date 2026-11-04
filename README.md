<div align="center">

# Aicser Desktop

**The Aicser AI data platform as a private, offline-first desktop app.**

Ask questions about your data, build dashboards, sheets, documents and notebooks, and work on files that
never leave your computer, with Aicser Cloud one click away when you need it.

[**Download the latest version**](https://github.com/Aicser-Platform/aicser-desktop-installer/releases/latest)

</div>

---

This repository hosts the official **installers** for Aicser Desktop on Windows, macOS and Linux. It holds
release files only; the application source code is not published here.

## Contents

- [Download](#download)
- [System requirements](#system-requirements)
- [Installation](#installation)
- [Updates](#updates)
- [What's included](#whats-included)
- [Plans](#plans)
- [Privacy and security](#privacy-and-security)
- [Uninstalling](#uninstalling)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Download

Open the [latest release](https://github.com/Aicser-Platform/aicser-desktop-installer/releases/latest) and,
under **Assets**, download the file for your system:

| System                          | File                              | Notes                                       |
| ------------------------------- | --------------------------------- | ------------------------------------------- |
| **Windows** (recommended)       | `Aicser_<version>_x64-setup.exe`  | Standard installer for most users           |
| Windows (IT deployment)         | `Aicser_<version>_x64_en-US.msi`  | For managed installs (Intune, Group Policy) |
| **macOS** (Apple silicon/Intel) | `Aicser_<version>_universal.dmg`  | One download for every Mac                  |
| **Linux** (Ubuntu, Debian)      | `Aicser_<version>_amd64.deb`      | Install with your package manager           |
| Linux (Fedora, RHEL)            | `Aicser-<version>-1.x86_64.rpm`   | Install with your package manager           |
| Linux (any distribution)        | `Aicser_<version>_amd64.AppImage` | Portable, no installation needed            |

Files ending in `.sig`, `.tar.gz` or named `latest.json` are used by the built-in updater. You do not need
to download them.

Releases marked **Pre-release** are previews for testing and may be less stable.

## System requirements

| System  | Minimum                                                                  |
| ------- | ------------------------------------------------------------------------ |
| Windows | Windows 10 or 11, 64-bit (x64)                                           |
| macOS   | macOS 10.15 Catalina or later, Apple silicon or Intel                    |
| Linux   | 64-bit (x86_64), Ubuntu 22.04 or later or equivalent, with WebKitGTK 4.1 |

Recommended: 8 GB of memory and 1 GB of free disk space, plus room for the data you work with locally.
An internet connection is needed only for Aicser Cloud features, sign-in and updates.

## Installation

### Windows

1. Download `Aicser_<version>_x64-setup.exe`.
2. Open it and follow the steps. If Microsoft Edge WebView2 is missing, the installer adds it
   automatically.
3. Start **Aicser** from the Start menu.

### macOS

1. Download `Aicser_<version>_universal.dmg` and open it.
2. Drag **Aicser** into the **Applications** folder.
3. Start **Aicser** from Applications or Launchpad.

### Linux

**Debian / Ubuntu**

```sh
sudo apt install ./Aicser_<version>_amd64.deb
```

**Fedora / RHEL**

```sh
sudo dnf install ./Aicser-<version>-1.x86_64.rpm
```

**AppImage**

```sh
chmod +x Aicser_<version>_amd64.AppImage
./Aicser_<version>_amd64.AppImage
```

## Updates

To update, download the newest version from the
[latest release](https://github.com/Aicser-Platform/aicser-desktop-installer/releases/latest) and run the
installer again. It replaces the old version and keeps your workspace, settings and sign-in. You can see
your current version in Settings › About.

## What's included

### On this computer: free, offline, no account

- **Local files**: open CSV, TSV, Excel, Parquet and JSON files and query them without changing the originals.
- **SQL editor**: autocomplete, formatting, results, charts, CSV export and query history.
- **Ask with your own key**: chat with your local data using your own Google Gemini key.
- **Sheets**: an Excel-compatible spreadsheet with formulas, sorting, filters, conditional formats, pivots
  and `.xlsx` import and export.
- **Docs**: Word-like documents in English and Khmer, with `.docx` open and export.
- **Slides**: presentations with themes, shapes, pictures, speaker notes, full-screen presenting and
  `.pptx` open and export.
- **Notebooks**: SQL, Markdown and Python cells (NumPy, pandas, Matplotlib), running on your computer.
- **Charts and dashboards**: build them over your local data.

### With Aicser Cloud: signed in

- **Ask**: the Aicser AI analytics engine, with charts, SQL, follow-up questions and citations from your
  knowledge base.
- **Data sources**: connect databases and upload files to shared projects.
- **Dashboards and insights**: share with your team, comment and export PDF reports.
- **Alerts**: get notified by email, Slack, Microsoft Teams or webhook when a number crosses a threshold.
- **Team and organization**: members, roles and access, billing, integrations and embedding.

## Plans

| Plan           | Includes                                                                    |
| -------------- | --------------------------------------------------------------------------- |
| **Free**       | Everything on this computer. No account needed.                             |
| **Pro**        | Free, plus AI tools for local work (with your approval), on up to 2 devices |
| **Team**       | Pro, plus team collaboration and alerts in Aicser Cloud                     |
| **Enterprise** | Team, plus the enterprise data platform, integrations and white-label       |

Plans are bought and managed inside the app. Paid plans keep working offline for up to 14 days.

## Privacy and security

- **Your local files stay on your computer.** Aicser reads a private copy for analysis and never changes
  or uploads the originals.
- **Credentials are kept in your system's secure storage** (Windows Credential Manager, macOS Keychain or
  the Linux Secret Service), never in plain files.
- **Nothing is sent without your action.** Local features work fully offline. Cloud features connect only
  to Aicser servers once you sign in; Ask with your own key sends your question and the needed query
  results to Google Gemini only.
- **Locked-down app.** A strict content security policy and deny-by-default permissions limit what the app
  can access on your system.

Download Aicser Desktop only from this repository's
[releases page](https://github.com/Aicser-Platform/aicser-desktop-installer/releases) or from the official
Aicser website.

## Uninstalling

- **Windows**: Settings › Apps › Installed apps › **Aicser** › Uninstall.
- **macOS**: drag **Aicser** from Applications to the Trash.
- **Linux**: `sudo apt remove aicser` (Debian/Ubuntu), `sudo dnf remove aicser` (Fedora/RHEL), or delete the
  AppImage file.

Uninstalling keeps your local workspace so you can pick up where you left off after reinstalling.

## Troubleshooting

| Problem                                   | What to do                                                                                                               |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Windows shows "Windows protected your PC" | Make sure the file came from this repository, then select **More info** › **Run anyway**.                                |
| macOS says the app "can't be opened"      | Make sure the file came from this repository, then open System Settings › Privacy & Security and select **Open Anyway**. |
| Linux AppImage does not start             | Make it executable (`chmod +x`). On newer Ubuntu releases, install `libfuse2`.                                           |
| Cloud features say you are offline        | Check your internet connection, proxy or firewall. Local features keep working.                                          |
| Signed out after an update                | Sign in again from Settings › Account. Your local workspace is not affected.                                             |

## Support

For help, contact Aicser support or your organization's Aicser administrator. When reporting a problem,
include your operating system, the Aicser version (Settings › About) and the steps that led to it.

---

<div align="center">

© Aicser. All rights reserved. Aicser Desktop is proprietary software, provided under the Aicser terms of service.

</div>
