<!-- 创建时间：2026-12-12；功能：Vibe Coding 项目索引；目的：汇总个人 vibe coding 项目介绍、界面截图与安装包快捷下载入口。最后同步：2026-12-12。 -->

# Vibe Coding Projects

个人 vibe coding 项目集合，均为解决日常开发、工业视觉调试与 AI 编码效率问题的桌面工具，全部开源托管在 GitHub。Windows 为主要平台，部分项目同时提供 Linux 版本。

## 项目总览

| 项目 | 一句话介绍 | 技术栈 | 最新版本 | 最近提交 | 安装包 |
| --- | --- | --- | --- | --- | --- |
| [PinReader](https://github.com/BlazarLin/PinReader) | 文档管理工作台：不搬运原文件，统一停靠取阅分散在各目录的 Markdown / HTML / PDF / TXT / 图片文档 | Electron + React + TypeScript + SQLite (FTS5) | 0.1.0（未发布 Release） | 2026-12-12 | 需从源码构建 |
| [ImageViewer](https://github.com/BlazarLin/ImageViewer) | 面向日常看图与工业视觉调试的图像查看器 | C++ / Qt / OpenCV | v2.5.4 | 2026-11-25 | Windows 安装版 / 便携版、Ubuntu DEB |
| [Pi-Harbor](https://github.com/BlazarLin/Pi-Harbor) | 本地 Pi 会话的桌面工作台：按项目浏览会话、搜索、继续对话 | C# / .NET 10 / Avalonia（跨平台）+ WPF | v2.1.0 | 2026-12-12 | Windows 跨平台版 / WPF 传统版、Linux DEB / tar.gz |
| [PackageTools](https://github.com/BlazarLin/PackageTools) | 打包助手：把程序目录或 ZIP 制作为中文向导的 Windows 安装包 | .NET（Windows x64 自包含） | 未发布 Release | 2026-11-13 | 需从源码构建 |
| [codexUsageWatch](https://github.com/BlazarLin/codexUsageWatch) | 桌面悬浮窗：实时监视 Codex 剩余用量与重置倒计时 | Python / PyQt5 | v1.3.0 | 2026-10-08 | Windows 安装版 / 便携版 |

## 快捷下载

> 以下为各项目当前最新 Release 的直链（链接与文件大小已于 2026-12-12 校验）。新版本发布后请以各项目的 [Releases](https://github.com/BlazarLin?tab=releases) 页面为准。

### ImageViewer v2.5.4（2026-11-25）

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| [ImageViewer-2.5.4-windows-x64-setup.exe](https://github.com/BlazarLin/ImageViewer/releases/download/v2.5.4/ImageViewer-2.5.4-windows-x64-setup.exe) | Windows 安装版：按当前用户安装，无需管理员，自动创建快捷方式 | 15.6 MB |
| [ImageViewer-2.5.4-windows-x64.zip](https://github.com/BlazarLin/ImageViewer/releases/download/v2.5.4/ImageViewer-2.5.4-windows-x64.zip) | Windows 便携版：解压即用 | 19.6 MB |
| [ImageViewer-2.5.4-linux-x64.deb](https://github.com/BlazarLin/ImageViewer/releases/download/v2.5.4/ImageViewer-2.5.4-linux-x64.deb) | Ubuntu DEB：要求 Ubuntu 22.04+，内置 Qt / OpenCV 运行库 | 52.5 MB |

[版本说明与 SHA-256](https://github.com/BlazarLin/ImageViewer/releases/tag/v2.5.4) · 两种 Windows 包均无需预装 Qt / OpenCV。

### Pi-Harbor v2.1.0（2026-12-12）

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| [Pi-Harbor-Avalonia-win-x64.zip](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.1.0/Pi-Harbor-Avalonia-win-x64.zip) | **推荐** · Windows 跨平台桌面版（Avalonia，2.1 全新界面）便携版：解压后运行 `Pi-Harbor-Avalonia.exe` | 74.4 MB |
| [Pi-Harbor-Setup-win-x64.exe](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.1.0/Pi-Harbor-Setup-win-x64.exe) | Windows 传统 WPF 安装版：当前用户安装、开始菜单入口，支持升级与卸载 | 54.7 MB |
| [Pi-Harbor-win-x64.zip](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.1.0/Pi-Harbor-win-x64.zip) | Windows 传统 WPF 便携版：解压后运行 `Pi-Harbor.exe` | 78.9 MB |
| [pi-harbor_2.1.0_amd64.deb](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.1.0/pi-harbor_2.1.0_amd64.deb) | Ubuntu / Debian（跨平台版）：安装到 `/opt/pi-harbor`，提供 `pi-harbor` 命令与桌面图标 | 35.7 MB |
| [Pi-Harbor-linux-x64.tar.gz](https://github.com/BlazarLin/Pi-Harbor/releases/download/v2.1.0/Pi-Harbor-linux-x64.tar.gz) | Linux 便携版（跨平台版）：解压后直接运行，或执行包内 `install-linux.sh` | 45.1 MB |

[版本说明与 SHA256SUMS](https://github.com/BlazarLin/Pi-Harbor/releases/tag/v2.1.0) · 已验证 Pi 0.85.1、Windows 10/11 x64、Ubuntu 24.04 x64。所有包均自带 .NET 运行库。

> 说明：v2.1.0 Release 的实际资产仍同时包含 WPF 传统版（`Pi-Harbor-Setup-win-x64.exe`、`Pi-Harbor-win-x64.zip`）与 Avalonia 跨平台版（`Pi-Harbor-Avalonia-win-x64.zip`）。上游已宣布后续版本统一为 Avalonia 打包、不再发布 WPF 版，届时安装包命名以各版本 Release 页为准。

### codexUsageWatch v1.3.0（2026-10-08）

| 文件 | 说明 | 大小 |
| --- | --- | --- |
| [CodexUsageWatch-Setup-1.3.0.exe](https://github.com/BlazarLin/codexUsageWatch/releases/download/v1.3.0/CodexUsageWatch-Setup-1.3.0.exe) | 安装版：用户级安装、免管理员，可选桌面快捷方式与开机自启，自带卸载器 | 36.6 MB |
| [CodexUsageWatch-portable-win64.zip](https://github.com/BlazarLin/codexUsageWatch/releases/download/v1.3.0/CodexUsageWatch-portable-win64.zip) | 便携版：解压即用 | 36.3 MB |

[版本说明](https://github.com/BlazarLin/codexUsageWatch/releases/tag/v1.3.0) · 需本机已安装并登录 Codex CLI（`codex login`）。

### PinReader 与 PackageTools

这两个项目目前没有发布 Release 或 Tag，没有可直接下载的安装包，需要从源码构建：

- **PinReader**（Node.js 24+）：`npm install && npm run package:win` 生成直装版 `PinReader-Setup-<version>.exe`，`npm run package:win:all` 同时生成便携版 `PinReader-Portable-<version>.exe`。仓库已内置 GitHub Actions 发版流水线，推送 `v*` 格式 Tag 或在 Actions 页手动触发 `Release Windows` 工作流，即可自动构建并发布带安装包与 `SHA256SUMS.txt` 的 Release。
- **PackageTools**：仓库内提供 `build.cmd` / `build.ps1` 构建脚本。

## 项目详细介绍

### PinReader

- **定位**：面向开发、技术与研究文档的本地桌面管理与阅读工作台（Windows 优先）。核心理念是「不搬运原文件」：项目文档、需求稿、技术调研、论文 PDF 继续留在各自的仓库与文件夹中，PinReader 通过原路径轻量索引把它们「钉」进统一工作台。
- **界面截图**：

![PinReader 工作台主页](docs/images/PinReader/01-dashboard.png)

**工作台主页**：「正在阅读」进度卡片、「待读队列」、`MD / HTML / PDF / TXT / 图片` 顶栏一键快筛与侧栏「全部笔记」计数。

![PinReader 阅读区与笔记抽屉段落高亮](docs/images/PinReader/02-reader-notes.png)

**阅读区与笔记抽屉**：70px 极薄单行工具条最大化内容视口，右侧笔记抽屉点击「跳转原文」自动定位并高亮对应段落。

![PinReader 双栏分屏对照阅读](docs/images/PinReader/03-split-view.png)

**双栏分屏对照阅读**：任意两篇文档左右分屏，支持拖拽调宽、50/50 均分与左右互换。

![PinReader 全部笔记管理中心](docs/images/PinReader/04-notes-manager.png)

**全部笔记管理中心**：集中汇总全库划词摘录与批注，支持实时搜索、按文档 / 分类筛选与「跳转原文」。

- **核心能力**：
  - 拖拽入库，默认「待读」：从资源管理器拖拽 `.md` / `.html` / `.pdf` / `.txt` / 图片文件或整个文件夹，原路径零冗余引用；可按需「收纳托管」复制到工作台私有目录。
  - 阅读流转：待读 → 阅读中 → 已读 → 常驻参考 / 归档，精确断点续读，按格式、分类、标签多维筛选。
  - 全格式统一内置阅读器：Markdown（GFM 表格、代码高亮、Mermaid、本地图片、TOC）、HTML（`local-doc://` 只读协议 + 沙箱隔离）、PDF（PDF.js，缩放、大纲、页码记忆）、TXT（等宽 / 阅读双模式、行号、页内查找）、图片（缩放、平移、旋转）。
  - 极薄单行阅读条与「真专注模式」（`F11`）。
  - 划词一键加入笔记，自动记录段落 / 页码 / 标题锚点，点击笔记回跳并高亮原文。
  - SQLite FTS5 全文检索（`Ctrl + K`）：跨库检索标题、路径、标签、笔记与正文，带命中摘要高亮。
  - 多标签页与双栏分屏对照阅读，重启后自动恢复工作区会话与阅读进度。
  - 目录自动监听（`chokidar`）、全库失链 / 修改巡检、一键批量重定位、外部编辑器联动。
  - 双向文档关联（需求 ↔ 设计 ↔ 实现 ↔ 参考）与文本版本快照 Diff。
  - 可选 AI 速读 / 分诊 / 划词问答：支持 OpenAI 兼容接口或本地 Ollama，默认关闭。
- **源码**：<https://github.com/BlazarLin/PinReader>

### ImageViewer

- **定位**：面向日常看图与工业视觉调试的桌面图像查看器（Windows / Ubuntu）。
- **界面截图**：

![ImageViewer 小缩略图与统一分析面板](docs/images/ImageViewer/260908首版界面.png)

- **核心能力**：
  - 常见格式（PNG / JPEG / BMP / TIFF / WebP / GIF），支持中文路径、拖放、命令行打开。
  - 光标锚定缩放、缩放预设、高倍率像素网格、8 倍局部放大镜（Ctrl+M）、状态栏实时坐标与 RGBA 值。
  - 亮度 / 对比度 / Gamma / 灰度与通道查看；平滑、锐化、阈值、边缘、形态学等 OpenCV 预处理。
  - 通道并排视图（RGB / HSV）、原图与处理图分割对比、JSON 参数预设。
  - ROI 通道统计（最小值、最大值、均值、标准差）与多通道直方图。
- **源码**：<https://github.com/BlazarLin/ImageViewer>

### Pi-Harbor

- **定位**：Pi Session Desk — 本地 Pi 会话的桌面工作台（Windows + Linux），无需启动本地 Web 服务。2.1 起主推基于 Avalonia 的跨平台桌面版；上游已宣布后续版本统一为 Avalonia 打包、停止发布 Windows 传统 WPF 版（v2.1.0 Release 中仍提供 WPF 安装版与便携版）。
- **界面截图**（2.1.0，独立合成数据）：

![Pi Harbor 2.1.0 主对话界面与右侧状态栏](docs/images/Pi-Harbor/v2-chat-inspector-quote.png)

**主对话界面**：顶置多会话标签条、LaTeX 公式渲染、输出文件卡片（右键选择打开方式）、右侧可折叠状态栏与输入框独立引用占位块。

![Pi Harbor 2.1.0 Overview 与历史使用率曲线](docs/images/Pi-Harbor/v2-overview-trend.png)

**Overview 首页**：以 `M` 为单位的用量统计、小时 / 天 / 月 / 年四档历史使用率曲线与 28 天热力方格。

![Pi Harbor 2.1.0 输入补全与文件标签](docs/images/Pi-Harbor/v2-composer-completion.png)

**输入区**：`@` 文件补全、紧凑文件标签与底部胶囊模型选择器。

![Pi Harbor 2.1.0 最小窗口自适应布局](docs/images/Pi-Harbor/v2-compact-minwindow.png)

**最小窗口自适应**：`960×640` 下紧凑工具步骤折叠、代码块一键复制与表格排版。

- **核心能力**：
  - 自动检索本机 Pi 会话并按真实目录分组，终端创建的会话同样进入列表、搜索和统计。
  - 全新跨平台 Obsidian Command 界面：50px 矢量图标窄轨、会话抽屉、顶置多会话标签条、居中紧凑阅读流，模型切换集成至底部悬浮输入胶囊。
  - 右侧可折叠会话状态栏（`Ctrl+I`）：上一轮完成耗时、上轮消耗、当前对话累计 Tokens 与输入 / 输出 / 缓存占比、工具执行汇总与涉及文件清单。
  - 划选文字即刻浮现「引用」条，引用以独立占位块加入输入框，不污染正文输入。
  - LaTeX 公式渲染；输出中真实存在的本地文件渲染为交互卡片，右键可选择「打开方式」或在文件管理器中定位。
  - 全局搜索（`Ctrl+Shift+F`）覆盖会话名称、项目路径与全部已保存消息；`@` 引用文件，`/` 选择 Pi 命令、模板或 skill；粘贴图片与缩略图预览。
  - 归档 / 未读标记与批量整理；每个会话使用独立 Pi 进程，可并行处理；完成后触发系统通知、侧栏未读与任务栏角标。
  - 模型思考与流式交互动画，流式过程实时计时。
- **源码**：<https://github.com/BlazarLin/Pi-Harbor>

### PackageTools（打包助手）

- **定位**：将可运行程序目录、文件夹或 ZIP 制作为 Windows 安装包，适合工业软件及依赖环境交付。
- **界面截图**：

![打包设置](docs/images/PackageTools/packaging.png)

**打包设置**：选择程序目录或 ZIP、勾选交付内容、填写软件名称 / 版本 / 安装目录并选择图标。

![高级设置：权限、保留配置与废弃文件](docs/images/PackageTools/advanced.png)

**高级设置**：安装权限、更新时保留的现场配置与废弃文件清单。

![50 款内置图标](docs/images/PackageTools/icons.png)

- **核心能力**：
  - 中文安装向导；可勾选源目录下需要交付的文件或文件夹，主 EXE 可留空做纯文件 / 模型 / 依赖库打包。
  - 多配置复用、自定义文字版本号（如 `3.0.6.3I5-RC1`）、50 款内置图标或自定义 ICO、可固定客户安装目录。
  - 升级备份：先完成并校验旧程序备份再安装；保留现场配置（已有内容不覆盖，卸载时保留）；显式列出废弃文件，升级时定向清理。
  - 路径检查、打包进度与日志；超出单文件大小限制时自动改为 EXE 加 BIN 分卷。
  - 发布版为 Windows x64 自包含程序，接收方无需另装 .NET。
- **源码**：<https://github.com/BlazarLin/PackageTools>

### codexUsageWatch

- **定位**：Windows 桌面悬浮窗，实时监视 Codex(GPT) 剩余用量与重置倒计时。
- **界面截图**：

![codexUsageWatch 悬浮窗](docs/images/codexUsageWatch/widget.png)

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
- 界面截图取自各项目仓库的 `docs/` 目录，本地副本位于本仓库 `docs/images/<项目名>/`，各项目更新截图后需同步替换。
