<div align="center">

# GitHub Trending Weekly

**Fresh repositories. Ranked by stars. Archived every week.**

An automated snapshot of the 10 most-starred repositories created during the last 7 days, generated with Python and GitHub Actions.

**[English](#overview) · [本周榜单](#本周榜单) · [历史榜单](#历史榜单)**

[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Weekly-2088FF?logo=githubactions&logoColor=white)](https://github.com/Cjj040721/GitHub-Trending-Weekly/actions)
[![Python](https://img.shields.io/badge/Python-Standard_Library-3776AB?logo=python&logoColor=white)](scripts/fetch_trending.py)
[![Ranking](https://img.shields.io/badge/Top-10_New_Repositories-2AA887)](#本周榜单)

</div>

---

<a id="overview"></a>
## 1. Overview

GitHub's Search API does not provide a weekly star-increment metric. This project uses a transparent approximation: **repositories created in the last 7 days, ranked by their current star count**. Every run rewrites this homepage and preserves a dated archive.

**Last updated:** 2026-11-30 17:44 (北京时间), automatically generated.

<a id="本周榜单"></a>
## 2. 本周榜单(2026-W49)

| 排名 | 项目 | 简介 | 语言 | ⭐ Star |
| --- | --- | --- | --- | --- |
| 1 | [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | An attempt at running GTA VI on PC | Rust | 14493 |
| 2 | [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | VIctory (Xbox Series compatibility layer) tuned for NVIDIA RTX cards: Series X at 2560x1440 with DLSS, about 26-30 fps on an RTX 5070, DLSS frame generation 2x-6x, an F1 settings menu and F3 stats panel, open water without dark blocks. Built on many repos combined into one. No game files or NVIDIA files included. | Rust | 10027 |
| 3 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | The Super Game Agent — ship your first $100K game with AI. Unity & Unreal for 20+ coding agents (Claude Code, Codex, DeepSeek) with 100+ viral games to remix. Publish 3D & mini-games to TapTap, WeChat, Douyin, Telegram & itch.io, and playable ads to 9 networks (AppLovin, Meta, TikTok & more). | TypeScript | 3907 |
| 4 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB), and from-scratch Mini-GPT trainer with live Braille TUI (32 KB) in 100% pure x86-64 NASM assembly. Zero C, zero libc, zero dependencies. | Python | 3887 |
| 5 | [Reukix/Reloc](https://github.com/Reukix/Reloc) | iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA) | Swift | 3765 |
| 6 | [ProjectLeonida/mandy](https://github.com/ProjectLeonida/mandy) | A continuation of Leonida, the Xbox > PC port interface for GTA VI | Python | 3625 |
| 7 | [fxceless/victory-fork](https://github.com/fxceless/victory-fork) | Work-in-progress fork of VIctory: getting an Xbox Series title to render and run on a Windows PC. No game files. | Rust | 3397 |
| 8 | [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | f*ck_data_brokers.py is a free, open-source Python script that sends opt-out and deletion requests to data brokers on your behalf. | Python | 2639 |
| 9 | [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | 100x is a skill by a former Cursor engineer that turns prompts into formally verified, production-ready code | JavaScript | 2567 |
| 10 | [Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer) | Free Windows 11 desktop app to customize Mica, Acrylic, and system backdrop effects for Win32 applications. | C# | 1902 |

<a id="历史榜单"></a>
## 3. 历史榜单

- [2026-W49](archives/2026-W49.md)
- [2026-W48](archives/2026-W48.md)
- [2026-W47](archives/2026-W47.md)
- [2026-W32](archives/2026-W32.md)
- [2026-W31](archives/2026-W31.md)

## 4. 它是怎么工作的

- `scripts/fetch_trending.py`:调用 GitHub Search API,取「最近 7 天新建、按 star 排序」的前 10 个仓库,重写本 README 并存档到 `archives/`。
- `.github/workflows/update.yml`:GitHub Actions 每周一上午(北京时间)自动运行脚本,有变化就自动 commit。
- 口径说明:GitHub API 不提供「本周 star 增量」,故采用「本周新建项目 star 数」作为热度近似,与多数 trending 榜单做法一致。
