<!-- 创建时间：2026-12-12；功能：Vibe Coding 项目索引；目的：汇总个人 vibe coding 项目介绍与安装包快捷下载入口。 -->

# Vibe Coding Projects

个人 vibe coding 项目集合，均为解决日常开发、工业视觉调试与 AI 编码效率问题的桌面工具，全部开源托管在 GitHub。Windows 为主要平台，部分项目同时提供 Linux 版本。

## 项目总览

| 项目 | 一句话介绍 | 技术栈 | 最新版本 | 安装包 |
| --- | --- | --- | --- | --- |
| [PinReader](https://github.com/BlazarLin/PinReader) | 文档管理工作台：本地管理并阅读 Markdown / HTML / PDF / TXT 技术文档 | Electron + React + TypeScript + SQLite (FTS5) | 0.1.0（未发布 Release） | 需从源码构建 |
| [ImageViewer](https://github.com/BlazarLin/ImageViewer) | 面向日常看图与工业视觉调试的图像查看器 | C++ / Qt / OpenCV | v2.5.4 | Windows 安装版 / 便携版、Ubuntu DEB |
| [Pi-Harbor](https://github.com/BlazarLin/Pi-Harbor) | 本地 Pi 会话的桌面工作台：按项目浏览会话、搜索、继续对话 | C# / .NET 10 / WPF + Avalonia | v2.0.0 | Windows 安装版 / 便携版、Linux DEB / tar.gz |
| [PackageTools](https://github.com/BlazarLin/PackageTools) | 打包助手：把程序目录或 ZIP 制作为中文向导的 Windows 安装包 | .NET（Windows x64 自包含） | 未发布 Release | 需从源码构建 |
| [codexUsageWatch](https://github.com/BlazarLin/codexUsageWatch) | 桌面悬浮窗：实时监视 Codex 剩余用量与重置倒计时 | Python / PyQt5 | v1.3.0 | Windows 安装版 / 便携版 |

## 快捷下载

> 以下为各项目当前最新 Release 的直链（链接已于 2026-12-12 校验可下载）。新版本发布后请以各项目的 [Releases](https://github.com/BlazarLin?tab=releases) 页面为准。

### ImageViewer v2.5.4（2026-11-25）

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| [ImageViewer-2.5.4-windows-x64-setup.exe](https://github.com/BlazarLin/ImageViewer/releases/download/v2.5.4/ImageViewer-2.5.4-windows-x64-setup.exe) | Windows 安装版：按当前用户安装，无需管理员，自动创建快捷方式 | 15.6 MB |
| [ImageViewer-2.5.4-windows-x64.zip](https://github.com/BlazarLin/ImageViewer/releases/download/v2.5.4/ImageViewer-2.5.4-windows-x64.zip) | Windows 便携版：解压即用 | 19.6 MB |
| [ImageViewer-2.5.4-linux-x64.deb](https://github.com/BlazarLin/ImageViewer/releases/download/v2.5.4/ImageViewer-2.5.4-linux-x64.deb) | Ubuntu DEB：要求 Ubuntu 22.04+，内置 Qt / OpenCV 运行库 | 52.5 MB |

[版本说明与 SHA-256](https://github.com/BlazarLin/ImageViewer/releases/tag/v2.5.4) · 两种 Windows 包均无需预装 Qt / OpenCV。

### Pi-Harbor v2.0.0（2026-12-11）

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| [Pi-Harbor-Setup-win-x64.exe](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.0.0/Pi-Harbor-Setup-win-x64.exe) | Windows 安装版：当前用户安装、开始菜单入口，支持升级与卸载 | 54.7 MB |
| [Pi-Harbor-win-x64.zip](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.0.0/Pi-Harbor-win-x64.zip) | Windows 便携版（WPF）：解压后运行 `Pi-Harbor.exe` | 78.8 MB |
| [Pi-Harbor-Avalonia-win-x64.zip](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.0.0/Pi-Harbor-Avalonia-win-x64.zip) | Windows 便携版（Avalonia，2.0 Obsidian Command 全新界面）：解压后运行 `Pi-Harbor-Avalonia.exe` | 74.3 MB |
| [pi-harbor_2.0.0_amd64.deb](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.0.0/pi-harbor_2.0.0_amd64.deb) | Ubuntu / Debian：安装到 `/opt/pi-harbor`，提供 `pi-harbor` 命令与桌面图标 | 35.7 MB |
| [Pi-Harbor-linux-x64.tar.gz](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.0.0/Pi-Harbor-linux-x64.tar.gz) | Linux 便携版：解压后运行 `Pi-Harbor-Avalonia`，或执行包内 `install-linux.sh` | 45.1 MB |

[版本说明与 SHA256SUMS](https://github.com/BlazarLin/Pi-Harbor/releases/tag/v2.0.0) · 已验证 Pi 0.85.1、Windows 10/11 x64、Ubuntu 24.04 x64。

### codexUsageWatch v1.3.0（2026-10-08）

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| [CodexUsageWatch-Setup-1.3.0.exe](https://github.com/BlazarLin/codexUsageWatch/releases/download/v1.3.0/CodexUsageWatch-Setup-1.3.0.exe) | 安装版：用户级安装、免管理员，可选桌面快捷方式与开机自启，自带卸载器 | 36.6 MB |
| [CodexUsageWatch-portable-win64.zip](https://github.com/BlazarLin/codexUsageWatch/releases/download/v1.3.0/CodexUsageWatch-portable-win64.zip) | 便携版：解压即用 | 36.3 MB |

[版本说明](https://github.com/BlazarLin/codexUsageWatch/releases/tag/v1.3.0) · 需本机已安装并登录 Codex CLI（`codex login`）。

### PinReader 与 PackageTools

这两个项目目前没有发布 Release 或 Tag，没有可直接下载的安装包，需要从源码构建：

- **PinReader**：`npm install && npm run package:win`（生成 Windows 安装包 / 绿色版）。
- **PackageTools**：仓库内提供 `build.cmd` / `build.ps1` 构建脚本。

## 项目详细介绍

### PinReader（产品名 DocWorkbench — 文档管理工作台）

- **定位**：面向开发、技术与需求文档的本地桌面管理与阅读工作台（Windows 优先）。
- **核心能力**：
  - 跨目录零冗余管控：从资源管理器拖拽 `.md` / `.html` / `.pdf` / `.txt` 文件或整个文件夹入库，默认原路径引用，可按需「收纳托管」复制到私有存储区。
  - 阅读流转：待读 → 阅读中 → 已读 → 常驻参考 / 归档，支持断点续读、多维分类与标签筛选。
  - 统一多格式内置阅读器：Markdown（GFM 表格、代码高亮、Mermaid、TOC）、HTML（沙箱隔离）、PDF（PDF.js，页码记忆）、TXT。
  - SQLite FTS5 全文检索、源文件变更与失链检测、文档级笔记与定位摘录、双栏分屏对照、版本快照 Diff。
  - 可选 AI 速读 / 分诊 / 划词问答，支持 OpenAI 兼容接口与 Ollama 本地模型。
- **源码**：<https://github.com/BlazarLin/PinReader>

### ImageViewer

- **定位**：面向日常看图与工业视觉调试的桌面图像查看器（Windows / Ubuntu）。
- **核心能力**：
  - 常见格式（PNG / JPEG / BMP / TIFF / WebP / GIF），支持中文路径、拖放、命令行打开。
  - 光标锚定缩放、缩放预设、高倍率像素网格、8 倍局部放大镜（Ctrl+M）、状态栏实时坐标与 RGBA 值。
  - 亮度 / 对比度 / Gamma / 灰度与通道查看；平滑、锐化、阈值、边缘、形态学等 OpenCV 预处理。
  - 通道并排视图（RGB / HSV）、原图与处理图分割对比、JSON 参数预设。
  - ROI 通道统计（最小值、最大值、均值、标准差）与多通道直方图。
- **源码**：<https://github.com/BlazarLin/ImageViewer>

### Pi-Harbor

- **定位**：Pi Session Desk — 本地 Pi 会话的桌面工作台（Windows + Linux），无需启动本地 Web 服务。
- **核心能力**：
  - 自动检索本机 Pi 会话并按真实目录分组，终端创建的会话同样进入列表、搜索和统计。
  - 「最近 10 个对话」可折叠分组，跨文件夹按最后交流时间倒序，悬停显示时间差与项目目录。
  - 全局搜索、按项目快捷新建会话、`@` 或 `/file` 引用文件候选、粘贴图片与图片预览，继续文字与图片对话。
  - 整轮思考与工具步骤折叠，每日 Token 方格与最近 28 天用量统计。
  - Windows 原生 WPF 前端；Linux 与跨平台版使用 Avalonia 前端，共用同一套数据层和视图模型。
- **源码**：<https://github.com/BlazarLin/Pi-Harbor>

### PackageTools（打包助手）

- **定位**：将可运行程序目录、文件夹或 ZIP 制作为 Windows 安装包，适合工业软件及依赖环境交付。
- **核心能力**：
  - 中文安装向导；可勾选源目录下需要交付的文件或文件夹，主 EXE 可留空做纯文件 / 模型 / 依赖库打包。
  - 多配置复用、自定义文字版本号（如 `3.0.6.3I5-RC1`）、50 款内置图标或自定义 ICO、可固定客户安装目录。
  - 升级备份：先完成并校验旧程序备份再安装；保留现场配置（已有内容不覆盖，卸载时保留）；显式列出废弃文件，升级时定向清理。
  - 路径检查、打包进度与日志；超出单文件大小限制时自动改为 EXE 加 BIN 分卷。
  - 发布版为 Windows x64 自包含程序，接收方无需另装 .NET。
- **源码**：<https://github.com/BlazarLin/PackageTools>

### codexUsageWatch

- **定位**：Windows 桌面悬浮窗，实时监视 Codex(GPT) 剩余用量与重置倒计时。
- **核心能力**：
  - 圆环仪表 + 健康配色（剩余 <30% 琥珀、<15% 红），倒计时显示下次重置时间。
  - 每 30 分钟自动查询，支持手动刷新；窗口可拖拽、置顶、缩放，位置与尺寸自动记忆。
  - 经 Codex CLI 官方 `app-server` 接口（`account/rateLimits/read`）查询配额，不触碰 `auth.json`，无掉登录风险。
  - 无控制台静默运行；仓库另附命令行版本 `codex_usage.py` 便于脚本化调用。
- **源码**：<https://github.com/BlazarLin/codexUsageWatch>

## 使用提示

- 以上应用均为未签名的开源程序，首次运行若出现 Windows SmartScreen 提示，点击「更多信息 → 仍要运行」即可。
- 便携版解压到任意目录直接运行；安装版均为按当前用户安装，不需要管理员权限。
- 安装包完整性可通过各 Release 页附带的 SHA-256 / SHA256SUMS 文件校验。
