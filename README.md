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

**Last updated:** 2026-12-07 17:42 (北京时间), automatically generated.

<a id="本周榜单"></a>
## 2. 本周榜单(2026-W50)

| 排名 | 项目 | 简介 | 语言 | ⭐ Star |
| --- | --- | --- | --- | --- |
| 1 | [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP server | Rust | 11900 |
| 2 | [larpcity/larp](https://github.com/larpcity/larp) | larp (CNF Build) - GPL-3.0-or-later Xbox Series to Windows D3D12 compatibility layer source (commit 1c2a608). No game files, code, or assets. | HLSL | 7211 |
| 3 | [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | Run macOS applications on your Windows desktop, with a background runtime and integrated app windows. | C++ | 4705 |
| 4 | [openai/mcpfs](https://github.com/openai/mcpfs) | MCP Filesystem Tools | Rust | 2759 |
| 5 | [ibelick/skills](https://github.com/ibelick/skills) | Making things with agents. | Markdown | 2130 |
| 6 | [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | A 326M-parameter decoder-only Transformer trained from scratch on 6.4B tokens using a single RTX 3060 Ti. Includes the full pretraining, SFT, and inference pipeline. | Python | 1756 |
| 7 | [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) | AI assistant and MCP server for Blender: visual chat, scene tools, multi-agent workflows. Works with ChatGPT/GPT, Claude, Gemini, Ollama, OpenCode. Blender AI addon, copilot for 3D, bpy Python scripting, MCP integration. | - | 1581 |
| 8 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | Game-Anything: Play Games. Learn Anything | JavaScript | 1415 |
| 9 | [Futureppo/fuck_baidunetdisk](https://github.com/Futureppo/fuck_baidunetdisk) | 去你妈的限速，百度网盘不限速下载！ | Go | 1334 |
| 10 | [paipiange/uncensored-nsfw-ai-zh](https://github.com/paipiange/uncensored-nsfw-ai-zh) | 无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+） | HTML | 1323 |

<a id="历史榜单"></a>
## 3. 历史榜单

- [2026-W50](archives/2026-W50.md)
- [2026-W49](archives/2026-W49.md)
- [2026-W48](archives/2026-W48.md)
- [2026-W47](archives/2026-W47.md)
- [2026-W32](archives/2026-W32.md)
- [2026-W31](archives/2026-W31.md)

## 4. 它是怎么工作的

- `scripts/fetch_trending.py`:调用 GitHub Search API,取「最近 7 天新建、按 star 排序」的前 10 个仓库,重写本 README 并存档到 `archives/`。
- `.github/workflows/update.yml`:GitHub Actions 每周一上午(北京时间)自动运行脚本,有变化就自动 commit。
- 口径说明:GitHub API 不提供「本周 star 增量」,故采用「本周新建项目 star 数」作为热度近似,与多数 trending 榜单做法一致。
