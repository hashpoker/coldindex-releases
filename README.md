<p align="center">
  <img src="assets/app-icon.png" alt="ColdIndex App Icon" width="96" height="96" />
</p>

<h1 align="center">ColdIndex</h1>

<p align="center">
  <strong>Scan external hard drives once. Search photos, video frames, duplicates, and backups offline — 100% read-only.</strong>
</p>

<p align="center">
  <a href="https://coldindex.top">Official Website</a> •
  <a href="https://github.com/hashpoker/coldindex-releases/releases/latest">Download Latest (v1.1.1)</a> •
  <a href="https://github.com/hashpoker/coldindex-releases/issues">Report a Bug / Request a Feature</a>
</p>

---

> **Note:** This repository hosts official compiled releases, checksums, changelogs, and the public issue tracker for **ColdIndex** (a commercial closed-source desktop app built with Rust + Tauri 2 + local SQLite).

## Why ColdIndex?

If you store photos, raw video footage, or project archives across **3–20+ external HDDs/SSDs**, finding a single clip or verifying whether a drive is safely backed up usually means pulling disks off the shelf and plugging them in one by one.

**ColdIndex** indexes each external drive into a fast local SQLite database on your computer and caches compact thumbnails—**without ever writing a single hidden file onto your external drives**.

### Key Features

- **100% Read-Only on External Drives** — Never creates `.coldindex`, `.DS_Store`, or hidden thumbnail folders on your cold storage media.
- **Offline Visual Search & QuickLook** — Search filenames, paths, extensions, sizes, and dates while drives are unplugged, with cached photo & video frame thumbnails.
- **Two-Drive Backup Check (`v1.1+`)** — Pick a source drive and compare it against a specific backup drive or *all other cataloged drives* to instantly list unbacked files.
- **Cross-Drive Duplicate Finder** — Detects duplicate files (`>= 1 MB`) across separate drives even if renamed, using `file size + head/tail 64 KB SHA-256` fingerprints (fast and gentle on 5400 RPM archive HDDs; strictly read-only, never auto-deletes).
- **Incremental Rescans & Volume Tracking** — Re-scan only what changed when you reconnect a drive.
- **Local-First & Zero Cloud** — No account required, no cloud uploads, and no tracking (only an optional daily update check against `coldindex.top/version.json` that you can disable in Settings).
- **Cross-Platform** — Native macOS Universal (`Apple Silicon + Intel`) and Windows (`x64`).

---

## Download (`v1.1.1`)

Get installers from **[GitHub Releases](https://github.com/hashpoker/coldindex-releases/releases/latest)** or directly from **[coldindex.top](https://coldindex.top)**:

| Platform | File | Size | SHA-256 |
|---|---|---|---|
| **macOS** (Apple Silicon & Intel Universal) | [`ColdIndex_1.1.1_universal.dmg`](https://github.com/hashpoker/coldindex-releases/releases/download/v1.1.1/ColdIndex_1.1.1_universal.dmg) | 13.8 MB | `101aeabc76d328b198c89bf02f9f873074438cc869c8e454d98f2b745ef233d4` |
| **Windows** (64-bit NSIS Setup) | [`ColdIndex_1.1.1_x64-setup.exe`](https://github.com/hashpoker/coldindex-releases/releases/download/v1.1.1/ColdIndex_1.1.1_x64-setup.exe) | 4.8 MB | `0cc8d9484dc5c1e603446f0464a18b9b5b5a55a86f9fcbab8ab5e3ee936ba716` |
| **Windows** (64-bit MSI) | [`ColdIndex_1.1.1_x64_en-US.msi`](https://github.com/hashpoker/coldindex-releases/releases/download/v1.1.1/ColdIndex_1.1.1_x64_en-US.msi) | 6.7 MB | `0c5464ba0d0e88b58c3ffcc5958694a417b0293c0eed014d5e4282b170d18cba` |

### First-Launch Note (Unsigned Indie Builds)

ColdIndex is independently developed and does not yet use paid Apple Developer ID / Microsoft EV code-signing certificates:

- **macOS:** After dragging `ColdIndex.app` into `/Applications`, if macOS Gatekeeper says the app is damaged or cannot be verified, clear the quarantine attribute once in Terminal:
  ```bash
  xattr -cr /Applications/ColdIndex.app
  ```
- **Windows:** If Microsoft Defender SmartScreen prompts on first run, click **More info → Run anyway**.

You can verify any installer against [`SHA256SUMS.txt`](https://github.com/hashpoker/coldindex-releases/releases/download/v1.1.1/SHA256SUMS.txt) before running it:
```bash
shasum -a 256 ColdIndex_1.1.1_universal.dmg
```

---

## Free vs. Pro

| Feature | Free | Pro (One-Time Lifetime) |
|---|---|---|
| Indexed external drives | Up to **2 drives** | **Unlimited drives** |
| Offline search & cached thumbnails | Included | Included |
| Cross-drive duplicate finder (`>= 1 MB`) | Included | Included |
| Two-drive Backup Check | Included | Included |
| 100% read-only local SQLite catalog | Included | Included |
| Devices per license | — | Up to **3 devices** |
| Price | **$0** | **$15** one-time (no subscription) |

---

## Comparison

| Tool | Platforms | Read-Only on Drives | Cross-Drive Backup Check | Pricing |
|---|---|---|---|---|
| **ColdIndex** | macOS & Windows | Yes | Built-in (Free & Pro) | Free (2 drives) / **$15** one-time |
| NeoFinder / abeMeda | macOS / Windows (separate) | Yes | Partial | ~$39+ per platform |
| DiskCatalogMaker | macOS only | Yes | No | ~$39.99 |
| WinCatalog | Windows only | Yes | No | ~$39.95 |

---

## Feedback & Support

- Found a bug or want a feature (e.g., new RAW camera format support, export formats, NAS/SMB workflows)? **[Open an Issue](https://github.com/hashpoker/coldindex-releases/issues/new)**.
- Official website & FAQ: **https://coldindex.top**

---

## 中文简介

**ColdIndex** 是一款面向摄影师、视频剪辑师与多硬盘归档用户的跨平台（macOS / Windows）离线移动硬盘目录与缩略图索引工具：
- **100% 只读不写盘**：所有索引与缩略图缓存均保存在本机 SQLite，绝不向移动硬盘写入任何隐藏文件。
- **断盘可视化搜索 + 跨盘查重 + 备份检查**：支持离线搜文件名/格式/缩略图、基于文件大小与头尾 64 KB SHA-256 跨盘查重、以及双下拉选择「源盘 vs 指定盘/其余全部盘」核对未备份文件。
- **免费与买断**：免费版支持 2 块硬盘（含搜索、缩略图、查重、备份检查）；Pro 版一次性买断解锁无限硬盘（支持 3 台设备，官网支持支付宝与国际卡）。
- 官网：https://coldindex.top/?lang=zh
