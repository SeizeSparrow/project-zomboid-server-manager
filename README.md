<div align="center">

<a href="https://seizesparrow.github.io/project-zomboid-server-manager/"><img src="assets/hero.svg" alt="Project Zomboid Server Manager banner" width="880"></a>

# Project Zomboid Server Manager

**Edit server settings, enable mods and create backups in one offline panel.**

[![Version](https://img.shields.io/badge/version-1.0.0-8b5cf6?style=for-the-badge)](https://seizesparrow.github.io/project-zomboid-server-manager/)  
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4?style=for-the-badge&logo=windows)](https://seizesparrow.github.io/project-zomboid-server-manager/)  
[![License](https://img.shields.io/badge/license-MIT-16a34a?style=for-the-badge)](LICENSE)  

[![⬇️ Download latest build](https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD-LATEST%20BUILD-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=18171f)](https://seizesparrow.github.io/project-zomboid-server-manager/)

*Free · offline · Windows 10/11 — no account, no telemetry.*

*The archive ships with a short access code, shown on the download page — the hosting provider requires it to serve the file.*

💡 **Good to know:** opens straight to the screen you need — no sign-in, no cloud, no waiting.

</div>

---

## 📖 Why You Need This

Project Zomboid Server Manager covers the everyday grind of Project Zomboid on your own files, without touching core game data and without an internet connection.


### ⚡ Key Features

| Feature | What it does |
|---|---|
| **Edit server settings** | Add entries to Edit server settings by ID or name, reorder them with a click, and the Project Zomboid file on disk is rewritten only after the integrity check passes. |
| **Enable mods** | Sort and filter enable mods by date or name without touching the underlying file — your Project Zomboid data keeps its original order on disk all the time. |
| **Create backups** | Mark entries done or pending in create backups with a checkbox; the Project Zomboid list counts both sides and shows the ratio at the top of the screen at a glance. |
| **Saved profiles** | The Saved profiles file is plain JSON: readable, hand-editable, diffable in git, and openable by any tool you already trust, not locked to this panel. |
| **Quick restore** | Quick restore checks the file before writing it: a malformed value is rejected on the spot and the previous Project Zomboid file stays intact instead of partially saved. |
| **Comparison view** | Type a value into Comparison view, press Enter, and it is on disk; the undo buffer keeps the last 20 edits, so a fat-fingered number never costs a session. |

## 📥 Download & Installation

1. **Download** the archive using the button at the top of this page.
2. **Extract** it with WinRAR or 7-Zip using the access code shown on the download page.
3. **Launch** the tool and point it at your game folder — it only writes where you choose.
4. **Run as Administrator only if** that folder is protected (e.g. inside Program Files); otherwise the normal start is enough.

Each entry is written when you change it, so closing the window early loses nothing.

## ❓ FAQ

<details>
<summary><b>Is this safe to use?</b></summary>

Yes. The tool works only with your local files: no code injection, no connection to game servers, nothing leaves your PC. It is the same kind of utility as a save editor or a config manager.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG copies of Project Zomboid?</b></summary>

Yes. The tool looks for the Project Zomboid folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender flag the download?</b></summary>

New unsigned tools that edit local files are often flagged by heuristic engines as a false positive: the warning is about the missing signature, not about a virus. Add the folder to Defender exclusions if it keeps removing the file.
</details>

<details>
<summary><b>Does it need an internet connection?</b></summary>

No. Every feature works offline — the tool only reads and writes files on your own machine.
</details>

## 🛠️ System Requirements

- **OS** — Windows 10 (1903+) or Windows 11, 64-bit
- **RAM** — 2 GB
- **Storage** — install into a user-writable folder (not Program Files)
- **Permissions** — admin only if you point the tool at a protected game folder

<div align="center">

<i>© 2026 Project Zomboid Server Manager · Not affiliated with the game's publisher or developer. · Free offline desktop utility, shipped as-is.</i>

</div>
