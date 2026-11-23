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

**Last updated:** 2026-11-23 16:54 (北京时间), automatically generated.

<a id="本周榜单"></a>
## 2. 本周榜单(2026-W48)

| 排名 | 项目 | 简介 | 语言 | ⭐ Star |
| --- | --- | --- | --- | --- |
| 1 | [ItsNotRexed/Leonida](https://github.com/ItsNotRexed/Leonida) | Leonida Is A Native PC Recompilation Of The Xbox Version Of Grand Theft Auto 6 | Python | 17654 |
| 2 | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | Rewrite your whole app in Rust, one piece at a time, checked against the original's recorded behavior at every step. CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby and Java. | Rust | 8283 |
| 3 | [bookwjitchieni1986/blender-ai-mcp-addon](https://github.com/bookwjitchieni1986/blender-ai-mcp-addon) | AI assistant and MCP server for Blender: visual chat, scene tools, multi-agent workflows. Works with ChatGPT/GPT, Claude, Gemini, Ollama, OpenCode. Blender AI addon, copilot for 3D, bpy Python scripting, MCP integration. | - | 2757 |
| 4 | [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | Don't rewrite it in Rust. Rewrite the 5% that's slow: profile Python, Node or Ruby apps, port the hot functions with your coding agent, prove they behave the same. | Rust | 2437 |
| 5 | [iamajmeena/neonclipping](https://github.com/iamajmeena/neonclipping) | Paste a link, get captioned 9:16 clips in ~2 min. Free, local, open-source clipping engine (audio-first, YouTube captions, local LLM). | Python | 2199 |
| 6 | [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | Agent skill for hill-climbing local LLM serving speed (decode, speculative decoding, prefill, KV, startup, TTFT) on any hardware and quantization | Python | 2014 |
| 7 | [omonkeyz/xbox-emulator](https://github.com/omonkeyz/xbox-emulator) | Progress notes for running Xbox Series X\|S builds on PC (TomBox + rage9) | Rust | 1424 |
| 8 | [R0Y00/Xbox2Windows](https://github.com/R0Y00/Xbox2Windows) | GTA VI static recompilation research for x64 Windows. Source-built EXEs run on Windows, and two translated pixel shaders match reference outputs on hardware and WARP. Full-game startup is unverified. | Python | 1368 |
| 9 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Windows shell replacement in Rust: taskbar, file manager, NTFS search, task manager, disk cleaner. One installer exe. | Rust | 1299 |
| 10 | [chuanqisun/spaceship](https://github.com/chuanqisun/spaceship) | Steer ideas like a space pilot! | HTML | 1056 |

<a id="历史榜单"></a>
## 3. 历史榜单

- [2026-W48](archives/2026-W48.md)
- [2026-W47](archives/2026-W47.md)
- [2026-W32](archives/2026-W32.md)
- [2026-W31](archives/2026-W31.md)

## 4. 它是怎么工作的

- `scripts/fetch_trending.py`:调用 GitHub Search API,取「最近 7 天新建、按 star 排序」的前 10 个仓库,重写本 README 并存档到 `archives/`。
- `.github/workflows/update.yml`:GitHub Actions 每周一上午(北京时间)自动运行脚本,有变化就自动 commit。
- 口径说明:GitHub API 不提供「本周 star 增量」,故采用「本周新建项目 star 数」作为热度近似,与多数 trending 榜单做法一致。
