<div align="center">

<img src="docs/assets/tnrp-hero-banner.jpg" alt="The Nimbus Recompilation Project (TNRP) — 16 Native Ports · 4 Consoles · One Launcher · Crossplay on Windows, Linux & Android" width="100%">

<br><br>

[![Website](https://img.shields.io/badge/Website-nimbusrecomp.org-7c3aed?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nimbusrecomp.org/)
[![Latest Release](https://img.shields.io/badge/Release-Alpha%202.4%20%2F%20Win%202.4.1-f59e0b?style=for-the-badge&logo=github&logoColor=black)](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux%20%7C%20Android-2563eb?style=for-the-badge)](#quick-install--setup-guide)
[![Games](https://img.shields.io/badge/TNRP%20Launcher-16%20Native%20Ports-10b981?style=for-the-badge)](#supported-games-16-titles--4-consoles)
[![AAL Total](https://img.shields.io/badge/AAL%20Ecosystem-24%20Ports%20(18%20World%20Firsts)-ec4899?style=for-the-badge)](#world-first-native-ports)

<br>

*NOTE* Rumble and APIS will come to the main TNRP launcher soon! For now it is available in the TNRP GC Vault and it's individual releases (Recomp Die Press) 

**The Nimbus Recompilation Project (TNRP)** is a free fan project by **Animorph Allocations (AAL)** bringing **16 statically recompiled console games across GameCube, GBA, PSP, and PlayStation 2** into one unified native launcher — with **zero emulation**, **precompiled Vulkan shaders**, **optional HD texture & movie packs**, and **built-in online crossplay across Windows, Linux, and Android**.

[**Download Latest Release**](#download-latest-builds-alpha-24--windows-241) · [**Quick Install & Setup**](#quick-install--setup-guide) · [**16 Supported Games**](#supported-games-16-titles--4-consoles) · [**Open-Source Stack & Textbooks**](#open-source-infrastructure--free-textbooks) · [**Watch Trailer**](https://pub-c43e1e02f5fe49a39b0aae898e74e6ce.r2.dev/video/alpha-2.3/TNRP-Alpha-2.3-Trailer.mp4)

</div>

---

> **Legal Notice — Bring Your Own Media:** TNRP distributes **only** the native runtime and launcher. **No copyrighted game assets, ROMs, disc images, or BIOS files are included.** You must supply your own legally dumped discs or ROMs matching the regions listed below.

---

## Download Latest Builds (Alpha 2.4 / Windows 2.4.1)

This repository distributes finished, verified release builds. Grab the build for your device below or from [**GitHub Releases**](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases):

| Platform | Requirements | Download | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Windows x64** | Windows 10/11 · Vulkan GPU | [**`Nimbus-Alpha-2.4.1-Windows-x64.zip`**](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/download/alpha-2.4.1/Nimbus-Alpha-2.4.1-Windows-x64.zip) | `4f62b269418367cc67a8d3192086bf07dae95765fb709e744d0496f4e719cd8e` |
| **Linux x86_64** | Linux (Ubuntu 26.04 / Steam Deck) · Vulkan GPU | [**`Nimbus-Alpha-2.4-Linux-x86_64.run`**](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/download/alpha-2.4/Nimbus-Alpha-2.4-Linux-x86_64.run) | `df884612eee0d02710970eac3286200e53e76bb5e866249f96cad874ecfbbb4f` |
| **Android arm64** | Android 13+ · Vulkan GPU (Phones & Handhelds) | [**`Nimbus-Alpha-2.4-Android-arm64.apk`**](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/download/alpha-2.4/Nimbus-Alpha-2.4-Android-arm64.apk) | `cdd35799fb7d9363e6dc3cea2ec1a231c5270b22174aecb195028576e4d311b5` |

> **Verify integrity:** Check your download against `SHA256SUMS` (`sha256sum -c SHA256SUMS` on Linux or `Get-FileHash <file> -Algorithm SHA256` in PowerShell).  
> **Windows Alpha 2.4.1 note:** Fixes an issue where launching `nimbus-launcher.exe` directly could report a missing `SDL3.dll`; both `nimbus.exe` and `nimbus-launcher.exe` now launch cleanly.  
> **Optional HD Texture & Movie Packs:** Download separately from [**nimbusrecomp.org**](https://nimbusrecomp.org/#alpha-2-4).

---

## Quick Install & Setup Guide

### 1. Install & Launch

<table>
<tr>
<td width="33%" valign="top">

#### Windows (x64)
1. Download **`Nimbus-Alpha-2.4.1-Windows-x64.zip`**.
2. Extract the entire zip to a normal folder (e.g. `C:\Games\Nimbus\`) — do **not** run directly from inside the zip preview.
3. Double-click **`nimbus.exe`** (or `nimbus-launcher.exe`).
4. If Windows prompts for a missing VC++ runtime, install the official [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe).

</td>
<td width="33%" valign="top">

#### Linux & Steam Deck (x86_64)
1. Download **`Nimbus-Alpha-2.4-Linux-x86_64.run`**.
2. Make it executable and launch:
```bash
chmod +x Nimbus-Alpha-2.4-Linux-x86_64.run
./Nimbus-Alpha-2.4-Linux-x86_64.run
```
3. **Steam Deck users:** Add the `.run` file as a Non-Steam Game in Desktop Mode (no Proton required — it runs natively!).

</td>
<td width="33%" valign="top">

#### Android (arm64)
1. Download **`Nimbus-Alpha-2.4-Android-arm64.apk`** on your phone or handheld (Retroid Pocket 5, Odin, Pixel, etc.).
2. Open the APK and allow installation from your browser/file manager if prompted.
3. Open **Nimbus** from your app drawer.
4. For optional HD textures on Android handhelds, always choose the **`-Android-2x-lite`** pack.

</td>
</tr>
</table>

### 2. First-Time Setup (Takes ~60 Seconds)

1. **Accept Terms & Enter Birth Year:** On first launch, review and accept the notice screen and confirm your birth year to enter the launcher.
2. **Link Your Legal Disc Image or ROM:**
   - Open the **Library** tab, select any game card, and click/tap **Link Disc / ROM** under **Your Files** (or use the **Files** tab to link multiple games at once).
   - Point Nimbus to your legally dumped `.iso`, `.gcm`, `.gba`, or `.cso`/`.iso` file matching the title's region ID.
   - Once verified, the card flips to **`READY`** — press **PLAY** to launch natively!
3. **Link Optional HD Texture & Movie Packs (Recommended):**
   - Download optional HD packs for your games from [**nimbusrecomp.org**](https://nimbusrecomp.org/#alpha-2-4).
   - Select **HD Textures** or **HD Movies** on the game's page in the launcher and pick the downloaded pack. Packs load automatically through the launcher — no manual folder hunting required.
4. **Play Online Crossplay (Zero Port Forwarding):**
   - Open the **Friends** tab to view your **Tag** and **Friend Code (`XXXX-XXXX`)**, add friends, or start a **Party** (up to 4 players with optional built-in voice chat).
   - On any game's page, pick **Quick Match**, **Find Matches** (public lobbies), **Host Online** (generates a shareable join code that works across any NAT/router), **Join by Code**, or **Host LAN**.
   - Regional relay servers run in **16 cities worldwide** with full crossplay across Windows, Linux, and Android.

### 3. Essential In-Game Controls & Shortcuts

| Action | Keyboard (PC) | Controller / Steam Deck |
| :--- | :--- | :--- |
| **Open In-Game Settings & Graphics Menu** | `F1` | **`Select / Back + Start`** |
| **Toggle Performance Overlay (FPS / Frame / GPU)** | `F3` | Via `F1` / In-Game Menu |
| **Fullscreen Toggle** | `F11` / `Alt + Enter` | Via In-Game Menu |
| **Rebind Controls / Swap HD Textures / Resolution** | `F1` → Settings | `Select / Back + Start` → Settings |

---

## Inside the Nimbus Launcher

<div align="center">
<table>
<tr>
<td align="center" width="33%">
<img src="docs/assets/launcher-game-online.jpg" alt="Nimbus Launcher — Game Page, Quick Match, Host Online, and File Linking" width="260"><br>
<sub><b>Game Page & Online Modes</b><br>One-tap Play, Quick Match, Public Lobbies, Room Codes & File Linking</sub>
</td>
<td align="center" width="33%">
<img src="docs/assets/launcher-friends.jpg" alt="Nimbus Launcher — Friends List and Friend Codes" width="260"><br>
<sub><b>Unified Friends List</b><br>Cross-platform Friend Codes & instant invites across all 16 games</sub>
</td>
<td align="center" width="33%">
<img src="docs/assets/launcher-party.jpg" alt="Nimbus Launcher — Party System and Voice Chat" width="260"><br>
<sub><b>Crossplay Parties & Voice</b><br>Up to 4-player parties, 2v2 team search & built-in noise-gated voice</sub>
</td>
</tr>
</table>
</div>

---

## How It Works: From Disc to Crossplay

<div align="center">
<img src="docs/assets/tnrp-disc-to-crossplay.jpg" alt="TNRP Architecture: From Disc to Crossplay" width="100%">
</div>

<br>

TNRP is **not an emulator** and contains **no CPU interpreter or JIT fallback**. Game executables from four distinct console architectures (**GameCube PowerPC**, **GBA ARM7TDMI**, **PSP MIPS Allegrex**, and **PS2 MIPS R5900**) are translated ahead of time into native C code, compiled into native cores, and connected to four console hosts sharing one unified **Vulkan renderer**, **precompiled shader pipeline**, **launcher**, **input stack**, and **crossplay netplay layer**.

- **Zero mid-match shader stutter:** Shaders are precompiled ahead of time.
- **Parallel HD asset pipeline:** Optional upscaled texture packs (including GPU-compressed BC7/ASTC packs preloaded into graphics memory for Bleach: Heat the Soul 7, Ultimate Ninja 5, and Gundam vs. Gundam NEXT PLUS) and HD movie packs ship as separate downloads.
- **One unified experience:** All 16 games share one launcher, one friends list, one party & voice system, and one controller configuration across Linux, Windows, and Android.

---

## Supported Games (16 Titles · 4 Consoles)

Every title below runs natively on **Windows x64**, **Linux x86_64**, and **Android arm64** with built-in crossplay:

### PlayStation Portable (6 Games — 6/6 World Firsts)

| Game | Region / ID | Highlights |
| :--- | :--- | :--- |
| **Bleach: Heat the Soul 7** *(New in 2.3)* | Asia · `NPHG00087` | 80+ fighters, 4-player Ad-Hoc upgraded to online crossplay, preloaded HD packs |
| **Mobile Suit Gundam: Gundam vs. Gundam NEXT PLUS** | Japan · `NPJH50107` | Japan-only arena fighter with English text options, HD textures & 2v2 (4P) online crossplay |
| **Ridge Racer 2** | Europe / Japan · `UCES00422` | 2–8 player online crossplay racing via Wireless Battle, plus HD texture & movie packs |
| **Dragon Ball Z: Tenkaichi Tag Team** | North America · `ULUS10537` | 2v2 tag battles online with up to 4 players across PC and handhelds |
| **Dragon Ball Z: Shin Budokai** | North America · `ULUS10081` | Dimps's PSP fighter with online versus across every platform |
| **Dragon Ball Z: Shin Budokai – Another Road** | North America · `ULUS10234` | Full Future Trunks story + Ad-Hoc versus upgraded to online crossplay |

### PlayStation 2 (5 Games — 4/5 World Firsts)

| Game | Region / ID | Highlights |
| :--- | :--- | :--- |
| **Yu Yu Hakusho Forever** *(New in 2.4)* | Japan · `SLPS-25499` | Japan-only PS2 arena fighter with HD texture/movie packs & 2P online crossplay |
| **Naruto Shippuden: Ultimate Ninja 5** | Europe / Japan · `SLES-55605` | Final PS2 Ultimate Ninja (never released in NA), preloaded HD textures & online play |
| **Dragon Ball Z: Infinite World** | North America · `SLUS-21842` | Final Budokai-engine title, running natively free of emulation slowdowns |
| **Super Dragon Ball Z** | North America · `SLUS-21442` | Crafts & Meister's arcade-style fighter with cross-platform online versus |
| **Dragon Ball Z: Budokai Tenkaichi 3** | North America · `SLUS-21678` | Lifted directly from the disc with 3-platform crossplay, precompiled shaders & parties |

### GameCube (3 Games — 2 World Firsts + 1 GameCube First)

| Game | Region / ID | Highlights |
| :--- | :--- | :--- |
| **Dragon Ball Z: Budokai 2** | North America · `GZ3E70` | First native port on any platform, with online versus & HD texture packs |
| **Dragon Ball Z: Sagas** | North America · `GZEE70` | 3D action-adventure with local & online 2P co-op, HD textures & upscaled cutscenes |
| **Dragon Ball Z: Budokai** | North America · `GD7E70` | First native port of the original GameCube release across Windows, Linux & Android |

### Game Boy Advance (2 Games — 2/2 World Firsts)

| Game | Region / ID | Highlights |
| :--- | :--- | :--- |
| **Dragon Ball Z: Supersonic Warriors** | North America · `AZJE70` | Local 2-player and online crossplay inside the launcher |
| **Dragon Ball Z: Taiketsu** | North America · `BDBE70` | Native multiplayer across every platform |

> **Imports brought to modern hardware:** Five TNRP titles — *Ultimate Ninja 5*, *Gundam vs. Gundam NEXT PLUS*, *Ridge Racer 2*, *Bleach: Heat the Soul 7*, and *Yu Yu Hakusho Forever* — never had an official North American release.

---

## Companion Standalone Apps (AAL Ecosystem — 24 Total Ports)

Three standalone GBA apps sit alongside the main TNRP launcher under **Animorph Allocations (AAL)**, bringing the ecosystem to **24 completed native ports** (**18 world firsts**) across Linux, Windows, and Android:

| Project | Games Included | World Firsts | Highlights |
| :--- | :--- | :---: | :--- |
| **TNRP** *(this repository)* | 16 games across GameCube, GBA, PSP & PS2 | **14 / 16** | Unified 4-console launcher, 2–8P crossplay, parties, voice, HD packs |
| [**TriBA**](https://github.com/AAL-TNRP-TRIBA/TriBA) | *The Legend of Zelda: A Link to the Past* (GBA), *Four Swords*, *The Minish Cap* | **2 / 3** | 2–4P rollback online crossplay & local split-screen |
| [**SABA**](https://github.com/AAL-TNRP-TRIBA/SABA) | *Sonic Advance*, *Sonic Advance 2*, *Sonic Advance 3* | **1 / 3** | 2–4P rollback online crossplay, Quick Match & compressed HD asset packs |
| [**KirBA**](https://github.com/AAL-TNRP-TRIBA/KirBA) | *Kirby & The Amazing Mirror*, *Kirby: Nightmare in Dream Land* | **1 / 2** | 2–4P rollback online co-op crossplay & Quick Match |

---

## World-First Native Ports

<details>
<summary><b>Click to expand the full 24-game World-First audit (TNRP, TriBA, SABA, KirBA)</b></summary>

<br>

**AAL > TNRP > STANDALONE (TriBA, SABA, KirBA).** Across all four projects, **18 of 24 native ports are world firsts**: 14 in TNRP, 2 in TriBA, 1 in SABA, and 1 in KirBA.

| Category (TNRP Launcher) | Count | Games |
| :--- | :---: | :--- |
| World-first native ports | **14** | Budokai 2, Sagas, Supersonic Warriors, Taiketsu, Tenkaichi Tag Team, Shin Budokai, Shin Budokai – Another Road, Infinite World, Super Dragon Ball Z, Ridge Racer 2, Naruto Shippuden: Ultimate Ninja 5, Gundam vs. Gundam NEXT PLUS, Bleach: Heat the Soul 7, Yu Yu Hakusho Forever |
| First port of the original GameCube release | **1** | Dragon Ball Z: Budokai (GameCube — ports the original GC version across Linux, Windows & Android with crossplay, rather than the Windows-only Xbox 360 HD Collection recompilation) |
| Independent clean-room lift with 3-platform crossplay | **1** | Dragon Ball Z: Budokai Tenkaichi 3 (lifted directly from the disc with precompiled shaders, built-in parties/voice, and Linux/Windows/Android crossplay) |

#### Standalone GBA Companions
- **TriBA** ([repo](https://github.com/AAL-TNRP-TRIBA/TriBA)): *Four Swords* (world-first playable native release + 2–4P online crossplay vs. local-only/incomplete projects like [FourSwordsRecomp](https://github.com/Jyhsus/FourSwordsRecomp), [lttp-recompiled](https://github.com/sp00nznet/lttp-recompiled), and [zeldaalttp](https://github.com/camthesaxman/zeldaalttp)); *A Link to the Past (GBA)* (world-first playable native port of the GBA release with Palace of the Four Sword & Riddle Quest, distinct from SNES ports [zelda3](https://github.com/snesrev/zelda3) and [ZeldaAlttPSNESRecomp](https://github.com/mstan/ZeldaAlttPSNESRecomp)); *The Minish Cap* (community projects include [zeldaret/tmc](https://github.com/zeldaret/tmc), [Project Picori](https://github.com/999sian/tmc), and [MinishCapRecomp](https://github.com/mstan/MinishCapRecomp); first 3-in-1 native app).
- **SABA** ([repo](https://github.com/AAL-TNRP-TRIBA/SABA) · [Alpha 1.0](https://github.com/AAL-TNRP-TRIBA/SABA/releases/tag/alpha-1.0)): *Sonic Advance 3* (world-first playable native cross-platform release with 2–4P rollback crossplay, Quick Match & HD packs; [SAT-R/sa3](https://github.com/SAT-R/sa3) is an in-progress C decomp); *Sonic Advance* & *Sonic Advance 2* (community projects include [SAT-R/sa2](https://github.com/SAT-R/sa2) and [SonicAdvanceRecomp](https://github.com/smiluredev/SonicAdvanceRecomp); SABA delivers the first 3-in-1 Linux/Windows/Android rollback crossplay release with compressed HD packs).
- **KirBA** ([repo](https://github.com/AAL-TNRP-TRIBA/KirBA) · [Alpha 1.0](https://github.com/AAL-TNRP-TRIBA/KirBA/releases/tag/alpha-1.0)): *Kirby: Nightmare in Dream Land* (world-first playable native cross-platform release with 2–4P rollback co-op; [overjt/knidl](https://github.com/overjt/knidl) is a GBA ROM decompilation); *Kirby & The Amazing Mirror* ([jiangzhengwenjz/katam](https://github.com/jiangzhengwenjz/katam) has community PC/web builds; KirBA brings both titles together across Linux, Windows & Android with rollback co-op crossplay).

</details>

---

## Open-Source Infrastructure & Free Textbooks

Rather than keeping the methods behind closed doors, TNRP has open-sourced its core recompilation infrastructure and published four free, full-length technical textbooks written straight from real engineering logs and code.

### Open-Source Tools & Runtime (GPLv3)

| Repository | Role |
| :--- | :--- |
| [**Nimbus Lifter**](https://github.com/thebabyhippo303/Nimbus-Lifter) | Ahead-of-time static binary translator (PowerPC / MIPS / ARM → C) |
| [**Eye of Providence**](https://github.com/thebabyhippo303/eye-of-providence) | Cross-platform Vulkan graphics renderer, HD pack loader & overlay |
| [**Kami-No-Shinden**](https://github.com/thebabyhippo303/Kami-No-Shinden) | Clean-room GameCube native host runtime |
| [**hashi-lib**](https://github.com/thebabyhippo303/hashi-lib) | Reusable runtime components for static recompilation |
| [**Kintoun**](https://github.com/thebabyhippo303/kintoun) | C decompilation beam-search permuter and matching workflow |

### Free Educational Textbooks

| Textbook | Read Online |
| :--- | :--- |
| **TNRP's Declassified Recomp Survival Guide** | [nimbusrecomp.org/textbook/](https://nimbusrecomp.org/textbook/) |
| **Hybrid Core Architecture** | [nimbusrecomp.org/hybrid-core-architecture/](https://nimbusrecomp.org/hybrid-core-architecture/) |
| **The PSP Porting Handbook** | [nimbusrecomp.org/psp-handbook/](https://nimbusrecomp.org/psp-handbook/) |
| **The GameCube Porting Handbook** | [nimbusrecomp.org/gamecube-handbook/](https://nimbusrecomp.org/gamecube-handbook/) |

---

## CDN Mirrors & Release Archive

<details>
<summary><b>Click to view CDN mirrors and previous release notes</b></summary>

<br>

- **Current CDN Mirrors:** [R2 Alpha 2.4](https://pub-c43e1e02f5fe49a39b0aae898e74e6ce.r2.dev/builds/alpha-2.4/) · [R2 Windows Alpha 2.4.1](https://pub-c43e1e02f5fe49a39b0aae898e74e6ce.r2.dev/builds/alpha-2.4.1/windows/)
- **Earlier CDN Archives:** [Alpha 2.3](https://pub-c43e1e02f5fe49a39b0aae898e74e6ce.r2.dev/builds/alpha-2.3/) · [Alpha 2.2.1 (Linux & Windows)](https://pub-c43e1e02f5fe49a39b0aae898e74e6ce.r2.dev/builds/alpha-2.2.1/) · [Alpha 2.2.2 (Android APK)](https://pub-c43e1e02f5fe49a39b0aae898e74e6ce.r2.dev/builds/alpha-2.2.2/android/Nimbus-Alpha-2.2.2-Android-arm64.apk) · [Alpha 2.2](https://pub-c43e1e02f5fe49a39b0aae898e74e6ce.r2.dev/builds/alpha-2.2/)
- **Release Notes:** [Alpha 2.4.1 (Windows)](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/tag/alpha-2.4.1) · [Alpha 2.4](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/tag/alpha-2.4) · [Alpha 2.3](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/tag/alpha-2.3) · [Alpha 2.2.2](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/tag/alpha-2.2.2) · [Alpha 2.2.1](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/tag/alpha-2.2.1) · [Alpha 2.2](https://github.com/thebabyhippo303/nimbus-recompilation-project/releases/tag/alpha-2.2)

</details>

---

<div align="center">

**Official Website:** [nimbusrecomp.org](https://nimbusrecomp.org/) · **Contact:** `TheNimbusProject@yahoo.com`

*Made with AI assistance · Animorph Allocations (AAL)*

</div>
