# SideQuest‑Trainer

**Author:** *IntersectScholar*
**Platform:** Windows 10 / Windows 11 (64‑bit) only
**Category:** Game trainer – cheat utilities for SideQuest and similar titles

---

## 🚀 What is SideQuest‑Trainer?

SideQuest‑Trainer is a lightweight, **Windows‑only** memory‑modding tool that injects custom cheats into SideQuest and other supported games.
- **Unlimited resources** – gold, gems, stamina, etc.
- **Toggleable hacks** – enable/disable individual cheats on‑the‑fly.
- **Configurable values** – set exact amounts you want.
- **Zero‑impact UI** – runs silently in the background with a tiny overlay.

All cheats are implemented via safe, read‑write memory patches; no DLL injection or kernel‑level modifications are used.

---

## 📦 Quick Install

| Action | Badge |
|--------|-------|
| **Download Trainer** | <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Installer-blue?style=flat-square&logo=windows" alt="Download"></a> |
| **View Documentation** | <a href="https://github.com/yourusername/SideQuest-Trainer/wiki"><img src="https://img.shields.io/badge/Docs-Wiki-lightgrey?style=flat-square&logo=github" alt="Wiki"></a> |
| **Report an Issue** | <a href="https://github.com/yourusername/SideQuest-Trainer/issues"><img src="https://img.shields.io/badge/Issues-Open-red?style=flat-square&logo=github" alt="Issues"></a> |

> **Note:** The installer automatically verifies Windows version and architecture. If you are on Windows 10/11 64‑bit you’re good to go.

---

## 🛠️ Features at a Glance

| ✅ Feature | Description |
|------------|-------------|
| **Resource Hacks** | Unlimited gold, gems, XP, stamina, etc. |
| **Stat Modifiers** | Change player level, damage, health, speed. |
| **One‑Click Toggles** | Activate/deactivate each cheat via the overlay. |
| **Save‑File Sync** | Changes persist across game restarts. |
| **Hotkey Support** | Assign custom hotkeys for each cheat. |
| **Low Footprint** | < 5 MB RAM, < 1 % CPU when idle. |
| **Auto‑Update** | Checks for new cheat tables on launch. |

---

## 📂 Repository Structure

```
SideQuest-Trainer/
├─ src/                # Core C++ source files (Win32 API, memory scanner)
├─ cheats/             # JSON‑based cheat tables for each supported game
├─ docs/               # Markdown docs, FAQ, changelog
├─ installer/          # NSIS script and assets for the one‑click installer
├─ .github/            # Issue templates & contribution guidelines
└─ README.md           # ← You’re here
```

---

## 🏁 Getting Started (Developers)

1. **Clone the repo**

   ```bash
   git clone https://github.com/yourusername/SideQuest-Trainer.git
   cd SideQuest-Trainer
   ```

2. **Build dependencies**
   - Visual Studio 2022 (Desktop development with C++)
   - Windows SDK 10.0.22621.0

3. **Compile**

   Open `SideQuest-Trainer.sln` and build the `Trainer` project in **Release‑x64** mode.

4. **Run**

   ```bash
   ./bin/Trainer.exe
   ```

   The trainer will auto‑detect any running SideQuest process and display the overlay.

---

## 🙋‍♀️ Contributing

Contributions are welcome! Please read our **[CONTRIBUTING.md](https://github.com/yourusername/SideQuest-Trainer/blob/main/CONTRIBUTING.md)** for guidelines on:

* Adding new game cheat tables (JSON format)
* Improving the overlay UI (Win32 GDI or Direct2D)
* Bug fixes & performance tweaks

---

## 📜 License

This project is licensed under the **MIT License** – see the [LICENSE](https://github.com/yourusername/SideQuest-Trainer/blob/main/LICENSE) file for details.

---

## 🔗 Related Projects

* **Cheat Engine** – General purpose memory scanner (for reference).
* **WinMem** – Another Windows‑only trainer framework.

---

> **Safety disclaimer:** Use this trainer at your own risk. It is intended for single‑player or offline modes only. The author is not responsible for bans, data loss, or any other consequences arising from its use.

---

**Happy hacking!** 🎮

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```