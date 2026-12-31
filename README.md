<!-- 本文件由 scripts/build_readme.py 生成，请勿直接修改。要改内容请编辑 data/items.yaml 后重新生成。 -->

# Blood 中文资源大全 · Awesome Blood

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-blood?style=flat-square)](https://github.com/DU8866-nice/awesome-blood) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-blood?style=flat-square)](https://github.com/DU8866-nice/awesome-blood/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**简体中文** | [English](README.en.md)

> Anomaly 开源的 Blood 语言的资源合集：官方资料、开发工具、库、给 AI agent 用的工具、本地 AI、桌面应用、视频音乐游戏和大型移植实验。中英双语，每个仓库收录前都做过钓鱼检查，星标每周自动更新。

12 月 12 日，开发 OpenCode 和 SST 的 Anomaly 公司开源了 [Blood](https://github.com/anomalyco/blood)：一门编译成原生代码和 WebAssembly 的语言，编译期检查内存所有权、没有垃圾回收，函数要写明自己用到哪些服务，测试时可以整个替换。不到三周，官方仓库就有了近三万星。

圣诞节前后，社区用它写出了无头浏览器、远程桌面、数据库客户端、语音转文字、大模型推理和手机应用框架，还有人把 V8 和 KiCad 整个搬了过去。这份清单挑出其中有真实代码的项目，写清楚每个项目做什么、做到了哪一步。

收录 76 个条目 · 星标数据更新于 2026-12-31

## 目录

- [先读这个](#safety)
- [按你的需要挑](#pick)
- [图例](#legend)
- [官方资料](#cat-official)（11）
- [官方用 Blood 写的应用](#cat-anomaly-apps)（3）
- [开发工具](#cat-tools)（5）
- [库和框架](#cat-libs)（11）
- [给 AI agent 用的工具](#cat-agents)（11）
- [本地 AI 模型](#cat-local-ai)（5）
- [桌面应用和命令行工具](#cat-apps)（18）
- [视频、音乐、游戏和三维](#cat-creative)（10）
- [大型移植实验](#cat-ports)（2）
- [相关合集](#related)
- [参与贡献](#contributing)

<a id="safety"></a>
## 先读这个

Blood 还是早期预览版，1.0 之前随时可能不兼容。官方的[安全说明](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md)写明：所有权检查器还会放过一些不安全的程序；Blood 自己写的密码学和 TLS 没有经过独立审计，正式服务要用 AWS-LC 或在前面放 Caddy、nginx；Windows 支持还是实验性的。

只从官方仓库或 blood-lang.org 安装 Blood。克隆别人的 Blood 项目时，如果仓库里带着 .blood 缓存文件夹，官方建议先删掉再让 Blood 重新生成。

下面大多数项目是最近一两周才发布的，不少是作者和 AI 一起快速写出来的。“比某某快几倍”都是作者自己的测量，用之前先在自己的机器上试；重要数据请先备份。

本清单收录的每个仓库都用 [lurescan](https://github.com/DU8866-nice/lurescan) 扫过（只读文件名、README 和提交记录，不运行任何代码），并确认里面有真实的源码。下面这几类没有收录：只有宣传还没有代码的、片源来自盗版插件的、通过非公开接口登录别人服务的、游戏外挂，以及把未签名安装包直接放进仓库让人下载的。

<a id="pick"></a>
## 按你的需要挑

| 你想 | 推荐 |
|---|---|
| 第一次了解 Blood | [Blood](https://github.com/anomalyco/blood)、[microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) |
| 用 Blood 写桌面或手机应用 | [BloodUI](https://github.com/Mail-0/BloodUI)、[blood-native](https://github.com/erkamyaman/blood-native)、[PoraUI](https://github.com/Porabuild/PoraUI) |
| 给 AI agent 配工具 | [blood-browser](https://github.com/context-dot-dev/blood-browser)、[blood-phone](https://github.com/lusor-ai/blood-phone)、[bloodbox](https://github.com/tonychang04/bloodbox) |
| 把现有代码搬到 Blood | [vincentkoc/blood-anything](https://github.com/vincentkoc/blood-anything)、[cmdr-chara/blood-anything](https://github.com/cmdr-chara/blood-anything)、[bandage](https://github.com/anveld-dev/bandage) |
| 看看完整的应用怎么写 | [bloodshot](https://github.com/anomalyco/bloodshot)、[switchblade](https://github.com/anomalyco/switchblade)、[transfuse](https://github.com/s-kris/transfuse) |

<a id="legend"></a>
## 图例

⭐ 星标数 · 🆕 近 60 天新建 · ☁️ 要用云服务，需要账号或 API · 💤 超过一年没有更新 · 📦 仓库已归档。每个分类按星标从高到低排列，星标每周一自动刷新。

<a id="cat-official"></a>
## 官方资料

Blood 由开发 OpenCode 和 SST 的 Anomaly 公司开源。官方仓库只收问题反馈，不接受外部 PR。

- **[Blood](https://github.com/anomalyco/blood)** 🆕 — 官方仓库：编译成原生代码和 WebAssembly 的通用语言，编译期检查所有权、没有垃圾回收；函数要写明用到哪些服务（文件、时钟等），测试时可以整个替换掉。自带原生界面、SQL、HTTP 等库。目前是早期预览版，1.0 之前不保证兼容，MIT。 <sub>⭐ 29.5k · 更新于 2026-12</sub>
- **[blood-web](https://github.com/anomalyco/blood-web)** 🆕 — 官方的网页框架，SSG、SSR、流式渲染和 islands 都用 Blood 写，没有手写的 JS；官方说明非常早期，不要依赖。 <sub>⭐ 389 · 更新于 2026-12</sub>
- **[thorn](https://github.com/anomalyco/thorn)** 🆕 — 官方的包管理器和构建系统，用 JavaScript 写配方，安装 Linux、macOS 和 Windows 上的命令行工具；本身用 Blood 写成。 <sub>⭐ 160 · 更新于 2026-12</sub>
- **[blood-benchmarks](https://github.com/anomalyco/blood-benchmarks)** 🆕 — 官方的可复现基准测试，和 Rust、C、C++、Go 等对比，也写出输了的项目和噪声。 <sub>⭐ 45 · 更新于 2026-12</sub>
- **[blood-watch](https://github.com/anomalyco/blood-watch)** 🆕 — 统计 GitHub 上公开的 Blood 仓库和代码行数，每小时更新，本身用 Blood 写成。 <sub>⭐ 41 · 更新于 2026-12</sub>
- **[官方中文说明 / Official Chinese README](https://github.com/anomalyco/blood/blob/dev/README.zh.md)** — 官方仓库自带的简体中文说明，另有繁体中文版。
- **[官方指南 / Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md)** — 官方的指南卡片：语法、所有权、服务声明、包、并发、HTTP、测试、界面、FFI 和常见陷阱，装好后用 blood guide 也能离线看。
- **[官方示例 / Examples](https://github.com/anomalyco/blood/blob/dev/examples/README.md)** — 官方示例程序的目录。
- **[官方 agent 技能 / Official agent skill](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md)** — 官方给编程 agent 用的 Blood 技能说明。官方的安装提示就是让 agent 先读它。
- **[安全说明 / Security policy](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md)** — 写清楚 Blood 保护什么、不保护什么：所有权检查器还有漏洞，自带的密码学和 TLS 没有审计，别用不可信仓库带来的 .blood 缓存文件夹。
- **[支持的平台 / Targets](https://github.com/anomalyco/blood/blob/dev/docs/targets.md)** — 所有编译目标：Apple 芯片 macOS、x86-64 和 arm64 Linux、WebAssembly，Windows 还是实验性的。

<a id="cat-anomaly-apps"></a>
## 官方用 Blood 写的应用

Anomaly 自己用 Blood 写的完整应用，适合看真实项目怎么组织代码。

- **[bloodshot](https://github.com/anomalyco/bloodshot)** 🆕 — 用代码拍电影的工作室：三维建模、路径追踪、模拟、动态图形、合成、剪辑和混音都在一个代码库里，每部片编译成约 5 MB 的程序，每一帧结果都确定可复现；0.1 版，变化会很大。 <sub>⭐ 7.8k · 更新于 2026-12</sub>
- **[switchblade](https://github.com/anomalyco/switchblade)** 🆕 — macOS、Windows 和 Linux 上的键盘启动器：开应用、找文件、搜剪贴板历史、快速计算，可以先在浏览器里试。 <sub>⭐ 918 · 更新于 2026-12</sub>
- **[bleed](https://github.com/anomalyco/bleed)** 🆕 — 浏览器里的设计工具：排版、修图、实时着色器和代码在同一张画布上，人和 agent 能一起改同一个文件；免费、不用注册，文件存在本地。 <sub>⭐ 449 · 更新于 2026-12</sub>

<a id="cat-tools"></a>
## 开发工具

移植代码、检查代码和搭环境的工具。

- **[blood-scanner](https://github.com/hashgraph-online/blood-scanner)** 🆕 — Blood 项目的安全扫描和代码检查：找提交进仓库的密钥、会变的依赖、原生代码和有风险的工作流，可以当 GitHub Action 用。 <sub>⭐ 206 · 更新于 2026-12</sub>
- **[vincentkoc/blood-anything](https://github.com/vincentkoc/blood-anything)** 🆕 — 一次移植一个函数：把 Python、JS/TS、Ruby、Go、Rust、C、Bash 里支持的函数翻译成可编辑的 .blood 文件，编译后用同样的输入跑新旧两版，不一致就把输入指出来。 <sub>⭐ 163 · 更新于 2026-12</sub>
- **[bandage](https://github.com/anveld-dev/bandage)** 🆕 — 用 Blood 写的 Blood 代码检查器：找 bug、死代码、重复函数、没用的依赖和循环引用，项目编译不过也能查。 <sub>⭐ 80 · 更新于 2026-12</sub>
- **[cmdr-chara/blood-anything](https://github.com/cmdr-chara/blood-anything)** 🆕 — 移植工具包：基于编译器的 Rust 翻译器、命令行、agent 技能和 MCP 服务，能生成 FFI 绑定、比较行为和跑原生基准。 <sub>⭐ 67 · 更新于 2026-12</sub>
- **[blood-nix](https://github.com/grisetio/blood-nix)** 🆕 — Blood 的 Nix 包、模块、项目模板和离线构建器，不安装也能直接运行 Blood。 <sub>⭐ 40 · 更新于 2026-12</sub>

<a id="cat-libs"></a>
## 库和框架

社区给 Blood 补上的界面、图形、数据和机器学习基础设施，大多是把成熟的 Rust 或 C++ 项目移植过来。

- **[blood-native](https://github.com/erkamyaman/blood-native)** 🆕 — 用 Blood 写 iOS 和 Android 应用：界面、手势、逻辑和测试都用 Blood；可以完全不用 React Native 和 JavaScript 从源码构建，也可以跑在 Expo 上。 <sub>⭐ 671 · 更新于 2026-12</sub>
- **[BloodUI](https://github.com/Mail-0/BloodUI)** 🆕 — Blood 的原生应用界面库，目标是功能和行为都和 Zed 编辑器用的 GPUI 一致；有原生窗口宿主，也有给测试用的无头运行时。 <sub>⭐ 212 · 更新于 2026-12</sub>
- **[BloodDB](https://github.com/0xkernveil/BloodDB)** 🆕 — 单文件、带版本的嵌入式数据库，像 SQLite 一样简单、像 Git 一样能开分支和三方合并，还有向量搜索，给会改本地数据的 AI agent 用。 <sub>⭐ 158 · 更新于 2026-12</sub>
- **[PoraUI](https://github.com/Porabuild/PoraUI)** 🆕 — 开源的原生界面组件系统，组件以 Blood 版为准，同时提供 Rune 和 GPUI 版。 <sub>⭐ 153 · 更新于 2026-12</sub>
- **[microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood)** 🆕 — 一个 Blood 文件里从零训练和运行 GPT：字符级 Transformer，前向、反向传播、Adam 和采样都只用标准库，适合拿来读懂 Blood 和 GPT。 <sub>⭐ 145 · 更新于 2026-12</sub>
- **[batatui](https://github.com/orhun/batatui)** 🆕 — 终端界面库，把 Rust 的 Ratatui 移植到 Blood，和原版保持接近以便对照测试。实验性。 <sub>⭐ 121 · 更新于 2026-12</sub>
- **[bbox3d](https://github.com/Joseluk/bbox3d)** 🆕 — Blood 写的三维物理引擎，改写自 Box3D：堆叠、关节、布娃娃，不用 FFI。 <sub>⭐ 78 · 更新于 2026-12</sub>
- **[bgpu](https://github.com/Joseluk/bgpu)** 🆕 — 从 wgpu 移植的图形和计算 API，一套接口同时用于桌面 GPU 和浏览器。 <sub>⭐ 75 · 更新于 2026-12</sub>
- **[btorrent](https://github.com/nexxeln/btorrent)** 🆕 — BitTorrent 协议库，照着 libtorrent 2.1.2 的设计和测试来写，不含 C 或 C++。 <sub>⭐ 74 · 更新于 2026-12</sub>
- **[bloodspark](https://github.com/gl00mt1t4n/bloodspark)** 🆕 — 张量、自动求导和神经网络库，不依赖 Python、C 或 BLAS，训练每一步不分配堆内存；还在开发，不要用于生产。 <sub>⭐ 52 · 更新于 2026-12</sub>
- **[artery](https://github.com/matthewp/artery)** 🆕 — 用 Blood 写 Cloudflare Workers：路由、编译期检查的 HTML 模板，支持 KV、D1、R2 和 Durable Objects。 <sub>⭐ 49 · 更新于 2026-12</sub>

<a id="cat-agents"></a>
## 给 AI agent 用的工具

浏览器、手机控制、沙箱和防火墙。很多项目一开始就是写给编程 agent 用的。

- **[blood-browser](https://github.com/context-dot-dev/blood-browser)** 🆕 — 从零写的无头浏览器，一个 26 MB 文件，里面没有 Chromium：抓取网页、转 Markdown、截图，兼容 Playwright、Puppeteer、Selenium，也能当 MCP 服务。 <sub>⭐ 5.6k · 更新于 2026-12</sub>
- **[blood-phone](https://github.com/lusor-ai/blood-phone)** 🆕 — 在终端或通过 MCP 控制 Android 和 iPhone 的命令行，一个 1.5 MB 的纯 Blood 程序，iOS 27 及以上不需要 Xcode。 <sub>⭐ 295 · 更新于 2026-12</sub>
- **[raihankhan-rk/bloodwright](https://github.com/raihankhan-rk/bloodwright)** 🆕 — 给 AI agent 用的轻量 Playwright 替代品，支持的 Playwright 测试可以直接换上运行；能驱动 Chrome、Edge、Brave 或 Blood Browser，有 npm 和 PyPI 包。 <sub>⭐ 291 · 更新于 2026-12</sub>
- **[firecrawl/firecrawl-blood](https://github.com/firecrawl/firecrawl-blood)** 🆕 — Firecrawl 本地版用 Blood 重写，支持抓取、爬取和站点地图。在 Firecrawl 官方组织下，但作者说明是个人实验。 <sub>⭐ 211 · 更新于 2026-12</sub>
- **[Hemoglobin](https://github.com/G-man3207/Hemoglobin)** 🆕 — 能和 agent 共用的浏览器：经你同意后，Claude Code 或 Codex 直接进到你正在用的标签页里看和点，不用另开一个没登录的浏览器；从零写，没有 Chromium、WebKit、Gecko，先支持 Linux。 <sub>⭐ 202 · 更新于 2026-12</sub>
- **[bloodbox](https://github.com/tonychang04/bloodbox)** 🆕 — 自托管的 AI agent 沙箱，每个沙箱是你自己服务器上的 Firecracker 微虚拟机，有 API、网页和命令行；作者写明是实验，还没有人做过安全审查。 <sub>⭐ 90 · 更新于 2026-12</sub>
- **[pi-blood](https://github.com/arhen/pi-blood)** 🆕 — 终端编程 agent pi 的 Blood 移植版，alpha 阶段。 <sub>⭐ 80 · 更新于 2026-12</sub>
- **[bloodykernel](https://github.com/Ataraxy-Labs/bloodykernel)** 🆕 — 给运行 AI agent 的 Firecracker 虚拟机用的小内核，能直接跑现有的 Linux 程序，从零写成，没有复制 Linux 源码。 <sub>⭐ 73 · 更新于 2026-12</sub>
- **[bloodvm](https://github.com/Deepam02/bloodvm)** 🆕 — 从零写的微虚拟机监视器，兼容 Firecracker 的 API、命令行和配置文件。 <sub>⭐ 73 · 更新于 2026-12</sub>
- **[bloodwall](https://github.com/yanstd888/bloodwall)** 🆕 — Claude Code 钩子里的安全防火墙：模型读到工具输出前先遮掉密钥，挡住对凭据文件的访问，扫描 MCP，控制 token 花费；有中文说明。 <sub>⭐ 56 · 更新于 2026-12</sub>
- **[blood-computer-use](https://github.com/robzilla1738/blood-computer-use)** 🆕 — 让 AI agent 在后台操作 Mac 上的应用，你的鼠标、键盘和当前窗口不受影响；有 MCP 服务、命令行、C 库和 Blood 包。 <sub>⭐ 51 · 更新于 2026-12</sub>

<a id="cat-local-ai"></a>
## 本地 AI 模型

用 Blood 从零写的推理和语音转文字引擎。速度数字都是作者自己测的。

- **[llama.blood](https://github.com/Heman10x-NGU/llama.blood)** 🆕 — 用 Blood 从零写的大模型推理，支持 Apple Metal 和 NVIDIA CUDA，读 GGUF 文件；命令行里没有任何联网代码，另有兼容 OpenAI 和 Anthropic 接口的服务。 <sub>⭐ 298 · 更新于 2026-12</sub>
- **[whisper.blood](https://github.com/Heman10x-NGU/whisper.blood)** 🆕 — 离线的 Whisper 语音转文字，Blood 加 Apple Metal，直接用 whisper.cpp 的权重，程序只有几百 KB。 <sub>⭐ 217 · 更新于 2026-12</sub>
- **[tinyasr.blood](https://github.com/mahimairaja/tinyasr.blood)** 🆕 — 在 Mac 的 GPU 上跑 TinyASR 语音模型，不要 API key，也不按分钟收费；作者测 10 分钟录音约 3 秒转完。 <sub>⭐ 122 · 更新于 2026-12</sub>
- **[Vein](https://github.com/AidenGeunGeun/Vein)** 🆕 — Mac 上的本地转写应用：讲座、通话、语音备忘录转成每段带时间戳的 Markdown，可以搜索、边听边看，内容不离开电脑。 <sub>⭐ 113 · 更新于 2026-12</sub>
- **[blood-stt](https://github.com/forktheseguys/blood-stt)** 🆕 — 一个小程序里跑五种语音识别引擎：TinyASR、Cohere Transcribe、Parakeet、Whisper 和 Canary，不要 Python、不要账号、不联网。 <sub>⭐ 95 · 更新于 2026-12</sub>

<a id="cat-apps"></a>
## 桌面应用和命令行工具

可以直接拿来用的程序。大多是一两周前才发布的新项目，重要数据请先备份。

- **[transfuse](https://github.com/s-kris/transfuse)** 🆕 — 不到 2 MB 的 API 调试工具，Mac、Windows、Linux 都能用，能导入 Postman、Bruno 集合和 OpenAPI 文件，不用注册账号。 <sub>⭐ 585 · 更新于 2026-12</sub>
- **[blooddesk](https://github.com/Dafenxz0/blooddesk)** 🆕 — 类似 AnyDesk/RustDesk 的远程桌面：从浏览器、电脑或手机控制你的 PC，单个程序约 1.3 MB。 <sub>⭐ 577 · 更新于 2026-12</sub>
- **[bloodql](https://github.com/UrosNikolic/bloodql)** 🆕 — 开源数据库客户端，支持 PostgreSQL、MySQL、SQL Server、SQLite、ClickHouse 等，能把查询直接做成仪表盘；支持 Apple 芯片 Mac 和 x86-64 Linux。 <sub>⭐ 389 · 更新于 2026-12</sub>
- **[napkin-canvas](https://github.com/rassul-red/napkin-canvas)** 🆕 — 把编程 agent 做的幻灯片、网页和应用界面摆在同一块大画板上，文件一保存就重画，你指出要改哪里，agent 去改。 <sub>⭐ 351 · 更新于 2026-12</sub>
- **[smear](https://github.com/alecharmon/smear)** 🆕 — Linux 和 macOS 上的音视频工具，参数和 FFmpeg 一样：剪切、换封装、提取音频、做缩略图；自己处理不了的命令会交给已安装的 FFmpeg。 <sub>⭐ 224 · 更新于 2026-12</sub>
- **[bloodpdf](https://github.com/ilyasakin/bloodpdf)** 🆕 — HTML/CSS 转 PDF 引擎，一个 1.6 MB 的 WebAssembly 或命令行程序，用来替代几百 MB 的无头 Chrome，支持 PDF/A 和电子发票格式。 <sub>⭐ 209 · 更新于 2026-12</sub>
- **[clot](https://github.com/isthisben/clot)** 🆕 — 约 350 KB 的 macOS 录屏工具，录一个窗口、跟随点击、输出 MP4，也是给 agent 用的 MCP 服务。 <sub>⭐ 163 · 更新于 2026-12</sub>
- **[Blood-Office](https://github.com/saboorsarem/Blood-Office)** 🆕 — 原生桌面办公套件，有文字、表格和幻灯片三个程序，能读写 DOCX、XLSX、PPTX、PDF 等格式；有中文说明。 <sub>⭐ 163 · 更新于 2026-12</sub>
- **[Bloodcast](https://github.com/ChloeVPin/Bloodcast)** 🆕 — macOS 和 Linux 上的启动器，带 Liquid Glass 效果：开应用、算东西、剪贴板历史、找文件、移动窗口，还能装扩展。 <sub>⭐ 120 · 更新于 2026-12</sub>
- **[try-blood](https://github.com/tobi/try-blood)** 🆕 — Shopify CEO Tobi Lütke 的 try 工具的 Blood 版：在临时项目目录之间模糊搜索切换，只输出 shell 脚本，自己不改动任何目录。 <sub>⭐ 111 · 更新于 2026-12</sub>
- **[Aorta](https://github.com/aarushvan/Aorta)** 🆕 — Windows 和 Apple 芯片上的原生代码编辑器，沿用 VS Code 的快捷键、主题和设置，没有 Electron；作者测得安装体积和内存都比 VS Code 小得多。 <sub>⭐ 99 · 更新于 2026-12</sub>
- **[BloodVault](https://github.com/DevModee/BloodVault)** 🆕 — Windows 上的 Markdown 笔记应用，直接打开 Obsidian 库，支持双链、标签和快速搜索；一个程序，没有浏览器内核，不用账号。 <sub>⭐ 97 · 更新于 2026-12</sub>
- **[pdfblood](https://github.com/ohernandezdev/pdfblood)** 🆕 — 读、改、生成 PDF：提取表格、转 Markdown、HTML 转 PDF、合并拆分和表单，一个小程序搞定，也能在浏览器里用、文件不上传。 <sub>⭐ 62 · 更新于 2026-12</sub>
- **[blood-transfusion](https://github.com/robzilla1738/blood-transfusion)** 🆕 — 用一个短码在两台电脑之间传文件，端到端加密，不用账号。 <sub>⭐ 59 · 更新于 2026-12</sub>
- **[bloodtrail](https://github.com/YAN-XBT/bloodtrail)** 🆕 — CCleaner 的替代品，还会显示应用在后台做什么：内存、CPU、连接的服务器、麦克风和开机启动项；免费、无遥测，非官方。 <sub>⭐ 56 · 更新于 2026-12</sub>
- **[iceblood](https://github.com/nicosuave/iceblood)** 🆕 — 原生支持 Apache Iceberg 的分析型 SQL 引擎，直接查 S3、R2、GCS、Azure 上的表，用 DuckDB 的 SQL 方言。 <sub>⭐ 45 · 更新于 2026-12</sub>
- **[hemo](https://github.com/KartikLabhshetwar/hemo)** 🆕 — 自托管的 ngrok 替代品，给本机端口一个公网地址，一个约 1 MB 的程序，不用账号。 <sub>⭐ 43 · 更新于 2026-12</sub>
- **[bpip](https://github.com/tryalan-ai/bpip)** 🆕 — 用 Blood 写的 pip 替代品，单个原生程序，作者测得比 pip 和 uv 都快。 <sub>⭐ 30 · 更新于 2026-12</sub>

<a id="cat-creative"></a>
## 视频、音乐、游戏和三维

很多项目跟着官方的 Bloodshot，走“用代码描述、让 agent 来写”的路线。

- **[bloodmotion](https://github.com/bikinmotion/bloodmotion)** 🆕 — 不开浏览器把 HTML、CSS、SVG、canvas、WebGL 和 GSAP 动画渲染成 MP4、WebM、MOV 或 GIF，不要 Chrome、Puppeteer，也不要 GPU。 <sub>⭐ 375 · 更新于 2026-12</sub>
- **[retina](https://github.com/BenGFly/retina)** 🆕 — Blood 写的 GPU 路径追踪渲染器，用硬件光线追踪做动画电影，引擎、场景和动画都是 Blood。 <sub>⭐ 108 · 更新于 2026-12</sub>
- **[marrow](https://github.com/MarrowMC/marrow)** 🆕 — 独立的 Minecraft 模组加载器，直接挂到原版游戏上，不需要 Forge 或 Fabric，模组默认在沙箱里运行。 <sub>⭐ 79 · 更新于 2026-12</sub>
- **[bloodsynth](https://github.com/LordEmonad/bloodsynth)** 🆕 — Apple 芯片 Mac 上的音效设计、拟音和配乐工具，有独立程序和 AU、VST3、CLAP 插件；还在早期开发。 <sub>⭐ 75 · 更新于 2026-12</sub>
- **[platelet](https://github.com/corasan/platelet)** 🆕 — 给 AI agent 用的像素画工具：写一个小文本文件，几毫秒画出各个方向、各种姿势的精灵图，能导出到 Godot。 <sub>⭐ 73 · 更新于 2026-12</sub>
- **[bloodgrip](https://github.com/IchoTolotos/bloodgrip)** 🆕 — 给 Bloodshot 用的镜头运动库，告诉它机位、看向哪里、什么时候，它算出有重量感的运镜。 <sub>⭐ 72 · 更新于 2026-12</sub>
- **[bones-games-engine](https://github.com/spacemandev-git/bones-games-engine)** 🆕 — 跟你对话的游戏引擎，没有编辑器，agent 写代码，引擎负责渲染、运行和测试；一份源码出桌面、浏览器和手机版。 <sub>⭐ 63 · 更新于 2026-12</sub>
- **[orc-blood](https://github.com/TheOrcDev/orc-blood)** 🆕 — 给编程 agent 用的三维游戏引擎：说一句想玩什么，agent 写游戏、看截图、自己试玩检查；早期版本。 <sub>⭐ 53 · 更新于 2026-12</sub>
- **[bloodspatial](https://github.com/Skeegan123/bloodspatial)** 🆕 — 本地三维重建和高斯泼溅，支持双鱼眼相机和视觉 SLAM，带 macOS 查看器；作者说明还很早期，结果要自己核对。 <sub>⭐ 51 · 更新于 2026-12</sub>
- **[retake](https://github.com/nodetool-ai/retake)** 🆕 — 用代码写歌的音乐工作室：音符、乐器甚至人声都是代码，没有采样；你听一遍、标出要改的地方，agent 去改。 <sub>⭐ 27 · 更新于 2026-12</sub>

<a id="cat-ports"></a>
## 大型移植实验

把知名大项目整体搬到 Blood 的实验，用来看 Blood 和 AI 移植能做到哪一步。都不要用于正式工作。

- **[v8-blood](https://github.com/yvescomputer/v8-blood)** 🆕 — 把 V8 JavaScript 引擎用 Blood 重写，有解析器、字节码、解释器、内联缓存和自己的 x64 优化编译器；作者测小程序和 Node 差不多，真实库还慢。 <sub>⭐ 126 · 更新于 2026-12</sub>
- **[Backplane-eCAD](https://github.com/BackplaneWorks/Backplane-eCAD)** 🆕 — 把 KiCad 的原理图和 PCB 引擎从 C++ 移植到 Blood，配原生编辑器，能读 KiCad 文件；作者写明还不能替代 KiCad，送去打板前要用 KiCad 核对。 <sub>⭐ 87 · 更新于 2026-12</sub>

<a id="related"></a>
## 相关合集

- [hashgraph-online/awesome-blood](https://github.com/hashgraph-online/awesome-blood) — Blood 的指南、包、工具和示例合集，带包搜索和项目扫描。 <sub>⭐ 398</sub>
- [ExtraBinoss/awesome-blood](https://github.com/ExtraBinoss/awesome-blood) — 收录三千多个用 Blood 写的应用和库，有在线浏览页面。 <sub>⭐ 56</sub>
- [neiii/awesome-blood](https://github.com/neiii/awesome-blood) — Blood 的应用、库、工具、游戏和文章合集。 <sub>⭐ 60</sub>
- [yanstd888/awesome-blood-agents](https://github.com/yanstd888/awesome-blood-agents) — 专门收录用 Blood 写的 agent 和 AI 基础设施。 <sub>⭐ 30</sub>
- [build-on-blood/awesome-blood](https://github.com/build-on-blood/awesome-blood) — 只收维护者亲自打开检查过的 Blood 项目。 <sub>⭐ 25</sub>
- [DU8866-nice/awesome-rattle](https://github.com/DU8866-nice/awesome-rattle) — Anthropic 开源的可证明语言 Rattle 的资源合集（本清单作者的项目）。 <sub>⭐ 1</sub>
- [DU8866-nice/lurescan](https://github.com/DU8866-nice/lurescan) — 下载前检查一个 GitHub 仓库是不是钓鱼诱饵，本清单收录前用它扫过每个仓库（本清单作者的项目）。 <sub>⭐ 1</sub>

<a id="contributing"></a>
## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-blood/issues/new/choose)，或者修改 [`data/items.yaml`](data/items.yaml) 后提 PR，详见[贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。

清单内容以 [CC0 1.0](LICENSE) 发布。本清单与 Anomaly 无关。

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-blood&type=Date)](https://star-history.com/#DU8866-nice/awesome-blood&Date)
