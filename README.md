<div align="center">

# 山河短剧工作室 · Shanhe Studio (山河卷)

**从第一行故事，到下一幕画面。**  
**Local-first AI Short-Drama, Comic-Drama & Filmmaking Desktop Studio for Windows.**

[![Official Website](https://img.shields.io/badge/Website-shanhe.narratcore.com-DEA052?style=flat-square)](https://shanhe.narratcore.com/)
[![Latest Release](https://img.shields.io/badge/Release-v3.2.1_Windows_x64-16A34A?style=flat-square)](https://shanhe.narratcore.com/download)
[![Package](https://img.shields.io/badge/Portable_EXE-47.0_MB_Zero_Install-2563EB?style=flat-square)](https://shanhe.narratcore.com/download/shanhe.exe)
[![MCP Ready](https://img.shields.io/badge/MCP-shanhe_Local_Server-7C3AED?style=flat-square)](https://shanhe.narratcore.com/features/canvas-mcp)

[🌐 官网主页](https://shanhe.narratcore.com/) · [⬇️ Windows 绿色便携版直连下载](https://shanhe.narratcore.com/download) · [📖 实机图文教程](https://shanhe.narratcore.com/guide) · [🎬 创作工作流](https://shanhe.narratcore.com/workflows) · [✍️ 姊妹产品：执笔工作室](https://shanhe.narratcore.com/zhibi)

</div>

---

> **说明 / Note**：本仓库为 **NarratCore / 山河短剧工作室（山河卷）** 的公开文档、更新日志、MCP 接入示例与社区反馈中心（软件本体为闭源桌面端，全部稿件、素材与 API Key 均留存在用户本机磁盘）。欢迎在 [Issues](https://github.com/wsmdbud/shanhe-studio/issues) 提交使用反馈与功能建议。

---

## 为什么做「山河短剧工作室」？ / Why Shanhe Studio?

用 AI 做短剧、漫剧和影视预演，创作者最常遇到四个真实痛点：
1. **原著与剧本全传云端 SaaS**，既担心版权外泄，又被高价云端积分套餐绑死；
2. **跨镜连戏频频穿帮**（上一镜道具在左手、下一镜莫名换右手，伤口翻边、轴线乱跳），发现时生成费已经扣掉；
3. **批量出图/出视频算不清账**，不知道这一批要花多少钱，失败重试还担心重复扣费；
4. **各家视频中转站 API 协议五花八门**，换一个模型就要重写半天胶水参数。

**山河短剧工作室（山河卷）** 是一款 **47 MB 单文件免安装 Windows 绿色便携桌面应用**：所有剧目、原著、分镜、素材与数据库 100% 沉淀在本机 SQLite 与本地磁盘；自带 API Key 按需直连，也可免 Key 接入本机 Ollama / Codex / Claude Code 等 Agent。

---

## 实机界面一览 / Interface Preview

| 首页沉浸指挥台（琥珀流金主题） | 剧本创作 × 山河导演实时共创 |
| :---: | :---: |
| ![首页指挥台](assets/shanhe-launcher.webp) | ![剧本创作与山河导演](assets/shanhe-workbench.webp) |

| 无限画布 × 11 套透明视频协议与节点连线 | 资产与主体库 × 跨剧全局素材库 |
| :---: | :---: |
| ![无限画布](assets/shanhe-canvas-night.webp) | ![资产与主体库](assets/shanhe-library.webp) |

---

## 核心能力与深度拆解 / Core Capabilities

| 核心模块 | 解决的真实痛点 | 详细介绍 |
| :--- | :--- | :--- |
| **五大联动空间 + 导演草稿保护** | 首页沉浸灵感对话、剧本创作、无限画布、资产与主体库、成片与剪映导出贯通；写分集只落草稿、改资料先弹「待确认修改」对照卡，确稿权牢牢归你 | [产品总览 →](https://shanhe.narratcore.com/shanhe) |
| **无限画布 11 套透明视频协议** | 内置 11 套主流视频生成协议，支持粘贴任意中转站官方 `cURL` / 响应 JSON 自动识别字段、安全干跑预览、500+ 节点视口虚拟化、`@` 联想自动建卡连线、视频无损首尾裁剪与抽音轨 | [视频协议专题 →](https://shanhe.narratcore.com/features/video-protocols) |
| **零手填跨镜连续性核查** | 自动沿镜头序列追踪持械左右手、伤痕侧向、湿透/破损等不可逆服化道状态与轴线方向，静默注入下一镜约束，仅把真实冲突推给导演确认 | [跨镜连续性专题 →](https://shanhe.narratcore.com/features/shot-continuity) |
| **生产级费用账本与 RPM 限速** | 批量生图/生视频前预估费用、发起即冻结单价快照（缺单价诚实标「未定价」不造假）、滑动窗口 RPM 限速、同模型主备故障转移与「仅重试失败项」防重复扣费 | [生成账本专题 →](https://shanhe.narratcore.com/features/usage-ledger) |
| **剪映专业版草稿一键直出** | 支持 5 大主流视频模型方言分段提示词一键复制、出片预检门禁、整集连播、离线 HTML 制片包与 `.srt` 字幕，以及标准剪映专业版草稿文件夹直出 | [剪映草稿专题 →](https://shanhe.narratcore.com/features/jianying-export) |
| **视觉桥 + 表格读取 + 上游 MCP** | 内置 **Vision Bridge**（Windows OCR 优先 + Tesseract 兜底 + 本地/API 视觉模型双后端）与本地视频抽帧工具；零依赖 `.xlsx` 多工作表读取；原生支持标准画布 MCP（`shanhe`）及外部 MCP 接入 | [画布 MCP 专题 →](https://shanhe.narratcore.com/features/canvas-mcp) |
| **本地优先安全与数据防损** | SQLite 启动完整性体检 + `VACUUM INTO` 原子滚动备份自动恢复；三主题极简切换（琥珀流金 / 曜石紫 / 浅色）；升级直接覆盖旧 `山河.exe` 100% 保留本机数据并自动清理旧运行缓存 | [实机教程 →](https://shanhe.narratcore.com/guide) |

---

## 快速开始 / Quick Start

1. **下载运行**：前往 [官网下载页](https://shanhe.narratcore.com/download) 直接下载 Windows x64 单文件绿色便携版 `山河.exe`（约 `47.0 MB`，免安装、无需预装 Node.js，支持断点续传）。
2. **接入模型**：在左下角「设置与模型」配置你的公网 API Key（支持 1 Key 拉取全站语言/生图/视频模型），或零密钥直连本机 Ollama / Codex / Claude Code。
3. **平滑升级**：已有旧版用户下载新版 `山河.exe` 直接覆盖运行即可，所有剧目、草稿、画布与设置保留在 `%LOCALAPPDATA%\山河\data` 中，100% 无损继承。
4. **接入外部 Agent（MCP）**：查看公开配置文档 [docs/mcp-setup.md](docs/mcp-setup.md)。

---

## English Overview

**Shanhe Studio (`山河短剧工作室`)** is a **local-first Windows desktop workbench** built for AI short-drama directors, screenwriters, and indie filmmakers:

- **100% Local Data & BYOK**: Single `47 MB` portable Windows `.exe`. Scripts, reference novels, storyboards, SQLite databases, and rendered assets stay on your own disk. Bring your own OpenAI-compatible / Anthropic / Gemini API keys or connect local endpoints (Ollama, Codex, Claude Code).
- **11 Transparent Video API Protocols**: Configure any video relay/provider with zero black-box lock-in—paste a `cURL` command or sample JSON to auto-map request/polling fields and dry-run before spending credits.
- **Zero-Manual-Entry Shot Continuity**: Automatically tracks prop hands, injury sides, irreversible wardrobe/prop states, and camera axis across shots, silently carrying constraints forward and flagging only real conflicts.
- **Production Cost Ledger & RPM Guard**: Pre-run cost estimates, immutable frozen pricing snapshots, sliding-window RPM rate limiting, same-model primary/backup failover, and retry-failed-only queues.
- **Vision Bridge, Spreadsheets & CapCut/Jianying Export**: Built-in Windows OCR + local/API vision bridge for non-vision LLMs, local video keyframe extraction, `.xlsx` multi-sheet reader with author-confirmed edits, local `shanhe` MCP server, and one-click Jianying/CapCut draft export.

👉 **Download & Documentation**: [https://shanhe.narratcore.com/download](https://shanhe.narratcore.com/download)

---

## 姊妹产品 / Sister Product

- **执笔工作室（ZhiBi Studio）**：面向长篇小说作者的本地免费写作工作台（定尺 / 落笔 / 过筛三步视图、故事正典、44 项写作 Skills、只改问题句的一键精修）→ [了解执笔](https://shanhe.narratcore.com/zhibi) · [执笔精修专题](https://shanhe.narratcore.com/features/novel-polish)

---

## 更新日志与反馈 / Changelog & Feedback

- 完整版本更新历史见 [CHANGELOG.md](CHANGELOG.md)
- 发现问题、提出新需求或适配新视频协议：欢迎直接提交 [GitHub Issue](https://github.com/wsmdbud/shanhe-studio/issues)
- 商务定制与交流联系：`singsuncolor@gmail.com` · [团队按需定制](https://shanhe.narratcore.com/pricing)
