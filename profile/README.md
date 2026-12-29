<p align="center">
  <a href="#tabs">Menu tabs</a> · <a href="#overview">Overview</a> · <a href="#keywords">Keywords</a> · <a href="#setup">Setup</a> · <a href="#reqs">Requirements</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a>
</p>

<h1 align="center">🎛️ Dungeonborne Menu Cheatz — External Menu for Dungeonborne on Windows</h1>

[![Download Dungeonborne Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><b>Extracts, loot value and threat layers — the raid ends at an exit, not at a kill.</b></p>
<p align="center"><sub>Menu Cheatz · 2026 edition · Windows 10 / 11 · 64-bit</sub></p>

A menu for Dungeonborne built for the raid loop: exit points, loot worth per slot, and threat layers separated by type. Most raids are decided by what you carry out, not by who you out-aim.

> **What this is:** an external menu for **Dungeonborne** — four tabs, a readable config beside the executable, one profile per playstyle, and nothing written outside its own folder.

| | |
|---|---|
| Product | Dungeonborne Menu Cheatz |
| Type | menu with loot and extract layers for an extraction shooter |
| Game | Dungeonborne |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="tabs"></a>
## ✨ Menu tabs

Four tabs, eight options each. Expand a tab for the full list.

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- FOV ring drawn on screen so the boundary is visible
- Recoil compensation layered on top of aim, tunable separately
- Hitbox priority — head, chest, nearest visible part
- Aim trace readout showing the last engagement inside the menu
- Per-profile smoothing so a sniper and a rifle never share a curve
- Visibility check so the assist never engages through geometry
- Per-weapon aim profiles switched with a hotkey
- Close-range deadzone so adjacent targets do not pull the crosshair

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Snaplines drawn from screen centre
- Skeleton distance scaling for long-range readability
- Grenade and utility markers with a fuse readout
- Streamproof rendering so the overlay stays out of captures
- Skeleton rendering with joint points
- Minimal mode — two colours, boxes only, one hotkey
- Vehicle and emplacement markers by type
- Distance markers in metres with a configurable cap

</details>

<details>
<summary><b>🎒 Loot & extracts</b> — 8 options</summary>

- Safe container hints
- Raid timer and exfil window
- Extract markers with a shortest-path hint
- Per-map presets so a dense map stays readable
- Value-per-slot loot sorting instead of flat categories
- Boss and elite spawn markers
- Quest and key item highlighting
- Container tier markers

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Menu scale, opacity and theme controls
- Click-through mode while the menu is collapsed
- Tabs with a search box across every module
- Menu opened with one key, no injection dialog
- Log viewer with severity filtering
- Clean exit with no background process left behind
- Portable folder layout — move it, back it up, delete it
- Log rotation so long sessions stay readable

</details>

---

<a id="overview"></a>
## 📖 Overview

Extraction shooters punish greed and reward information. Knowing which exit is open, what a container is worth per slot and whether a squad is holding the corridor matters more than a five percent accuracy gain. The menu sequences it that way: intel first, enemy boxes second, aim third.

A note on the external design: the menu runs as its own process, draws over the game window, and reads only what it needs. That is why the build ships as a folder with a launcher rather than a patched binary — and it is also why the whole thing can be removed with one directory delete, leaving nothing in the registry.

The honest boundary: this is a concept build. Behaviour follows the game's own patches, specific version numbers are not promised, and a value a patch changes has to be re-checked in the config.

---

<a id="edition"></a>
## 🆕 2026 Edition — What Changed

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

---

<a id="keywords"></a>
## 🔍 SEO Keywords

dungeonborne menu cheatz, dungeonborne menu cheats, dungeonborne cheat menu, dungeonborne mod menu, dungeonborne menu, dungeonborne cheats, dungeonborne hacks, dungeonborne cheat panel, dungeonborne cheat download, dungeonborne menu download 2026, dungeonborne cheats 2026, dungeonborne esp, dungeonborne esp download, dungeonborne wallhack, dungeonborne wallhack download, dungeonborne aimbot

dungeonborne aimbot download, dungeonborne triggerbot, dungeonborne triggerbot download, dungeonborne radar, dungeonborne radar download, dungeonborne loot esp, dungeonborne loot esp download, dungeonborne extract esp, dungeonborne extract esp download, dungeonborne boss esp, dungeonborne boss esp download, dungeonborne no recoil, dungeonborne no recoil download, dungeonborne mod menu download, dungeonborne cheat panel download, dungeonborne external menu

dungeonborne external menu download, dungeonborne value filter, dungeonborne value filter download, dungeonborne player esp, dungeonborne player esp download, dungeonborne cheat features, dungeonborne menu tabs, dungeonborne cheat overlay, dungeonborne external overlay, dungeonborne cheat config, dungeonborne cheat profile, dungeonborne menu settings, dungeonborne cheat guide, dungeonborne cheat setup, dungeonborne cheat tutorial, dungeonborne cheat not working

dungeonborne cheat update, dungeonborne cheat reddit, dungeonborne cheat github, dungeonborne cheat working, dungeonborne menu cheatz download, dungeonborne best cheats, dungeonborne cheat pc, dungeonborne cheat windows 10, dungeonborne cheat windows 11, dungeonborne cheat system requirements

---

<a id="setup"></a>
## 📥 Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Dungeonborne and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

- **Not into Program Files.** Windows protects the folder and the menu needs write access to `config/`.
- **Antivirus exclusions** if the launcher is flagged — packed executables attract heuristic hits.
- **Keep a default profile.** An untouched layout is the only honest baseline for comparison.

## Files

```text
dungeonborne-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

---

<a id="reqs"></a>
## 🖥️ Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |
| Privileges | Administrator | Administrator |

---

<a id="fix"></a>
## 🛠️ Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add the folder to exclusions |
| Overlay not visible | Start the menu before the game window appears |
| Aim feels too strong | Raise smoothing and lower the FOV radius |
| Vision tab costs frames | Reduce draw distance and disable skeletons |
| Keys stop responding | Keep the game window focused; check the hotkey editor |
| Menu key does nothing | The bind was changed — reset `keys.ini` |
| Settings not saved | The folder is read-only; move it out of Program Files |
| Nothing works after a patch | A patch shifted values; check for a refreshed build |

---

<a id="faq"></a>
## ❓ FAQ

**Does it sort loot by value?**  
Yes, by value per inventory slot — which is how a container should be judged, not by category.

**Are extracts live?**  
Yes, including transit and vehicle exits where the game has them.

**Is there a minimal mode?**  
Yes, threats only, on one hotkey.

**What does external mean?**  
The menu runs outside the game process and does not modify game files.

**Where is the config stored?**
In `config/` beside the executable, as plain text you can diff and back up.

**How do I remove it?**
Delete the folder. Nothing is registered system-wide and no service remains.

---

[![Download Dungeonborne Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<p align="center"><sub>Dungeonborne Menu Cheatz · external menu · 2026</sub></p>
