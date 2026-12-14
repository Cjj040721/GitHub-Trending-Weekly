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

**Last updated:** 2026-12-14 23:31 (北京时间), automatically generated.

<a id="本周榜单"></a>
## 2. 本周榜单(2026-W51)

| 排名 | 项目 | 简介 | 语言 | ⭐ Star |
| --- | --- | --- | --- | --- |
| 1 | [tiann/iDroid](https://github.com/tiann/iDroid) | Open an app. You're in iOS. | C++ | 12661 |
| 2 | [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Your own uncensored AI on your computer or phone. One command checks your device, picks the best ranked model, installs and tunes it in Ollama. Free, offline, private. | Python | 6568 |
| 3 | [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | Curated list of awesome Claude trading resources. | Python | 4553 |
| 4 | [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | The math behind quant trading bots: 10 levels, 50 formulas, 148 tested Python functions for any trading system. Interview questions included. | Python | 3873 |
| 5 | [anshpay/simbox](https://github.com/anshpay/simbox) | Run Apple's ecosystem at near-native speed on Linux, zero-VM iOS/iPadOS/watchOS/tvOS 27.2 simulators, Mac-free SwiftUI/XCTest dev, and 316ms instant-wake macOS KVM. | Python | 3295 |
| 6 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台 | TypeScript | 3246 |
| 7 | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) | 暂无简介 | - | 3207 |
| 8 | [sai2fast/zword](https://github.com/sai2fast/zword) | The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes. | Rust | 2933 |
| 9 | [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | Curated factory of every free AI API : 89 verified providers, 458 free models & upto 200,000 free requests a month. | Python | 2809 |
| 10 | [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | ACE Music V1 Flash: text to whole songs on your own computer, streamed faster than they play. A looped 2B language model, a DiT and an audio decoder for MLX, PyTorch/vLLM and C++. | Python | 2303 |

<a id="历史榜单"></a>
## 3. 历史榜单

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
