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

**Last updated:** 2026-12-21 15:06 (北京时间), automatically generated.

<a id="本周榜单"></a>
## 2. 本周榜单(2026-W52)

| 排名 | 项目 | 简介 | 语言 | ⭐ Star |
| --- | --- | --- | --- | --- |
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model. | Python | 36899 |
| 2 | [anthropics/rattle](https://github.com/anthropics/rattle) | 暂无简介 | Rust | 26995 |
| 3 | [the-shop/mitnc](https://github.com/the-shop/mitnc) | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive terms for everyone except Anthropic, PBC | - | 15546 |
| 4 | [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi radio becomes a software-defined LTE phone with a SoftSIM, real IP, UDP and TCP sockets. Includes a receive-only cell scanner. | C | 8159 |
| 5 | [saadkamal/opensky](https://github.com/saadkamal/opensky) | The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper. | JavaScript | 6744 |
| 6 | [azakhary/humanoit](https://github.com/azakhary/humanoit) | Open-source 3D character editor for body and face sculpting, strand-based hair grooming, garment design and animation. | JavaScript | 5672 |
| 7 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | Open-source ~10-14 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS. <6 ms capture, DeepSeek / Gemini Live / Ollama / any model + stdio MCP. | Rust | 4647 |
| 8 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | 3D modeling, lighting and path tracing for AI agents. One 1.15 MB file, no dependencies. | Python | 2539 |
| 9 | [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型 | JavaScript | 2426 |
| 10 | [emberian/swarmholler](https://github.com/emberian/swarmholler) | Search Anna’s Archive and other book and paper catalogs offline. Retrieve individual files via BitTorrent or find open-access PDFs by DOI. | Python | 2115 |

<a id="历史榜单"></a>
## 3. 历史榜单

- [2026-W52](archives/2026-W52.md)
- [2026-W51](archives/2026-W51.md)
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
